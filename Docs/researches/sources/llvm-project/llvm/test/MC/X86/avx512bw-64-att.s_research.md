# Research: sources/llvm-project/llvm/test/MC/X86/avx512bw-64-att.s

Source group: `group-006975-fd36f03c48ac`
Grouped report: `Docs/researches/groups/group-006975-fd36f03c48ac_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512bw-64-att.s`
- Purpose: large 64-bit AT&T syntax conformance suite for AVX-512BW instructions and related mask-register operations.
- Key coverage: extensive matrix across arithmetic, comparisons, packs/unpacks, shuffles, broadcasts, permutes, moves, narrowing/widening conversions, insert/extract ops, saturating arithmetic, mask ALU ops (`kand*`, `kxor*`, `kmov*`, `ktest*`, etc.), and immediate forms.
- Important configuration: `x86_64-unknown-unknown --show-encoding`; uses many high registers and deliberate displacement limits to stress EVEX prefix, SIB, and disp8-scaling behavior.
- Notable behavior/config: tests masking and `{z}`, memory broadcast forms like `{1to16}`, high GPR/mask register moves, and a few mnemonic aliases with suffix `.s` on `vmovdqu8/16`.
- Integration role: this is a broad ABI/tooling-relevant regression bed for the X86 MC layer, covering both vector instruction encoding and mask-register instruction encoding in 64-bit mode.
- Risks/study notes: extremely brittle by design; failures can come from encoder changes, disassembler pretty-print changes, alias policy shifts, or disp8-scaling logic. Best studied as a catalog of EVEX edge cases rather than as a coherent algorithmic program.
