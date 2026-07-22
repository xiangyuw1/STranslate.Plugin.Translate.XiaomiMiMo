# Changelog

## v1.0.0

- 初始版本
- 支持小米 MiMo API（`https://api.xiaomimimo.com/v1`）
- 默认模型 `mimo-v2.5`，Temperature `1.0`，Top P `0.95`
- 流式回调含 try-catch 防御，兼容非标准响应
- 支持 `reasoning_content` 字段跳过（不输出推理过程）
- 支持 `<think>` 标签过滤
