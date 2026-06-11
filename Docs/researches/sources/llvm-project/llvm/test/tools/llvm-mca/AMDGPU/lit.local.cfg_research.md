# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/lit.local.cfg

Source group: `group-007059-27c0757fc52c`
Grouped report: `Docs/researches/groups/group-007059-27c0757fc52c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/lit.local.cfg`
Purpose: local lit gating for the AMDGPU `llvm-mca` test directory.

Important symbols/configuration: it checks `config.root.targets` and sets `config.unsupported = True` when `"AMDGPU"` is absent.

Dependencies: depends on lit configuration objects (`config`) supplied by LLVM’s test harness.

Integration role: prevents these tests from running in builds where the AMDGPU backend is not enabled, avoiding false failures from missing target support.

Risks: minimal; behavior is binary and directory-wide. If target naming changes upstream, this gate would need updating.

Study notes: this is infrastructure, not performance modeling; it explains why AMDGPU tests may silently skip in reduced-target LLVM builds.
