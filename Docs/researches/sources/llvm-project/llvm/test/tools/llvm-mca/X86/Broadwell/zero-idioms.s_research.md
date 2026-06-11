# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/zero-idioms.s

Source group: `group-007098-c0768afe06f9`
Grouped report: `Docs/researches/groups/group-007098-c0768afe06f9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/zero-idioms.s`
Purpose: verifies Broadwell zero-idiom recognition and its effect on latency, register mapping, resources, and timeline behavior.

Important configuration/symbols:
- `RUN: llvm-mca ... -timeline -register-file-stats -iterations=1`
- Header comment states the expected non-zero-idiom exceptions on BDW:
- 16/8-bit GPRs
- MMX
- `ANDN` variants
- Tests compare self-destructive forms across scalar, SSE, AVX, and AVX2-style encodings: `sub/xor`, `pcmpgt*`, `psub*`, `andn*`/`pandn`, `xor*`/`pxor`.

Dependencies/integration:
- Depends on Broadwell renamer/zero-idiom logic inside MCA, plus timeline and register-file-stat output.
- Integrates as a semantic test, not just a port/uOp test: it checks zero latency, mapping reduction, and retired timeline shape.

Risks:
- This file encodes subtle microarchitectural policy; regressions may come from rename logic, dependency breaking, or register-file accounting rather than scheduler changes.
- Some “same operand” forms only zero on XMM/YMM, not MMX or `ANDN`; easy area for accidental overgeneralization.

Study notes:
- Recognized zero idioms have latency `0` and no resource pressure in the per-instruction breakdown.
- MMX self-ops (`pcmpgt*`, `psub*`, `pxor`) do not get rename-based zeroing on BDW and still occupy execution resources.
- `ANDN`/`VANDNP*` self-forms are explicitly not treated as zero idioms here.
- Register-file stats show reduced mappings (`24` total, max `14`), confirming dependency-breaking behavior is part of the test intent.
