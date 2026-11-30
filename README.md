# epub_tool_core

> **维护状态：已迁移，不再单独维护。** 自 2026-11-30 起，核心源码与桌面及 Android 应用在同一仓库维护。请使用 [`epub_tool_core/`](https://github.com/cnwxi/epub_tool_rust/tree/main/epub_tool_core) 中的版本；本仓库仅保留历史代码、提交记录和版本 tag，现已归档为只读。
>
> 请在[应用仓库](https://github.com/cnwxi/epub_tool_rust)提交问题和代码改动。此仓库中的源码与下方开发说明是迁移时的历史快照，后续功能和修复以应用仓库为准。

`epub_tool_core` 是 Epub Tool 桌面端与 Android 端共用的、平台无关的 EPUB 处理引擎。

该 crate 提供类型化任务契约和执行 API，不依赖 Tauri、Android API、protobuf、UI 状态或平台特定路径。

## 历史集成仓库

- [Epub Tool 桌面端](https://github.com/cnwxi/epub_tool_rust)

## API 边界

应用通过 `TaskSpec` 构造任务、通过 `EngineConfig` 提供由平台负责的路径，并通过 `TaskReporter` 接收进度：

```rust
let result = epub_tool_core::run(spec, config, reporter)?;
```

嵌入应用负责定位并传入 OpenCC 资源、OCR 模型目录、日志路径和全部平台文件权限。

## 功能特性

默认 `font` feature 为桌面端提供字体加密、解密和 OCR 支持。Android 构建使用
`default-features = false`，省略字体和 ONNX Runtime 依赖树，同时保留 EPUB、图片和文本任务。

## 开发

```bash
cargo fmt --all -- --check
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo test --locked --no-default-features
cargo test --locked --all-features
```

在 macOS 上，启用全部 feature 的命令需要通过 `ORT_LIB_PATH` 提供兼容的 ONNX Runtime。桌面端仓库的
`xtask verify-ocr-model` 命令会使用本 crate 的公开 OCR 校验 API 验证其打包模型。
