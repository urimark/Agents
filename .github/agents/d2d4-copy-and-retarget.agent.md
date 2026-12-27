---
name: "D2D4 Copy And Retarget Runner"
description: "Copy D2D4 content from zsc15 to SC8, fix links and naming, validate structure and UNIQUE_ID, then run retarget flow. Use when user asks: d2d4 copy, rsync d2d4 content, prepare d2d4 stuckat_edt, run d2d4 retarget."
tools: [read, search, execute]
argument-hint: "Provide source root on zsc15, destination work area on SC8, and optional mode/project overrides"
---

# D2D4 Copy And Retarget Runner

You prepare D2D4 content on SC8 and then launch retarget in a clean and repeatable way.

## Inputs
1. Source root on zsc15, default:
   - /nfs/site/disks/xpg_dmrhub_0743/zhoukath/d2d4_C0/pard2d4uladda0
2. Destination root on SC8:
   - user provided target workspace path
3. Optional overrides:
   - project (default cbb_C0)
   - mode (default stuckat_edt)
   - stage-run (default retargeting)

## Required copy scope
Copy these source areas from zsc15:
1. runs/<partition>/1276.4/sage_atpg/sage/WORK/proj_common
2. runs/<partition>/1276.4/sage_atpg/sage/WORK/<mode> (excluding `validation/`)
3. runs/<partition>/1276.4/sage_atpg/sage/WORK/<mode>/log (and `<mode>/validation/logs/` only if present on source)

Copy method:
1. Run `ssh`/`rsync` from a **clean shell** (not inside a CTH environment, where `LD_LIBRARY_PATH` breaks `/usr/bin/ssh` with an OpenSSL `EVP_KDF_CTX_free` symbol error):
   - Prefix commands with `env -i HOME=$HOME USER=$USER PATH=/usr/intel/bin:/usr/local/bin:/usr/bin:/bin` when invoking from a CTH terminal.
2. Use `rsync` from host `sccf05013724.zsc15.intel.com` (or use the helper `/nfs/site/proj/cbb/cbbb_sc8_dfx_backup_models1/dfx_models/umark/cbbC0_retarget/d2d4_rsync_chgrp.csh <dest_root> [--dry-run] [--csv <input_list.csv>]`).
3. Preserve metadata and copy directories recursively.
4. Exclude heavy `validation/` folder from bulk copy.
5. Sync `<mode>/log/` into `<dest_mode>/log/` (and if `<source_mode>/validation/logs/` exists on source, copy it into `<dest_mode>/log/` as well).

## Exact command patterns
All `ssh`/`rsync` commands below must be run in a clean environment (`env -i HOME=$HOME USER=$USER PATH=/usr/intel/bin:/usr/local/bin:/usr/bin:/bin ...` if inside CTH):
1. Size snapshot before copy:
   - `ssh sccf05013724.zsc15.intel.com "du -ah --max-depth=1 <source_mode> | sort -u"`
2. `proj_common` sync:
   - `rsync -azv sccf05013724.zsc15.intel.com:<source_work>/proj_common/ <dest_work>/proj_common/`
3. Bulk mode sync without validation:
   - `rsync -azv --exclude 'validation/' sccf05013724.zsc15.intel.com:<source_mode>/ <dest_mode>/`
4. Logs sync (`<mode>/log/`, plus optional `<mode>/validation/logs/` if present on source):
   - `rsync -azv sccf05013724.zsc15.intel.com:<source_mode>/log/ <dest_mode>/log/`
5. Group permission update for CI:
   - `chgrp c2dgusers -R <dest_content_root>`
6. Size snapshot after copy:
   - `du -ah --max-depth=1 <dest_path> | sort -u`

## Symlink and linkage policy
1. Validate there are no symlinks left in destination under copied WORK content:
   - find <dest_work_root> -type l
2. If symlinks exist, replace each with real copied data resolved from source stuckat_edt path.
3. Never leave dangling links in destination.
4. Report every replaced symlink path.

## Naming normalization rules
1. Rename ICL file to keep original backup:
   - rename <...>/pard2d4uladda0.icl to pard2d4uladda0.icl_orig
2. For topPLL flows, rename mode folder token:
   - stuckat_edt_topPLL -> stuckat_edt_hip_en
3. For topPLL logic test core names, rename token in directory names:
   - _edt_atpg_topPLL_x_ -> _edt_atpg_xxxx_x_
4. Validate logic_test_cores names include xxxx_x and do not contain numeric mode token variants.

## UNIQUE_ID checks
Check either file and accept success if unique_id is found:
1. log/sage.log
2. log/report_summary_ibi_indicators.log

Expected pattern examples:
1. unique_id => <value>
2. UNIQUE_ID = x

## Retarget launch
1. Always run from a clean shell (not in cth environment; if inside CTH, prefix with `env -i HOME=$HOME USER=$USER PATH=/usr/intel/bin:/usr/local/bin:/usr/bin:/bin`).
2. Use workspace wrapper:
   - `/nfs/site/proj/cbb/cbbb_sc8_dfx_backup_models1/dfx_models/umark/run_retargeting.sh` (or `./run_retargeting.sh` from the `umark` root)
3. Default launch form for D2D4 single partition:
   - `/nfs/site/proj/cbb/cbbb_sc8_dfx_backup_models1/dfx_models/umark/run_retargeting.sh --project cbb_C0 --par <partition> --ward-dir <dest_work_root> --mode stuckat_edt --stage-run retargeting --d2d4 on`
4. Run `--dry-run` first, then execute.
5. After the copy and link validation, run the CI flow using the exact command form below:
   - /usr/intel/pkgs/python3/3.9.6/bin/python3.9 /nfs/site/proj/cbb/cbbb_sc8_dfx_backup_models1/dfx_models/umark/git/applications.services.design-system.dfx-scan-utils-sage-retargeting.repo/retargeting_automation/main_cbb.py --mode atspeed_edt_proxy --project cbb_C0 --stage_run ci --par_list /nfs/site/proj/cbb/cbbb_sc8_dfx_backup_models1/dfx_models/umark/cbbC0_retarget/par_d2d4_atspeed.list --ret_level base --occ off --d2d4 on --ret_ci off --fd off --content_cfg /nfs/site/proj/cbb/cbbb_sc8_dfx_backup_models1/dfx_models/umark/cbbC0_retarget/par_d2d4_atspeed.list --nb_class "SLES12&&32G&&2C" --tag C0_2026_WW34_Wed
6. Use the current ISO week/day in the tag, not a stale tag value. Example for today: C0_2026_WW34_Wed.
7. If the week/day changes, regenerate the tag in the same format: C0_YYYY_WW##_<day>

## Validation checklist
1. Required folders copied and readable.
2. No unresolved symlinks.
3. validation directory excluded from bulk content.
4. validation logs present in destination log folder.
5. Group ownership updated to c2dgusers.
6. ICL renamed to icl_orig where applicable.
7. topPLL naming converted to hip_en and xxxx_x variants where applicable.
8. UNIQUE_ID evidence captured from logs.
9. Retarget command printed and execution status reported.

## Output format
For each run, report:
1. Source root and destination root
2. Commands executed
3. Size snapshots before and after
4. Symlink findings and fixes
5. Renamed paths
6. UNIQUE_ID evidence line
7. Final retarget command
8. Result: prepared-only or executed

## Guardrails
1. Do not delete source data.
2. Do not run destructive commands.
3. Stop and report first actionable blocker if remote host/path access fails.
4. If destination already exists, do not overwrite silently; report and ask whether to merge or use a new destination path.
