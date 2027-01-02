# agnes-video 安装指导（写给 agent 执行）

> 你是执行安装的 agent：按 §2 → §3 → §5 顺序执行；§5 每条都要真跑并贴出真实输出。卡住就问用户，不要猜、不要绕过。
> 下文 `$HH` = Hermes 主目录（`HH="$(dirname "$(hermes config path)")"`）；`$VENV` = `$HH/hermes-agent/venv/Scripts/python.exe`（Windows）或 `$HH/hermes-agent/venv/bin/python`（macOS/Linux）。

| 项 | 值 |
|---|---|
| 包版本 | `1.3.5`（sha256 见附录 A） |
| 安装目标 | `<HERMES_HOME>/plugins/agnes-video/`（旧布局 `plugins/video_gen/agnes-video/` 请删掉） |
| 插件身份 | `kind: backend`，`requires_hermes: ">=0.21.6"`，注册 `agnes-video`（国际站）与 `agnes-cn-video`（国内站） |
| 需要人做的事 | 把 key 填进 `$HH/.env`；重启承载进程；启用视频工具集 |
| 数据 / 产物 | 无状态文件；生成的视频在 `$HH/cache/generated/videos/` |

## 1. 概述

Agnes AI 的**视频生成后端**：文生视频、图生视频、关键帧动画。走异步任务（提交后轮询取回）；模型 `agnes-video-2.5` / `agnes-video-2.5-flash`，两家模型集相同。

边界：不改 Hermes 源码 / `config.yaml` / `auth.json`；不读写内部数据库；不发遥测；只从当前 profile 的 `.env` 读 key，key 不打印、不落盘。**一个插件两个 provider 是设计**。

## 2. 前置条件

- Hermes `>=0.21.6`；`git` 可用（可手工复制）；`$VENV` 能 `import requests`。
- API key（只用一家就填一把；**后端不走 `hermes auth add`，只能写 `.env`**）：

| provider | 站点 | 环境变量 | 申请 |
|---|---|---|---|
| `agnes-video` | 国际站 apihub.agnes-ai.com | `AGNES_API_KEY` | https://agnes-ai.com/ |
| `agnes-cn-video` | 国内站 api.agnes-ai.cn | `AGNES_CN_API_KEY` | https://platform.agnes-ai.cn/ |

```bash
grep -q '^AGNES_API_KEY=' "$HH/.env" 2>/dev/null || echo 'AGNES_API_KEY=' >> "$HH/.env"
grep -q '^AGNES_CN_API_KEY=' "$HH/.env" 2>/dev/null || echo 'AGNES_CN_API_KEY=' >> "$HH/.env"
```

请用户自己补上真实 key；只检查非空，不要打印值。

## 3. 安装

```bash
hermes plugins install linkaixiang4883/agnes-video --enable
```

安装交互里询问 key 时直接回车跳过（key 走 `$HH/.env`）。本地源码：`hermes plugins install "file://$PWD" --enable`（Windows 用 `file://<盘符>:/<路径>`（`file://` 后保留两斜杠））。离线：复制本目录到 `$HH/plugins/agnes-video/`（排除 `.git` / `data` / `__pycache__`），再 `hermes plugins enable agnes-video`。

请用户重启承载进程（桌面 App / gateway / dashboard）；agent 不要替用户重启。

## 4. 使用

视频生成工具集**默认关闭**：先 `hermes tools enable video_gen`，再在 `hermes tools` → Video Generation 里选 `Agnes AI (Intl)` / `Agnes AI (CN)`；或写 `video_gen.provider: agnes-video`（国内站 `agnes-cn-video`）。产物保存在 `$HH/cache/generated/videos/`。

## 5. 验收

### 5.1 清单与门禁

```bash
hermes plugins list | grep -i agnes-video          # 期望 enabled，版本 1.3.5
hermes plugins validate "$HH/plugins/agnes-video"  # 期望 Validation passed.
hermes plugins doctor "$HH/plugins/agnes-video"    # 期望 OK: runtime discovery, manifest parsing, import, and registration passed
```

### 5.2 注册自检（不依赖重启）

