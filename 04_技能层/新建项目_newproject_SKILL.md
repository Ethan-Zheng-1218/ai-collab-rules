---
name: newproject
description: >-
  Initialize a new software project with the user's standard 3-tier workflow layout
  (For Human, For AI with PROJECT_STATE.md / DESIGN_RULES.md / HANDOFF.md, For Pending,
  README.md, AGENTS.md linked to parent project rules, .gitignore, and local git).
  Use whenever the user says "我要新开一个项目", "新开一个项目", "新开项目",
  "新建项目", "初始化项目", "start a new project", "create a new project",
  or asks to set up a new project folder structure.
---

# New Project (`newproject`)

Set up any new software project with a clean separation between human-facing deliverables (`For Human`), AI engineering & 3-notebook memory (`For AI`), and pending/deletable files (`For Pending`), seamlessly wired into the parent project's navigation card.

> **Anti-Jump-Start Reminder**: When the user asks to initialize a new project without specifying product features yet, ONLY initialize this workspace skeleton—do NOT invent features or write application code before aligning with Boss (or entering the `Dora` design flow).

## Standard Directory Layout

```text
<ProjectRoot>/
├── For Human/              # Boss 平时唯一打开的目录：最新试用版（最多留最近3版）、方案对照 HTML、产品计划
├── For AI/                 # AI 管理的开发与记忆区
│   ├── app/ (或 工程/)      # 实际源码开发目录
│   ├── PROJECT_STATE.md    # 账本 1：项目现状总账（软件当前长什么样、生效入口、版本脉络）
│   ├── DESIGN_RULES.md     # 账本 2：本项目专属视觉与交互子设定（锁定画风防割裂）
│   └── HANDOFF.md          # 账本 3：当轮任务接力单（Dora 方案 -> Cody 执行 -> Anna 验收）
├── For Pending/            # 待清理过程文件、已核对重复件、淘汰构建包（可整夹清理，不入 Git）
├── README.md               # 目录总说明、速查入口与整理规则
├── AGENTS.md               # 第三层薄入口（自动衔接上级母项目总规范 + 本项目三本账）
└── .gitignore              # 保护私人数据、编译缓存与 For Pending 不入库
```

## Steps

1. **Confirm Project Root & Name**
   - Determine `<ProjectName>` and `<ProjectRoot>` from the user's prompt (or current workspace if already inside an empty target folder, typically `<母项目根目录>/<ProjectName>`).
   - Default `<CodeDir>` to `app` (or `工程` if the user prefers Chinese directory naming).
   - If the project needs a fixed-path local resource/personal data folder (e.g., `media/` or `data/`), place it at `<ProjectRoot>/` and mark it as protected in `AGENTS.md`, `README.md`, and `.gitignore`.

2. **Create Directories & Local Git**
   - Create `For Human`, `For AI/<CodeDir>`, and `For Pending` under `<ProjectRoot>/`.
   - If `<ProjectRoot>/.git` does not exist yet, run `git init` inside `<ProjectRoot>` (local-only version tracking; never configure or push to a remote unless explicitly requested).

3. **Create `<ProjectRoot>/AGENTS.md` (Layer 3 Thin Entry)**
   - Check whether `../AGENTS.md` exists relative to `<ProjectRoot>`:
     - If `../AGENTS.md` exists (i.e. inside `<母项目根目录>/<ProjectName>`), set `<ParentRulesPath>` to `../AGENTS.md`.
     - Otherwise, set `<ParentRulesPath>` to `<母项目根目录>/AGENTS.md`.
   - Write `<ProjectRoot>/AGENTS.md`:

   ```markdown
   # <ProjectName> · AI 必读入口

   1. **必读上级总规范**：开始工作前，先读母项目导航卡 [<ParentRulesPath>](<ParentRulesPath>)（确认审美底线、快慢双车道及按需细则触发条件）。
   2. **必读本项目账本**：
      - 目录与清理规则：[README.md](README.md)
      - 项目现状总账：[For AI/PROJECT_STATE.md](For%20AI/PROJECT_STATE.md)
      - 本项目专属视觉设定：[For AI/DESIGN_RULES.md](For%20AI/DESIGN_RULES.md)
      - 当轮角色接力单：[For AI/HANDOFF.md](For%20AI/HANDOFF.md)（微调快车道免填；Dora / Cody / Anna 多窗口流转必填）
   3. **工作目录与保护红线**：
      - 实际开发工作目录为 `For AI/<CodeDir>`。所有新增产物严格按 `For Human/`、`For AI/`、`For Pending/` 归位。
      - 严禁在测试、重构或清理时触碰项目外的个人文件及 Boss 的真实用户数据目录。
   ```

