# agnes-video

[![Hermes](https://img.shields.io/badge/Hermes-%E2%89%A5%200.21.6-6e56cf?style=flat-square)](https://github.com/NousResearch/hermes-agent)
![version](https://img.shields.io/badge/version-1.3.5-2f81f7?style=flat-square)
![license](https://img.shields.io/badge/license-MIT-3fb950?style=flat-square)

用 Agnes AI 生成视频：支持文生视频、图生视频、关键帧动画；任务异步提交后自动轮询。提供 `agnes-video`（国际站）和 `agnes-cn-video`（国内站）两个后端，模型 `agnes-video-2.5` / `agnes-video-2.5-flash`。

## 安装

```bash
hermes plugins install linkaixiang4883/agnes-video --enable
```

需要 Hermes `>=0.21.6`。

## 配置

- API key：`AGNES_API_KEY`（国际站）或 `AGNES_CN_API_KEY`（国内站），写进 `$HERMES_HOME/.env`（这两个视频后端不走 `hermes auth add`）。
- 视频生成默认关闭：先执行 `hermes tools enable video_gen`，再在 `hermes tools` → Video Generation 里选对应后端。

## 输出与数据

生成的视频保存在 `$HERMES_HOME/cache/generated/videos/`；轮询只在内存中进行，不写状态文件，也不写插件安装目录。

## 文档

- [AGENT-INSTALL.md](AGENT-INSTALL.md)：安装、依赖与验收
- [CHANGELOG.md](CHANGELOG.md)：版本变更
