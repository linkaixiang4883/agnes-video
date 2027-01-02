# agnes-video

Hermes Agent 插件。**本目录就是插件根**（仓库根 = 插件根）。

## Layout

`__init__.py`：`agnes-video` / `agnes-cn-video` 两个 backend。

## Commands

```bash
hermes plugins validate . --require-sdk
hermes plugins doctor .
```

## 实现要点

- 没有离线单测：改完跑 `validate` / `doctor`，再按 `AGENT-INSTALL.md` 用真实 key 生成一次验收（轮询 2s × 300s）。

## 文档与技能

- 文档地图：`README.md`（一句话说明 + 安装）· `AGENT-INSTALL.md`（前置核对 → 安装 → 验收 → 故障对照；附录 A 哈希以它为准）· `CHANGELOG.md`（版本变更；dev 期间只写 `## [Unreleased]`）。
- 先加载技能：`agnes` 的视频生成章节；改后端注册时另加 `hermes-model-provider-plugin`。

## 架构、接口与排障

- **注册面**：SDK `plugin = hermes_sdk.Plugin()` + 两次 `plugin.provider()` 工厂（各持 `Services`），实例是基类 + `agnes-video` / `agnes-cn-video` 两个子类；结果用 `video_result` / `video_error`，视频字节自写到 `services.media_dir("videos")`（200MB 上限）；流程 `POST /v1/videos` → `GET /agnesapi?video_id=…` 轮询（2 秒 × 300 秒）→ `cache/generated/videos/`；请求体禁传 `height` / `width` / `num_frames`；`requires_hermes: ">=1.1.0"`。
- **凭据边界**：只认 env 的 key，后端内部走 SDK `services.secrets.get()`（与 image 同，多 profile 不串 key）。
- **排障**：选不到先 `hermes tools enable video_gen` 再 `hermes tools` 选后端，鉴权失败查对应站 env key；轮询在调用线程内同步进行，一个任务占一个工作线程，不要并发拉起大量任务。模型与轮询细节见技能 `agnes` 视频章节，本节不抄第二份。

## Rules

通道锁定：所有改动（含有关联 issue 的）一律走本地开发流程（§3），不开 PR、不建 worktree；唯一例外站主当次明说开 PR。

- 不改 Hermes 源码；插件能力只走公开插件面。
- 不读取、不打印、不提交任何密钥；key 由用户写 `$HERMES_HOME/.env`，两个视频后端走 SDK `services.secrets.get()` 按 profile 取。
- 无状态文件；轮询在内存完成，生成产物写 `$HERMES_HOME/cache/generated/videos/`，不写本仓库。
- 改代码/文档后跑 `hermes plugins validate . --require-sdk`（本插件无离线单测；另可跑 `AGENT-INSTALL.md` §5.2 注册自检）；改插件文件后重算 `AGENT-INSTALL.md` 附录 A 哈希。
- **Git 流程**：稳定分支 `main`、开发分支 `dev`（**仅本地，永不 push**）；不开 PR、不用 worktree、**不打 tag**、不改名/删分支。日常只提交 `dev`；**发版只认用户原话「走git流程发版」** → `merge --squash dev` 到 `main` 一个 release 提交（版本五处同改 + CHANGELOG 转正 + 哈希重算）→ `git diff dev --stat` 验空 → `dev reset --hard main` → 只推 `origin main` 并 `ls-remote` 对账。完整步骤见主仓 `hermes-plugins` 的 `AGENTS.md` §4.0 / §7.4；技能示例不适用本仓，未授权只改 `dev`。
- `CHANGELOG.md` 只在 `## [Unreleased]` 记改动，版本号发布时统一 bump；全仓 LF；不提交 `__pycache__/`、`data/`、`.venv/`。
