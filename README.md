<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="MergeLock — No proof receipt, no merge." src="./assets/hero-light.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://pypi.org/project/fable-engine/"><img alt="fable-engine 1.3.9" src="https://img.shields.io/badge/fable--engine-1.3.9-E64222?style=flat-square&amp;labelColor=161B22" /></a>
  <img alt="511 tests passing" src="https://img.shields.io/badge/tests-511%20passing-3F3F46?style=flat-square&amp;labelColor=161B22" />
  <img alt="Python 3.10+" src="https://img.shields.io/badge/python-3.10%2B-3F3F46?style=flat-square&amp;labelColor=161B22" />
  <img alt="MIT License" src="https://img.shields.io/badge/license-MIT-3F3F46?style=flat-square&amp;labelColor=161B22" />
</p>

<p align="center">
  <sup>27 stars &nbsp;·&nbsp; Zero runtime dependencies &nbsp;·&nbsp; MCP stdio + Shell JSON &nbsp;·&nbsp; Formerly Fable Mode</sup>
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> &nbsp;·&nbsp;
  <a href="#install">Install</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick start</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#demos">Demos</a>
</p>

Agents lie. Not on purpose — they just optimize for finishing. Ask one to fix a bug and it'll skip straight to editing files, swear it ran the checks, and hand you a broken diff with complete confidence.

Prompt advice doesn't fix that. You can't beg a model to slow down. **You lock the workspace.** MergeLock puts a mechanical, deterministic gate in front of write access — no timer, no proof, no merge.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img alt="" src="./assets/divider-light.svg" width="100%" />
</picture>

## How it works

Four stages. Strictly sequential. Skip one and the door stays shut.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/flow-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/flow-light.svg" />
  <img alt="MergeLock four-stage pipeline: Think, Prove, Attack, Write" src="./assets/flow-light.svg" width="100%" />
</picture>

| Stage | Workspace | What has to happen |
| :--- | :--- | :--- |
| **01 · Think** | Locked | Time-locked deliberation. The agent can't write until the timer ends. |
| **02 · Prove** | Locked | Claims need evidence — tool receipts, hashes, and invariants. |
| **03 · Attack** | Locked | A five-vector red-team swarm tries to break the code. |
| **04 · Write** | Unlocked | Workspace opens. What got verified lands in a sealed record. |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img alt="" src="./assets/divider-light.svg" width="100%" />
</picture>

## Install

One package on PyPI (`fable-engine`). Python 3.10+, zero runtime dependencies. It ships the MCP stdio server and the Agent Skill together — setup is explicit, so it never activates silently behind your back.

```bash
uvx --from fable-engine==1.3.9 fable-mode setup --yes
```

Or install straight into your environment:

```bash
pip install fable-engine
```

<details>
<summary><strong>No MCP host? Use the shell JSON transport.</strong></summary>

<br />

For sandboxes without an MCP host, invoke the control plane over shell JSON with `fable-mode call`:

```bash
# [PLACEHOLDER: replace with exact subcommand / JSON payload arguments from repo docs]
fable-mode call ...
```

<sub>Repo is <strong>MergeLock</strong> (<code>REX-codebase/mergelock</code>). Package stays <code>fable-engine</code> and CLI stays <code>fable-mode</code> from its Fable Mode origin.</sub>

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img alt="" src="./assets/divider-light.svg" width="100%" />
</picture>

## Quick start

Every session starts locked. You don't convince the gate you're ready — you satisfy it.

| Step | Call / state | Result |
| :--- | :--- | :--- |
| **1** | Session opens | Workspace starts **locked**. Zero write access. |
| **2** | `create_session` | Pass `objective` and `time_budget_minutes` to begin deliberation. |
| **3** | Record proof | Log evidence and an invariant before touching files. |
| **4** | `unlock_execution` *(early)* | **Rejected** until both the timer and proof pass. |
| **5** | `get_status` | Read phase, time remaining, evidence, and lock state. |

<details>
<summary><strong>Conceptual call shape (replace with exact tool schemas)</strong></summary>

<br />

