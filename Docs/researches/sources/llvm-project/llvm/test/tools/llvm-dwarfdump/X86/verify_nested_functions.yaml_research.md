# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_nested_functions.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_nested_functions.yaml`
Purpose: positive test that nested subprogram DIEs with adjacent ranges verify successfully. The CU spans `0x1000-0x2000`, `main` spans `0x1000-0x1500`, and child `nested` spans `0x1500-0x2000`; integration is containment/overlap logic for nested functions, and the study note is that touching at the boundary is treated as valid non-overlap.
