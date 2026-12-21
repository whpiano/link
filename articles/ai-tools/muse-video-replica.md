# muse-video-replica（Muse 视频复刻 Skill）

- **原链接：** <https://github.com/Jasper1277/muse-video-replica>
- **分类：** AI 工具
- **标签：** `Skill` `视频提示词` `ffmpeg` `Meta Muse`
- **收录日期：** 2026-12-21

## 这是什么

一个给 AI Agent 用的 Skill：把参考短视频“工程化拆解”成可直接用于 Meta Muse Video 复刻的提示词包，而不是让大模型凭语义瞎猜。

## 主要功能 / 要点

- 用 ffprobe/ffmpeg 测量画幅、时长、帧率、切点、音轨
- 10% 网格读取构图坐标与瑕疵；把“高级质感”等抽象词翻译成相机/物理指令
- 按景别提供微生理档、强动词档、干净首帧三套模板
- 绕开 Muse 的 5 个工程硬坑；成片跑偏时有只改 1–2 段的返工指令

## 适合谁

做短视频 AI 复刻的创作者；使用 Claude Code / Codex 等支持 SKILL.md 的 Agent 用户。适合 10 秒左右单人/少人视频，不适合长对白、20 秒以上群舞等。

## 怎么用

把目录放进 skills 目录，然后给 Agent 一条原片让它按 Skill 拆解（具体见仓库 README）。

## 注意事项

- 需本地有 ffmpeg 和原片；依赖 Meta Muse Video 服务
- 安装 Skill 前建议先审阅其 SKILL.md 与脚本内容
- 复刻他人视频请注意版权与肖像权

---

[← 返回导航首页](../../README.md)
