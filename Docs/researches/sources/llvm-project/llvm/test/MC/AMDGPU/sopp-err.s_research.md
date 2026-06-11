# Research: sources/llvm-project/llvm/test/MC/AMDGPU/sopp-err.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/sopp-err.s`
- Purpose: Negative coverage for `SOPP` message syntax (`sendmsg`), `s_waitcnt`, `s_waitcnt_depctr`, and branch-offset validation.
- Important symbols/config: Tests message ID/operation/stream rules, GPU-specific message availability, counter name/value parsing, duplicate depctr fields, and 16-bit signed branch offset limits.
- Dependencies: AMDGPU-specific operand parsers for `sendmsg(...)`, wait-counter grammars, and depctr field encodings; multiple target families through `gfx1200`.
- Integration role: Keeps high-surface-area parser diagnostics stable for control/ordering instructions that are ABI- and scheduler-relevant.
- Risks: `sendmsg` semantics change across generations; depctr counters are especially brittle because syntax is permissive but value ranges are tiny and target-dependent.
- Study notes: This file is a map of assembler-front-end policy, especially for when a token sequence is syntactically valid but semantically unsupported.
