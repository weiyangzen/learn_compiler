# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kISelLowering.cpp

Source group: `group-006526-2b570c5f78d1`
Grouped report: `Docs/researches/groups/group-006526-2b570c5f78d1_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kISelLowering.cpp`
- Purpose: main SelectionDAG lowering implementation for the M68k backend. It defines legal/expand/custom actions, ABI lowering for calls/returns/varargs, target-specific address/TLS lowering, condition-code materialization, select/branch lowering, dynamic alloca, and late DAG combines.
- Important symbols/configuration: `M68kTargetLowering` constructor sets register classes, boolean representation (`ZeroOrNegativeOneBooleanContent`), atomic support limits, PIC/TLS behavior, and many `setOperationAction` rules. Key entry points are `LowerCall`, `LowerFormalArguments`, `LowerReturn`, `LowerOperation`, `PerformDAGCombine`, and `EmitInstrWithCustomInserter`.
- Dependencies: tightly coupled to `M68kSubtarget`, `M68kMachineFunctionInfo`, generated calling-convention helpers from `M68kGenCallingConv.inc`, `M68kInstrInfo`, and the target-specific DAG opcodes/patterns emitted by the `.td` files. Many lowering decisions explicitly branch on subtarget features like `atLeastM68020()` and ELF/PIC/TLS models.
- Integration role: this is the semantic bridge between generic LLVM IR/SelectionDAG nodes and the machine patterns in `M68kInstr*.td`. It emits target DAG nodes such as `M68kISD::CALL`, `RET`, `TC_RETURN`, `SETCC`, `CMOV`, `BTST`, `Wrapper`, `WrapperPC`, and atomic/TLS forms that TableGen patterns later select.
- Risks: tail-call support is intentionally incomplete (`canGuaranteeTCO` always `false`, multiple `FIXME`/`TODO`s), segmented-stack alloca lowering is unreachable, atomics rely on libcalls or CAS depending on subtarget, and several comments marked `???` indicate unsettled reasoning in return/sret and forwarded vararg handling. Big-endian stack-slot adjustments for small integers are manual and easy to regress.
- Study notes: read in this order for architecture flow: constructor legality setup; call/return lowering; `LowerSETCC`/`LowerSELECT`/`LowerBRCOND`; symbol/TLS lowering; custom inserter for `CMOV`; DAG-combine helpers. The BTST optimizations and CCR reuse logic explain many of the bit/control patterns in later `.td` files.
