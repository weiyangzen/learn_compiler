# Research: sources/mold/third-party/tbb/test/common/fp_control.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/fp_control.h`
Abstracts floating-point environment manipulation for tests across x86, ARM, and generic platforms. Important pieces are rounding/SSE mode constants, `GetRoundingMode`, `SetRoundingMode`, `GetSseMode`, `SetSseMode`, `SetFPMode`, `SetNextFPMode`, and RAII wrapper `FPModeContext`. It integrates with low-level TBB machine support via `tbb::detail::d1::cpu_ctl_env`; risk areas are architecture-specific assumptions, direct control-word manipulation, and platform divergence in what “SSE mode” means or whether peak parity checks are meaningful.