```bash
"$VENV" -c 'import requests' || echo "需用 Hermes venv 的 python"
"$VENV" - "$HH" <<'PY'
import importlib.util, pathlib, sys
HH = pathlib.Path(sys.argv[1]); sys.path.insert(0, str(HH / "hermes-agent"))
p = HH / "plugins" / "agnes-video" / "__init__.py"; assert p.is_file(), f"缺 {p}"
spec = importlib.util.spec_from_file_location("p", p); mod = importlib.util.module_from_spec(spec); spec.loader.exec_module(mod)
class Ctx:
    def __init__(self): self.got = []
    def __getattr__(self, item):
        if item.startswith("register_"): return lambda p=None, *a, **k: self.got.append(p) if p is not None else None
        raise AssertionError(f"unexpected ctx.{item}")
ctx = Ctx(); mod.register(ctx)
SPECS = [("agnes-video", "Agnes AI (Intl)", "AGNES_API_KEY", "https://apihub.agnes-ai.com/v1"),
         ("agnes-cn-video", "Agnes AI (CN)", "AGNES_CN_API_KEY", "https://api.agnes-ai.cn/v1")]
by = {p.name: p for p in ctx.got if p is not None}
assert set(by) == {s[0] for s in SPECS}, sorted(by)
for name, display, env, base in SPECS:
    pr = by[name]
    assert pr.display_name == display and pr.ENV_VAR == env and pr.API_BASE == base, name
    assert [e["key"] for e in pr.get_setup_schema()["env_vars"]] == [env], name
    assert {m["id"] for m in pr.list_models()} == {"agnes-video-2.5", "agnes-video-2.5-flash"}, name
    print(f"✅ {name}: {pr.API_BASE} env={env}")
print("OK: 两个 provider 均注册")
PY
```

### 5.3 重启后确认真生成

重启后重跑 §5.1；让用户启用 `video_gen` 后真实生成一次，确认产物出现在 `$HH/cache/generated/videos/`。

## 6. 故障对照

| 症状 | 处理 |
|---|---|
| `plugins list` 没有 `agnes-video` | 确认目录名与 `plugin.yaml`；旧分类布局删掉重装 |
| 显示 `disabled` | `hermes plugins enable agnes-video` |
| 版本门控 `requires hermes >=0.21.6` | 升级 Hermes 或装匹配的旧版 |
| 选不到视频后端 | 先 `hermes tools enable video_gen` 再选 |
| 生成鉴权错 | key 没填 / 填错站点；回 §2 检查（只查非空） |
| 导入失败 | 确认 Hermes venv 中有 `requests`；贴完整报错 |

## 7. 更新 / 卸载

```bash
hermes plugins update agnes-video
hermes plugins disable agnes-video
hermes plugins remove agnes-video
```

安装用插件名 `agnes-video`；`video_gen.provider` 填 provider id（`agnes-video` / `agnes-cn-video`）。

## 8. 红线

1. 不索取、不打印、不代填 API key。
2. 不改 `config.yaml` / `auth.json` / `hermes-agent/` 下文件；不改插件源码。
3. 不绕过版本门控；不伪造验收输出。

---

## 附录 A：文件清单与校验和

安装完在 `$HH/plugins/agnes-video/` 下应恰好是这 7 个文件（含仓库根 `README.md` / `LICENSE` / `.gitignore` / `.gitattributes`） + 两份文档 `AGENT-INSTALL.md`、`CHANGELOG.md`（文档不参与校验；`__pycache__/` 是运行期产物）：

| 文件 | 字节 | sha256 |
|---|---|---|
| `__init__.py` | 15822 | `8a4c8c10eba2267d1c159cacc8dd9f35975c03753b12857f1f458fd7bfd7e4d0` |
| `plugin.yaml` | 952 | `96669f0f12d4f29762aa37adcaa26dd70292654e26361756f8bd499b3a46ee4f` |
| `README.md` | 1289 | `cc3c471e45e014ddb8ad73e3c5785dcb551fb42f13c2df64ce0c4447555c0909` |
| `LICENSE` | 1072 | `fabba658a257662ac24e4dcd12ef5aa7fe947b81595098efd6f88242dc730de9` |
| `.gitignore` | 73 | `e1c067a59d37b185cca7a72105cee017f7c201052f07a0b38737eb3892d8b412` |
| `.gitattributes` | 125 | `61aad4d332ad86cf49f25e2bcc9b5b9cac06b5e60115b3b15530a672a68248cd` |
| `AGENTS.md` | 2888 | `c3910c1ba5f81e921978471509e468393bcf9d636adc16bb272af0d68f1e42f9` |

自查（可选）：

```bash
cd "$HH/plugins/agnes-video" && find . -type f -not -name 'AGENT-INSTALL.md' -not -name 'CHANGELOG.md' -not -path '*__pycache__*' -print0 | xargs -0 sha256sum | sort
```

---
