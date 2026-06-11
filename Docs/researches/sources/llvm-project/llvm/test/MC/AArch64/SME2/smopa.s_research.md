# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smopa.s

Source group: `group-006721-0c628cba9c2e`
Grouped report: `Docs/researches/groups/group-006721-0c628cba9c2e_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smopa.s`
- Purpose: positive MC regression for `smopa` encoding and disassembly.
- Key configuration: `+sme2` only; RUN lines cover encoding, disassembly, feature rejection, unknown decoding without SME2, and byte-stream round-trip.
- Coverage: `smopa za[0-3].s, p?/m, p?/m, z?.h, z?.h` across varied tile IDs, predicate pairs, and source registers, including upper-numbered Z registers.
- Dependencies/integration: validates the SME2 tile/predicate/vector operand path end-to-end through assembler and disassembler.
- Risks/study notes: only the visible `.s` tile with `.h` source-element form is covered here. The test is concise compared with the SML* files, so it is easier to maintain but less combinatorially exhaustive.
