---
name: upgrade-project
description: >-
  Upgrade an existing legacy software project in-place to the user's 3-tier software workflow
  (linking ../AGENTS.md and completing PROJECT_STATE.md, DESIGN_RULES.md, HANDOFF.md in For AI/)
  while strictly preserving all existing protected paths, build commands, and shortcuts.
  Use whenever the user says "接入新规矩", "按新规矩升级", "升级老项目", "更新项目规范",
  or asks to adopt the new software rules on an old project.
---

# Upgrade Legacy Project In-Place (`upgrade-project`)

Wire an existing software project into the user's 3-tier workflow in-place (no moving folders, so Desktop shortcuts and hardcoded paths never break), while preserving all historical project rules and personal data protections.

## Workflow Steps

1. **Read-Only Audit First**
   - Inspect `<ProjectRoot>` (`AGENTS.md`, `README.md`, `For Human/`, `For AI/`, `For Pending/`, `.gitignore`, `.git`).
   - Tell Boss in 1 plain Chinese sentence what notebooks or links will be added, without dumping code.

2. **Wire `<ProjectRoot>/AGENTS.md` to Parent Rules (Zero Memory Loss)**
   - **Never delete** existing project-specific protected path lists, `%APPDATA%` / `media/` / `data/` warnings, or packaging scripts in `AGENTS.md`!
   - Prepend/update the top entry block of `<ProjectRoot>/AGENTS.md` so it explicitly links to:
     1. Parent project navigation card: `../AGENTS.md` (if `../AGENTS.md` exists, else `<母项目根目录>/AGENTS.md`).
     2. Project notebooks: `README.md`, `For AI/PROJECT_STATE.md`, `For AI/DESIGN_RULES.md` (if one already exists at e.g. `For AI/app/DESIGN_RULES.md`, link to that existing file instead of duplicating), and `For AI/HANDOFF.md`.

3. **Complete Missing Folders & 3 Notebooks**
   - Ensure `For Human/`, `For AI/`, and `For Pending/` exist; ensure `For Pending/` is in `.gitignore`; run local `git init` if `.git` is missing (never `git push`).
   - Create any missing notebook in `For AI/`:
     - `For AI/PROJECT_STATE.md` (summarize current version and active deliverable from existing README/files if newly created).
     - `For AI/DESIGN_RULES.md` (only if the project doesn't already have one).
     - `For AI/HANDOFF.md` (3-section handoff template for `Dora` / `Cody` / `Anna`).

4. **Check `For Human/` Build Accumulation (>3 Versions Rule)**
   - If `For Human/` contains **more than 3** historical runnable build folders or installers, do **NOT** delete them silently: report in plain Chinese how many old versions are piled up and ask Boss whether to move versions older than the latest 3 into `For Pending/`.
