<p align="center">
  <img src="./assets/logo.svg" width="96" height="96" alt="Team (Neon) Logo" />
</p>

<h1 align="center">Team (Neon) — <code>/team</code></h1>

<p align="center">
  <b>全员真·继承当前模型（支持 Gemini 4 Neon）的 Antigravity 多智能体工程与科研团队插件</b><br />
  <a href="./README.md">English</a> · 简体中文
</p>

---

## 为什么做 `/team`？

实测 Antigravity 内置的 `/teamwork` 时会发现，其隐藏内置角色（`teamwork`、`teamwork_orchestrator`、`teamwork_implementer`、`teamwork_test_writer` 等）在底层硬编码绑定了 `Gemini 4 Hydrogen`，即使主会话选了 **Gemini 4 Neon**（甚至用 `PreToolUse` Hook 覆写参数），团队成员也无法继承 Neon；同时还存在全程黑盒不可见、小任务跳过 `Victory Auditor` 终审、缺少失败记忆与断点续跑等问题。

**`team-neon`** 通过 Antigravity 官方插件机制提供完整替代与升级，**全队 6 个专职角色全部配置 `model: inherit`**，并内建硬性工程防线：

- **100% 全员继承主会话模型（真·Neon 团队）**：绝不走 `flash` / `pro` 自动降档；主会话选单模型 **Gemini 4 Neon**，全队实打实跑在 Neon 上，未来上了更新更强的模型也会自动跟随升级。
- **双引擎底座**：
  - **层级子代理引擎（默认）**：上下文干净隔离，配 `.team/<run-id>/` 结构化账本与里程碑换棒机制。
  - **Swarm 实时消息板引擎（`[board]`）**：把全套角色搬上 Antigravity 可视化消息板，实时围观协作流，并支持按需给 `critic` / `auditor` 指定不同模型做**跨模型对抗评审**。
- **S / M / L 三档自适应**：小任务（`[fast]`）跳过多余传话层直接快跑，但**全档位强制保留独立黑盒测试 + 铁面终审**。
- **工具层物理禁写隔离**：`tw-explorer` 与 `tw-critic` 在工具白名单中物理移除 `write_file` 和 `edit_file`，从机制上杜绝“审稿人顺手改代码引发文件冲突”。
- **强制 6 项反作弊终审**：任何任务必须由 `tw-auditor` 亲自复跑规范验收命令、核查原始退出码与输出，并逐项审计 6 类假通过模式（弱化/跳过断言、Mock 核心逻辑、硬编码测试答案、吞异常返回成功、违反 Integrity Mode、残留垃圾文件），未签发 `VERDICT: PASS` 严禁结项。
- **抗退化记忆与两轮止损**：持久化 `DECISIONS.md` 与 `FAILURES.md`（踩坑黑名单，所有新派生/换棒代理强制先读），内置**同一缺陷两轮修复硬止损**防死循环，支持 **`[resume <状态目录>]`** 断点续跑。

---

## 架构总览

```mermaid
flowchart LR
  User["用户 (/team)"] --> Cmd["Commander (主会话)"]
  Cmd -->|"最多 3 题高密度访谈"| Brief["MISSION_BRIEF.md + STATE.md"]
  Brief -->|"S 档轻量"| ImplS["tw-implementer"]
  Brief -->|"S 档轻量"| ChalS["tw-challenger (黑盒对抗)"]
  ImplS --> AudS["tw-auditor (6 项反作弊终审)"]
  ChalS --> AudS
  Brief -->|"M / L 档"| Orch["tw-orchestrator (总控/换棒)"]
  Orch --> Exp["tw-explorer (物理只读)"]
  Orch --> Impl["tw-implementer (独占文件)"]
  Orch --> Chal["tw-challenger (黑盒压测)"]
  Impl --> Crit["tw-critic (物理只读审查)"]
  Crit --> Aud["tw-auditor (PASS / REJECT)"]
  Chal --> Aud
  Brief -->|"[board] 看板模式"| Swarm["Swarm 实时消息板 UI"]
```

---

## 安装方式

### 方式一：Antigravity CLI 一键安装（推荐）

```bash
agy plugin install https://github.com/EarthOnlinePlayer5732/team-neon
```

### 方式二：Antigravity App / IDE 手动安装

直接克隆到全局插件目录 `~/.gemini/config/plugins/team`：

**macOS / Linux：**
```bash
git clone https://github.com/EarthOnlinePlayer5732/team-neon.git ~/.gemini/config/plugins/team
```

**Windows (PowerShell)：**
```powershell
git clone https://github.com/EarthOnlinePlayer5732/team-neon.git "$HOME\.gemini\config\plugins\team"
```

