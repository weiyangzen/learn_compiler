# Research: sources/llvm-project/llvm/lib/Target/X86/X86AsmPrinter.h

Source group: `group-006613-8a1dfdfa3855`
Grouped report: `Docs/researches/groups/group-006613-8a1dfdfa3855_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86AsmPrinter.h`
- Purpose: declaration of `X86AsmPrinter`, its helper state, and new-PM wrapper passes.
- Important symbols: fields for `Subtarget`, `FaultMaps`, `CodeEmitter`, FPO/import-call flags, `ImportCallKind`, `SectionToImportedFunctionCalls`, nested `StackMapShadowTracker`, and lowering/printing method declarations.
- Dependencies/config: depends on generic `AsmPrinter`, `FaultMaps`, `StackMaps`, and pass-builder APIs; forward-declares MC and X86 types to keep the interface boundary manageable.
- Integration role: defines the public/private contract for the large emission implementation in `X86AsmPrinter.cpp`, including extension points like `emitKCFITypeId`, inline asm printers, and format-specific stub emission.
- Risks/study notes: the private state shows which concerns the printer owns: stackmap shadow accounting, Windows FPO selection, import-call optimization bookkeeping, and weak Swift async flags. It is a useful map before reading the `.cpp` because many behaviors are stateful rather than purely local.
