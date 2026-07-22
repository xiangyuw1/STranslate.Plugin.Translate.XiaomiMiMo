# STranslate.Plugin.Translate.XiaomiMiMo

适用于 [STranslate](https://github.com/STranslate/STranslate) 的小米 MiMo 翻译插件。

## 为什么需要这个插件

STranslate 官方 OpenAI 插件在近期上游更新（commit `97ba0a14`）中移除了流式回调的 try-catch 错误处理，导致使用小米 MiMo 等第三方 OpenAI 兼容 API 时，在流式传输结束阶段因 `choices` 数组为空而抛出 `ArgumentOutOfRangeException`（`Index was out of range`）。

本插件基于 OpenAI 插件重构，针对小米 MiMo API 做了以下适配：

- **恢复流式回调的 try-catch 防御**，兼容非标准响应数据
- **`choices` 数组空检查**，避免索引越界
- **`reasoning_content` 字段处理**，跳过 MiMo 推理模型的思考过程输出
- **默认配置**：API 地址 `https://api.xiaomimimo.com/v1`，模型 `mimo-v2.5`，Temperature `1.0`，Top P `0.95`

## 使用方法

1. 前往 [小米 MiMo 开放平台](https://platform.xiaomimimo.com/) 申请 API Key
2. 在 STranslate 中添加翻译服务，选择 **Xiaomi MiMo** 插件
3. 填入 API Key，确认 API 地址和模型无误即可使用

## 开发

```powershell
# 构建插件
dotnet build STranslate.Plugin.Translate.XiaomiMiMo.csproj --configuration Debug

# 运行宿主调试
dotnet run --project ..\..\..\..\STranslate\STranslate.csproj
```

## 许可

MIT
