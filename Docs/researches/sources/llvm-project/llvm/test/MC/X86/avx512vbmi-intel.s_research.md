# Research: sources/llvm-project/llvm/test/MC/X86/avx512vbmi-intel.s

Source group: `group-006980-f5007c6d9c99`
Grouped report: `Docs/researches/groups/group-006980-f5007c6d9c99_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vbmi-intel.s`
This is the Intel-syntax counterpart to the previous VBMI test, using `-x86-asm-syntax=intel -output-asm-variant=1`. It covers the same instruction families and most of the same operand classes, but the value here is syntax-path coverage: destination-first Intel spellings, Intel memory qualifiers (`xmmword ptr`, `ymmword ptr`, `zmmword ptr`, `qword ptr`), and Intel-form broadcasts like `qword ptr [rcx]{1to2}`. Its integration role is to ensure the MC parser/printer agrees across syntax modes while still producing the same EVEX bytes. Risks: semantic duplication with the AT&T file is intentional, but maintenance burden is high because both syntax paths must stay aligned. Study note: compare it side by side with `avx512vbmi-att.s` when tracing how LLVM normalizes the same encoding across assembler syntaxes.
