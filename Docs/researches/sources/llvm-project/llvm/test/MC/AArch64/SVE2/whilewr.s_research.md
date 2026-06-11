# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilewr.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilewr.s`
Positive test for `whilewr` encodings with `x30` sources and all predicate element sizes. It verifies assembly bytes, objdump output, feature requirements, and `<unknown>` decoding when `-sve2` is used.

Study note: compare against `whilerw.s`; the family differs mainly by opcode bits. This is ABI/binary-tooling relevant because it fixes exact instruction bytes.
