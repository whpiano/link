# 3uFPSync-iOS

- **原链接：** <https://github.com/soci-art/3uFPSync-iOS>
- **分类：** GitHub 开源项目
- **标签：** `iOS` `IPA` `侧载` `FairPlay`
- **收录日期：** 2026-12-21

## 这是什么

一个 iOS 侧载工具：在手机上完成与 3u 服务器的 FairPlay 授权同步，从而安装 3uTools 下载的加密 IPA。

## 主要功能 / 要点

- iOS 27 上可在手机内自配对，也可导入电脑生成的配对文件
- 内置回环隧道，无需 LocalDevVPN / StikDebug（外部回环仍可用）
- 一键授权、重新授权；已授权设备自动跳过在线授权
- 内置 LocalDevVPN 安装包，支持批量安装多个 IPA，可从文件 App 等“打开方式”导入
- 界面支持简中/繁中/英/日/韩/西语

## 适合谁

折腾 iOS 侧载、需要安装 3uTools 加密 IPA 的进阶用户。

## 怎么用

按仓库 README 的步骤配对、授权，在“安装”页选择 IPA 安装（此处不代为执行任何安装）。

## 注意事项

- ⚠️ 涉及把第三方服务器的 FairPlay 授权写入设备、绕开 App Store 授权，存在版权/合规与账号安全风险
- 需要连接第三方（3u）服务器，设备与凭证信息会外发，请自行评估
- 非 App Store 来源，上游只实测过 LocalDevVPN 样本，其它 App 不保证可用

---

[← 返回导航首页](../../README.md)
