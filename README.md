# dsh-minimal-anchored

[中文说明](./README.zh-CN.md)

An experimental DeepSeek Harness agent preset: bootstrap the first model request
with the **official Minimal tool schemas** — persistent `bash` and
`str_replace_editor` — under the Minimal complete system prompt, a capped output
budget, and no auto-injected workspace/skill context. After the session records
its first durable promotion signal (a `tool/call` or the first
`assistant/message`, whichever comes first), the full Standard tool catalog is
exposed.

This is a community project. It is not an official DeepSeek preset and is not
affiliated with or endorsed by DeepSeek.

## Why

DeepSeek V4 Pro conditions strongly on the API-visible tool catalog. The
upstream experiment
[`xiaobright/dsh-anchored-standard`](https://github.com/xiaobright/dsh-anchored-standard)
bootstrapped the first request with `pwsh`/`bash` + `read`, a 1024-token output
cap, and stripped injected context. Its open
[issue #11](https://github.com/xiaobright/dsh-anchored-standard/issues/11)
later showed, in controlled Windows experiments, that the **first-request tool
schema itself is the decisive variable**:

| First-request tools | Source | n | First line | `let me` |
|---|---|---|---|---|
| persistent `bash` + `str_replace_editor` | official Minimal preset | 5 | 5/5 `We need...` | 0.0 |
| `pwsh` + `read` | anchored-standard | 8 | 8/8 `The user wants / Let me...` | 2.0–2.6 |

This preset changes only the bootstrap surface: it mounts the official Minimal
persistent-shell and editor groups and exposes **`bash` + `str_replace_editor`**
on request #1, while keeping the 1024-token cap and the first-request context
suppression. After promotion the session gets the full Standard catalog (plus
those two tools).

## How it works

1. Keep the Minimal complete system prompt:
   `You are a helpful software engineer assistant.`
2. On the first model request, expose only the official Minimal tool schemas:
   persistent `bash` and `str_replace_editor`.
3. Strip auto-injected context on request #1 — the AGENTS.md/CLAUDE.md workspace
   digest and the available-skills reminder that true Minimal never mounts
   (`suppressedContextSources`). User-initiated skill gestures are not
   filtered, and both injections return unchanged from request #2 on.
4. Cap request #1 at `bootstrapMaxTokens` (default 1024); release the cap after
   promotion.
5. After the first durable `tool/call` OR the first `assistant/message`, expose
   the full Standard catalog. Request #1 always sees the bootstrap catalog;
   request #2 always sees the full catalog.
6. Derive the phase from durable session events, so resume and reload preserve
   it.

## Results

Local evidence, Windows 11 + opencode-go + `deepseek-v4-pro` +
`reasoningEffort=max`, 2026-08-15. Counts use the same fingerprint as upstream
(completed reasoning text, case-insensitive, word-boundary matches):

| Preset | Prompt language | First-request tools | `maxTokens` | `we` | `let's` | `let me` |
|---|---|---|---:|---:|---:|---:|
| dsh-anchored-standard (real session) | Chinese | `pwsh`, `read` | 1024 | 0 | 0 | 5 |
| dsh-anchored-standard (control) | English | `pwsh`, `read` | 1024 | 3 | 2 | 0 |
| dsh-minimal-anchored #1 | English | `bash`, `str_replace_editor` | 1024 | 2 | 1 | 0 |
| dsh-minimal-anchored #2 | English | `bash`, `str_replace_editor` | 1024 | 3 | 1 | 0 |
| dsh-minimal-anchored | Chinese | `bash`, `str_replace_editor` | 1024 | 0 | 0 | 1 |

One additional uncounted Windows session reported by the user showed
`we`/`let's`-style reasoning with no `let me`.

Limitations, stated plainly:

- `we` / `let's` / `let me` are trajectory fingerprints, not performance
  claims. Reproducing the wording does not guarantee any score or capability
  change.
- English prompts reproduce reliably in the tests above. **Chinese prompts do
  not produce a stable English `we` fingerprint**; see upstream issue
  [#6](https://github.com/xiaobright/dsh-anchored-standard/issues/6) and
  [#11](https://github.com/xiaobright/dsh-anchored-standard/issues/11).
- The model endpoint may drift over time. Treat these numbers as a snapshot,
  not a contract.

## Compatibility

Developed and tested against:

- DeepSeek Harness `0.1.0-rc.5`
- repository commit [`47f9438`](https://github.com/deepseek-ai/deepseek-harness/tree/47f943859bef60e4160492346772ded9b24f765a)
- Node.js 24 on Windows

DeepSeek Harness is currently a developer preview and explicitly permits
breaking changes. Review upstream composition changes before using this preset
with a newer release.

On Windows the bootstrap shell is persistent `bash`; make sure a `bash` is
available (for example Git for Windows or WSL) before starting a session.

## Install

Clone this repository, then copy the entire `preset` directory into the user
preset root under the id `minimal-anchored`.

PowerShell:

```powershell
$dshHome = if ($env:DSH_HOME) { $env:DSH_HOME } else { Join-Path $env:USERPROFILE '.dsh' }
$target = Join-Path $dshHome '.agent-presets\minimal-anchored'
if (Test-Path -LiteralPath $target) { throw "Preset already exists: $target" }
New-Item -ItemType Directory -Force -Path (Split-Path -Parent $target) | Out-Null
Copy-Item -Recurse -LiteralPath '.\preset' -Destination $target
```

Linux/macOS:

```sh
dsh_home="${DSH_HOME:-$HOME/.dsh}"
mkdir -p "$dsh_home/.agent-presets"
test ! -e "$dsh_home/.agent-presets/minimal-anchored"
cp -R preset "$dsh_home/.agent-presets/minimal-anchored"
```

Fully restart DeepSeek Harness, create a blank session, and select
**Minimal Anchored Standard (experimental)**. Do not switch an active session
from a different preset.

## Verify

Export the session JSONL and inspect `request/header` events:

- the first header should contain only `bash` and `str_replace_editor`, with
  `config.maxTokens: 1024` and the Minimal persona system prompt;
- the first request's messages should contain no AGENTS.md/CLAUDE.md digest and
  no available-skills reminder;
- after the first tool call or first assistant reply, the next changed header
  should contain the full Standard catalog (plus `bash` and
  `str_replace_editor`);
- subsequent requests keep that full catalog and restore the standard context
  injections.

Run the local zero-dependency tests with:

```sh
npm test
```

## Important behavior

- With the default `promoteOn: either`, the session promotes after its first
  durable `tool/call` OR its first `assistant/message`, whichever comes first.
  Set `promoteOn: tool-call` to require a tool call.
- A failed tool execution still promotes the session because the durable
  `tool/call` already exists.
- A missing bootstrap tool degrades to the full catalog with a one-time warning
  instead of failing requests; invalid `promoteOn` values fail at preset mount.
- While a session is unpromoted, the pre-step filter strips messages whose
  `source.kind` is listed in `suppressedContextSources` (default:
  `agent-instructions` and `skill-catalog`). Set the list to `[]` to disable the
  context filter. A filter failure degrades to keeping every message.
- The tool catalog changes once, so request-prefix cache continuity also
  changes once between the first and second model requests.
- The preset has the same trust level as shell access. Review its files before
  installation.
- The plugin performs no network requests and adds no telemetry.

## Attribution

This project is derived from
[`xiaobright/dsh-anchored-standard`](https://github.com/xiaobright/dsh-anchored-standard)
at commit `6472c1c`, with the first-round budget-cap listener fix synced from
upstream PR #13 (commit `c774e60`); the upstream project is itself based on the
DeepSeek Harness Standard preset. The Minimal persistent-shell and editor
groups are copied from the official DeepSeek Harness Minimal preset. Copyright
and license details are kept in [`LICENSE`](./LICENSE) and
[`NOTICE`](./NOTICE).

## License

MIT. See [`LICENSE`](./LICENSE) and [`NOTICE`](./NOTICE).
