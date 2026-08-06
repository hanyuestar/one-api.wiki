# one-api (Forked from songquanpeng/one-api)

OpenAI 接口管理 & 分发系统，支持多种大模型渠道的统一接入与分发。

## 快速链接

- [[Image-Generation]] — 图片生成（生图）接口配置指南
- [[Channel-Types]] — 渠道类型一览表，含各类型支持的能力

## 本 Fork 新增特性

相较于上游 [songquanpeng/one-api](https://github.com/songquanpeng/one-api)：

1. **阿里百炼（AliBailian）生图支持** — 渠道类型 49 现已支持通义万相 wanx-v1 / stable-diffusion-xl / stable-diffusion-v1.5 图片生成（DashScope 异步 API）
2. **火山引擎（Doubao）生图支持** — 渠道类型 40 现已支持 Seedream 4.0 / 4.5 / 5.0 系列图片生成（OpenAI 兼容 `/api/v3/images/generations`）
3. **Air 主题渠道类型补全** — 补充了 百度V2(47)、讯飞V2(48)、阿里百炼(49)、OpenAI兼容(50)、Gemini OpenAI(51) 五个缺失类型
