# agnes-video

Hermes Agent 插件。**本目录就是插件根**；本文件位于该仓库的 git 根，Hermes 会在本仓库任意子目录作为 cwd 时自动把它（以及路径上的嵌套 `AGENTS.md`）拼进系统提示词。其他 agent 也可读取本文件。

## Layout

`__init__.py`：`agnes-video` / `agnes-cn-video` 两个 backend。

## Commands

```bash
hermes plugins validate .
hermes plugins doctor agnes-video
```

## 实现要点

- 生成后端只认 env key；请求体禁传 `height/width/num_frames`。
- 轮询 2s × 300s；产物写 `$HERMES_HOME/cache/generated/videos/`。
- 没有离线单测；用 `hermes tools enable video_gen` 后做一次真生成验收。

## 文档与技能

- 文档地图：`README.md`（一句话说明 + 安装）· `AGENT-INSTALL.md`（前置核对 → 安装 → 验收 → 故障对照；附录 A 哈希以它为准）· `CHANGELOG.md`（版本变更；dev 期间只写 `## [Unreleased]`）。
- 先加载技能：`agnes` 的视频生成章节；改后端注册时另加 `hermes-model-provider-plugin`。

## 架构、接口与排障

- **注册面**：基类 + `agnes-video` / `agnes-cn-video` 两个子类；流程 `POST /v1/videos` → `GET /agnesapi?video_id=…` 轮询（2 秒 × 300 秒）→ 下载到 `$HERMES_HOME/cache/generated/videos/`；请求体禁传 `height` / `width` / `num_frames`。
- **凭据边界**：只认 env 的 key，后端内部走 `secret_scope.get_secret()`（与 image 同，多 profile 不串 key）。
- **排障**：选不到先 `hermes tools enable video_gen` 再 `hermes tools` 选后端，鉴权失败查对应站 env key；轮询在调用线程内同步进行，一个任务占一个工作线程，不要并发拉起大量任务。模型与轮询细节见技能 `agnes` 视频章节，本节不抄第二份。

## Rules

通道锁定：所有改动（含有关联 issue 的）一律走本地开发流程（§3），不开 PR、不建 worktree；唯一例外站主当次明说开 PR。

- 不修改 Hermes 源码；插件能力只走公开插件面。
- 不读取、不打印、不提交任何密钥；key 由用户写入 `$HERMES_HOME/.env`，模型 provider 走框架凭据。
- 无插件状态文件：轮询在内存完成，生成产物写 `$HERMES_HOME/cache/generated/videos/`，不写本仓库。
- 改代码/文档后跑对应测试与 `hermes plugins validate .`；改插件文件后重算 `AGENT-INSTALL.md` 附录 A 哈希。
- **Git 流程铁律（本仓写死；与 `git-workflow` 技能示例冲突时以本条为准）**：稳定分支 `main`、开发分支 `dev`（**仅本地，永不 push**，远端永远只有 `main`）；日常改动只提交 `dev`，`dev` 领先 `main` 是未发版正常状态；**不开 PR、不用 worktree、不打任何 tag、不改名/删除分支**（技能示例里的 PR/annotated tag/push tag/`develop` 占位名对本仓一律不执行）。发版唯一触发是用户原话「走git流程发版」（「发版吧」不算，先请用户说口令）→ `merge --squash dev` 到 `main` 一个 release 提交（五处版本 + CHANGELOG 转正 + 哈希重算）→ `git diff dev --stat` 验空 → `dev reset --hard main` → 只推 `origin main` 并 `ls-remote` 对账。完整编号步骤见主仓 `hermes-plugins` 的 `AGENTS.md` §4.0 / §7.4；不要提议切换流程，不要把技能示例步骤抄成本仓规则。
- **发版红线（2026-12-09）**：任何 `version` bump、`main` 更新、`git push`、公开发布前，必须先听到用户说「走git流程发版」；「开整」「重启好了」「改页面 / 加图表 / 修 bug」都不是授权。未批准只改 `dev` / 工作区并跑测试。
- `CHANGELOG.md` 的 `## [Unreleased]` 记录改动；版本号只在发布时统一 bump。
- 全仓 LF；不提交 `__pycache__/`、`data/`、`.venv/`。

