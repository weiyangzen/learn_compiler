# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyTargetMachine.h

Source group: `group-006608-b4ab72ad5a49`
Grouped report: `Docs/researches/groups/group-006608-b4ab72ad5a49_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyTargetMachine.h`
Purpose: declares the WebAssembly `TargetMachine` subclass and exported EH/SjLj option globals.

Important symbols/configuration:
- Namespace `WebAssembly` extern `cl::opt<bool>` declarations for EH/SjLj mode flags
- `WebAssemblyTargetMachine` members:
  - `TLOF`
  - `SubtargetMap`
  - `UsesMultivalueABI`
- Overrides for pass config, subtarget selection, `MachineFunctionInfo`, TTI, MIR YAML conversion/parsing, and `usesPhysRegsForValues()`

Dependencies:
- Includes `WebAssemblySubtarget.h` and `CodeGenTargetMachineImpl`

Integration role:
- Public façade consumed by LLVM target registry and backend clients.
- Caches subtargets by `CPU + FS` key and exposes ABI policy (`usesMultivalueABI()`).

Risks:
- `SubtargetMap` key is plain string concatenation of `CPU + FS`; it works because both values are controlled strings, but delimiters are absent.
- `UsesMultivalueABI` is determined from MC ABI name string equality with `"experimental-mv"`; ABI policy is stringly typed here.

Study notes:
- The header shows the backend’s externally visible hooks; most behavior is implemented in the `.cpp`.
- `usesPhysRegsForValues() == false` is a strong design statement about wasm’s register/value model.
