# Research: sources/llvm-project/llvm/lib/Target/X86/X86MachineFunctionInfo.h

Source group: `group-006627-47c5a71550c5`
Grouped report: `Docs/researches/groups/group-006627-47c5a71550c5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86MachineFunctionInfo.h`
- `Purpose:` declaration of X86-specific per-machine-function state used across frame lowering, calling convention lowering, AMX handling, WinEH, red-zone/alloca tracking, and MIR YAML.
- `Important symbols/config:` `AMXProgModelEnum`, `yaml::X86MachineFunctionInfo`, and the main `X86MachineFunctionInfo` class with many getters/setters for frame indices, stack sizes, SEH state, AMX program model, push2/pop2 padding candidates, Swift async context, preallocated call metadata, and FP/BP clobber flags.
- `Dependencies:` LLVM CodeGen core types (`MachineFunctionInfo`, `Register`, `ForwardedRegister`, MIR YAML traits), STL `set`, optional storage.
- `Integration role:` shared state container consumed by multiple X86 passes and lowering stages; e.g. AMX pre-tile config checks `AMXProgModel`, `MOVPC32r` CFA adjustment code sets `HasCFIAdjustCfa`, frame lowering likely consumes many stack-related fields.
- `Behavioral highlights:` `getCalleeSavedFrameSize()` folds in `padForPush2Pop2`; `setAMXProgModel` forbids mixing models; preallocated-call bookkeeping assigns stable IDs and side arrays during isel.
- `Risks:` many fields have implicit lifecycle/phase assumptions and almost no invariants beyond asserts. Serialization is partial, so MIR-based workflows only preserve what mapping traits expose. `RestoreBasePointerOffset` being `signed char` is a tight representation choice.
- `Study notes:` separate fields into themes when reading: frame/return state, varargs, TLS/stack args, SEH/WinEH, AMX, Swift async, preallocated calls, and call-clobber annotations.