安装完成后新开一个对话（或在 Antigravity App 的 **Customizations > Installed** 确认 **Team (Neon)** 已启用）即可使用。

### 更新插件

```bash
git -C ~/.gemini/config/plugins/team pull --ff-only
```

---

## 使用指南

> **重要提示**：使用前请在模型选择器里直接选单模型 **`Gemini 4 Neon`**（不要选默认把执行切给 Hydrogen 的 `Orchestrator`，除非你已在 **Settings > Models > Orchestrator Settings** 中将 `Executor Model` 也改为 `Gemini 4 Neon`）。

```text
/team <你的目标描述>
```

### 可选快捷开关（可组合放在最前面）

| 开关 | 作用 |
| :--- | :--- |
| `[skip-interview]` | 跳过 3 题需求访谈，直接采用推荐默认配置开跑 |
| `[fast]` | 强制 **S 档轻量模式**（跳过中间编排层，直接并行实现 + 黑盒测试 → 强制终审） |
| `[deep]` | 强制 **L 档深度里程碑模式**（多里程碑拆解 + 换棒防上下文退化 + 全套门禁） |
| `[board]` | 启用 **Swarm 实时消息板底座**（可视化围观，并可在提示词中指定跨模型审稿） |
| `[resume <state-dir>]` | 从已有 `.team/<run-id>/` 状态目录断点续跑，不重跑已通过的里程碑 |

### 示例

```text
/team 重构订单结算模块为幂等状态机，补全并发边界测试
/team [fast] [skip-interview] 写一个带黑盒测试的 Python 命令行配置校验器
/team [board] 并行优化三个数据管道，让 critic 和 challenger 对抗验收
/team [resume .team/20261207-023000-billing] 继续剩余里程碑
```

---

## 内置角色一览

全部 6 个专职子代理位于 [`agents/`](./agents/)，均声明 `model: inherit`、`subagent: true`、`mainAgent: false`：

| 角色名 | 定位 | 实测工具权限边界 | 模型策略 |
| :--- | :--- | :--- | :--- |
| `tw-orchestrator` | 里程碑总控官 / 独占文件锁管理员 / 换棒协调器 | 全套工具 + `invoke_subagent` / `manage_subagents` + MCP | `inherit` |
| `tw-explorer` | 只读代码与架构侦察兵 | **物理只读**（无 `write_file` / `edit_file`） | `inherit` |
| `tw-implementer` | 独占文件实现工程师 | 全套开发工具 + MCP（严格遵守 `OWNERSHIP.md`） | `inherit` |
| `tw-critic` | 零上下文独立代码审查员（`P0`/`P1`/`P2` 分级） | **物理只读**（无 `write_file` / `edit_file`） | `inherit` |
| `tw-challenger` | 黑盒对抗测试与边界压测员 | `read_file`、`write_file`、`edit_file`、`run_command`（仅限测试文件） | `inherit` |
| `tw-auditor` | 铁面终审官 / 6 项反作弊门禁 | `read_file`、`write_file`（仅写 `AUDIT_VERDICT.md`）、`run_command`（无 `edit_file`） | `inherit` |

---

## 状态账本产物（`.team/<run-id>/`）

完整模板见 [`skills/team/references/templates.md`](./skills/team/references/templates.md)：

- `MISSION_BRIEF.md` — 不可篡改的任务契约、验收清单与严格度模式（`development` / `demo` / `benchmark`）
- `SPEC.md` — 接口契约、边界条件与规范验收命令
- `OWNERSHIP.md` — 独占文件所有权表，杜绝并发写冲突
- `STATE.md` — 实时里程碑状态机与返工计数器（支撑 `[resume]`）
- `DECISIONS.md` — 关键架构决策日志（ADR）
- `FAILURES.md` — 踩坑黑名单，所有新派生或换棒代理强制先读
- `AUDIT_VERDICT.md` — `tw-auditor` 签发的 `PASS` / `REJECT` 终审报告（含原始命令输出与 6 项反作弊核查）
- `RELAY_HANDOFF.md` — L 档跨里程碑换棒交接单

---

## 客观代价与边界

- **配额与耗时**：全员运行在 Gemini 4 Neon 上推理深度远高于 Hydrogen，但单步耗时和配额消耗也会相应增加；小改动建议加 `[fast]` 省掉多余编排层。
- **专项能力定位**：聚焦通用高严谨软件工程与科研流程，不包含原生 `/teamwork` 服务端内置的 Lean 4 定理证明专用锦标赛路由；所有角色均为纯 Markdown 配置，可随时按需扩展专属角色。

---

## 社区与友链

- [LINUX DO](https://linux.do/) — 真诚、友善、团结、专业，共建你我引以为荣之社区。

---

## 许可证

[MIT](./LICENSE)
