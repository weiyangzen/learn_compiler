# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/IR/BasicPtxBuilderInterface.cpp

## Purpose
`BasicPtxBuilderInterface.cpp` implements the support code behind the NVVM basic PTX builder interface. Its job is to lower interface-bearing NVVM operations into `LLVM::InlineAsmOp` operations with correct PTX text, register constraints, operand ordering, predicate handling, and result replacement behavior.

## Important APIs/data structures
- `PtxBuilder::insertValue()` records one operand/result with a `PTXRegisterMod` of `Read`, `Write`, or `ReadWrite`, appending register constraints and building the inline asm operand list.
- `PtxBuilder::build()` constructs the final `LLVM::InlineAsmOp`.
- `PtxBuilder::buildAndReplaceOp()` replaces or erases the source interface op after building the inline asm.
- `getRegisterType(Type/Value, Location)` maps MLIR/LLVM scalar, pointer, and packed vector types to PTX inline assembly constraints.
- `packResultTypes()` decides whether inline asm results should be a single scalar or a literal LLVM struct.
- `countPlaceholderNumbers()` and `rewriteAsmPlaceholders()` convert `{ $rwN }`, `{ $wN }`, and `{ $rN }`-style interface placeholders into compact inline-asm operand numbers.
- `canonicalizeRegisterConstraints()` rewrites read-write `+X` constraints to output `=X` constraints plus tied operand indices.

## Control Flow
The builder first receives values through `insertValue()`. For scalar values it appends the value and the deduced register class directly; for LLVM structs it may extract elements for read/read-write operands, or preserve the aggregate for write-only results. Read-write operands are initially tracked with `+` constraints because the interface models a single logical value that is both input and output.

`build()` computes result types, strips the trailing constraint comma, canonicalizes read-write constraints, optionally rewrites PTX placeholders for automatic register mapping, prepends a predicate guard when requested, replaces TableGen-friendly `%` placeholders with `$`, and creates `LLVM::InlineAsmOp` with dialect `AD_ATT`.

`buildAndReplaceOp()` then handles replacement cases: no result erases the wrapper; manual mapping returns the inline asm results directly; simple single-result cases replace the source op or update the read-write operand's external uses; multi-result cases unpack a struct result with `LLVM::ExtractValueOp` and distribute the pieces to declared results and/or read-write operands.

## Dependencies
- Depends on `BasicPtxBuilderInterface.h` and generated `BasicPtxBuilderInterface.cpp.inc` for the interface surface.
- Emits LLVM dialect ops: `LLVM::InlineAsmOp`, `LLVM::ExtractValueOp`, and uses `LLVM::LLVMStructType`, `LLVM::LLVMPointerType`, and `LLVM::ConstantOp`.
- Uses MLIR rewrite infrastructure through `PatternRewriter`.
- Uses LLVM utilities including `Regex`, `StringExtras`, `formatv`, and debug logging.
- Encodes the NVPTX shared-memory address-space convention with `kSharedMemorySpace = 3`.

## Integration Points
- Used by NVVM-to-LLVM lowering paths that implement NVVM operations as inline PTX.
- The register constraint strings must match LLVM inline assembly rules and NVIDIA PTX constraint semantics.
- Placeholder rewriting is the bridge between TableGen-authored PTX templates and `LLVM::InlineAsmOp` operand numbering.
- Result packing must align with how MLIR represents multiple LLVM inline asm outputs: multiple logical values are represented as fields of a single LLVM struct.

## Risks
- Register class deduction is intentionally narrow; unsupported types emit diagnostics that require upstream bitcasts.
- Read-write operand canonicalization is delicate because tied constraint indices must stay synchronized with operand ordering.
- Predicate handling assumes the predicate constraint is the last non-tied constraint after canonicalization.
- Struct and multi-result paths rely on unpacking order matching `packResultTypes()`, so changes to operand ordering can silently miswire outputs.
- Automatic placeholder rewriting sorts placeholder numbers by read-write, write-only, and read-only groups; PTX templates must follow that contract.

## Test/build signals
- Build coverage requires generated interface code and LLVM dialect op definitions to be available.
- Useful runtime tests are MLIR lowering tests that check emitted `llvm.inline_asm` strings, constraints, predicates, read-write tied operands, and struct unpacking.
- Edge cases worth covering include shared-memory pointers, packed f16/f8/f4 vectors, multi-result ops, RW-only ops, mixed RW plus declared results, and manual register mapping.
