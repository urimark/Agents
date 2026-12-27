# Retargeting Copilot Agents

This directory contains custom GitHub Copilot agents for running CBB retargeting flows and preparing/retargeting D2D4 content on SC8.

## Agents Overview

| Agent | File | Purpose |
| --- | --- | --- |
| **CBB Retarget Runner** | `cbb-retarget-runner.agent.md` | Launches CBB retargeting flows via `./run_retargeting.sh` with minimal inputs, testcase-derived flags, and Excel workbook support. |
| **D2D4 Copy And Retarget Runner** | `d2d4-copy-and-retarget.agent.md` | Copies D2D4 content from zsc15 to SC8 via `rsync`, resolves symlinks, normalizes naming, validates `UNIQUE_ID`, and runs retarget/CI flows. |

---

## 1. CBB Retarget Runner (`cbb-retarget-runner.agent.md`)

Runs the CBB retargeting flow (`main_cbb.py`) through the workspace wrapper `./run_retargeting.sh` with minimal user inputs.

### Trigger Phrases
- `run retargeting`
- `launch cbb flow`
- `execute main_cbb with fewer args`

### Inputs
- **Required (one of):**
  - Single partition: `--par <partition> --ward-dir <path>`
  - Partition list: `--parlist <path>`
- **Optional overrides:** `--project <value>`, `--mode <value>`, `--stage-run <value>`, `--die <value>`, `--occ <on|off>`, `--fd <on|off>`, `--fivr <on|off>`, `--d2d4 <on|off>`, `--ret-ci <on|off>`, `--ratio <value>`, `--tag <value>`, `--status`

### Key Features
- **Safety checks & clean shell:** Verifies `run_retargeting.sh` (at `/nfs/site/proj/cbb/cbbb_sc8_dfx_backup_models1/dfx_models/umark/run_retargeting.sh`), `--parlist`, and `--ward-dir` exist before execution; supports `--dry-run`; launches in a clean environment (`env -i ...`) when invoked from a CTH shell to satisfy the wrapper's `CTH_SESSION_ID`/`CTH_TOOLS_LOADED` guard.
- **Workbook Flow Override:** Iterates sheets in `Si Content - CBB C0.xlsx` to derive:
  - Mode: `AS` → `atspeed_edt`, `SA` → `stuckat_edt` (with `HIPEN` → `*_hip_en`)
  - OCC flag: `OCC` in sheet name → `occ on`, else `off`
  - Source path: prefers `ATPG (CI Area)` over `ATPG (Local)` to compute `ward-dir`
  - Testcase flags: `fivr`, `d2d4`, `die` (`ccf` vs `base`)
  - Runs each row in a clean shell from `./cbbC0_retarget` and updates `Retarget (Local)` (and `Retarget CI area` when `ret_ci` is on).
- **Testcase-Derived NetBatch & Config Rules:**
  - `fivr`: adds `--content_cfg .../fivr_cfg_stuckat_edt_proxy.txt`, sets `--nb_class "SLES12&&256G&&2C"`
  - `d2d4` (non-`fivr`): `--nb_class "SLES12&&256G&&2C"`
  - `cbo`: `--nb_class "SLES12&&128G&&2C"`
  - Other testcases: `--nb_class "SLES12&&64G&&2C"`
  - Always appends `--tag <STEP>_<YEAR>_WW<WORKWEEK>_<Day>` (e.g., `C0_2026_WW31_Tue`).

---

## 2. D2D4 Copy And Retarget Runner (`d2d4-copy-and-retarget.agent.md`)

Prepares D2D4 ATPG/SAGE content from zsc15 onto SC8, performs structural and naming normalization, validates `UNIQUE_ID`, and runs retargeting and CI flows.

### Trigger Phrases
- `d2d4 copy`
- `rsync d2d4 content`
- `prepare d2d4 stuckat_edt`
- `run d2d4 retarget`

### Inputs
- **Source root on zsc15** (default: `/nfs/site/disks/xpg_dmrhub_0743/zhoukath/d2d4_C0/pard2d4uladda0`)
- **Destination root on SC8** (user-provided target workspace path)
- **Optional overrides:** `project` (default `cbb_C0`), `mode` (default `stuckat_edt`), `stage-run` (default `retargeting`)

### Workflow Steps
1. **Copy from zsc15 (`sccf05013724.zsc15.intel.com`) in a clean shell:**
   - Runs `ssh`/`rsync` in a clean environment (`env -i ...` if invoked from a CTH shell, avoiding OpenSSL `LD_LIBRARY_PATH` conflicts).
   - Captures before/after `du` size snapshots.
   - `rsync`s `WORK/proj_common`, `WORK/<mode>` (excluding `validation/`), and `WORK/<mode>/log/` (plus `validation/logs/` if present on source).
   - Updates group ownership with `chgrp c2dgusers -R <dest_content_root>`.
2. **Symlink Resolution:**
   - Scans destination with `find <dest_work_root> -type l` and replaces any symlinks with real copied data so no dangling links remain.
3. **Naming Normalization:**
   - Renames `pard2d4uladda0.icl` to `pard2d4uladda0.icl_orig`.
   - Converts `topPLL` tokens: `stuckat_edt_topPLL` → `stuckat_edt_hip_en` and `_edt_atpg_topPLL_x_` → `_edt_atpg_xxxx_x_`.
4. **`UNIQUE_ID` Validation:**
   - Verifies `unique_id` / `UNIQUE_ID` exists in `log/sage.log` or `log/report_summary_ibi_indicators.log`.
5. **Retarget & CI Launch:**
   - Runs from a clean shell (outside `cth` environment).
   - Executes `./run_retargeting.sh` with `--dry-run` first, then runs the retarget flow.
   - Launches the CI flow (`main_cbb.py --stage_run ci`) using a dynamically generated ISO week/day tag (`C0_YYYY_WW##_<Day>`).

### Guardrails
- Never deletes source data or runs destructive commands.
- Does not silently overwrite an existing destination; asks whether to merge or use a new path.
- Stops and reports the first actionable blocker on remote access or validation failures.
