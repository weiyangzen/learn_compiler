# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesdimc.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesdimc.s`
Positive encoding/feature test for `aesdimc`, covering x2/x4 vector lists and `q` lane selection. It uses the same re-disassembly pattern as other SVE2p1 files and depends on `+sve-aes2,+sve2p1` or `+ssve-aes`.

Integration role: exact-byte regression coverage for inverse mix-columns AES instructions in the MC layer. Study note: compare opcodes with `aesd.s` to see the family relationship.
