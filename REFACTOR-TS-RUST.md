# Headroom 重构方案：TypeScript + Rust + Fjall + LanceDB

> 本文档记录对 Headroom 项目的系统性分析，以及将三层栈（Python + TypeScript + Rust）简化为两层栈（TypeScript + Rust）的完整设计方案，同时将四个存储后端统一为 Fjall + LanceDB。

---

## 目录

1. [现状分析](#一现状分析)
2. [问题诊断](#二问题诊断)
3. [目标架构](#三目标架构)
4. [Rust 层变更](#四rust-层变更)
5. [存储层设计](#五存储层设计)
6. [TypeScript 层设计](#六typescript-层设计)
7. [二进制分发](#七二进制分发)
8. [迁移计划](#八迁移计划)
9. [不变量保证](#九不变量保证)

---

## 一、现状分析

### 1.1 当前三层架构

```
Python 层（CLI + Framework Adapters）
    ↓ PyO3
Rust 层（headroom-core + headroom-proxy）
    ↓
存储层（SQLite + DashMap + Redis + Qdrant）
```

TypeScript SDK 作为独立的 HTTP 客户端，调用代理服务器，不包含任何压缩逻辑：

```
TypeScript SDK → HTTP → Rust proxy
```

### 1.2 Python 层做了什么

通过并行子代理对全部源码的深度分析，Python 层的实际工作只有两件事：

1. **消息格式转换**：将各框架（LangChain、Agno、Strands）的消息格式转换为 OpenAI 标准格式，交给 `TransformPipeline` 压缩，再转换回来
2. **CLI 工具**：`headroom proxy`、`headroom wrap`、`headroom learn` 等命令

三个主要集成的核心代码几乎完全相同：

```python
# agno/model.py, strands/model.py, langchain/chat_model.py —— 都是这一行
result = self.pipeline.apply(messages=openai_messages, model=model, model_limit=model_limit)
```

Python 层本身**不包含**任何压缩逻辑，压缩全部由 Rust 完成（`headroom-core` 通过 PyO3 暴露）。

### 1.3 四个存储后端

| 后端 | 用途 | 问题 |
|------|------|------|
| `DashMap` LRU | 开发/测试时的内存 CCR 存储 | 进程退出后丢失 |
| SQLite (WAL) | 生产默认 CCR 持久化 | 已有 Fjall 可替代 |
| Redis（可选） | 多主机水平扩展 | 需要独立服务进程 |
| Qdrant | 语义缓存 + 跨代理记忆向量搜索 | 需要独立服务进程 |

四个后端解决的问题：KV 存储、TTL、并发安全、向量相似度搜索。维护四套后端带来了不必要的复杂性。

---

## 二、问题诊断

### 2.1 Python 没有技术必要性

Python 在这个项目中仅作为"胶水层"存在：

- **格式转换**：TypeScript 完全可以做相同的工作
- **CLI 工具**：Bun/Deno/Node.js 均可实现，Claude Code 本身就是 TypeScript CLI
- **Rust 绑定**：`napi-rs` 是 TypeScript 侧成熟的 Rust 绑定方案，对标 PyO3

Python 存在的历史原因：
- 项目最初以 Python 为主要语言
- LangChain、Agno、Strands 是 Python-first 框架
- PyPI 是 AI 开发者的主要包管理器

**以上均不适用于用户群体为 npm 生态的场景。**

### 2.2 存储分散的根源

没有一个嵌入式数据库能同时覆盖"高频 KV + TTL"和"向量搜索"，因此历史上选择了多个专用工具。但 2025 年的新项目已能解决这个问题：

- **Fjall 3.0**：纯 Rust LSM-tree，原生 TTL（Compaction Filter），多 Keyspace，线程安全
- **LanceDB**：纯 Rust，嵌入式，向量搜索（HNSW/IVF）+ 列式存储，无需服务器进程

两个库均可嵌入 Rust 进程，无需外部服务，完全符合 local-first 原则。

---

## 三、目标架构

### 3.1 新两层架构

```
┌──────────────────────────────────────────────────────┐
│                  TypeScript 层                        │
│                                                      │
│  headroom-cli (Bun)                                  │
│  ├── proxy        wrap        stats        learn     │
│                                                      │
│  headroom-ai (npm package)                           │
│  ├── adapters/openai.ts      withHeadroom(client)    │
│  ├── adapters/anthropic.ts   withHeadroom(client)    │
│  ├── adapters/vercel-ai.ts   headroomMiddleware()    │
│  ├── adapters/langchain.ts   withHeadroom(model)     │
│  └── adapters/gemini.ts      withHeadroom(client)    │
│                                                      │
└──────────────────────┬───────────────────────────────┘
                       │ napi-rs (.node binary)
┌──────────────────────▼───────────────────────────────┐
│                   Rust 层                             │
│                                                      │
│  headroom-core    压缩算法（不变）                     │
│  headroom-store   统一存储（新增）                     │
│  headroom-proxy   Axum 代理（小改）                   │
│  headroom-napi    TS 绑定（替换 headroom-py）          │
│                                                      │
└──────────────────────┬───────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────┐
│                  存储层                               │
│                                                      │
│  Fjall 3.0        KV + TTL + multi-keyspace          │
│  LanceDB          向量搜索 + 列式存储                  │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### 3.2 与现有架构对比

| 维度 | 现在 | 目标 |
|------|------|------|
| 语言层数 | 3（Python + TS + Rust） | 2（TS + Rust） |
| Python 绑定 | PyO3 (`headroom-py`) | 删除 |
| TS 绑定 | HTTP 调代理 | napi-rs（进程内） |
| 存储后端数 | 4（DashMap + SQLite + Redis + Qdrant） | 2（Fjall + LanceDB） |
| 发布渠道 | PyPI + npm | npm only |
| 用户安装 | `pip install` 或 `npm install` | `npm install` |
| 压缩延迟（Library 模式） | HTTP RTT + 压缩时间 | 仅压缩时间（进程内） |

---

## 四、Rust 层变更

### 4.1 Workspace 结构

```toml
# Cargo.toml
[workspace]
members = [
    "crates/headroom-core",    # 不变（所有压缩算法）
    "crates/headroom-store",   # 新增（统一存储层）
    "crates/headroom-proxy",   # 小改（换存储后端）
    "crates/headroom-napi",    # 新增（替换 headroom-py）
    "crates/headroom-parity",  # 不变（对标测试）
]
# 删除: crates/headroom-py
```

### 4.2 headroom-napi（新 crate）

```
crates/headroom-napi/
├── Cargo.toml
├── build.rs          # napi-rs 代码生成
├── src/
│   ├── lib.rs        # #[napi] 入口
│   ├── compress.rs   # compress() 暴露
│   ├── retrieve.rs   # retrieve() 暴露
│   └── types.rs      # JS ↔ Rust 类型映射
└── index.js          # 平台 .node 加载逻辑（由 @napi-rs/cli 生成）
```

```toml
# crates/headroom-napi/Cargo.toml
[lib]
crate-type = ["cdylib"]

[dependencies]
napi        = { version = "2", features = ["async", "napi4"] }
napi-derive = "2"
headroom-core  = { path = "../headroom-core" }
headroom-store = { path = "../headroom-store" }
tokio = { version = "1", features = ["rt-multi-thread"] }
serde_json = { workspace = true }
```

**核心暴露接口：**

```rust
// crates/headroom-napi/src/compress.rs
use napi_derive::napi;

#[napi(object)]
pub struct JsCompressResult {
    pub messages:           Vec<serde_json::Value>,
    pub tokens_before:      u32,
    pub tokens_after:       u32,
    pub tokens_saved:       u32,
    pub compression_ratio:  f64,
    pub transforms_applied: Vec<String>,
    pub ccr_hashes:         Vec<String>,
    pub compressed:         bool,
}

#[napi]
pub async fn compress(
    messages: Vec<serde_json::Value>,
    model:    String,
    options:  Option<JsCompressOptions>,
) -> napi::Result<JsCompressResult> {
    // spawn_blocking 释放 JS 事件循环（等价于 PyO3 的 py.allow_threads）
    let result = tokio::task::spawn_blocking(move || {
        headroom_core::compress(messages, &model, options.map(Into::into))
    })
    .await
    .map_err(|e| napi::Error::from_reason(e.to_string()))??;

    Ok(result.into())
}

#[napi]
pub async fn retrieve(hash: String, query: Option<String>) -> napi::Result<Option<String>> {
    let store = get_global_store();
    Ok(store.get_ccr(&hash, query.as_deref()))
}

#[napi]
pub fn detect_content_type(content: String) -> String {
    headroom_core::detect_content_type(&content).to_string()
}
```

### 4.3 workspace 新增依赖

```toml
# Cargo.toml [workspace.dependencies] 新增
napi        = { version = "2", features = ["async", "napi4"] }
napi-derive = "2"
fjall       = "3"
lancedb     = "0.20"
arrow-array = "53"

# 删除
# pyo3 = { version = "0.22", features = ["abi3-py310"] }
```

---

## 五、存储层设计

### 5.1 headroom-store crate 结构

```
crates/headroom-store/
├── Cargo.toml
└── src/
    ├── lib.rs           # 统一 trait + 工厂函数
    ├── fjall/
    │   ├── mod.rs
    │   ├── ccr.rs       # CCR KV 存储（替换 SQLite + DashMap）
    │   ├── toin.rs      # TOIN 压缩学习数据
    │   └── sessions.rs  # 会话统计
    └── lance/
        ├── mod.rs
        ├── semantic.rs  # 语义缓存（替换 Qdrant semantic cache）
        └── memory.rs    # 跨代理记忆（替换 Qdrant memory）
```

### 5.2 Fjall 键空间设计

```rust
// crates/headroom-store/src/fjall/ccr.rs
pub struct FjallStore {
    db:       fjall::Keyspace,
    ccr:      fjall::PartitionHandle,  // hash → [8字节过期时间戳 + content]
    toin:     fjall::PartitionHandle,  // tool_signature → compression hints JSON
    sessions: fjall::PartitionHandle,  // session_id → stats JSON
}

// TTL 编码：前 8 字节为 Unix 时间戳（大端），后续为 payload
fn encode_ttl(content: &[u8], ttl: Duration) -> Vec<u8> {
    let expires_at = (SystemTime::now() + ttl)
        .duration_since(UNIX_EPOCH).unwrap().as_secs();
    let mut buf = Vec::with_capacity(8 + content.len());
    buf.extend_from_slice(&expires_at.to_be_bytes());
    buf.extend_from_slice(content);
    buf
}

fn decode_ttl(raw: &[u8]) -> Option<&[u8]> {
    let expires_at = u64::from_be_bytes(raw[..8].try_into().ok()?);
    let now = SystemTime::now().duration_since(UNIX_EPOCH).unwrap().as_secs();
    if now > expires_at { return None; }
    Some(&raw[8..])
}

// Compaction Filter：后台自动清理，无需 cron 或扫表
struct TtlCompactionFilter;
impl fjall::CompactionFilter for TtlCompactionFilter {
    fn decision(&self, _level: usize, _key: &[u8], value: &[u8]) -> fjall::Decision {
        if decode_ttl(value).is_none() {
            fjall::Decision::Remove
        } else {
            fjall::Decision::Keep
        }
    }
}
```

**各 Keyspace 的 TTL 策略：**

| Keyspace | TTL | 说明 |
|----------|-----|------|
| `ccr` | Proxy: 5min / MCP: 1hr | 原始内容缓存，按使用场景区分 |
| `toin` | 24hr | 工具压缩学习数据 |
| `sessions` | 1hr | 会话统计，短期保留 |

### 5.3 LanceDB 表设计

```rust
// crates/headroom-store/src/lance/semantic.rs
// 语义缓存表：相似请求复用压缩结果
// Schema（Arrow 格式）:
// id           Utf8           UUID
// embedding    FixedSizeList  1024-dim f32
// msg_hash     Utf8           原始消息 SHA256（精确匹配时直接命中）
// result_json  Utf8           序列化 CompressResult
// created_at   Int64          Unix timestamp（手动 TTL 过滤）

// 查询：余弦相似度 >= 0.95 视为缓存命中
pub async fn lookup(
    &self,
    embedding: &[f32],
    threshold: f32,       // 默认 0.95
    ttl_secs: i64,        // 默认 3600
) -> Option<CompressResult> {
    let now = chrono::Utc::now().timestamp();
    self.table
        .search(embedding)
        .distance_type(DistanceType::Cosine)
        .limit(1)
        .filter(format!("created_at > {}", now - ttl_secs))
        .execute()
        .await
        .ok()?
        .into_iter()
        .find(|row| row.distance <= (1.0 - threshold))
        .map(|row| serde_json::from_str(&row.result_json).ok())
        .flatten()
}
```

### 5.4 统一存储 Trait

```rust
// crates/headroom-store/src/lib.rs
pub trait CcrStore: Send + Sync {
    fn put(&self, hash: &str, content: &str, ttl: Duration);
    fn get(&self, hash: &str, query: Option<&str>) -> Option<String>;
    fn len(&self) -> usize;
}

pub trait VectorStore: Send + Sync {
    async fn put_semantic(&self, embedding: Vec<f32>, msg_hash: &str, result: &CompressResult);
    async fn get_semantic(&self, embedding: &[f32], threshold: f32) -> Option<CompressResult>;
    async fn put_memory(&self, embedding: Vec<f32>, content: &str, agent_id: &str);
    async fn search_memory(&self, embedding: &[f32], limit: usize) -> Vec<MemoryEntry>;
}

// 工厂：从配置构建存储实例，失败则 Fatal（与现有原则一致）
pub fn build_stores(config: &StoreConfig) -> Result<(Arc<dyn CcrStore>, Arc<dyn VectorStore>)> {
    let ccr   = FjallCcrStore::open(&config.data_dir, config.ccr_ttl)?;
    let vec   = LanceVectorStore::open(&config.data_dir).await?;
    Ok((Arc::new(ccr), Arc::new(vec)))
}
```

---

## 六、TypeScript 层设计

### 6.1 包结构（pnpm monorepo）

```
packages/
├── headroom-ai/                  # 主包（用户 npm install 这一个）
│   ├── src/
│   │   ├── index.ts              # 统一导出
│   │   ├── compress.ts           # compress() — 调用 napi binary
│   │   ├── types.ts
│   │   └── hooks.ts
│   ├── adapters/
│   │   ├── openai.ts             # 现有，保留
│   │   ├── anthropic.ts          # 现有，保留
│   │   ├── vercel-ai.ts          # 现有，保留
│   │   ├── langchain.ts          # 新增（替换 Python HeadroomChatModel）
│   │   └── gemini.ts             # 现有，保留
│   └── package.json
│
├── headroom-cli/                 # 替换 Python CLI
│   ├── src/
│   │   ├── index.ts
│   │   └── commands/
│   │       ├── proxy.ts          # headroom proxy --port 8787
│   │       ├── wrap.ts           # headroom wrap claude/cursor/aider
│   │       ├── stats.ts          # headroom stats
│   │       └── learn.ts          # headroom learn
│   └── package.json
│
└── @headroom-ai/                 # 预编译平台包（napi-rs 生成）
    ├── linux-x64-gnu/
    ├── linux-arm64-gnu/
    ├── darwin-x64/
    ├── darwin-arm64/
    └── win32-x64-msvc/
```

### 6.2 核心 compress() — napi 调用

```typescript
// packages/headroom-ai/src/compress.ts
import { createRequire } from 'node:module';

// 加载平台对应的 .node binary（由 napi-rs 生成的 index.js 处理平台选择）
const native = (() => {
    try {
        return require('./headroom.node');
    } catch {
        // 回退：调用代理 HTTP（开发环境或无预编译包时）
        return null;
    }
})();

export async function compress(
    messages: OpenAIMessage[],
    options: CompressOptions = {},
): Promise<CompressResult> {
    if (native) {
        // 进程内压缩，无 HTTP RTT
        return native.compress(messages, options.model ?? 'gpt-4o', options);
    }
    // 回退到代理模式
    return compressViaProxy(messages, options);
}
```

### 6.3 LangChain.js 适配（新增）

```typescript
// packages/headroom-ai/adapters/langchain.ts
// 对应 Python 的 HeadroomChatModel
// LangChain.js 同样不允许 callback 修改消息，因此使用相同的包装模式

import type { BaseChatModel } from '@langchain/core/language_models/chat_models';
import type { BaseMessage } from '@langchain/core/messages';
import { compress } from '../src/compress.js';

export function withHeadroom<T extends BaseChatModel>(
    model: T,
    options: CompressOptions = {},
): T {
    const originalGenerate = model._generate.bind(model);
    const originalStream   = model._stream?.bind(model);

    (model as any)._generate = async (
        messages: BaseMessage[],
        ...args: unknown[]
    ) => {
        const openai     = langchainToOpenAI(messages);
        const result     = await compress(openai, options);
        const optimized  = openAIToLangchain(result.messages);
        return originalGenerate(optimized, ...args);
    };

    if (originalStream) {
        (model as any)._stream = async function* (
            messages: BaseMessage[],
            ...args: unknown[]
        ) {
            const openai    = langchainToOpenAI(messages);
            const result    = await compress(openai, options);
            const optimized = openAIToLangchain(result.messages);
            yield* originalStream(optimized, ...args);
        };
    }

    return model;
}
```

### 6.4 CLI 示例（Bun）

```typescript
// packages/headroom-cli/src/commands/proxy.ts
import { parseArgs } from 'node:util';
import { spawnSync } from 'node:child_process';

export function proxyCommand(args: string[]) {
    const { values } = parseArgs({
        args,
        options: {
            port:   { type: 'string', default: '8787' },
            host:   { type: 'string', default: '127.0.0.1' },
            target: { type: 'string', default: 'https://api.anthropic.com' },
        },
    });

    // 启动 Rust proxy binary（也可以通过 napi 直接调用）
    spawnSync(
        getProxyBinaryPath(),
        ['--port', values.port, '--host', values.host, '--target', values.target],
        { stdio: 'inherit' },
    );
}
```

---

## 七、二进制分发

### 7.1 napi-rs optionalDependencies 模式

```json
// packages/headroom-ai/package.json
{
    "name": "headroom-ai",
    "version": "1.0.0",
    "napi": {
        "name": "headroom",
        "triples": {
            "defaults": true,
            "additional": [
                "aarch64-unknown-linux-gnu",
                "aarch64-apple-darwin"
            ]
        }
    },
    "optionalDependencies": {
        "@headroom-ai/linux-x64-gnu":   "workspace:*",
        "@headroom-ai/linux-arm64-gnu": "workspace:*",
        "@headroom-ai/darwin-x64":      "workspace:*",
        "@headroom-ai/darwin-arm64":    "workspace:*",
        "@headroom-ai/win32-x64-msvc":  "workspace:*"
    }
}
```

用户 `npm install headroom-ai`，npm 自动根据 `os`/`cpu` 字段选装对应平台包，**无需用户安装 Rust 或 Python**。

### 7.2 GitHub Actions 构建矩阵

```yaml
# .github/workflows/build-napi.yml
jobs:
  build:
    strategy:
      matrix:
        include:
          - target: x86_64-unknown-linux-gnu
            os: ubuntu-latest
          - target: aarch64-unknown-linux-gnu
            os: ubuntu-latest
            cross: true
          - target: x86_64-apple-darwin
            os: macos-latest
          - target: aarch64-apple-darwin
            os: macos-latest
          - target: x86_64-pc-windows-msvc
            os: windows-latest

    steps:
      - uses: actions/checkout@v4
      - uses: actions-rs/toolchain@v1
        with: { toolchain: stable, target: ${{ matrix.target }} }

      - name: Build napi binary
        run: |
          npx @napi-rs/cli build \
            --platform \
            --release \
            --target ${{ matrix.target }} \
            --manifest-path crates/headroom-napi/Cargo.toml

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: headroom-${{ matrix.target }}
          path: "*.node"
```

---

## 八、迁移计划

### P1 — headroom-store（存储层统一）

**目标：** Fjall 替换 SQLite + DashMap；LanceDB 替换 Qdrant

- 新建 `crates/headroom-store`
- 实现 `FjallCcrStore`，通过 `CcrStore` trait 对外暴露
- 实现 `LanceVectorStore`，通过 `VectorStore` trait 对外暴露
- 更新 `headroom-proxy` 使用新存储（trait 接口不变，热路径逻辑不动）
- 删除 SQLite、DashMap、Qdrant 依赖
- 通过现有集成测试验证存储行为一致性

**关键约束：** CCR hash 格式不变（12 字符 SHA256 前缀），现有 `<<ccr:HASH>>` 标记继续有效。

### P2 — headroom-napi（TypeScript 绑定）

**目标：** 用 napi-rs 替换 headroom-py（PyO3）

- 新建 `crates/headroom-napi`，暴露 `compress`、`retrieve`、`detect_content_type`
- 建立 napi parity 测试套件（对标现有 PyO3 parity fixtures）
- 更新 `packages/headroom-ai/src/compress.ts`：优先加载 `.node` binary，回退 HTTP
- 验证：与 Python 侧 17 个 SmartCrusher fixtures 字节对等

### P3 — TypeScript CLI

**目标：** 用 Bun/TypeScript 重写 Python CLI，功能完全对等

- 实现 `headroom proxy`、`headroom wrap`、`headroom stats`、`headroom learn`
- 配置文件路径保持不变（`~/.headroom/`），兼容现有用户数据
- E2E 测试：对比 Python CLI 输出

### P4 — LangChain.js 适配

**目标：** 补全 TS 侧缺失的 LangChain 集成

- 实现 `adapters/langchain.ts` 的 `withHeadroom(model)`
- 支持 `invoke`、`stream`、`ainvoke`、`astream`、`bind_tools`
- 对应 Python 侧 `HeadroomChatModel` 的功能覆盖

### P5 — 删除 Python

**目标：** 仓库无 Python 代码

- 删除 `crates/headroom-py`
- 删除 `headroom/` Python 包（含所有 `integrations/`、`transforms/`、`proxy/`）
- 删除 `pyproject.toml`、`uv.lock`、`.pre-commit-config.yaml`（Python hooks）
- 更新 CI：移除 Python 构建步骤，添加 napi 构建矩阵

### P6 — npm 发布

**目标：** `npm install headroom-ai` 完整可用

- 配置 pnpm workspace + @napi-rs/cli 发布流程
- 预编译 5 个平台 binary（linux-x64/arm64, darwin-x64/arm64, win32-x64）
- 发布到 npm registry

### 阶段时序

```
P1 存储层  ──────────┐
P2 napi 绑定 ────────┤── 可并行
P3 CLI     ──────────┘
                      │
P4 LangChain.js ──────┤── P1/P2 完成后
P5 删除 Python ───────┘
                      │
P6 npm 发布 ──────────── P3/P4/P5 全部完成后
```

---

## 九、不变量保证

原有 10 个 Rust 压缩不变量（I1-I10）**全部保留**，本次重构不触及 `headroom-core` 的任何压缩逻辑：

| 不变量 | 影响 | 状态 |
|--------|------|------|
| I1 字节保真度 | `headroom-core` 内部，不变 | ✅ 保留 |
| I2 缓存热区不变 | `headroom-core` 内部，不变 | ✅ 保留 |
| I3 仅追加 | `headroom-core` 内部，不变 | ✅ 保留 |
| I4 确定性 | `headroom-core` 内部，不变 | ✅ 保留 |
| I5 令牌感知 | `headroom-core` 内部，不变 | ✅ 保留 |
| I6 位置保留 | `headroom-core` 内部，不变 | ✅ 保留 |
| I7 工具定义规范化 | `headroom-core` 内部，不变 | ✅ 保留 |
| I8 禁区透传 | `headroom-proxy` 层，不变 | ✅ 保留 |
| I9 TOIN 观察不突变 | 存储层键空间隔离，不变 | ✅ 保留 |
| I10 认证模式盖 | `headroom-proxy` 层，不变 | ✅ 保留 |

### 存储层迁移的数据兼容性

- CCR hash 格式不变：12 字符 hex（SHA256 前缀）
- `<<ccr:HASH N_rows_offloaded>>` 标记格式不变
- `~/.headroom/` 目录结构保留，Fjall DB 文件新增至 `~/.headroom/store/`

### 多主机场景

Fjall 为单进程存储，不支持多实例共享。多主机场景下 Redis 仍作为可选后端（feature flag），通过 `CcrStore` trait 实现，调用方无感知。默认单机路径由 Fjall 完全覆盖。

---

## 附录：依赖变更汇总

### 新增 Rust 依赖

```toml
napi        = { version = "2", features = ["async", "napi4"] }
napi-derive = "2"
fjall       = "3"
lancedb     = "0.20"
arrow-array = "53"
```

### 删除 Rust 依赖

```toml
# 全部移除
pyo3        = { version = "0.22", features = ["abi3-py310"] }
rusqlite    = { features = ["bundled"] }
```

### 新增 npm 依赖

```json
{
  "@napi-rs/cli": "^2.18",
  "bun": "^1.1"
}
```

### 删除 Python 依赖

```
pyproject.toml     整个文件删除
uv.lock            整个文件删除
headroom/          整个目录删除
```