4. **Create `<ProjectRoot>/README.md`**
   Write `<ProjectRoot>/README.md` (replace `<ProjectName>` and `YYYY-MM-DD`):

   ```markdown
   # <ProjectName> · 目录与清理规则

   **平时只打开 [For Human](For%20Human/)。**

   | 你想做什么 | 打开哪个文件 |
   | --- | --- |
   | 试用当前版本 | [For Human](For%20Human/) 里的最新试用版目录（如 `01_试用版_v0.1.1/`） |
   | 看看生成了什么方案 | [For Human](For%20Human/) 里的方案对照页（如 `02_方案对照_A_待确认.html`，优先在内置浏览器直接预览） |
   | 看以后准备做什么 | [For Human](For%20Human/) 里的产品计划（如 `03_产品计划_v0.1.md`） |

   ## 哪些能删

   | 位置 | 处理方式 | 原因 |
   | --- | --- | --- |
   | `For Pending` | **可整夹删除或待定清理** | 存放悬而未决的过程文件、超出 3 版上限的旧编译包、重复件与空日志 |
   | `For Human`、启动入口、规则文件 | **保留** | 当前可交付试用版（最多滚动保留最近 3 版）、方案入口、产品计划和协作规则 |
   | `For AI` | **交给 AI 管理，别整夹删** | 包含源码、三本记忆账本与测试脚本。想腾空间可让 AI「只清理编译缓存」 |
   | `AGENTS.md`、`.gitignore` | **保留，平时不用看** | 让后续 AI 自动遵守母子规范，避免私人数据或缓存入库 |

   本次初始化日期为 YYYY-MM-DD。其他没标「可删除」的文件默认保留。

   ## 整理与版本规则

   1. **先分读者**：使用说明、可运行试用版、方案对照和产品计划进 `For Human`。源码、三本账、测试和缓存进 `For AI`。待清理过程文件、旧构建包、重复件和空日志进 `For Pending`。
   2. **名字写明用途和状态**：面向 Boss 的文件用「两位序号_内容_状态或版本」，如 `02_首页方案_A_待确认.html`。同一轮多方案按 A、B、C 编号，下一轮顺延不复用旧编号。禁用「新建」「最终版2」「最新」等含糊名称。
   3. **同一批方案给一个内置预览入口**：优先在 Codex / Antigravity 内置浏览器直接打开对照页，写清模拟演示、可试用、已验收的区别。
   4. **不满意先标「已淘汰」**：从推荐项移出并保留出处；涉及唯一原稿或私人数据时不可擅删。
   5. **滚动只留最近 3 版 + 中文 Git**：版本号逢十进位（如 `1.1.10` -> `1.2.1`），每次有效改动打本地简明中文 Git commit（不自动 push）；`For Human` 内最多只保留最近 3 个可运行版本，桌面只留最新 1 个快捷入口。
   ```

5. **Create `.gitignore` and the 3 Notebooks in `For AI/`**
   - Write `<ProjectRoot>/.gitignore`:
     ```gitignore
     For Pending/
     For AI/临时/
     node_modules/
     dist/
     target/
     build/
     test-results/
     .test-*/
     *.log
     ```
   - Write `<ProjectRoot>/For AI/PROJECT_STATE.md`:
     ```markdown
     # <ProjectName> · 项目现状总账（PROJECT_STATE）

     - **初始化日期**：YYYY-MM-DD
     - **当前最新版本号**：未发版（立项对齐阶段）
     - **当前形态与技术栈**：待与 Boss 对齐确认
     - **当前生效交付物（`For Human/`）**：暂无
     - **受保护的固定路径 / 私人数据目录**：暂无（如有新增须第一时间登记在此）
     - **阶段进展摘要**：已完成标准目录与三本账初始化，等待需求与设计对齐。
     ```
   - Write `<ProjectRoot>/For AI/DESIGN_RULES.md`:
     ```markdown
     # <ProjectName> · 专属视觉与交互设定（DESIGN_RULES）

     > 继承母项目通用审美底线（全局统一思源黑体 `Noto Sans SC`、图标优先少汉字、零 AI 说教废话、禁用纯黑 `#000` 与荧光色、反过度数字化精算感）。本项目独有的具体画风在首轮设计定稿后登记于此，后续新增任何页面必须 100% 保持一致。

     ## 1. 整体气质与布局基调
     - 待首轮设计定稿后填写

     ## 2. 色彩变量表
     - 页面底色 / 卡片表面 / 主文字 / 强调色：待首轮设计定稿后填写

     ## 3. 字号、圆角与间距标尺
     - 待首轮设计定稿后填写
     ```
   - Write `<ProjectRoot>/For AI/HANDOFF.md`:
     ```markdown
     # <ProjectName> · 当轮任务接力单（HANDOFF）

     > 仅用于 Dora -> Cody -> Anna 多窗口正规流程接力（日常小微调走快车道免填）。本轮经 Boss 最终验收后，将摘要合入 `PROJECT_STATE.md` 并重置本单。

     ## 1. 【Dora 施工方案】（状态：待填写）
     - **需求目标**：
     - **已选定预览稿**：（填写 `For Human/` 下经 Boss 拍板的 HTML 路径）
     - **界面与交互要点**：
     - **验收重点提示**：

     ## 2. 【Cody 执行记录】（状态：待执行）
     - **目标版本号与改动摘要**：
     - **自检与预览/热替换状态**：
     - **本地中文 Git 提交记录**：

     ## 3. 【Anna 验收结论 / 返工清单】（状态：待验收）
     - **实测截图与交互检查结果**：
     - **母子规范一致性核查**：
     - **返工项（若有）**：
     - **⚠️ 待 Boss 真机确认项（若有）**：
     ```

6. **Verify**
   - Confirm `For Human/`, `For AI/<CodeDir>/`, `For AI/PROJECT_STATE.md`, `For AI/DESIGN_RULES.md`, `For AI/HANDOFF.md`, `For Pending/`, `README.md`, `AGENTS.md`, and `.gitignore` all exist.
   - Briefly report in plain Chinese that the project skeleton is ready and everyday deliverables will appear in `For Human/` (or directly in the built-in browser).
