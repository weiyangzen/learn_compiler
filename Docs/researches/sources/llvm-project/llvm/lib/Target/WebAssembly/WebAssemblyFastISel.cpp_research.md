# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFastISel.cpp

Source group: `group-006604-e5c6a7b9916c`
Grouped report: `Docs/researches/groups/group-006604-e5c6a7b9916c_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFastISel.cpp`
- Purpose: implements the WebAssembly-specific `FastISel` backend, selecting a subset of LLVM IR directly to wasm machine instructions without going through SelectionDAG for supported cases.
- Important symbols/configuration: `WebAssemblyFastISel` owns an `Address` helper for folding base+offset+GV/frame-index addressing. Key feature gates are `Subtarget->hasAddr64()`, `hasReferenceTypes()`, `hasExceptionHandling()`, `hasSIMD128()`, and `hasSignExt()`. Generated pattern code is pulled in via `WebAssemblyGenFastISel.inc`.
- Dependencies: uses IR type/data-layout analysis, `FunctionLoweringInfo`, register creation, memory operand construction, and wasm-specific instruction classes/opcodes. It also interacts with `WebAssemblyFunctionInfo` for parameter/result signatures in `fastLowerArguments`.
- Integration role: provides a fast path for common IR patterns: argument lowering, constants/allocas, calls, select, trunc/zext/sext, integer and float compares, bitcasts, loads/stores, conditional branches, returns, and unreachable. Unsupported cases fall back to target-independent or DAG selection.
- Addressing and memory: `computeAddress` recursively folds `bitcast`, pointer/int no-ops, inbounds GEPs, allocas, and some `add`/`sub` forms into wasm load/store operands, while rejecting unsupported address spaces and negative/wrapping offsets.
- Load-folding logic: `tryToFoldLoadIntoMI` recognizes patterns such as sign/zero extension, `and` masks, shift-based sign extension, and copy-to-extend sequences, replacing them with narrower extending loads when legal; this is one of the most target-specific optimization areas in the file.
- ABI-relevant behavior: `fastLowerArguments` emits wasm `ARGUMENT_*` pseudos, rejects varargs/Swift/byval-like cases, and populates wasm param/result types in `WebAssemblyFunctionInfo`. `selectCall` distinguishes direct vs indirect calls and rejects unsupported funcref-based indirect cases in FastISel.
- Risks: type legality is narrow and many cases intentionally return false, so mismatches between fast and fallback selection can be subtle. Address folding is conservative around wrapping arithmetic and special address spaces. Load-folding patterns rely on very specific opcode shapes and single-use assumptions.
- Study notes: start with `getLegalType`, `computeAddress`, `selectCall`, `selectLoad`/`selectStore`, and `tryToFoldLoadIntoMI`. Those define most of the backend-specific policy rather than boilerplate opcode emission.
