# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZAsmPrinter.cpp

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZAsmPrinter.cpp`
Purpose: main assembly printer from `MachineInstr`/LLVM IR metadata to MC/assembly output, with substantial z/OS GOFF/XPLINK handling. Important symbols: large `emitInstruction` switch lowers pseudo/custom ops (returns, calls, ADA access, vector rewrites, traps, EXRL pooling, patchpoints, XRay sleds); `AssociatedDataAreaTable` tracks ADA slots; z/OS-specific flows emit PPA1/PPA2, IDRL, ADA sections, aliases-at-definition, GOFF ctor/dtor tables, and special constant lowering via `S_RCon/S_VCon/S_QCon`. Dependencies/integration: uses target streamer hooks, HLASM/GNU printers for formatting helpers, GOFF sections/symbols, `SystemZMCInstLower`, machine frame/subtarget info, EBCDIC conversion, and module flags for product/version/time metadata. Risks/study notes: this file is the core ABI bridge for z/OS; many behaviors depend on triple, feature bits, module flags, and GOFF section APIs, so regressions here can break linkage or runtime metadata even if instruction encoding remains correct.
