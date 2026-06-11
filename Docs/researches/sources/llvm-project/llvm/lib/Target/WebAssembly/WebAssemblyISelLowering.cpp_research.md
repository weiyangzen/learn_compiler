# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyISelLowering.cpp

Source group: `group-006605-f55c1d26ea01`
Grouped report: `Docs/researches/groups/group-006605-f55c1d26ea01_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyISelLowering.cpp`
- Purpose: main WebAssembly `TargetLowering` implementation. It defines legal/custom/expand actions, calling convention lowering, frame/global/TLS/intrinsic lowering, custom inserters, and a substantial set of DAG combines for SIMD, atomics, bulk memory, wide arithmetic, and wasm-specific address spaces.
- Important symbols/configuration:
  - Constructor configures register classes, pointer type behavior, legal/custom actions for loads/stores/globals/TLS/varargs/frame indices/calls/vectors/atomics/bulk-memory-adjacent ops, and target DAG combines.
  - Calling/return lowering:
    - `LowerCall` enforces supported calling conventions, tail-call restrictions, byval/vararg buffer handling, Swift ABI filler args, funcref call table setup, and emits `WebAssemblyISD::CALL`/`RET_CALL`.
    - `LowerFormalArguments` models incoming args as `WebAssemblyISD::ARGUMENT`, populates `WebAssemblyFunctionInfo`, and handles caller-provided vararg buffer pointers.
    - `LowerReturn` emits `WebAssemblyISD::RETURN`.
  - Memory/address-space lowering:
    - `LowerLoad` / `LowerStore` convert wasm var-address-space accesses either to `GLOBAL_GET/SET` or `LOCAL_GET/SET`, using `WebAssemblyFrameLowering::getLocalForStackObject`.
    - `LowerGlobalAddress`, `LowerGlobalTLSAddress`, `LowerExternalSymbol`, `LowerJumpTable`, `LowerBR_JT`, `LowerVASTART`, `LowerFRAMEADDR`, `LowerRETURNADDR` specialize ABI/symbol handling.
  - Custom inserters:
    - `LowerFPToInt`, `LowerMemcpy`, `LowerMemset`, `LowerCallResults` expand pseudos into CFG diamonds/triangles or final call instructions.
  - SIMD/wide-arithmetic helpers:
    - `Replace128Op`, `LowerMUL_LOHI`, `LowerUADDO`, `LowerBUILD_VECTOR`, `LowerVECTOR_SHUFFLE`, `LowerShift`, `LowerEXTEND_VECTOR_INREG`, and many DAG-combine helpers optimize toward wasm SIMD/wide instructions.
- Dependencies/integration:
  - Deeply tied to `WebAssemblySubtarget`, `WebAssemblyMachineFunctionInfo`, wasm intrinsics, target opcodes/nodes, SelectionDAG, MachineFrameInfo, and later MC lowering/custom inserter stages.
  - Central backend policy point: instruction selection, ABI lowering, symbol addressing, and vector canonicalization all funnel through here.
- Risks:
  - This file encodes many proposal-gated feature interactions (`SIMD128`, `FP16`, `RelaxedSIMD`, `WideArithmetic`, `ReferenceTypes`, `BulkMemory`, `TailCall`, `ExceptionHandling`); regressions can be highly feature-specific.
  - Several transforms create/reshape CFG during custom insertion; PHI/successor correctness is critical.
  - Many combines depend on precise vector shapes and legalization phase ordering; comments explicitly call out infinite-loop and type-legalizer crash hazards.
  - Some functionality intentionally hard-fails (`computed gotos`, `clear_cache`, unsupported calling-convention features).
- Study notes:
  - Wasm-specific address spaces are first-class: globals and promotable allocas bypass linear memory entirely.
  - Bulk memory pseudos are lowered to safe CFGs to preserve C `memcpy`/`memset` semantics around zero-length out-of-bounds cases.
  - Funcref indirect calls are implemented via a special table slot and then cleared to avoid hidden GC roots.
