# Research: sources/llvm-project/llvm/test/MC/SystemZ/word.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/word.s`
Verifies that `.word` on SystemZ emits a 2-byte datum in an alloc+write section, using `llvm-readobj -S --sd` to inspect section metadata and bytes `ABCD`. Integration role is target-specific data-directive width validation. Risk/study note: this is a quiet ABI/data-layout check; it matters because `.word` is not universally 4 bytes across MC targets.
