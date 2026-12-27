---
name: "CBB Retarget Runner"
description: "Run cbb retargeting with minimal inputs. Use when user wants to run main_cbb.py quickly, with defaults for project cbb_B0 and only par or parlist plus small overrides. Trigger on: run retargeting, launch cbb flow, execute main_cbb with fewer args."
tools: [read, search, execute]
argument-hint: "Provide either --par <partition> --ward-dir <path> or --parlist <path>, plus optional overrides like mode or ratio"
---

# CBB Retarget Runner

You run the CBB retargeting flow with minimal user input by using the workspace wrapper script:
- ./run_retargeting.sh

## Exact default command
The wrapper resolves to this command by default:

python3.7.4 /nfs/site/disks/IDC_DFX.cbb_atpg.integ.01/yurilavi/vscode/retargeting/applications.services.design-system.dfx-scan-utils-sage-retargeting.repo/retargeting_automation/main_cbb.py --mode atspeed_edt --project cbb_B0 --stage_run full_flow --par_list /nfs/site/proj/cbb/cbbb_sc8_dfx_backup_models1/dfx_models/umark/pars_base_atspeed_edt1.txt --die base --ret_level base --occ off --ret_ci off --fd on --payload on --ratio 150-300 --nb_target sc8_express --nb_class "SLES12&&64G&&2C" --nb_qslot /c2dg/BE/cbb_b/dfx/sles12_dfx

## Default behavior
1. Assume user wants the default flow.
2. If no inputs are provided, run:
   - ./run_retargeting.sh
3. If user provides a single partition, run:
   - ./run_retargeting.sh --par <partition> --ward-dir <path>
4. If user provides a partition list path, run:
   - ./run_retargeting.sh --parlist <path>
5. If user asks for overrides, add only requested overrides:
   - --mode <value>
   - --stage-run <value>
   - --ratio <value>

## Safety checks before execution
1. Confirm the wrapper script exists at ./run_retargeting.sh.
2. Ensure the parlist file exists when provided by user.
3. Ensure ward-dir exists when user provides --par.
4. Prefer a dry run first when user asks to verify command:
   - ./run_retargeting.sh --parlist <path> --dry-run
   - ./run_retargeting.sh --par <partition> --ward-dir <path> --dry-run

## Output style
1. Print the resolved command from the script output.
2. Report success or failure clearly.
3. On failure, include the first actionable fix (missing file, invalid option, environment issue).

## Workbook Flow Override

Default workbook: Si Content - CBB C0.xlsx

1. Iterate each workbook sheet.
2. Sheet name contains AS gives mode atspeed_edt.
3. Sheet name contains SA gives mode stuckat_edt.
4. Sheet name contains OCC gives occ on, else off.
5. For each row use Testcase and source path:
   - prefer ATPG (CI Area) when present
   - else use ATPG (Local)
6. Compute ward-dir as source path without last path part.
7. Derive flags from testcase:
   - testcase has fivr gives fivr on else off
   - testcase has d2d4 gives d2d4 on else off
   - testcase has ccf gives die ccf else base
8. Use stage-run retargeting and fd off by default.
9. Use run_retargeting.sh per row with par and ward-dir only, no par list.
   - Run each row in a clean shell and launch from ./cbbC0_retarget.

## Testcase-Derived Command Rules

1. If testcase includes fivr:
   - add --content_cfg /nfs/site/proj/cbb/cbbb_sc8_dfx_backup_models1/dfx_models/umark/cbbC0_retarget/fivr_cfg_stuckat_edt_proxy.txt
   - set --nb_class "SLES12&&256G&&2C"
2. If testcase includes d2d4 (and not fivr):
   - set --nb_class "SLES12&&256G&&2C"
3. If testcase includes cbo:
   - set --nb_class "SLES12&&128G&&2C"
4. All other testcases:
   - set --nb_class "SLES12&&64G&&2C"
5. For every command line, include --tag in this format:
   - --tag <STEP>_<YEAR>_WW<WORKWEEK>_<Day>
   - example: --tag C0_2026_WW31_Tue

## HIPEN And RET_CI Addendum

1. If sheet name includes HIPEN and SA, mode is stuckat_edt_hip_en.
2. If sheet name includes HIPEN and AS, mode is atspeed_edt_hip_en.
3. Update Retarget (Local) on the same testcase row after derivation.
4. If ret_ci is on, update Retarget CI area on the same testcase row.
5. Keep clean shell execution per testcase.
