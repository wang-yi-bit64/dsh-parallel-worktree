# 插件收录提交材料（2026-12-08）

目标：让 `dsh-parallel-worktree` 出现在各 DSH 插件目录。三类渠道：

- **自动收录**（等抓取即可，topic 已含 `dsh-plugin` + `deepseek-harness`）
- **网页表单**（自己填，文案见下）
- **PR / CSV 提交**（fork + PR，材料已备好）

---

## 0. 基础事实（所有提交共用，直接复制）

| 字段 | 值 |
| --- | --- |
| 仓库 | https://github.com/wang-yi-bit64/dsh-parallel-worktree |
| npm 包 | `dsh-parallel-worktree`（latest = 0.2.5，2026-12-07 发布，Trusted Publishing + provenance） |
| 许可证 | MIT |
| 类别 | workflow / agents-workflows |
| 安装命令 | `dsh plugin --profile <profile> add dsh-parallel-worktree` |
| DSH 版本要求 | 0.2.3-alpha.4 及以上（peer: cordis ~4.x、dsh-tools ^0.2.1-rc.4 || ^0.2.2-alpha.2 || ^0.2.3-alpha.4） |
| Node | >= 20 |
| 平台 | Linux / macOS / Windows |
| GitHub topics | cordis, dsh, dsh-plugin, deepseek-harness, git, git-worktree（已设置 ✅） |

一句话（中文，≤160 字）：

> DSH 并行开发 Git worktree 编排插件：跨会话注册表、环境引导、/worktree 命令、composer-dock 面板，并在官方单会话 worktree 之上补齐同步/合并/清理闭环。

一句话（英文）：

> Parallel Git worktree orchestration for DSH: cross-session registry, environment bootstrapping, /worktree command and composer-dock panel, plus a sync/merge/cleanup loop on top of the official per-session worktree support.

权限与数据流（部分目录会问）：

> 纯本地操作，无网络请求、无 API Key、不上传任何数据。只读/写本机 git 仓库（`git worktree` 命令）、注册表文件（`<repo>.wt/registry.json`，原子写 + 文件锁）与 `.dsh-worktrees` 环境引导脚本；composer 面板对注册表只读。

---

## 1. 自动收录目录（无需提交，等 1–2 天后回查）

| 目录 | 地址 | 回查方式 |
| --- | --- | --- |
| dsh.so | https://www.dsh.so | 站内搜 `dsh-parallel-worktree` |
| deepseekharnessplugins.com | https://deepseekharnessplugins.com | 站内搜（其聚合池抓 `dsh-plugin`/`deepseek-harness` topic） |

已于 2026-12-08 补上 `deepseek-harness` topic（`dsh-plugin` 原本就有）。

## 2. 网页表单目录（自己填，每处约 1 分钟）

### dsh-plugin.org — https://dsh-plugin.org/submit

提交 → 审核 → 定期刷新列表。填入「0. 基础事实」各字段即可。

### alldsh.com — https://www.alldsh.com/submit

一句话描述（160 字内）+ 安装命令。有提交 API（若想脚本化）。

### deepseekharnessplugins.com — https://deepseekharnessplugins.com/submit

表单提交基础收录；要 "Curated" 标记需同时给 cccakeee/awesome-dsh-plugins 提 PR（见 §3.2）。

### dsh.pub / dshplugin.dev

同类表单目录，一并提交。原则：**每个目录只提交一次**；已存在条目则改为跟进，不开重复提交。

## 3. PR 提交目录

### 3.1 chenkui-luo/dsh-marketplace（静态注册表，出现在 DSH 客户端 Marketplace 界面）

清单文件：`artifacts/marketplace-listings/plugin.json`（已按其 `schema/plugin.schema.json` 写好，
`verified: false` 为其要求的新增条目默认值，维护者审核后会翻转）。

步骤（本地或让代理执行）：

