# Research: sources/llvm-project/llvm/test/MC/MachO/x86_64-reloc-arithmetic.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/x86_64-reloc-arithmetic.s`
Purpose: checks arithmetic aliasing of a code label and relocation against the derived symbol. Important symbols/configuration: `_bar = _foo + 2`, `leaq _bar(%rip), %rcx`, one `X86_64_RELOC_SIGNED`, and `_bar` emitted as a section symbol with value `0x102` and flag `0x200`. Integration role: covers section-relative arithmetic on x86_64 Mach-O; risk is collapsing `_bar` back to `_foo` or misencoding the signed relocation.
