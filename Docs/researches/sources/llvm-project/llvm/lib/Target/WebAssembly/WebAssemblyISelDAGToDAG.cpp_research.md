# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyISelDAGToDAG.cpp

Source group: `group-006605-f55c1d26ea01`
Grouped report: `Docs/researches/groups/group-006605-f55c1d26ea01_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyISelDAGToDAG.cpp`
- Purpose: SelectionDAG-to-MachineInstr selector for WebAssembly. It handles pre-isel frame-object hoisting, custom intrinsic/atomic/call selection, address folding, and emits target-specific machine nodes before falling back to generated pattern matching.
- Important symbols:
  - `WebAssemblyDAGToDAGISel` extends `SelectionDAGISel`; `PreprocessISelDAG` hoists unused wasm-local stack objects via `WebAssemblyFrameLowering::getLocalForStackObject`.
  - `Select` custom-lowers:
    - `ISD::ATOMIC_FENCE` to `COMPILER_FENCE` or `ATOMIC_FENCE` with wasm memory order encoding.
    - wasm TLS intrinsics to `GLOBAL_GET`.
    - `wasm_ref_test_func` into `TABLE_GET_FUNCREF` + `REF_TEST_FUNCREF` with encoded function signature.
    - EH intrinsics (`wasm_catch`, `wasm_throw`, `wasm_rethrow`).
    - `WebAssemblyISD::{CALL,RET_CALL}` into split `CALL_PARAMS`/`CALL_RESULTS` machine nodes.
  - Address selection helpers (`SelectAddrOperands*`, `SelectAtomicAddrOperands*`) fold constants, target globals, some `OR`/`ADD` forms, and attach atomic order immediates.
  - `encodeFunctionSignature` packs wasm func type metadata into a large `APInt` placeholder for later MC lowering.
- Dependencies/integration:
  - Depends on generated matcher code `WebAssemblyGenDAGISel.inc`, `WebAssemblyFrameLowering`, `WebAssemblyUtilities`, wasm binary format enums, EH info, and target symbols/tables.
  - Forms the bridge from legalized DAG nodes to machine pseudos consumed by later custom inserters / MC lowering.
- Risks:
  - Signature packing is intentionally hacky (`xor` to force `CImm` emission); this is fragile and coupled to MC lowering assumptions.
  - Address folding is disabled in PIC for some cases and relies on `NoUnsignedWrap`/known-bits reasoning; incorrect folds would change memory semantics.
  - Call lowering depends on later recombination of split call nodes.
- Study notes:
  - Atomic ordering is collapsed to wasm’s `ACQ_REL` or `SEQ_CST` encoding.
  - `SelectInlineAsmMemoryOperand` only supports simple `"m"` memory operands.
