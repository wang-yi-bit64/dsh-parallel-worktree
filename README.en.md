# dsh-parallel-worktree

[![CI](https://github.com/wang-yi-bit64/dsh-parallel-worktree/actions/workflows/ci.yml/badge.svg)](https://github.com/wang-yi-bit64/dsh-parallel-worktree/actions/workflows/ci.yml) [![npm](https://img.shields.io/npm/v/dsh-parallel-worktree.svg)](https://www.npmjs.com/package/dsh-parallel-worktree)

Parallel development for a single repository on DSH: open one isolated git worktree per task so several agents or terminals can work at once without stepping on each other.

It is the engineering layer on top of DSH's official worktree support: the official side creates one isolated checkout for a session (switching into it, reclaiming it on archive), while this plugin adds a **cross-session registry, outside-repo layout conventions, environment bootstrapping, and a sync/merge/cleanup closing loop**, plus a `/worktree` command for humans. See the [feature-by-feature comparison](#feature-by-feature-comparison-with-the-official-worktree-support-updated-in-025).

> English documentation (this file). The Chinese main document is [README.md](./README.md).

## Directory listing

This project authorizes [DSH Plugin](https://dsh-plugin.org/) to list this repository and display its plugin information.

---

## What you see in DSH

After installing and restarting DSH Desktop, open **Settings → Plugins**. The plugin appears as a card with:

- a **title** — `Parallel Worktrees` in English UIs, 「并行 Worktree（多分支并行开发）」 in Chinese UIs;
- a **one-line description** of what it does (also localised);
- an **icon** — the bundled original `icon.svg` (one base line, three parallel checkouts), drawn with `currentColor` so it reads in both light and dark themes.

All three come from `locale/en.json`, `locale/zh.json` and `icon.svg` inside the package. DSH reads them **without activating the plugin**, so the plugin list stays recognisable even when it is disabled. A missing field falls back to the package's `name` / `description`; malformed metadata shows a diagnostic on the card instead of making it disappear.

The client half (the `client` part of the same package) contributes two pieces of session UI:

- a **Dock badge** in the **composer dock below the session input**, **always visible**: inside a managed worktree it reads `⛛ <name> <branch>`; outside one it reads `⛛ Parallel worktrees` (with the repository's worktree count when there is any), and opening it still lists every worktree — it is an entry point, not something that only appears in special folders;
- a **worktree panel** that pops upward when the badge is opened, listing every worktree of the repository. Each row shows name / branch / state / dirty / **ahead (↑n) / behind (↓n)** / whether it is "current" / the full path, with a **copy path** button; the header has only **refresh** and **close**. When the current folder is not a Git repository the panel shows one explanatory line instead of nothing.

The panel is **read-only**: its data comes only from `/worktree status --json` (once on mount) and `/worktree list --json` (once when opened, once per refresh), with no polling; there is no create, remove or merge entry point, because those writes stay on the `/worktree` command and the model tools by design (so a UI misclick can never discard uncommitted work). The panel, the commands and the tools read the same manager and the same `registry.json`, so they always show one set of data.

## Why it exists

The official worktree support puts checkouts under `.agents/worktrees/<name>` inside the repository, with a lifecycle tied to **one session** (switch in after creating, reclaim on archive). When several long-lived tasks run in parallel you keep hitting the same problems:

- checkouts pollute the repository, `git status` gets noisy and `.gitignore` needs hand maintenance;
- there is no overview of which branches are open, which are dirty, and how far behind the base they are;
- a fresh worktree has no `.env` and needs its `node_modules` reinstalled;
- uncommitted work in the main checkout does not come along, so you stash and patch by hand;
- finishing means merging, deleting the directory and deleting the branch in the right order — get it wrong and you leave a mess.

This plugin turns all of that into queryable, repeatable operations.

## Features

- **Create**: the `worktree_create` tool and `/worktree create` run `git worktree add`, create the branch and write the registry.
- **Layout**: worktrees live **outside** the repository by default, in a sibling directory `<repo>.wt/`, so the main checkout stays clean; `inside` (`<repo>/.worktrees/`) is also supported and keeps `.gitignore` up to date automatically.
- **Environment bootstrapping**: optionally carry the main checkout's uncommitted changes (`git diff --binary` + `apply --3way`) and untracked files into the new worktree, copy `.env` / `.env.local`, and reuse `node_modules` through a junction or symlink (a junction on Windows needs no administrator rights).
- **Visibility**: `worktree_list` returns one table — branch, path, whether it still exists, dirty state, HEAD, commits ahead of / behind the base.
- **Sync**: `/worktree sync` merges the base into the worktree (default `rebase --autostash`, `merge` on request); conflicts abort automatically and report `MERGE_CONFLICT`.
- **Merge and finish**: `/worktree merge` runs `merge --no-ff` in the main checkout, optionally removing the checkout (`--remove`) and deleting the branch (`--delete-branch`); a dirty main checkout or a detached HEAD is refused up front.
- **Cleanup**: `/worktree remove` (a dirty worktree needs `--force`) and `/worktree prune` (drops registry entries whose directory is gone).
- **Concurrency safety**: registry writes are atomic (`tmp` + rename) and serialised across processes by a `registry.lock` file; `batch` creates several worktrees under the same lock.

## Supported DSH versions

0.2.6 verified the DSH 0.4.0 host contracts one by one (not just widened version ranges); both current release channels and the older 0.2.x line stay in range:

| DSH channel | Version | cordis | dsh-tools | schemastery | This plugin |
| --- | --- | --- | --- | --- | --- |
| `latest` / `next` | 0.4.0-rc.1 | 4.3.0 | 0.4.0-rc.1 | 3.21.0 | ✅ (since 0.2.6) |
| `alpha` | 0.4.0-alpha.3 | 4.2.2-alpha.4 | 0.4.0-alpha.3 | 3.20.2-alpha.4 | ✅ (since 0.2.6) |
| older stable | 0.2.2-rc.5 | 4.1.0 | 0.2.2-rc.5 | 3.19.0 | ✅ |
| older alpha | 0.2.3-alpha.4 | 4.2.0-alpha.3 | 0.2.3-alpha.4 | 3.20.0-alpha.3 | ✅ (since 0.2.5) |

Contracts checked: `defineTool`'s `parameters` / `output.schema` / `render` / `presentCall` signatures are unchanged and `ToolCallKind` still includes `other`; since 0.4.0 every object node in an output schema must declare `additionalProperties: true|false` explicitly (this plugin already writes `false`), and argument-validation messages now quote the path (`"name"`, `"obj.list[0]"`), which the local fallback now mirrors; `ctx.subprocess.spawn` (`graceMs` / `maxBytes` / `collected.readFrom` / `done`), `ctx.commands.register` and `workingDirectory.get` are unchanged; the client slots `conversation.composer.dock` and `plugins.bundle.config` both still exist, and `plugins.bundle.config` is now called with `view: 'summary' | 'page'` (the settings page returns `null` for `summary`); the `sessions.list` snapshot no longer carries `current` (the dock lives in a `scope: 'session'` slot and reads the framework-provided `sessionId`); remote services are still `remote:commands` / `remote:settings` (dotted inject names normalize to colons); the settings service still exposes only volatile fields, with the same `{ get() }` live-reference protocol.

**The 0.4.0 compatibility gate**: since DSH 0.4.0 both profile start-up and plugin installation check the package manifest — when `engines.dsh` is present it alone decides, otherwise every `@deepseek-ai/dsh-*` peer range is checked. An unmet requirement skips or refuses the plugin unless the profile's `compatibility.json` grants an explicit exemption (`dsh plugin --profile <name> allow-version <pkg@version> --dsh-version <exact> --accept-risk`). 0.2.6 declares `engines.dsh: ^0.2.1-rc.4 || ^0.4.0-alpha.3`, so both 0.2.x and 0.4.0 channels pass directly; **0.2.5 and earlier have peer ranges that do not cover 0.4.0 and are refused by the gate on 0.4.0**.

**How 0.2.4 and earlier behave on 0.2.3-alpha**: DSH installs plugins with pnpm, and both peers are marked `optional`, so pnpm only prints an `unmet peer` warning and **still installs and works**; installing the same profile with npm, however, fails outright with `ERESOLVE`. 0.2.5 completes the ranges so neither package manager reports a conflict.

> The official model tool was renamed from `create_worktree` to `enter_worktree` / `exit_worktree` in 0.2.3-alpha (still those names in 0.4.0). This plugin's tools have always been `worktree_create` / `worktree_list` / `worktree_status`, so they are unaffected and never collide.

## Release status

| Channel | Latest version | Notes |
| --- | --- | --- |
| npm `dsh-parallel-worktree` | **0.2.5** (`latest`, published 2026-12-07) | npm has seen 0.2.0 through 0.2.5 in order (`0.0.0-stage` is an early placeholder prerelease and `latest` does not point at it); 0.2.6 is not published yet |
| GitHub Releases | **v0.2.5** (published 2026-12-07) | the [v0.2.5 Release](https://github.com/wang-yi-bit64/dsh-parallel-worktree/releases/tag/v0.2.5), with the auto-generated source tarball/zip |
| Repository `main` | **0.2.6** | adapted to DSH 0.4.0, not tagged or published yet |

**What changed in 0.2.6**: DSH 0.4.0 support (`latest`/`next` 0.4.0-rc.1, `alpha` 0.4.0-alpha.3): added the `engines.dsh` compatibility declaration to pass the 0.4.0 compatibility gate; extended the peer / dependency ranges with cordis `~4.3.0`, dsh-tools `^0.4.0-alpha.3` and schemastery `~3.21.0`; aligned the local `defineTool` fallback's validation messages with 0.4.0 (quoted paths, nested paths, `additionalProperties` wording); adapted the client settings page to the `view` argument of `plugins.bundle.config` and documented that `sessions.list` dropped `current`. **0.2.5 on npm does not cover 0.4.0 and is refused by the compatibility gate on 0.4.0**; install from the git URL below until 0.2.6 is published.

**What changed in 0.2.5**: peer ranges now cover dsh 0.2.3-alpha (cordis `~4.2.0-alpha.3`, dsh-tools `^0.2.3-alpha.4`, schemastery `~3.20.0-alpha.3`) while still covering stable; corrected the comparison with the official worktree support (see the [feature-by-feature comparison](#feature-by-feature-comparison-with-the-official-worktree-support-updated-in-025)); fixed a test case that only held on Windows.

`publish.yml` is triggered by `v*` tags and publishes to npm (Trusted Publishing / OIDC, with provenance), while the GitHub Release is created by a separate `gh release create`. To track unpublished commits on `main`, install from the git URL (and still make sure the package name is in `dsh.profile.bundles`):

```powershell
dsh plugin --profile desktop add github:wang-yi-bit64/dsh-parallel-worktree
```

## Install

Activation looks at three things for the same package: it declares `dsh.bundle` (this one ships `cordis.patch.yml`), its name is listed in the profile's `dsh.profile.bundles`, and its files resolve from `node_modules`. Pick one of the two routes below, depending on who should own the package files.

### A. Install from npm (recommended)

In DSH: **Settings → Plugins → Add plugin** (the arrow menu also offers "install a third-party plugin" — package name, git repository or local directory), type `dsh-parallel-worktree` and confirm. The plugin manager runs `pnpm add` inside the profile, records the package in `<profile>/package.json` under `dependencies` (an exact version) and registers it in `dsh.profile.bundles`; the finished entry shows the version pnpm actually installed.

The command-line equivalent takes two steps — `dsh plugin` only forwards its arguments to pnpm inside the profile directory and **does not touch bundles**:

```powershell
dsh plugin --profile desktop add dsh-parallel-worktree    # runs pnpm add in the profile
```

Then add the package name to `<profile>/package.json`:

```json
{ "dsh": { "profile": { "bundles": ["...", "dsh-parallel-worktree"] } } }
```

On this route the package lives in `<profile>/node_modules/dsh-parallel-worktree` and pnpm owns it: it is a declared dependency, so any number of plugin-manager `pnpm install` runs leave it alone.

> **The DSH 0.4.0 compatibility gate**: before installing, the plugin manager checks the manifest's `engines.dsh` (which alone decides when present) or `@deepseek-ai/dsh-*` peer ranges and refuses an incompatible package (`dsh: installation rejected ...`). The current 0.2.5 on npm does not cover 0.4.0; on 0.4.0 install from the git URL until 0.2.6 is published, or wait for the release. To run an incompatible version anyway, grant an explicit exemption with `dsh plugin --profile desktop allow-version <pkg@version> --dsh-version <exact> --accept-risk` (`version-exemptions` lists existing grants).

### B. Install from a source checkout (`install.mjs`, no pnpm)

Offline machines, no npm access, or a profile whose pnpm project should not manage this package — use the installer shipped inside the package:

```powershell
# run from the plugin directory (the repository root)
node install.mjs                    # into %USERPROFILE%\.dsh\profiles\desktop
node install.mjs --dry-run          # show the plan, write nothing
node install.mjs --profile desktop  # another profile (name or directory)
```

The script does two things:

1. preflight — checks the package can be loaded as a bundle (`dsh.bundle.patch` must point at an existing `cordis.patch.yml` inside the package);
2. copy the package files to **`<DSH_HOME>/node_modules/dsh-parallel-worktree`** (by default `%USERPROFILE%\.dsh\node_modules\`) and append `dsh-parallel-worktree` to `dsh.profile.bundles`.

**Why does the script install into `~/.dsh/node_modules` and not the profile?** A profile directory is itself a pnpm project (`pnpm-lock.yaml`, `node_modules/.modules.yaml`), and the DSH plugin manager runs `pnpm install` there: **any directory that is not declared in `dependencies` is treated as extraneous and deleted**. Once that happens, start-up fails with:

```text
dsh: cannot resolve profile bundle "dsh-parallel-worktree" from the dsh installation or <profile>; run 'dsh plugin --profile <name> install' if its dependency is not installed
```

`~\.dsh\node_modules` is an ancestor of the profile in Node's `node_modules` lookup, and DSH's `app-boot` resolves bundles with `require.resolve.paths()`, so the package is found there just the same — while pnpm never manages that directory. In-app plugin updates and any number of `pnpm install` runs leave it alone. (Route A is the mirror image: that copy has to be a declared dependency to survive.)

It backs up `package.json` to `package.json.bak-<timestamp>` before editing and rolls back on failure. `--no-bundles` copies files without touching bundles; `--force` skips the same-version notice. The copy includes `locale/`, `icon.svg` and every runtime file — the plugin card depends on them, and a missing piece degrades the card to the bare package name. The script also removes a stale copy that older versions left in `<profile>/node_modules`.

**Do not add the package to `dependencies` by hand.** A line without a pnpm run leaves `pnpm-lock.yaml` inconsistent, and the next `pnpm install` prunes the directory anyway. Either let the plugin panel / pnpm install it (A), or use the script (B).

**Fully quit and restart DSH Desktop** afterwards (closing the window is not enough) — profiles are composed at start-up, and the profile directory is locked while the desktop is running, so `install.mjs` should run with the app closed.

To verify: run `/worktree help` in any session inside a git repository — the subcommand list appearing means registration succeeded (`/worktree help` does not need git state; `/worktree list` does). If the command is missing, check the newest log under `<profile>/.plugin-manager/logs`. The two common failures are `ERR_MODULE_NOT_FOUND ... imported from <profile>/` (package files not in place) and `declares no dsh.bundle` (missing `dsh.bundle.patch`).

## Quick start

Pick one of the two paths.

### A. Use the slash command

Inside a repository (the main checkout or an existing worktree), in any session:

```text
/worktree create feature/login
/worktree list
/worktree path feature/login
```

Typical `create` output:

```text
✓ 已创建 worktree feature/login
  分支   wt/feature/login
  路径   D:\code\portal.wt\feature\login
  起点   main @ 4f3c9a1b
  注册表 D:\code\portal.wt\registry.json

在终端 cd 到上面的路径，或在新会话里把它设为工作目录；该目录的改动与主工作区隔离。
```

(Command output is Chinese in this release. It says: created the worktree, here is the branch, the path, the base `<ref> @ <sha>`, and the registry file; then: `cd` there in a terminal, or point a new session at that directory — changes are isolated from the main checkout.)

`list` prints the overview table and `path` prints only the directory, handy for copying.

### B. Ask the agent

Express the same thing in chat (copy-pasteable):

```text
Create an isolated worktree for the login-page revamp: branch off main, name it feature/login,
and carry the uncommitted changes from the main checkout. From now on only touch files in that directory.
```

The agent calls `worktree_create`:

```json
{ "name": "feature/login", "base": "main", "carryUncommitted": true }
```

and receives (abridged; the real value is JSON text):

```json
{
  "name": "feature/login",
  "branch": "wt/feature/login",
  "path": "D:\\code\\portal.wt\\feature\\login",
  "repoRoot": "D:\\code\\portal",
  "baseCommit": "4f3c9a1b...",
  "createdAt": "2026-11-03T06:12:40.000Z",
  "manifestPath": "D:\\code\\portal.wt\\registry.json",
  "warnings": []
}
```

The agent then switches its working directory to `path` and works there. The switch is the session's own action — this plugin never touches the session working directory.

## Five real scenarios

Each one reads as: what you tell the agent → what it calls → what you get. Merge and removal have no model tools; you run those commands yourself.

### 1. Open a new task

```text
You: Open a worktree for the payment-retry work, name feature/pay-retry, use release/1.8 as the base,
     and reuse the main checkout's node_modules instead of reinstalling.
Agent: worktree_create({ name: "feature/pay-retry", base: "release/1.8", linkNodeModules: true })
```

Result: a checkout at `<repo>.wt/feature/pay-retry`, branch `wt/feature/pay-retry`, based on the commit `release/1.8` points at; `node_modules` is junctioned to the main checkout and usable immediately.

### 2. List every worktree

```text
You: Which worktrees exist for this repo? Which are dirty, which are behind main?
Agent: worktree_list({})
```

The response's `worktrees` array carries `name` / `branch` / `path` / `state` / `exists` / `dirty` / `head` / `ahead` / `behind`. `ahead` and `behind` are commit counts relative to the base. `state` is `active`, `merged`, or `missing` (directory gone — clean it with `/worktree prune`).

### 3. Move into a worktree

```text
You: I want to edit the feature/login checkout — point the session's working directory at it.
Agent: worktree_status({ name: "feature/login" })  → path
Agent: (after switching) I'm in that directory now; clean, 2 ahead / 0 behind.
```

If opening a new session is overkill, `/worktree path feature/login` gives you the path to `cd` into.

### 4. Sync with the base

```text
You: feature/login is behind main — bring it up to date, and stop if there are conflicts.
(human command; the agent cannot run it)
/worktree sync feature/login --base main
```

Output: `✓ 已把 main 同步进 worktree feature/login（rebase）` plus `BASE 4f3c9a1b` / `HEAD 9a12e77c`; if there were uncommitted changes, an extra `注意：同步前存在未提交改动（rebase 已自动 autostash）` line. A real conflict aborts automatically and reports `MERGE_CONFLICT`; the worktree is left at its pre-sync state.

### 5. Merge and clean up

```text
You: feature/login is tested — merge it into main, then drop both the checkout and the branch.
/worktree merge feature/login --base main --remove --delete-branch
```

Output: `✓ 已把 wt/feature/login 合并进 main`, the merge commit SHA, `checkout  已移除`, `分支      已删除`; if the main checkout was on another branch, an extra `主工作区已从 <branch> 切换到 main`. Afterwards `/worktree list` no longer shows it.

## Command reference

### `/worktree` subcommands

| Subcommand | Alias | Arguments | What it does | Output notes |
| --- | --- | --- | --- | --- |
| `create` | `new` | `<name> [--base <ref>] [--carry] [--link] [--no-env]` | new checkout + branch + registry entry | `✓ 已创建 worktree <name>`, branch, path, base `<ref> @ <sha8>`, registry path; warnings under `警告：` |
| `batch` | — | `<name1> <name2> ... [--base <ref>]` | create sequentially, collect failures | `批量创建：成功 N，失败 M`; per item `✓ name → branch  path` or `✗ name [CODE] message`; returns an error if anything failed |
| `list` | `ls` | — | table of all worktrees | columns `# 名字 分支 状态 脏 HEAD 领先/落后 路径`; first run says no worktrees are registered yet |
| `status` | `st` | `[name]` | inspect one worktree or the current one | `worktree <name>` + branch / path / state / dirty / HEAD / ahead-behind / created; outside a managed checkout it prints the repo and root |
| `path` | — | `<name>` | print only the checkout directory | one absolute path |
| `sync` | — | `<name> [--base <ref>] [--merge\|--rebase]` | merge the base into the worktree | `✓ 已把 <base> 同步进 worktree <name>（<mode>）` + BASE/HEAD; conflicts auto-abort |
| `merge` | — | `<name> [--base <ref>] [--message <msg>] [--remove] [--delete-branch]` | `merge --no-ff` in the main checkout | merge commit SHA + whether the main checkout switched + checkout/branch disposition; both are kept by default |
| `remove` | `rm` | `<name> [--force\|-f] [--delete-branch]` | remove the checkout (optionally the branch) | path + branch disposition; a dirty worktree is refused without `--force` |
| `prune` | — | — | drop registry entries whose directory is gone | `✓ 没有需要清理的注册项（保留 N 个）`, or one line per removed entry |
| `help` | — | — (also empty input, `-h`, `--help`) | help | subcommand cheat-sheet |

Options accept all three shapes: `--base main`, `--base=main`, short `-f`. Arguments are split on whitespace, so quote values containing spaces (`--message "fix: login redirect"`).

`merge` **keeps** both the checkout and the branch by default (verify first, delete later); pass `--remove --delete-branch` to finish in one step.

### `--json`: structured output

Every subcommand accepts `--json` (shorthand `-j`), which returns the result as a single JSON text line for panels and scripts. It only changes the output format, never the behaviour or the permissions.

Success is always `{ "ok": true, "action": "<subcommand>", ... }`. Fields per action:

| action | Fields |
| --- | --- |
| `create` | `name`, `branch`, `path`, `baseRef`, `baseCommit`, `repoRoot`, `wtRoot`, `manifestPath`, `warnings[]` |
| `batch` | `created[]` (`name` / `branch` / `path`), `failed[]` (`name` / `code` / `message`) |
| `list` | `repoRoot`, `wtRoot`, `layout`, `baseBranch` (`null` when it cannot be detected), `registry`, `worktrees[]` (same fields as the `worktree_list` tool) |
| `status` | `repoRoot`, `wtRoot`, `layout`, `baseBranch` (`null` when it cannot be detected), `inWorktree`, `worktree` (`null` outside a managed checkout) |
| `path` | `name`, `path` |
| `sync` | `name`, `branch`, `path`, `base`, `baseCommit`, `head`, `mode`, `dirtyBefore` |
| `merge` | `name`, `branch`, `base`, `mergeCommit`, `switchedFrom`, `removed`, `branchDeleted`, `note` |
| `remove` | `name`, `path`, `branch`, `deletedBranch`, `dirty` |
| `prune` | `pruned[]` (`name` / `path`), `kept` |

For `status`, `inWorktree=true` means the session working directory lies inside a managed worktree (the client Dock badge keys off it); `worktree` then holds that entry's details and is `null` in the main checkout or any unregistered directory.

Failures come back with `kind: error` and the text `{"ok":false,"code":"...","message":"...","hint":"..." or null}`: `code` follows the error-code table (`NOT_GIT_REPO`, `WORKTREE_NOT_FOUND`, `NAME_REQUIRED`, ...); an unknown subcommand is `UNKNOWN_SUBCOMMAND`. A partially failed `batch` still returns `ok: true`, with the failures listed in `failed[]`.

Two caveats: `/worktree` is the human command surface and models cannot call it — `--json` only changes the output format and does not open that surface to models; and the JSON still travels on the ordinary text channel (`kind` stays `success` / `error`), so older hosts and existing parsers keep working.

### The three model tools

| Tool | Parameters | Purpose |
| --- | --- | --- |
| `worktree_create` | `name` (required), `base`, `carryUncommitted`, `linkNodeModules`, `copyEnv` | create a worktree, return its details and warnings |
| `worktree_list` | none | list every worktree of the current repository |
| `worktree_status` | `name` (optional) | inspect the current or a named worktree; `inWorktree` is `false` outside managed checkouts |

Parameter details:

| Parameter | Type | Default | Meaning |
| --- | --- | --- | --- |
| `name` | string, required | — | worktree name, also used for the path and the branch (default branch `wt/<name>`). May contain `/` for nesting (`feature/login`); each segment is letters/digits/`. _ -`, starting with a letter or digit; `..`, backslashes, spaces and `~ ^ : ? * [ ] @ { }` are rejected; total length <= 100 |
| `base` | string | the main checkout's current branch (or the configured `baseBranch`) | base ref: branch, commit or tag |
| `carryUncommitted` | boolean | `false` | copy the main checkout's uncommitted changes (`git diff --binary` then `apply --3way`) and untracked files into the new worktree; `node_modules/` and `.git/` are skipped |
| `linkNodeModules` | boolean | plugin config (default `false`) | link the main `node_modules` into the new worktree (junction on Windows, no admin rights needed) |
| `copyEnv` | boolean | `true` | copy the plugin's configured env files (default `.env`, `.env.local`) |

`worktree_create` returns:

| Field | Meaning |
| --- | --- |
| `name` / `branch` / `path` | worktree name / new branch (`wt/<name>`) / absolute checkout directory |
| `repoRoot` | main repository root |
| `baseCommit` | full SHA of the base commit |
| `createdAt` | creation time (ISO 8601) |
| `manifestPath` | path of `registry.json` |
| `warnings` | array of warnings (e.g. a failed `--link` degrades to a warning instead of failing the create) |

`worktree_list` returns `repoRoot`, `wtRoot` (the worktree root), `layout` (`sibling`/`inside`), possibly `baseBranch`, `registry` (registry path) and `worktrees[]` where each entry has:

| Field | Meaning |
| --- | --- |
| `name` / `branch` / `path` | name / branch / checkout directory |
| `state` | `active` \| `merged` \| `missing` |
| `exists` | whether the directory still exists |
| `dirty` | whether there are uncommitted changes |
| `head` | current HEAD short SHA (may be absent) |
| `ahead` / `behind` | commits ahead of / behind the base |
| `baseCommit` / `createdAt` / `lastSyncAt` | base commit at creation, creation time, last sync time (may be absent) |

`worktree_status` returns `repoRoot`, `layout`, `inWorktree` (boolean) and an optional `worktree` with `name` / `branch` / `path` / `state` / `exists` / `dirty` / `head` / `ahead` / `behind` / `baseCommit`. A missing `worktree` means the session is in the main checkout or in an unregistered directory.

All three render as raw JSON in a single text block — the field names themselves are the contract.

## A typical parallel rhythm

```text
/worktree create feature/auth
/worktree create feature/pay
/worktree list                     # who is dirty, who is behind
/worktree sync feature/auth --base main
/worktree merge feature/auth --remove --delete-branch
```

With Agent Teams: give each teammate its own `/worktree create` directory and let them edit there; merge in order yourself. Because the directories are disjoint, no two agents ever write the same working tree.

## Configuration

**Settings UI (recommended)**: after installing and restarting, open the **Plugins → Parallel Worktree detail page** — the "Plugin settings" form sits right under the description: nine documented fields, and Save applies immediately (writes land in the profile patch's `config` section; the next `create` / `list` / `sync` uses the new values, existing worktrees are untouched). DSH only exposes hot-reloadable fields in forms, so the `enabled` switch lives on the card toggle, not the form.

Configurable fields (`storageRoot` is new; the rest match the existing configuration):

| Field | Default | Meaning |
| --- | --- | --- |
| `storageRoot` | (empty) | **Where worktree files live**: empty = `<repo>.wt/` next to the repo; `{repo}` placeholder expands to the repo name; relative paths resolve against the repo's parent; absolute paths are used as-is. Ignored for the `inside` layout |
| `layout` | `sibling` | `sibling` (outside, `<repo>.wt/`) \| `inside` (`<repo>/.worktrees/`, auto .gitignore) |
| `dirName` | `.worktrees` | Directory name when `layout=inside` |
| `siblingSuffix` | `.wt` | Suffix of the sibling directory when `layout=sibling` |
| `branchPrefix` | `wt/` | Prefix for created branches; empty = use the worktree name directly |
| `baseBranch` | (empty) | Default base when `--base` is omitted; empty = probe the main checkout |
| `syncMode` | `rebase` | `rebase` \| `merge` |
| `copyEnv` | `[".env", ".env.local"]` | Env files copied from the main checkout on create; empty array = copy nothing |
| `linkNodeModules` | `false` | Link the main repo `node_modules` into new worktrees by default (junction on Windows) |
| `enabled` | `true` | Master switch (card toggle / patch); `false` skips the plugin entirely |

The equivalent manual form — the profile's `cordis.patch.yml` (where the settings UI saves) or the plugin row's `config`:

```yaml
- id: parallel-worktree
  name: dsh-parallel-worktree
  config:
    storageRoot: "D:/wt/{repo}"   # new: worktree storage root, {repo} placeholder supported
    layout: sibling               # sibling (<repo>.wt/ next to the repo) | inside (<repo>/.worktrees/)
    dirName: .worktrees           # directory name when layout=inside
    siblingSuffix: .wt            # suffix of the sibling directory when layout=sibling
    branchPrefix: "wt/"           # prefix for created branches
    baseBranch: main              # default base when --base is omitted; unset = probe the main checkout
    syncMode: rebase              # rebase | merge
    copyEnv: [".env", ".env.local"]
    linkNodeModules: false
    enabled: true
```

The plugin row itself (`cordis.patch.yml`):

```yaml
- insert:
    - id: parallel-worktree
      name: dsh-parallel-worktree
```

With `enabled: false` the plugin is skipped entirely — no tools, no command — while its plugin card stays visible (metadata is read statically).

## Directories and registry

### Three placements

| Layout | Trigger | Checkout root | `.gitignore` |
| --- | --- | --- | --- |
| Sibling (default) | `layout: sibling` (default) | `<repo>.wt\` next to the repository, e.g. `D:\code\portal` → `D:\code\portal.wt\` | not needed, it lives outside the repo |
| Inside | `layout: inside` | `<repo>\.worktrees\` (`dirName` configurable) | the plugin appends `# dsh-parallel-worktree` and `/.worktrees/` to the repo-root `.gitignore` on first create |
| Custom suffix / directory name | change `siblingSuffix` or `dirName` | derived by the two rules above | same as the matching row |

To move the placement: change `layout` (or `siblingSuffix` / `dirName`) and **delete the old registry before recreating**. The registry records the `layout` it was created with; a mismatch raises `LAYOUT_MISMATCH`, whose hint names the registry file and gives both fixes (switch back, or delete the registry). One repository has exactly one registry, so it has exactly one layout.

```text
D:\code\portal               # main repository
D:\code\portal.wt\            # default wtRoot (outside the repo, not in git)
  registry.json               # registry v1: name/branch/path/base/timestamps
  registry.lock               # cross-process write lock (short-lived)
  feature\login\              # worktree checkout
  fix\header\
```

`/` in a name maps to nested directories, so `feature/login` → `feature\login`. The registry stores the base commit, creation time and most recent sync/merge information; `prune` only drops entries whose directory is gone and never touches live worktrees.

With `layout: inside` the registry lives at `<repo>\.worktrees\registry.json` and travels with the repository; the trade-off is that it is part of the working tree, so make sure the `.gitignore` line is committed when you share the repo.

## Living with other worktree tooling

Several worktree capabilities can be installed at once. They occupy different layers:

| Capability | Provider | Exposes | Checkout directory | Changes session cwd | Registry |
| --- | --- | --- | --- | --- | --- |
| This plugin | `dsh-parallel-worktree` | tools `worktree_create` / `worktree_list` / `worktree_status`, command `/worktree` | `<repo>.wt\` outside the repo by default, `inside` on request, any absolute path via `storageRoot` | no | `registry.json` |
| Official worktree runtime | `@deepseek-ai/dsh-experimental-worktree` (ships with DSH) | the `ctx.worktrees` service (create / enter / exit / restore + archive cleanup); registers no command | `.agents/worktrees/<name>` inside the repo (`directory` must be a repo-relative path) | yes | none (state lives in the session log) |
| Official model tool | `@deepseek-ai/dsh-experimental-tool-worktree` (ships with DSH) | `create_worktree` on stable; renamed to `enter_worktree` / `exit_worktree` as of 0.2.3-alpha | same as above | yes | none |
| Official Forge bundle | `@deepseek-ai/dsh-experimental-forge-bundle` (ships with DSH, the "Change requests & worktrees" card) | the new-session "New worktree" option, a creation card, missing-worktree restore; tracks GitHub/GitLab PRs in the session sidebar | **does create checkouts**: `.agents/worktrees/` inside the repo | yes | none |
| Task-scoped | `dsh-task-worktree` (third party) | also registers `/worktree` (`mode-on` / `mode-off` / `create` / `list` / `status` / `finish` / `bring-back` / `remove` / `prune`) | its own convention | no | per-repo manifest |
| View | `@cerbur/clutch-dsh-worktree` (third party) | adds a Worktree view that groups sessions by git worktree | creates nothing | no | none |

**With the official model tools: no conflict, both can be installed.** The tool names never collide (official `create_worktree` / `enter_worktree` / `exit_worktree` vs this plugin's `worktree_create` / `worktree_list` / `worktree_status`). The official tool switches the session's working directory right after creating and keeps checkouts inside the repo with no registry; this plugin leaves the session directory alone and gives you the registry, the outside-repo layout, environment bootstrapping and the closing loop. Use the official one for a quick throwaway checkout and this one for longer-lived parallel tasks.

### Feature-by-feature comparison with the official worktree support (updated in 0.2.5)

The official support has been complete since DSH 0.2.2-rc.1: the `dsh-experimental-worktree` runtime plus the Forge bundle's new-session "New worktree" option, creation progress card, missing-worktree restore and archive cleanup. **It does create checkouts** — the claim in 0.2.4 and earlier of this document that it "creates no checkout" was wrong and is corrected here.

Only the "create one checkout" step overlaps. Everything else differs structurally:

| Capability | Official (runtime + Forge bundle) | This plugin |
| --- | --- | --- |
| Checkout location | inside the repo only, `.agents/worktrees/`; `directory` is forced to a repo-relative path (no `\`, `:`, `..`) | outside the repo by default (`<repo>.wt/`); `storageRoot` accepts any absolute path |
| Cross-session ledger | none — creation/entry records live in that session's log and follow the session | `registry.json` belongs to the repository, queryable across sessions, `prune`-able |
| Global status table | no dedicated list; branches carrying a worktree are only visible indirectly in the local-changes "viewed branch" menu | `worktree_list`: one table with dirty / HEAD / ahead↑ / behind↓ |
| Sync with base | no local sync; "update branch" only acts on the remote PR | `/worktree sync`, rebase or merge, conflicts auto-abort |
| Local merge and cleanup | none | `/worktree merge --remove --delete-branch` |
| Environment bootstrapping | explicitly not done: no uncommitted changes, no dependency install, no submodule init | copies `.env`, junctions `node_modules`, can carry uncommitted changes |
| `/worktree` command | registers no slash command | full command surface (with `--json`) |
| Deletion model | archiving a session reclaims its clean, unreferenced checkout (branch kept) | human confirmation; the model has no delete capability |
| Entering an existing checkout | `enter_worktree` moves the session into an existing worktree in the pool | leaves the session cwd alone, returns `path` for you to switch |
| Missing-worktree restore | yes (re-checks out in place, recreating the branch from its base commit if needed) | no (`state: missing` plus `/worktree prune`) |
| PR review | yes (GitHub/GitLab: checks, reviews, diffs, merge) | does not touch PRs |

The mental models differ: the official support is "**one isolated checkout per session, reclaimed on archive**"; this plugin is "**one person shepherding several long-lived parallel branches, merging them back in order**".

**No conflict, both can be installed.** Tool names differ, the official packages register no `/worktree`, and the checkout directories do not overlap (`.agents/worktrees/` vs `<repo>.wt/`). Used together, you work inside a checkout this plugin created, push it, and the Forge card picks up the PR from there. Which to pick: if you only want "this session shouldn't dirty the main working tree", the official support is enough; for "three or four tasks at once, knowing which is dirty or behind, then merging back", use this plugin.

**With `@cerbur/clutch-dsh-worktree`: no conflict.** It is a presentation layer (group sessions by worktree); it neither creates nor modifies worktrees and has no command. This plugin is the operation layer — the view will show the checkouts you create here.

**With `dsh-task-worktree`: conflict.** It also registers a slash command named `worktree`, and command names are globally unique in DSH. When both plugins load, the later registration throws and that plugin fails to load:

```text
command "worktree" is already registered (for a per-agent variant, mount a command-injected plugin under that agent's `agent.ctx`)
```

Symptom: `/worktree` still works, but its subcommands do not match this document — you see `mode-on`, `finish`, `bring-back` and friends. Triage:

1. open **Settings → Plugins** and look for a load-failure diagnostic;
2. check the order in `<profile>/package.json`'s `dsh.profile.bundles` — whichever comes first registers first;
3. keep one: remove the other from `bundles` (or uninstall it) and restart.

On this machine `dsh-task-worktree` is listed in `dependencies` but **not** in `dsh.profile.bundles`, so it is not loaded and `/worktree` belongs to this plugin.

## FAQ

### Start-up fails with `cannot resolve profile bundle "dsh-parallel-worktree"` — what now?

The package files were deleted by pnpm as an extraneous directory. A profile is a pnpm project: when the plugin manager runs `pnpm install`, anything not declared in `dependencies` is pruned. Older versions of this installer put the package in `<profile>/node_modules`, so it was pruned.

Just re-run the installer — it now installs into `<DSH_HOME>/node_modules`, which pnpm never manages:

```powershell
node install.mjs --profile desktop --force
```

Then **fully quit and restart** DSH Desktop. To confirm the files are in place:

```powershell
Test-Path "$env:USERPROFILE\.dsh\node_modules\dsh-parallel-worktree\package.json"   # must be True
```

Or switch to the npm route: install from the plugin panel, or run `dsh plugin --profile desktop add dsh-parallel-worktree` and then register the package name in `dsh.profile.bundles`. That makes it a real profile dependency, so pnpm treats it as its own and stops pruning it.


### 1. How is this different from DSH's built-in worktree support? Do they clash?

They do not clash — the tool names differ, and the official packages register no `/worktree`. The official tool only creates a checkout, switches the session directory to it, keeps it inside the repo under `.agents/worktrees/`, and ties its lifecycle to that one session (reclaiming a clean checkout on archive). This plugin creates the checkout + branch + registry entry, keeps checkouts outside the repo by default, never touches the session directory, and keeps a ledger that belongs to the repository rather than a session. "This session shouldn't dirty the main working tree": official. Three or four tasks at once, wanting to know who is dirty and merge them back: this plugin. Full comparison [above](#feature-by-feature-comparison-with-the-official-worktree-support-updated-in-025).

### 2. `/worktree` subcommands do not match — another worktree plugin is installed?

See the previous section: when several plugins register the same `worktree` command, only one wins. Run `/worktree help` to see whose subcommand set is active, then keep a single plugin and restart.

### 3. The directory is not a git repository, or I am in a subdirectory

The plugin locates the repository through git, so you must be inside a git working tree. Otherwise you get `NOT_GIT_REPO` (hint: `git init` or enter an existing repository). Running from any subdirectory is fine — it uses `git rev-parse --git-common-dir` to find the main root. Running inside an existing worktree works too, and the registry is always the main repository's: there is never one registry per worktree.

### 4. Can the same branch have two worktrees?

No — git itself forbids one branch being checked out twice. The three related codes:

- `BRANCH_EXISTS`: the branch already exists — rename, or `git branch -D` it first;
- `PATH_EXISTS`: the target directory already exists — rename, or delete the directory;
- `NAME_EXISTS`: the registry already has that name — `/worktree remove <name>` first.

### 5. Paths with spaces, non-ASCII characters, or another drive?

All fine. Every git call goes through an argv array (no shell concatenation), so spaces and non-ASCII characters survive. Quote the value in slash commands when it contains spaces (`--message "fix: login redirect"`). Checkouts can live on another drive; the `node_modules` link depends on volume/filesystem capability, so it may fail on non-NTFS or network paths — that only lands in `warnings` and does not block creation.

### 6. Windows long paths (> 260 characters)

Both git and Node are bounded by the legacy Windows `MAX_PATH`; the symptom is `GIT_FAILED` with a path-not-found/creation error underneath. Two fixes:

- keep the checkout root short — the default sibling `<repo>.wt` inherits the repository name, so deep repositories overflow; change `siblingSuffix` / `dirName`, or keep repositories shallow (e.g. `D:\code\portal`);
- enable long paths: *Computer Configuration → Administrative Templates → System → Filesystem → Enable Win32 long paths*, or set `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem\LongPathsEnabled = 1`, and keep git reasonably recent.

### 7. Pitfalls of sharing `node_modules` with the link

`linkNodeModules` links the main `node_modules` into the new checkout (a junction on Windows, no admin rights needed), which makes it usable immediately. Three pitfalls:

- **shared state**: running `npm install` or bumping a version on either side changes both, which easily produces "works in the main checkout, fails in the worktree";
- **tool compatibility**: incremental builds, file watchers and some pnpm setups react slowly to junctions or report duplicate modules;
- **deletion order**: remove the link before removing the checkout (`cmd /c rmdir <checkout>\node_modules` deletes only the link, not its contents; avoid recursive delete tools), so a delete never follows the link into the main repository.

If you need independent dependencies, skip the link and install inside the worktree (copying the main lockfile first is a good start).

### 8. Do I have to edit `.gitignore` myself?

Not for the default `sibling` layout — checkouts live outside the repository. Only `layout: inside` needs it, and the plugin appends the lines to the repository-root `.gitignore` on first create:

```text
# dsh-parallel-worktree
/.worktrees/
```

Commit that line when you share the repository, otherwise teammates see the checkout directories as untracked files.

### 9. Can the profile directory be moved or renamed?

Not directly. DSH resolves plugins by package name under the profile's `node_modules`; after a move, start-up fails with `ERR_MODULE_NOT_FOUND`. Uninstall and reinstall instead — worktree data is untouched (it lives in and around your repositories, not in the profile).

### 10. Does uninstalling delete my worktrees?

No. Uninstalling only removes the package itself (`<DSH_HOME>/node_modules/dsh-parallel-worktree` for an `install.mjs` install, `<profile>/node_modules/dsh-parallel-worktree` for the npm route) and one line from `bundles`. Worktree directories, branches and `registry.json` all remain — clean them up with `/worktree remove` / `prune` or by hand. After uninstalling those directories are still ordinary git checkouts, and the branches still exist.

### 11. Why can't the agent merge or remove?

A deliberate trade-off: `merge` rewrites the main branch, `remove` can discard uncommitted work, and `prune` edits the registry — all irreversible or wide-reaching, so they live on the human-only command. The model surface is limited to create/list/status, which keeps an agent from "helpfully" deleting your branch. Ask it to prepare the command; you run it.

### 12. Why didn't the session working directory change after creating?

By design (the official worktree tools do change it). Use the `path` returned by `worktree_create`, or `/worktree path <name>` and `cd` yourself.

### 13. Can I edit `registry.json` by hand?

Not advisable. Writes are atomic replacements under a file lock, and manual edits drift from actual git state (a deleted directory still in the registry shows as `state: missing`; fix with `/worktree prune`). Broken JSON raises `MANIFEST_CORRUPT`; the fix is deleting the registry and letting it rebuild (history is lost, the worktree directories are not affected).

### 14. How many worktrees can one repository have?

Practically unlimited for git; the constraint is disk and dependencies — each checkout is a full file tree, so avoid copying `node_modules` (use the link, or install only where needed).

## Error codes

Failures print `✗ <message>`, and `WorktreeError`s add a `→ suggestion` line. By scenario:

| Code | Meaning | Usual fix |
| --- | --- | --- |
| `NO_CWD` | session working directory unknown | reopen the session inside a directory |
| `NOT_GIT_REPO` | not inside a git working tree | `git init` or enter an existing repository |
| `LAYOUT_MISMATCH` | registry layout differs from the current config | restore the old `layout`, or delete the registry |
| `NO_REGISTRY` | this repository has no registry yet | `/worktree create <name>` first |
| `NAME_REQUIRED` | `name` missing | pass a name |
| `INVALID_NAME` | illegal name (`..`, spaces, backslashes, too long) | rename per the rules |
| `INVALID_BRANCH` | illegal branch name | check `branchPrefix` |
| `NAME_EXISTS` | registry already has that name | `remove` it first, or rename |
| `PATH_EXISTS` | target directory exists | rename, or delete the directory |
| `BRANCH_EXISTS` | branch already exists | rename, or `git branch -D` |
| `BASE_NOT_RESOLVED` | base ref cannot be resolved | check the ref, `git fetch` if needed |
| `GIT_FAILED` | `git worktree add` failed | read the stderr in the message (long paths / permissions) |
| `WORKTREE_MISSING` | registry entry exists, directory gone | `/worktree prune` |
| `WORKTREE_NOT_FOUND` | name is not registered | `/worktree list` to see the names |
| `BASE_REQUIRED` | sync/merge without a base | `--base <ref>` or configure `baseBranch` |
| `BASE_NOT_CHECKED_OUT` | main checkout cannot switch to the base | `git switch <base>` manually and retry |
| `BRANCH_MISSING` | the worktree's branch is gone | `/worktree prune` |
| `DIRTY_MAIN` | main checkout has uncommitted changes | commit or stash first |
| `DIRTY_WORKTREE` | the worktree has uncommitted changes | `remove --force` (discards them), or commit/stash before a merge-mode sync |
| `DETACHED_MAIN` | main checkout is on a detached HEAD | `git switch <base>` first |
| `MERGE_CONFLICT` | rebase/merge conflict, aborted automatically | resolve by hand with rebase/merge in that directory |
| `MANIFEST_CORRUPT` | `registry.json` is broken | delete and rebuild it |
| `LOCK_TIMEOUT` | another process held the registry lock | wait for the other operation, then retry |

## Development and tests

```powershell
node install.mjs --dry-run      # preflight + print the install plan
node --test test/manager.test.mjs test/schema.test.mjs test/tools.test.mjs test/cwd.test.mjs test/commands-json.test.mjs
```

Currently 31 tests: 29 pass, 0 fail, 2 skipped (both need the host `@deepseek-ai/dsh-tools`, which plain Node cannot resolve). They need no DSH desktop process — plain Node plus your local git — and create temporary repositories they clean up afterwards. When the host `@deepseek-ai/dsh-tools` cannot be resolved, tool definitions fall back to the local equivalent in `lib/schema.js` (same validation rules, covered by `schema.test.mjs`).

The `expandStorageRoot` cases assert one equivalent set of paths per platform (drive letters and backslashes on Windows, absolute POSIX paths elsewhere), so Windows and Linux both genuinely cover that logic instead of one platform always failing.

After editing code, re-validate the locale and icon too: `locale/*.json` must be valid JSON with non-empty `meta.title` and `meta.description` (an empty string is treated as malformed and collapses the whole card into a diagnostic).

## Uninstall

The removal route mirrors the install route.

### A. Installed from npm / pnpm (plugin panel or `dsh plugin add`)

```powershell
dsh plugin --profile desktop remove dsh-parallel-worktree    # runs pnpm remove in the profile
```

This updates `dependencies` and `pnpm-lock.yaml` in `<profile>/package.json` and removes `<profile>/node_modules/dsh-parallel-worktree`; drop `dsh-parallel-worktree` from `dsh.profile.bundles` afterwards. Uninstalling from the plugin panel handles both steps.

### B. Installed with `install.mjs`

```powershell
node uninstall.mjs                   # from the default profile
node uninstall.mjs --profile desktop # a specific profile (name or directory)
node uninstall.mjs --dry-run         # show the plan only
```

It removes `dsh-parallel-worktree` from `dsh.profile.bundles` (and from `dependencies` if present), deletes `<DSH_HOME>/node_modules/dsh-parallel-worktree` (and, when that target exists, the stale copy older versions left in `<profile>/node_modules`), and backs `package.json` up to `package.json.bak-<timestamp>` first.

Note it **does not run pnpm**: if the package was installed as a profile dependency, the script only edits the manifest and the files under `<profile>/node_modules` stay until the next `pnpm install` — use route A for that case.

**Restart DSH afterwards.** No worktree data is touched: checkout directories, branches and `registry.json` all remain, and those directories are still ordinary git checkouts; clean them up with `/worktree remove` / `/worktree prune` or by hand.

## Design trade-offs

- **Humans own the closing actions.** The model surface is create/list/status only; merge/remove/prune stay in `/worktree`. Irreversible operations need a human confirmation.
- **Checkouts live outside the repository by default.** The main checkout stays clean, `.gitignore` needs no maintenance, `git status` is unpolluted. The cost is that checkouts are not inside the repo tree (an IDE must open them separately) — `layout: inside` buys that back.
- **The registry is ours, not git's.** It can store the base commit, creation time and last sync, and it can prune; the cost is possible short-term drift from actual git state, so `list`/`status` probe `exists` / `dirty` / `ahead` / `behind` live on every call.
- **Conflicts always abort.** Commands must be predictable unattended; conflict resolution is left to a human.
- **The session working directory is never changed.** The plugin stays a pure tool; the directory choice belongs to the user or the agent.

