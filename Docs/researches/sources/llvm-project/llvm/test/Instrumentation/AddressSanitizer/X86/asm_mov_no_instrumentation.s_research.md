# Research: sources/llvm-project/llvm/test/Instrumentation/AddressSanitizer/X86/asm_mov_no_instrumentation.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/AddressSanitizer/X86/asm_mov_no_instrumentation.s`
Purpose: ensures inline/handwritten `mov` assembly is not instrumented with ASan runtime checks. Important symbol is `mov1b`; `CHECK-NOT` asserts no calls to `__asan_report_load1@PLT` or `__asan_report_store1@PLT` appear around the raw `movb` instructions. Dependencies/integration: `llvm-mc` output piped through `FileCheck`, X86/Linux triple, SSE2 corei7 settings. Risks/study notes: this is negative instrumentation coverage; it guards against over-instrumenting assembly blocks.
