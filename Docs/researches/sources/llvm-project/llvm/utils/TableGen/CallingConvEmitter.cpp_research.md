# Research: sources/llvm-project/llvm/utils/TableGen/CallingConvEmitter.cpp

Source group: `group-007275-3adde85a161a`
Grouped report: `Docs/researches/groups/group-007275-3adde85a161a_research.md`

## `sources/llvm-project/llvm/utils/TableGen/CallingConvEmitter.cpp`
- Purpose: TableGen backend `gen-callingconv` that generates calling-convention assignment functions and auxiliary argument-register lists from `CallingConv` records.
- Important symbols: `CallingConvEmitter::run`, `emitCallingConv`, `emitAction`, `emitArgRegisterLists`, `getQualifiedRegisterName`, and helper `emitCCHeader`. State includes `AssignedRegsMap`, `AssignedSwiftRegsMap`, `DelegateToMap`, `CurrentAction`, `SwiftAction`, and a `Counter` for unique temporary names.
- Configuration/logic: The emitter first declares prototypes for non-custom CCs, then emits bodies, then optionally emits register-list data behind an `#else` paired with `!defined(GET_CC_REGISTER_LISTS)`. `SwiftAction` is inferred from superclass names beginning with `CCIfSwift`.
- Dependencies: Consumes `CallingConv`/action records via `Record` APIs, register metadata via `CodeGenTarget` and `CodeGenRegisters`, and generated C++ APIs such as `CCState::AllocateReg`, `AllocateStack`, `HandleByVal`, and `CCValAssign::*`.
- Integration role: Converts declarative calling-convention DSL actions into target-specific C++ lowering logic, including delegation across CCs and exported arrays like `<CCName>_ArgRegs` and `<CCName>_Swift_ArgRegs`.
- Risks: Action dispatch is stringly/class-name driven; unknown subclasses hit `PrintFatalError`. `CCAssignToRegWithShadow` enforces equal shadow-list length and fails hard otherwise. Delegation merging in `emitArgRegisterLists` is iterative and assumes reducible dependency structure; unresolved cycles or unexpected graph shapes would leave incomplete register propagation.
- Study notes: `emitAction` covers predicate wrappers (`CCIfType`, `CCIf`), register/stack assignment, promotion/bitcast/truncation/pass-indirect, byval handling, delegation, and custom hooks. Register names can come from either `DefInit` or `StringInit`, with string operands validated against known registers.
