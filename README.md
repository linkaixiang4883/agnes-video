# agnes-video

Hermes Agent 插件：Agnes AI 视频生成后端（国际站 / 国内站）

## 安装

```bash
hermes plugins install linkaixiang4883/agnes-video --enable
```

- 要求 Hermes `>=0.21.6`。
- 本仓库根目录就是插件；安装时不要再带子目录。
- 安装后按插件类型重启承载进程（dashboard / gateway / 桌面 App），详见安装文档。
- 从本地源码安装：`hermes plugins install "file://C:/path/to/agnes-video" --enable`（Windows 上 `file://` 必须两斜杠）。

## 文档

- [AGENT-INSTALL.md](AGENT-INSTALL.md)：完整安装、依赖与验收步骤
- [CHANGELOG.md](CHANGELOG.md)：版本变更

## 版本

当前 `1.3.4`。无插件状态文件；生成产物写 `$HERMES_HOME/cache/generated/videos/`，不写插件目录。
