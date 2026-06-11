# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/eh-frame-return-address-reg.s

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/eh-frame-return-address-reg.s`
Purpose: checks `.eh_frame` version-1 CIE decoding, specifically that the return address register is read as a raw ubyte (`0xF0` -> `240`) rather than ULEB128. Key symbols are the hand-written CIE/FDE in `.eh_frame` and `_start` as the referenced code range. Dependencies are `llvm-mc`, `llvm-dwarfdump -v`, and Linux/x86_64 unwind parsing; integration role is frame-dump compatibility with older DWARF/eh-frame rules. Risk: tightly coupled to exact printer formatting and to the distinction between version-1 and later encodings.
