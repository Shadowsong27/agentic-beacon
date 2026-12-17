<p align="center">
  <img src="agentic-beacon-banner.png?v=2" alt="Agentic Beacon" width="100%" />
</p>

<p align="center">
  <strong>📖 <a href="https://shadowsong27.github.io/agentic-beacon/">Read the full documentation →</a></strong>
</p>

<p align="center">
  <a href="https://github.com/Shadowsong27/agentic-beacon/blob/main/LICENSE"><img src="https://img.shields.io/github/license/Shadowsong27/agentic-beacon" alt="License: MIT" /></a>
  <a href="https://pypi.org/project/agentic-beacon/"><img src="https://img.shields.io/pypi/pyversions/agentic-beacon" alt="Python Version" /></a>
  <a href="https://github.com/Shadowsong27/agentic-beacon/stargazers"><img src="https://img.shields.io/github/stars/Shadowsong27/agentic-beacon" alt="GitHub Stars" /></a>
  <img src="https://img.shields.io/badge/status-deprecated-orange.svg" alt="Status: Deprecated" />
  <a href="https://shadowsong27.github.io/agentic-beacon/"><img src="https://img.shields.io/badge/docs-online-blue.svg" alt="Documentation" /></a>
</p>

> [!WARNING]
> **Status: Deprecated & Archived (December 2026)**
>
> `agentic-beacon` is no longer actively maintained and this repository is being archived. Existing releases on PyPI remain available under the MIT license, and any warehouse you built with Beacon is just plain Markdown and Git — nothing is locked in.

## Why Beacon Is Being Deprecated

2026 brought a tremendous shift in how agentic engineering actually works in practice. Relying on 100% interactive, foreground coding sessions is no longer the most effective way to build software. Increasingly, the real leverage comes from background, autonomous, and multi-agent / swarm workflows running across isolated workspaces and hosts.

`agentic-beacon` was originally designed around a human-centric CLI model: a developer manually adopting artifacts, syncing per-repo symlinks, and statically preloading context into local agent configs. In a background/swarm world, that model turns from a convenience into friction and a blocker — static preloading bloats every run's context window, local symlink wiring complicates isolated workspaces, and human-driven sync steps sit in the wrong layer of the stack.

What *has* proven genuinely valuable is the **knowledge base itself** — the accumulated architecture notes, engineering conventions, and reusable skills. That knowledge is worth preserving and investing in; the delivery mechanism just needs to evolve.

## Where Things Are Heading

For my own setup (at least for the near-term future), I am dissolving Beacon's responsibilities into agent-native primitives rather than a human-centric CLI:

- **Native MCP knowledge retrieval:** an internal knowledge service that agents query on demand over MCP, instead of statically preloading files into every repo and session.
- **Direct skill registry integration:** a git-backed skill registry wired straight into a personal agent orchestration system, binding and materializing only the skills a given agent or project actually needs at launch time.

Thank you to everyone who tried, starred, or contributed to `agentic-beacon` along the way. Feel free to fork the repo or keep using your existing warehouse Markdown however fits your workflow best.

---

**The package manager for AI coding agents. Centrally manage and distribute contexts, knowledge, and skills across your team — with native support for Claude Code and OpenCode.**

> *Git for AI Prompts. DRY for AI Agents.*

Beacon also handles **agent config wiring** — it bootstraps and maintains your agent's config files (`opencode.json`, `AGENTS.md`) so synced artifacts are picked up without hand-editing. Claude Code reads `AGENTS.md` only while no `CLAUDE.md` exists, so `abc doctor` reports any `CLAUDE.md` that hides it. See [Agent Config Wiring](https://shadowsong27.github.io/agentic-beacon/concepts/how-it-works/#agent-config-wiring) for details.

## Quickstart

### Installation

```bash
uv tool install agentic-beacon
```