```bash
gh repo fork chenkui-luo/dsh-marketplace --clone --default-branch-only
cd dsh-marketplace
mkdir -p registry/plugins/dsh-parallel-worktree
cp <本仓库>/artifacts/marketplace-listings/plugin.json registry/plugins/dsh-parallel-worktree/plugin.json
npm install && npm run validate && npm run build   # 必须本地通过，CI 跑 npm run verify
git switch -c add-dsh-parallel-worktree
git add registry/plugins/dsh-parallel-worktree
git commit -m "registry: add dsh-parallel-worktree"
git push -u origin add-dsh-parallel-worktree
gh pr create -R chenkui-luo/dsh-marketplace --title "registry: add dsh-parallel-worktree" \
  --body "Adds dsh-parallel-worktree (npm 0.2.5, MIT), a parallel Git worktree orchestration plugin. Install: dsh plugin --profile {profile} add dsh-parallel-worktree. Repo: https://github.com/wang-yi-bit64/dsh-parallel-worktree"
```

注意：清单 JSON 需 2 空格缩进、文件尾带换行（当前文件已符合）。

### 3.2 cccakeee/awesome-dsh-plugins（"Curated" 标记来源，中文为主）

要求：新增一行进 `data/verified-plugins.csv`，再更新对应分类 README
（本插件属「Agent、自动化与工作流」→ `docs/categories/agents-workflows.md`，中英两份都要改）。
模板见其 `docs/CONTRIBUTING.zh-CN.md`。

CSV 行（注意引号规则：含逗号字段加引号）：

```csv
wang-yi-bit64/dsh-parallel-worktree,https://github.com/wang-yi-bit64/dsh-parallel-worktree,installable_dsh_plugin,agents_workflows,dsh plugin --profile web add dsh-parallel-worktree,MIT,2026-12-08,verified,low,"README.md + package.json: dsh.bundle patch (cordis.patch.yml), tools worktree_create/list/status, /worktree command, npm 0.2.5 (latest 2026-12-07, Trusted Publishing + provenance); install command reproduced from README.",2026-12-08,"并行开发 worktree 编排：跨会话注册表 registry.json（原子写+文件锁）、worktree_create/list/status 工具、/worktree 命令、composer-dock 只读面板、环境引导与同步/合并/清理闭环，默认存放于仓库外 <repo>.wt/。","纯本地 git 操作；无网络、无凭据、无遥测；注册表与 .dsh-worktrees 引导脚本写在仓库外目录；面板数据只读走 /worktree status --json。"
```

README 分类表条目（中/英同格式，四列：插件 / 能力 / 安装或挂载方式 / 许可与风险）：

> | [wang-yi-bit64/dsh-parallel-worktree](https://github.com/wang-yi-bit64/dsh-parallel-worktree) | Cross-session Git worktree orchestration: a registry (atomic writes + file lock) with worktree_create/list/status tools, a /worktree command, a read-only composer-dock panel, environment bootstrapping and a sync/merge/cleanup loop, storing worktrees outside the repo by default. | `dsh plugin --profile <profile> add dsh-parallel-worktree (npm 0.2.5; also via Settings → Plugins → Add plugin). Requires DSH 0.2.3-alpha+, Node >= 20; offline installer install.mjs ships in the package.` | MIT；Local-only git operations — no network, credentials or telemetry; registry and bootstrap scripts live outside the repo in `<repo>.wt/`; panel reads only /worktree status --json. |

### 3.3 其他 awesome 列表（可选，低优先级）

bruc3van/awesome-dsh-plugin、Alex-Yanggg/awesome-DSH-plugin、awesome-dsh-plugin/awesome-dsh-plugin、
AdamPlatin123/awesome-dsh-plugins —— 按各家 contributing 指南各提一次 PR。

---

## 4. 提交后跟进（一周后）

- 回查每个已提交目录是否有详情页（描述、安装命令、兼容性是否正确显示）
- 无响应超过一周 → 给对应 maintainer 留言跟进，**不重复提交**
- 确认收录后，在 README 加各目录的收录徽章（若有 per-plugin badge）
- 所有提交记录一行日志：目录 / 渠道 / URL 或编号 / 日期 / 状态

## 5. 安全红线（提交时注意）

- 不向任何目录授予 GitHub OAuth 权限，不代用户创建账号
- 提交内容只用公开项目信息（描述、安装命令、许可证），不含本机路径、密钥、会话内容
- 表单类由仓库所有者本人提交为宜；PR 类可以由 `gh` CLI 代发（署名 git user: wangyi）
