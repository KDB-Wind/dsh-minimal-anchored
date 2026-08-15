# dsh-minimal-anchored

[English](./README.md)

这是一个实验性的 DeepSeek Harness agent preset：第一次模型请求使用
**官方 Minimal 的工具 schema**——持久 `bash` 和 `str_replace_editor`，
配合 Minimal 完整 system prompt、受限输出预算，并且不注入工作区/技能上下文。
会话记录首次持久晋升信号（`tool/call` 或首次 `assistant/message`，先到者为准）
后，开放完整 Standard 工具目录。

这是社区项目，并非 DeepSeek 官方 preset，也不代表 DeepSeek 的认可或背书。

## 为什么这样做

DeepSeek V4 Pro 会强烈依赖 API 中可见的工具目录选择执行轨迹。上游实验
[`xiaobright/dsh-anchored-standard`](https://github.com/xiaobright/dsh-anchored-standard)
最初用 `pwsh`/`bash` + `read`、1024 输出帽和首轮上下文剥离来做首轮锚定；其
[issue #11](https://github.com/xiaobright/dsh-anchored-standard/issues/11)
的 Windows 对照实验进一步表明：**首轮工具 schema 本身是决定变量**。

| 首轮工具 | 来源 | n | 首行 | `let me` |
|---|---|---|---|---|
| 持久 `bash` + `str_replace_editor` | 官方 Minimal preset | 5 | 5/5 `We need...` | 0.0 |
| `pwsh` + `read` | anchored-standard | 8 | 8/8 `The user wants / Let me...` | 2.0–2.6 |

本 preset 只改变 bootstrap 的工具面：挂载官方 Minimal 的持久 shell 与编辑器
group，首轮暴露 **`bash` + `str_replace_editor`**，同时保留 1024 输出帽和首轮
上下文剥离。晋升后恢复完整 Standard 目录（并额外保留这两个工具）。

## 工作原理

1. 保持 Minimal 的完整 system prompt：
   `You are a helpful software engineer assistant.`
2. 首次模型请求只暴露官方 Minimal 工具 schema：持久 `bash` 与
   `str_replace_editor`。
3. 首次请求剥离自动注入的上下文——AGENTS.md/CLAUDE.md 工作区摘要和可用技能
   目录提醒（`suppressedContextSources`）。用户主动的技能手势不被过滤，两者从
   请求 #2 起原样恢复。
4. 请求 #1 使用 `bootstrapMaxTokens`（默认 1024）封顶，晋升后释放。
5. 首次持久 `tool/call` **或** 首次 `assistant/message` 后开放完整 Standard
   目录：请求 #1 恒为 bootstrap 目录，请求 #2 起恒为完整目录。
6. 从持久 session event 推导阶段，resume 和 reload 不会丢失状态。

## 实测结果

本地证据：Windows 11 + opencode-go + `deepseek-v4-pro` +
`reasoningEffort=max`，2026-08-15。统计口径与上游一致（完成态 reasoning 文本、
大小写不敏感、词边界匹配）：

| Preset | 题面语言 | 首轮工具 | `maxTokens` | `we` | `let's` | `let me` |
|---|---|---|---:|---:|---:|---:|
| dsh-anchored-standard（真实会话） | 中文 | `pwsh`, `read` | 1024 | 0 | 0 | 5 |
| dsh-anchored-standard（对照） | 英文 | `pwsh`, `read` | 1024 | 3 | 2 | 0 |
| dsh-minimal-anchored #1 | 英文 | `bash`, `str_replace_editor` | 1024 | 2 | 1 | 0 |
| dsh-minimal-anchored #2 | 英文 | `bash`, `str_replace_editor` | 1024 | 3 | 1 | 0 |
| dsh-minimal-anchored | 中文 | `bash`, `str_replace_editor` | 1024 | 0 | 0 | 1 |

另有一个未逐项计数的 Windows 用户会话反馈：reasoning 全部为 `we`/`let's`
风格，没有 `let me`。

明确的边界：

- `we` / `let's` / `let me` 只是轨迹指纹，不是能力或得分承诺。复现措辞不等于
  一定带来性能变化。
- 英文题面在上述测试中稳定复现；**中文题面不会产生稳定的英文 `we` 指纹**，
  见上游 issue [#6](https://github.com/xiaobright/dsh-anchored-standard/issues/6)
  和 [#11](https://github.com/xiaobright/dsh-anchored-standard/issues/11)。
- 模型端点行为可能随时间漂移。以上数字只是快照，不是保证。

## 兼容范围

开发和验证版本：

- DeepSeek Harness `0.1.0-rc.5`
- 仓库提交 [`47f9438`](https://github.com/deepseek-ai/deepseek-harness/tree/47f943859bef60e4160492346772ded9b24f765a)
- Windows / Node.js 24

DeepSeek Harness 目前仍是开发者预览版，官方明确说明未来会有破坏性变更。
升级 Harness 后应先对照上游组合变化再继续使用。

Windows 上 bootstrap shell 是持久 `bash`：开始会话前请确认系统里有可用的
`bash`（例如 Git for Windows 或 WSL）。

## 安装

克隆本仓库，将整个 `preset` 目录复制到用户 preset 根目录，目标目录命名为
`minimal-anchored`。

PowerShell：

```powershell
$dshHome = if ($env:DSH_HOME) { $env:DSH_HOME } else { Join-Path $env:USERPROFILE '.dsh' }
$target = Join-Path $dshHome '.agent-presets\minimal-anchored'
if (Test-Path -LiteralPath $target) { throw "Preset already exists: $target" }
New-Item -ItemType Directory -Force -Path (Split-Path -Parent $target) | Out-Null
Copy-Item -Recurse -LiteralPath '.\preset' -Destination $target
```

Linux/macOS：

```sh
dsh_home="${DSH_HOME:-$HOME/.dsh}"
mkdir -p "$dsh_home/.agent-presets"
test ! -e "$dsh_home/.agent-presets/minimal-anchored"
cp -R preset "$dsh_home/.agent-presets/minimal-anchored"
```

完整重启 DeepSeek Harness，新建空白会话，选择 **Minimal Anchored Standard
(experimental)**。不要在已经产生内容的会话中途切换 preset。

## 验证加载

导出 session JSONL，检查 `request/header`：

- 第一份 header 应只有 `bash` 和 `str_replace_editor`，且
  `config.maxTokens` 为 `1024`，system prompt 为 Minimal 原句；
- 第一次请求的消息中不应包含 AGENTS.md/CLAUDE.md 摘要或可用技能目录提醒；
- 首次工具调用或首次助手回复后，下一份变更 header 应包含完整 Standard 目录
  （并额外包含 `bash` 与 `str_replace_editor`）；
- 此后请求保持完整目录，并恢复常规上下文注入。

本仓库零依赖测试：

```sh
npm test
```

## 重要行为

- 默认 `promoteOn: either`：首次持久 `tool/call` **或** 首次
  `assistant/message`（先到者为准）后晋升；改为 `promoteOn: tool-call` 可要求
  必须出现工具调用。
- 工具执行即使失败，只要 `tool/call` 已持久化，下一步仍会晋升。
- bootstrap 工具缺失时降级为完整目录并一次性告警；非法的 `promoteOn` 值会在
  preset 挂载时报错。
- 会话未晋升期间，pre-step 过滤器剥离 `source.kind` 列在
  `suppressedContextSources` 中的消息（默认 `agent-instructions` 与
  `skill-catalog`）。设为 `[]` 可关闭上下文过滤。过滤器出错时降级为保留全部消息。
- 工具目录只变化一次，因此第一、第二次请求之间也会发生一次前缀缓存变化。
- preset 与 shell 访问具有相同信任等级，安装前应自行审阅文件。
- 插件不会发起网络请求，也不增加遥测。

## 归属

本项目派生自
[`xiaobright/dsh-anchored-standard`](https://github.com/xiaobright/dsh-anchored-standard)
的提交 `6472c1c`，并同步了上游 PR #13（提交 `c774e60`）的首轮预算帽监听器
修复；后者基于 DeepSeek Harness Standard preset。Minimal 的持久 shell 与编辑器
group 复制自 DeepSeek Harness 官方 Minimal preset。版权与许可细节保留在
[`LICENSE`](./LICENSE) 与 [`NOTICE`](./NOTICE) 中。

## 许可证

MIT。详见 [`LICENSE`](./LICENSE) 与 [`NOTICE`](./NOTICE)。
