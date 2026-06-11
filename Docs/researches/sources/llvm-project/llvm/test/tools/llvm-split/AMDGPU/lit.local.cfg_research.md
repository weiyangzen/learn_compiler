# Research: sources/llvm-project/llvm/test/tools/llvm-split/AMDGPU/lit.local.cfg

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-split/AMDGPU/lit.local.cfg`
Purpose: LIT configuration gate for AMDGPU-specific `llvm-split` tests.

Important symbols/configuration: Checks `if not "AMDGPU" in config.root.targets: config.unsupported = True`.

Dependencies: LIT `config` object populated by LLVM test harness.

Integration role: Prevents running tests on builds without AMDGPU target support.

Risks: Hardcoded target name string; if target naming changes, tests may mis-gate.

Study notes: Very standard local capability guard.