```text
# [PLACEHOLDER: swap for exact MCP request/response schemas from the repo]

1. create_session(objective, time_budget_minutes)   -> locked
2. <record evidence + invariant tool call>          -> proof logged
3. unlock_execution()  # before timer + proof pass  -> REJECTED
4. get_status()                                     -> phase, time, evidence, lock
5. unlock_execution()  # after gates + attack pass  -> unlocked + sealed record
```

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img alt="" src="./assets/divider-light.svg" width="100%" />
</picture>

## Architecture

No framework bloat. No external runtime stack. Just a deterministic control plane between the agent and your disk.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg" />
  <img alt="MergeLock control plane architecture diagram" src="./assets/architecture-light.svg" width="100%" />
</picture>

<details>
<summary><strong>Optional AI evidence adjudicator (off by default)</strong></summary>

<br />

Want a second pair of eyes before the bolt slides open? Turn on the optional reviewer model to audit evidence prior to unlock.

| Property | Behavior |
| :--- | :--- |
| **Default** | Off — you opt in explicitly |
| **Implementation** | stdlib-only |
| **Network budget** | One bounded HTTPS call |
| **Failure mode** | **Fail-closed** — if anything errors or rejects, the gate stays locked |

<sub><code>[PLACEHOLDER: add exact opt-in flag / configuration variable from repo docs]</code></sub>

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img alt="" src="./assets/divider-light.svg" width="100%" />
</picture>

## Demos

Two recordings live as GitHub `user-attachments`. Swap the placeholders below for your uploaded attachment URLs so GitHub renders them as inline video players.

<table>
  <tr>
    <td width="50%" valign="top" align="left">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./assets/demo-kerr-dark.svg" />
        <source media="(prefers-color-scheme: light)" srcset="./assets/demo-kerr-light.svg" />
        <img alt="KERR // ORRERY — WebGL demo video placeholder" src="./assets/demo-kerr-light.svg" width="100%" />
      </picture>
      <br />
      <strong>KERR // ORRERY</strong> · WebGL demo<br />
      <sub><code>[REPLACE_WITH_KERR_ORRERY_VIDEO_URL]</code></sub>
    </td>
    <td width="50%" valign="top" align="left">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./assets/demo-overview-dark.svg" />
        <source media="(prefers-color-scheme: light)" srcset="./assets/demo-overview-light.svg" />
        <img alt="Fable Mode overview video placeholder" src="./assets/demo-overview-light.svg" width="100%" />
      </picture>
      <br />
      <strong>Fable Mode Overview</strong> · Walkthrough<br />
      <sub><code>[REPLACE_WITH_FABLE_MODE_OVERVIEW_VIDEO_URL]</code></sub>
    </td>
  </tr>
</table>

<details>
<summary><strong>Paste-ready embed block for GitHub user-attachments</strong></summary>

<br />

On github.com, drop bare `user-attachments` MP4 links onto their own lines — GitHub turns them into native inline players automatically:

```markdown
<!-- KERR // ORRERY (WebGL demo) -->
[REPLACE_WITH_KERR_ORRERY_VIDEO_URL]

<!-- Fable Mode overview -->
[REPLACE_WITH_FABLE_MODE_OVERVIEW_VIDEO_URL]
```

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img alt="" src="./assets/divider-light.svg" width="100%" />
</picture>

## Specs

| Field | Value |
| :--- | :--- |
| **Repository** | `REX-codebase/mergelock` *(formerly Fable Mode)* |
| **PyPI / CLI** | `fable-engine` (`1.3.9`) · `fable-mode` |
| **Runtime** | Python 3.10+ · zero runtime dependencies |
| **Tests** | 511 passing |
| **Protocol** | MCP stdio server + Agent Skill · `fable-mode call` shell JSON |
| **Stars** | 27 |
| **License** | MIT |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img alt="" src="./assets/divider-light.svg" width="100%" />
</picture>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark-mode.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/logo-light-mode.svg" />
    <img alt="MergeLock" src="./assets/logo-light-mode.svg" width="38" height="38" />
  </picture>
</p>

<p align="center">
  Built by <strong>theGOATmeeh</strong> (Agrim Sharma) — systems dev, <em>&ldquo;every codebase gets Rust.&rdquo;</em><br />
  Also building <strong>inkflow</strong> and <strong>crystalos</strong>.<br />
  <sub>MIT License &nbsp;·&nbsp; No proof receipt, no merge.</sub>
</p>
