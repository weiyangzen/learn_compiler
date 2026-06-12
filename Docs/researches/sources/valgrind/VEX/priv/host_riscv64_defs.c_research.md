# Research: sources/valgrind/VEX/priv/host_riscv64_defs.c

## Purpose

`host_riscv64_defs.c` implements the RISC-V64 host instruction support layer declared by `host_riscv64_defs.h`. It constructs tagged `RISCV64Instr` objects, pretty-prints them, describes their register usage to the generic register allocator, remaps virtual registers to real registers, emits RISC-V64 machine-code bytes, and patches generated code for direct chaining and profiling.

This file is the concrete backend bridge between instruction selection and executable host code. The selector produces `RISCV64Instr` values; this file makes those values visible to diagnostics, register allocation, code emission, and runtime patching.

## Important APIs/data structures

- `ppHRegRISCV64()` prints integer and floating-point real registers using ABI names, while delegating virtual registers to generic `ppHReg()`.
- `iregEnc()` and `fregEnc()` enforce real-register class and encoding constraints before machine-code emission.
- `showRISCV64*()` helpers map enum values to assembly mnemonics for CSRs, integer ALU ops, immediate ops, loads/stores, atomics, floating-point ops, conversions, comparisons, and load/store FP ops.
- `RISCV64Instr_*()` constructors allocate and populate one `RISCV64Instr` tagged-union value for each supported host instruction or pseudo-instruction.
- `ppRISCV64Instr()` renders each instruction, including pseudo-instructions such as `CSEL`, `FpCSEL`, `CAS`, `XDirect`, `XIndir`, `XAssisted`, `EvCheck`, and `ProfInc`.
- `getRRegUniverse_RISCV64()` defines the real-register universe. Allocatable integer registers are `x18` through `x27` and `x10` through `x17`; allocatable floating-point registers are `f0` through `f7`, `f10` through `f17`, and `f28` through `f31`. `x0`, `x2`, and `x8` are present but not allocator-owned.
- `getRegUsage_RISCV64Instr()` and `mapRegs_RISCV64Instr()` are the allocator-facing metadata and rewrite hooks.
- `genSpill_RISCV64()`, `genReload_RISCV64()`, and `genMove_RISCV64()` synthesize allocator support instructions for `HRcInt64` and `HRcFlt64`.
- `emit_RISCV64Instr()` is the hand-written assembler for all instruction tags.
- `evCheckSzB_RISCV64()`, `chainXDirect_RISCV64()`, `unchainXDirect_RISCV64()`, and `patchProfInc_RISCV64()` define fixed byte-layout contracts used by VEX runtime patching.

## Control Flow

The first section provides register printing and register-encoding helpers. Encoding helpers assert that inputs are non-virtual real registers of the expected class before returning the five-bit architectural register number.

Instruction construction is uniform: each `RISCV64Instr_*` function allocates with `LibVEX_Alloc_inline`, sets a `RISCV64in_*` tag, fills the matching union arm, and returns the instruction. Constructors do light shape validation; most exact constraints are checked later by emission.

Pretty-printing is a large switch on `i->tag`. Simple cases print one instruction. Pseudo-instruction cases print the expanded control-flow template, such as conditional branch plus moves for `CSEL`, load-reserved/store-conditional loops for `CAS`, dispatcher jumps for exits, and patch-placeholder text for profiling.

Register allocator setup starts in `getRRegUniverse_RISCV64()`. It lazily initializes a static `RRegUniverse`, appends allocatable integer registers, then allocatable FP registers, then fixed non-allocatable registers, and validates the universe. The usage and remap functions mirror the instruction tag space. Calls are special: they write all caller-saved allocator-owned registers and read only the integer and FP argument registers actually used by the call. Exit pseudo-instructions list only values needed when the block continues or exits; profiler increments intentionally expose no allocator-visible registers because they hardwire `t0` and `t1`.

Emission uses low-level format helpers: `emit_R`, `emit_I`, `emit_S`, `emit_B`, `emit_U`, `emit_CR`, `emit_CI`, and `emit_CJ`. These helpers assemble individual 16-bit compressed and 32-bit RISC-V instruction words in little-endian order. `imm64_to_ireg()` materializes arbitrary 64-bit constants recursively, while `addr48_to_ireg_EXACTLY_18B()` emits a fixed 18-byte address materialization sequence for later patching.

`emit_RISCV64Instr()` then switches over every instruction tag and emits exact bytes. Normal arithmetic/load/store/FP cases map enum variants to opcodes, funct fields, and immediate encodings. Pseudo-instructions expand into short instruction sequences: conditional select branches around moves, CAS loops over `lr`/`sc`, calls through `t0`, exits through dispatcher addresses, event checks using `host_EvC_COUNTER` and `host_EvC_FAILADDR`, and profile increments over a later-patched counter address.

