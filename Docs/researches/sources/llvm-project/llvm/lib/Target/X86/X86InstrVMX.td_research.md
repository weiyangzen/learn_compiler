# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrVMX.td

Source group: `group-006625-4f40bb393092`
Grouped report: `Docs/researches/groups/group-006625-4f40bb393092_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrVMX.td`
- Purpose: defines Intel VMX virtualization instructions.
- Important symbols/config: EPT/VPID invalidation (`INVEPT*`, `INVVPID*` plus EVEX 64-bit forms), VM entry/exit/control ops (`VMCALL`, `VMCLEARm`, `VMLAUNCH`, `VMRESUME`, `VMXOFF`, `VMXON`), pointer ops (`VMPTRLDm`, `VMPTRSTm`), field access ops (`VMREAD*`, `VMWRITE*`), and `VMFUNC`.
- Dependencies: uses generic templates from `X86InstrUtils.td`, mode predicates, `TB/T8/PD/XS`, `EVEX`, `NoCD8`, and `WIG`.
- Integration role: adds encoding/asm metadata for VMX instructions, including 32/64-bit splits and promoted EVEX forms for some invalidation instructions. The `mayLoad`/`mayStore` annotations on VMCS memory instructions matter for aliasing and scheduling.
- Risks: several instructions have unusual operand directionality (`VMREAD` memory-destination vs register source, `VMWRITE` inverse), so operand-order bugs are plausible. Like the SVM/TDX files, most records have no semantic patterns and are intended mainly for MC/asm support.
- Study notes: the file is structurally parallel to `X86InstrSVM.td`; focus on how VMX memory forms declare side effects and on the EVEX-promoted `INVEPT64_EVEX` / `INVVPID64_EVEX` encodings.
