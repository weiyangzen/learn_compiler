# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umlsl.s

Source group: `group-006724-b9b4b3a92af9`
Grouped report: `Docs/researches/groups/group-006724-b9b4b3a92af9_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlsl.s`
- Purpose: exhaustive positive MC test for SME2 `umlsl`, the unsigned multiply-subtract long forms accumulating into `za.s`.
- Configuration: same harness pattern as `umlal.s`: assembly, feature-gating failure, objdump round-trip, unknown decoding without SME2, and encode→disassemble verification.
- Important checks: exact bytes plus canonical mnemonics for plain vector-vector, indexed-lane, `vgx2`, `vgx4`, grouped-list, and dual-grouped-list forms; aliases using range syntax are normalized in output.
- Dependencies/integration: depends on `llvm-mc`, `llvm-objdump`, `FileCheck`, and `sed`; it validates encoding tables and printer/parser agreement for the subtract variant.
- Integration role: mirrors `umlal.s` closely, so together they assert that add/subtract opcode differences survive assembly and disassembly while sharing operand-shape coverage.
- Risks: because the file is mostly a mnemonic/opcode variant of `umlal.s`, copy/paste drift is a real maintenance hazard; failures may be noisy because many cases exercise the same matcher path.
- Study notes: the key value is differential coverage versus `umlal`: same operand families, different opcode bits and printed mnemonic, making it useful for spotting accidental aliasing between accumulate and subtract encodings.