Runtime patching assumes fixed templates. `chainXDirect_RISCV64()` verifies an unchained `XDirect` dispatcher-call template and rewrites it to jump to a target block. `unchainXDirect_RISCV64()` verifies the chained template and restores the dispatcher. `patchProfInc_RISCV64()` verifies the placeholder profile-counter template and patches in the real counter address.

## Dependencies

This file includes `libvex_trc_values.h`, `host_riscv64_defs.h`, and `main_util.h`. It relies on the header's instruction and register declarations plus VEX utility and allocator APIs such as `LibVEX_Alloc_inline`, `vassert`, `vpanic`, `vex_printf`, `HReg`, `HRegUsage`, `HRegRemap`, `RRegUniverse`, `RetLoc`, `IRJumpKind`, `VexInvalRange`, `VexEndness`, `addHRegUse`, `lookupHRegRemap`, and `RRegUniverse__check_is_sane`.

The emitter assumes RISC-V64 little-endian output and uses VEX scalar aliases (`UChar`, `UShort`, `UInt`, `ULong`, `Long`, `HWord`, `Bool`, `Int`) and helpers such as `vex_sx_to_64()`.

## Integration Points

Instruction selection integrates through the exported `RISCV64Instr_*` constructors and through `genMove_RISCV64()` for allocator-level move creation.

The generic register allocator integrates through `getRRegUniverse_RISCV64()`, `getRegUsage_RISCV64Instr()`, `mapRegs_RISCV64Instr()`, `genSpill_RISCV64()`, and `genReload_RISCV64()`. These functions define which registers are allocatable, how each instruction reads and writes registers, and how spills map to baseblock-relative loads/stores.

Machine-code generation integrates through `emit_RISCV64Instr()`. The caller supplies dispatcher addresses for direct chaining, indirect exits, and assisted exits; the emitter asserts required pointers when a pseudo-instruction needs them.

Runtime translation management integrates through `evCheckSzB_RISCV64()`, `chainXDirect_RISCV64()`, `unchainXDirect_RISCV64()`, and `patchProfInc_RISCV64()`. These functions return invalidation ranges so callers can flush or invalidate modified generated code.

Assisted exits integrate with VEX trace-control values by translating selected `IRJumpKind` values to `VEX_TRC_JMP_*` constants before jumping to the assisted dispatcher.

## Risks

The emitter is a manual assembler, so opcode, funct, immediate-bit, compressed-instruction, and endianness errors would directly generate bad host code.

Several pseudo-instructions depend on exact byte lengths. `XDirect` chaining requires an 18-byte address materialization plus a two-byte jump/call form; `ProfInc` requires a 28-byte template; `EvCheck` is fixed at 20 bytes. Any emitted length change must be synchronized with patching and size helpers.

The address materialization path assumes Sv39/Sv48-style 48-bit canonical addresses for patchable sequences. Hosts or dispatch addresses outside that representation would violate assertions.

Register-use metadata is correctness-critical. Calls, atomics, exits, and profiler templates use hardwired registers (`t0`, `t1`, `s0`, `sp`, `x0`) that must remain consistent with allocator visibility.

There is a notable maintenance hazard in byte comments versus assertions for chained/unchained `c.jr` and `c.jalr` bytes. The patch functions protect the actual byte patterns with assertions, but comments and replacement bytes must still be reviewed together.

Immediate ranges are heavily asserted. Selector changes that generate out-of-range offsets, shifts, or branch deltas will panic rather than spill into a fallback sequence.

The real-register universe is lazily initialized by a static flag and is not designed for concurrent first use.

## Test/Build Signals

No build or test command was run for this research item. Source-level validation signals include pervasive `vassert()` checks for mode64, real-register encoding, immediate ranges, branch displacement bounds, fixed template bytes, output buffer size, and final emitted length.

`RRegUniverse__check_is_sane()` validates the constructed register universe. `emit_RISCV64Instr()` asserts each emitted instruction sequence fits within 44 bytes. `EvCheck` cross-checks its emitted length with `evCheckSzB_RISCV64()`. Patch functions verify pre-patch byte templates before writing replacements.

Useful focused tests after changing this file would include disassembly checks for every `RISCV64in_*` emission case, register-allocation stress with spills/reloads for integer and FP registers, helper-call clobber tests, CAS and LLSC behavior tests, event-check size tests, direct-chain chain/unchain tests, profile-counter patch tests, and FP rounding/conversion checks.