> Air-gapped? Download the wheel from the [Releases page](https://github.com/Shadowsong27/agentic-beacon/releases) and run `uv tool install ./agentic-beacon-*.whl`. To upgrade an existing install, pass `--reinstall`: `uv tool install ./agentic-beacon-*.whl --reinstall`.

### First-time Setup

**Starting fresh (no warehouse exists yet)**

```bash
# 1. Create your team warehouse — a git repo that holds shared agent artifacts
abc warehouse init my-org-warehouse
cd my-org-warehouse
# add contexts, knowledge, skills — then push to git

# 2. Connect a project to the warehouse
cd ~/my-project
abc warehouse connect --path ~/my-org-warehouse

# 3. Pick artifacts and sync
abc adopt   # interactive TUI — browse and select contexts, skills, agents
abc sync    # creates per-file symlinks, wires contexts into Claude Code / OpenCode
```

**Joining a team that already has a warehouse**

```bash
git clone git@github.com:your-org/warehouse.git ~/my-org-warehouse

cd ~/my-project
abc warehouse connect --path ~/my-org-warehouse
abc adopt
abc sync
```

### Day-to-day Workflow

```
abc adopt                               — pick up new artifacts from the warehouse
abc sync                                — repair symlinks after beacon.yaml changes

code with agent                         — agent reads symlinked contexts, knowledge, and skills

abc warehouse status                    — see warehouse edits you've made this session
abc warehouse contribute -m "…" --push  — commit and push back to the warehouse
teammates git pull                      — they get the update immediately, no resync needed
```

`abc sync` is only needed when your `beacon.yaml` changes or symlinks drift — not on every warehouse pull.

## Interactive Artifact Adoption

`abc adopt` opens an interactive TUI to browse warehouse artifacts. Press `Space` to select, `Enter` to confirm. `beacon.yaml` is updated with your selections; knowledge files referenced inside contexts and skills are pulled in automatically on the next `abc sync`.

<p align="center">
  <img src="docs/screenshots/adopt-tui.png" alt="abc adopt TUI" width="100%" />
</p>

| Key | Action |
|-----|--------|
| `Space` | Toggle selection |
| `Enter` | Confirm and write to beacon.yaml |
| `a` / `n` | Select all / Select none |
| `t` | Toggle show-all (view already-adopted artifacts) |
| `Esc` / `q` | Cancel |

## The Problem

When a team adopts AI coding agents, each project accumulates its own `AGENTS.md` or `CLAUDE.md`. Standards diverge. A pattern discovered in one repo never reaches the others. When guidelines change, someone copy-pastes updates into 15 repos and misses three.

This is **Context Drift** — the same DRY problem that version control solved for code, except it hasn't been solved for agentic engineering artifacts yet.

## How It Works

There are two moving parts:

**Warehouse** — a single git repository owned by your team. It holds the shared source of truth: contexts, knowledge, skills, and agent definitions. Cloned locally on every developer's machine; commit it like any other repo.

**Beacon** — a per-project connector. Running `abc warehouse connect` creates `.agentic-beacon/` in your project with a `beacon.yaml` that declares which contexts, skills, and agents this project needs.

```
Warehouse clone (local git repo)              Your project / global
────────────────────────────                  ────────────────────────────────
contexts/    ── abc sync (symlink) ──►  .agentic-beacon/artifacts/contexts/
                                        opencode.json / AGENTS.md (wired)
skills/      ── abc sync (symlink) ──►  .agentic-beacon/artifacts/skills/
                                        .opencode/skills/<name>/  (wired)
                                        .claude/skills/<name>/    (wired)
knowledge/   ── auto-derived      ──►  .agentic-beacon/artifacts/knowledge/
             (from markdown links            (symlinked on demand)
              in contexts & skills)
agents/      ── abc sync (symlink) ──►  .claude/agents/<name>.md
                                         .opencode/agents/<name>.md
```

Everything is a per-file **symlink** into the warehouse clone — one physical file per artifact per machine, no duplicate copies. Edits made through any symlink (project artifacts or project-local agent files) land directly in the warehouse working tree. Commit with `abc warehouse contribute` and teammates get it through their existing symlinks on the next `git pull` — no per-project resync.

**Knowledge is auto-derived.** There is no `knowledge:` key in `beacon.yaml`. `abc sync` scans markdown links inside adopted contexts and skills, resolves warehouse knowledge references, and symlinks them transitively. Add a reference — it appears. Remove the last one — the symlink is pruned.

**Frontmatter dependencies.** Skills declare `requires:` in YAML frontmatter; agents declare dependencies in `agents/agents.yaml`. `abc sync` validates all declared dependencies are adopted and errors early if any are missing.

> **Platform support:** macOS and Linux only.

## Artifact Types

|  | Tool-agnostic | Tool-specific |
|---|---|---|
| **Project-scoped** | 📄 Contexts · 🧠 Knowledge | ⚡ Skills · 🤖 Agents |
| **Global** | — | — |

- **Contexts** — boot instructions and coding standards; wired into `opencode.json` / `AGENTS.md` automatically on sync.
- **Knowledge** — atomic decisions, lessons, and facts; auto-derived from markdown links in contexts and skills.
- **Skills** — reusable workflows wired as slash commands into each tool's live directories.
- **Agents** — sub-agent definitions declared per-project in `beacon.yaml` and symlinked into project-local `.claude/agents/` and `.opencode/agents/`; edits flow back to the warehouse through the symlink.

> See **[Artifact Types](https://shadowsong27.github.io/agentic-beacon/concepts/artifact-types/)** for the full design rationale.

## When to Use Agentic Beacon

| Use it when… | Skip it when… |
|---|---|
| You have multiple projects that should share the same agent instructions | You have a single project with no plans to standardize across repos |
| Your team keeps rewriting the same contexts and skills from scratch in each repo | You need a one-off codebase bundle to feed into a chat session |
| Knowledge from one coding session should compound across the whole team | You need production observability for LLM calls in a deployed app |
| You want agent edits from any session to flow back into a shared, version-controlled source | Your team has no shared git workflow or a central warehouse makes no sense for your setup |
| You're running multiple AI tools (Claude Code, OpenCode) and want one source of truth for all of them | |

## Documentation

📚 **Full documentation site:** [shadowsong27.github.io/agentic-beacon](https://shadowsong27.github.io/agentic-beacon/)

### Concepts
- **[How It Works](https://shadowsong27.github.io/agentic-beacon/concepts/how-it-works/)** — Warehouse + beacon mental model and sync flow
- **[Philosophy](https://shadowsong27.github.io/agentic-beacon/design/philosophy/)** — Why this exists, why markdown not RAG, why lightweight (Design)
- **[Artifact Types](https://shadowsong27.github.io/agentic-beacon/concepts/artifact-types/)** — Scope and tool-specificity axes; how they drive command design

### Guides
- **[Quick Start](https://shadowsong27.github.io/agentic-beacon/quickstart/)** — Onboarding walkthrough
- **[Warehouse Creation](https://shadowsong27.github.io/agentic-beacon/guides/warehouse-creation/)** — Creating and structuring a warehouse
- **[Contributing Back](https://shadowsong27.github.io/agentic-beacon/guides/contributing-back/)** — Commit agent improvements back to the warehouse

### Reference
- **[beacon.yaml](https://shadowsong27.github.io/agentic-beacon/reference/beacon-yaml/)** — Full configuration schema
- **[CLI Reference](https://shadowsong27.github.io/agentic-beacon/reference/cli/)** — Full command reference

### Examples (examples/)
- **[Beacon Configs](./examples/beacon-configs/)** — Example `beacon.yaml` configurations for common project setups

---

If you find Agentic Beacon useful, consider [giving it a star](https://github.com/Shadowsong27/agentic-beacon) — it helps others discover the project.

**Last Updated:** 2026-05-05
