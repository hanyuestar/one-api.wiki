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

## 版本更新

- **v1.0.8（2026-08-21）**：修复全局倍率 map 并发读写 panic（H1）；PostgreSQL 首字延迟 AVG 类型转换（M1）；前端版本号 Docker 构建传递（M3）；流式异步计费改用 `context.WithoutCancel`（L6）；SQLite/MySQL 均值 ROUND 四舍五入（L3）；deepl 响应体关闭（L4）；图片日志补全计费明细（L7）；统计接口支持按渠道筛选（M2）；air 主题数据看板菜单常驻（M4）；首次登录强制改密（L1）；三主题日志横排与 air 主题 UI 统一。
- **v1.0.7（2026-08-18）**：日志模块全面增强（摘要卡 / 用时 / 首字 / 分组 / IP 列 / 计费明细展开）；TTFT 首字延迟统计；计费明细结构化与公式反查；模型分析看板。
