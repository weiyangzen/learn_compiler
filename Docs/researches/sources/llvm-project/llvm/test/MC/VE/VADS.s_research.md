# Research: sources/llvm-project/llvm/test/MC/VE/VADS.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VADS.s`
Vector signed word add coverage: `vadds.w.sx`, `vadds.w.zx`, alias spellings `vadds.w`, and partial forms `pvadds.lo/up`. Role is preserving both canonical and compatibility spellings plus mask variants. Risk/study note: alias normalization is central here; several distinct spellings intentionally disassemble to one canonical form.
