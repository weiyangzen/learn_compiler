# Research: sources/systemtap/runtime/compatdefs.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/compatdefs.h`
Kernel-only compatibility layer for compat-task detection, `task_pt_regs`, `_stp_current_pt_regs`, register-validity heuristics, and `get_kretprobe` fallback. It depends heavily on kernel config/arch feature probes and integrates low-level tapset/runtime access to task/register state. Risks are architecture churn and correctness gaps in heuristic `_stp_task_pt_regs_valid`.
