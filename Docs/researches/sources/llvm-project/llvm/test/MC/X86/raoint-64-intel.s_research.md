# Research: sources/llvm-project/llvm/test/MC/X86/raoint-64-intel.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/raoint-64-intel.s`
Purpose: Intel-syntax equivalent of the mixed-mode RAO-INT test, covering `qword ptr` and `dword ptr` memory ops in long mode. Important symbols mirror the AT&T file, including 32-bit-address operands like `[esp + 8*esi + ...]`. Integration role: long-mode Intel parser/printer parity; risk is address-size override mishandling in Intel syntax.
