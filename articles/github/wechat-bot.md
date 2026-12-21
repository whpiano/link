# wechat-bot（WeChat Bot）

- **原链接：** <https://github.com/wangrongding/wechat-bot/blob/main/README.zh-CN.md>
- **分类：** GitHub 开源项目
- **标签：** `微信机器人` `Wechaty` `ChatGPT` `DeepSeek` `Telegram`
- **收录日期：** 2026-12-21

## 这是什么

基于 Wechaty 的微信/IM Agent 项目，可把微信、飞书、Telegram、WhatsApp 的消息接入 ChatGPT、DeepSeek、Ollama、Claude、Pi 等 AI 服务自动回复。

## 主要功能 / 要点

- 微信扫码登录，对白名单消息自动回复
- 支持用 Pi 作为项目 Agent，多 IM 通道
- 通过 wx-cli 读取本地微信聊天、联系人、群成员、朋友圈缓存，并对群/好友做统计或 AI 分析
- 飞书、Telegram（Bot API 轮询）、WhatsApp Cloud 接入

## 适合谁

想做微信 AI 助手、群聊分析的开发者。

## 怎么用

按 README 安装并配置 AI 服务密钥，用 wb 命令启动（此处不代为执行）。

## 注意事项

- ⚠️ Web 协议微信登录有封号风险，建议用小号
- 读取本地微信数据库涉及隐私，需谨慎
- 需自备各 AI 服务的 API Key；README 含赞助商广告位

---

[← 返回导航首页](../../README.md)
