# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVAtomicOps.td

## Purpose
This TableGen file defines SPIR-V dialect atomic operations corresponding to the atomic instruction section of the SPIR-V specification. It models atomic read-modify-write, compare-exchange, load/store, exchange, and extension vendor atomic floating add operations.

## Important APIs/Data Structures
`PointeeTypeMatchTrait` is a reusable `TypesMatchWith` trait that ties an operand or result type to the pointee type of a SPIR-V pointer. `SPIRV_AtomicUpdateOp` defines update operations without an explicit value, while `SPIRV_AtomicUpdateWithValueOp` defines update operations that take a value. Operation definitions include `AtomicAnd`, `AtomicCompareExchange`, `AtomicCompareExchangeWeak`, `AtomicLoad`, `AtomicStore`, `AtomicExchange`, `EXT.AtomicFAdd`, `AtomicIAdd`, `AtomicIDecrement`, `AtomicIIncrement`, `AtomicISub`, `AtomicOr`, `AtomicSMax`, `AtomicSMin`, `AtomicUMax`, `AtomicUMin`, and `AtomicXor`.

## Control Flow
The file is declarative. Generated verifiers enforce pointer pointee matching through traits and type constraints. Each operation's textual assembly starts with memory scope and memory semantics attributes before operands and pointer type. Several ops set `hasVerifier = 0`, indicating no extra custom verifier beyond generated constraints. `AtomicCompareExchangeWeak` and `EXT.AtomicFAdd` provide explicit availability constraints.

## Dependencies
The file includes `SPIRVBase.td` and side-effect interfaces. It depends on SPIR-V type constraints such as `SPIRV_AnyPtr`, `SPIRV_Integer`, `SPIRV_Numerical`, and `SPIRV_Float`, attribute constraints such as `SPIRV_ScopeAttr` and `SPIRV_MemorySemanticsAttr`, and availability definitions for versions, extensions, and capabilities.

## Integration Points
Generated atomic op classes feed the SPIR-V dialect operation set, binary serialization, documentation, and availability interfaces. Memory scope and memory semantics attributes are shared with barrier operations. Lowering pipelines that translate memory operations to SPIR-V atomics rely on the pointer/pointee matching traits to reject invalid IR early.

## Risks
Atomic semantics are sensitive to memory scope and memory ordering. Compare-exchange has separate equal and unequal semantics, where unequal semantics have restrictions described in the source comments; if those are not enforced elsewhere, invalid programs may pass. Extension operations require exact extension/capability gating. Pointer pointee matching only checks type shape and does not by itself validate all SPIR-V memory model constraints.

## Test/Build Signals
Build signals include generated op classes and availability/serialization output for standard and extension atomic ops. Tests should cover parser/printer formats, type mismatch diagnostics between pointer pointee/value/result/comparator, availability checks for deprecated weak compare-exchange and `SPV_EXT_shader_atomic_float_add`, and serialization round trips for memory scope and semantics operands.
