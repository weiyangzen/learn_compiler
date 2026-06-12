# Research: sources/valgrind/VEX/priv/host_amd64_defs.c

## Purpose

`host_amd64_defs.c` implements the private AMD64 host instruction model declared by `host_amd64_defs.h`. It is the AMD64 back-end support layer that constructs host operands and instructions, prints them for diagnostics, describes their register usage to the generic register allocator, rewrites virtual registers to allocated real registers, emits machine code bytes, and patches generated code for block chaining and profiling.

The file is intentionally low level. Most exported constructors allocate small VEX-owned objects and assert shape constraints, while the larger switch statements define the actual ABI between instruction selection, register allocation, the emitter, and runtime patching.

## Important APIs/data structures

- `getRRegUniverse_AMD64()` lazily builds the AMD64 real-register universe. Allocatable integer registers are `R12`, `R13`, `R14`, `R15`, `RBX`, `RSI`, `RDI`, `R8`, `R9`, and `R10`; allocatable vector registers are `XMM3` through `XMM12`. `RAX`, `RCX`, `RDX`, `RSP`, `RBP`, `R11`, `XMM0`, and `XMM1` are present but not allocator-owned.
- `ppHRegAMD64()` and the private `ppHRegAMD64_lo32()` print real and virtual registers in 64-bit or low-32-bit form.
- `showAMD64CondCode()`, `showAMD64UnaryOp()`, `showAMD64AluOp()`, `showAMD64ShiftOp()`, `showA87FpOp()`, and `showAMD64SseOp()` translate enum values to assembly-like mnemonics.
- `AMD64AMode_IR()` and `AMD64AMode_IRRS()` construct memory addressing forms. Their private helpers print, register-account, remap, and encode base/index/scale/displacement forms.
- `AMD64RMI_*`, `AMD64RI_*`, and `AMD64RM_*` construct operand wrappers for reg/mem/imm combinations. Their private helpers keep source-only operands distinct from destination-capable operands.
- `AMD64Instr_*` constructors allocate `AMD64Instr` objects, assign the corresponding `Ain_*` tag, populate union fields, and assert constraints such as valid shift sizes, conditional-store sizes, non-`Acc_ALWAYS` conditional moves, x87 stack counts, and supported SSE load/store widths.
- `ppAMD64Instr()` prints a textual rendering of each instruction variant.
- `getRegUsage_AMD64Instr()` tells the allocator which registers an instruction reads, writes, or modifies, and marks move instructions for coalescing.
- `mapRegs_AMD64Instr()` applies an `HRegRemap` to every remappable register embedded in an instruction.
- `genSpill_AMD64()`, `genReload_AMD64()`, `genMove_AMD64()`, and `directReload_AMD64()` provide allocator-specific spill, reload, move, and direct-reload transformations.
- `emit_AMD64Instr()` is the hand-written assembler. It writes one `AMD64Instr` into a caller-provided byte buffer and returns the byte count.
- `evCheckSzB_AMD64()`, `chainXDirect_AMD64()`, `unchainXDirect_AMD64()`, and `patchProfInc_AMD64()` define fixed-size runtime patching contracts for event checks, direct block chaining, unchaining, and profile counters.

## Control flow

Initialization starts in `getRRegUniverse_AMD64()`. The first call initializes a static `RRegUniverse`, appends allocatable registers first, appends non-allocatable fixed registers afterward, checks sanity, and caches the result. Later calls return the same static object.

Operand construction is straightforward: constructors allocate with `LibVEX_Alloc_inline`, set a tag, fill the union payload, and assert representation invariants. The associated helper functions switch on the tag to print operands, add register usage, remap embedded registers, or emit ModRM/SIB bytes.

Instruction construction follows the same tagged-union pattern. The constructor layer does limited validation, but most behavioral meaning is established later by the printer, allocator metadata, and emitter. `ppAMD64Instr()` is a large switch over `i->tag`; each case prints an assembly-like form that mirrors the emitter's intended output, including pseudo-instructions such as `XDirect`, `XIndir`, `XAssisted`, `EvCheck`, and `ProfInc`.

`getRegUsage_AMD64Instr()` is the allocator-facing control-flow hub. It initializes an `HRegUsage`, then switches on the instruction tag. Normal ALU instructions distinguish moves, compares, and modifying operations. Calls list caller-saved clobbers, parameter-register reads based on `regparms`, and the fixed `R11` temporary. Multiplication, division, `ACAS`, and `DACAS` account for hardwired ISA registers such as `RAX`, `RDX`, `RBX`, and `RCX`. Conditional loads and vector conditional loads mark destinations as modified because the old value survives when the condition is false.

`mapRegs_AMD64Instr()` mirrors the register-usage switch and rewrites every allocator-managed operand through `lookupHRegRemap`. Fixed ABI scratch registers used by calls, exits, profiling, atomic instructions, and stack/base pointers are not remapped.

Spill and reload generation selects `movq`-style integer memory operations for `HRcInt64` and 16-byte SSE load/store operations for `HRcVec128`, always relative to `RBP`. `directReload_AMD64()` recognizes selected instructions that can consume a spilled value directly from its stack slot instead of forcing a separate reload.

Machine-code emission starts with encoding helpers for register numbers, ModRM/SIB bytes, REX bits, immediates, and address modes. `emit_AMD64Instr()` then switches on `Ain_*` tags and emits exact byte sequences. It includes specialized encodings for small immediates, 32-bit zero-extension forms, x87 operations, SSE/SSE2/SSSE3/F16C/FMA operations, atomic compare-and-swap, event checks, and transfer pseudo-instructions. Unsupported forms fall through to `bad`, print the instruction, and panic.

Runtime patching depends on byte-level layouts emitted by `emit_AMD64Instr()`. `Ain_XDirect` emits a 13-byte patchable sequence that initially calls a chain-me dispatcher through `R11`; `chainXDirect_AMD64()` rewrites that range to a direct jump or long indirect jump, and `unchainXDirect_AMD64()` restores the dispatcher call. `Ain_ProfInc` emits a 13-byte `movabsq $0,%r11; incq (%r11)` skeleton, and `patchProfInc_AMD64()` fills the 64-bit counter address into the immediate field.

## Dependencies

This file includes only VEX-private headers visible at the top of the source: `libvex_basictypes.h`, `libvex.h`, `libvex_trc_values.h`, `main_util.h`, `host_generic_regs.h`, and `host_amd64_defs.h`.

Important dependent APIs and types include `HReg`, `HRegUsage`, `HRegRemap`, `RRegUniverse`, `HInstr`, `VexArchInfo`, `RetLoc`, `IRJumpKind`, `VexEndness`, `VexInvalRange`, and basic VEX scalar aliases such as `UInt`, `ULong`, `Addr`, `Addr64`, `Bool`, and `UChar`.

The implementation relies heavily on VEX utility functions and macros: `LibVEX_Alloc_inline`, `vassert`, `vpanic`, `vex_printf`, `toUChar`, `toUInt`, `toBool`, `LIKELY`, `sameHReg`, `hregClass`, `hregEncoding`, `hregIsVirtual`, `mkHReg`, `lookupHRegRemap`, `addHRegUse`, `initHRegUsage`, `RRegUniverse__init`, `RRegUniverse__check_is_sane`, and misaligned little-endian read/write helpers.

## Integration points

Instruction selection integrates through the exported `AMD64Instr_*`, operand, and amode constructors. The selector builds these host instructions, and later pipeline stages rely on their tags and fields having the invariants asserted by the constructors.

The generic register allocator integrates through `getRRegUniverse_AMD64()`, `getRegUsage_AMD64Instr()`, `mapRegs_AMD64Instr()`, `genSpill_AMD64()`, `genReload_AMD64()`, `genMove_AMD64()`, and `directReload_AMD64()`. These functions define which real registers are allocatable, which instructions are coalescable moves, and how virtual registers are lowered to real registers.

The machine-code generation path integrates through `emit_AMD64Instr()`. The caller supplies dispatcher addresses for direct chaining, indirect exits, and assisted exits; the emitter asserts that required dispatcher pointers are present for pseudo-instructions that can reach them.

The runtime code patching layer integrates through `chainXDirect_AMD64()`, `unchainXDirect_AMD64()`, and `patchProfInc_AMD64()`. These functions assume the exact byte sequences emitted for `Ain_XDirect` and `Ain_ProfInc`, return a `VexInvalRange`, and only support little-endian hosts.

`Ain_XAssisted` integrates AMD64 host exits with VEX trace-control values by translating selected `IRJumpKind` values to `VEX_TRC_JMP_*` constants before jumping to the assisted dispatcher.

## Risks

The main risk is byte-encoding correctness. `emit_AMD64Instr()` is a manual assembler, so REX bits, ModRM/SIB fields, operand-size overrides, sign extension, implicit zero extension, and fixed-register operands must all be correct for every supported instruction form.

Register-usage metadata is correctness-critical. If a register is marked read instead of modified, omitted from call clobbers, or remapped when it should remain fixed, the allocator can silently generate corrupted code.

Patchable-code lengths are brittle. `Ain_XDirect`, `Ain_EvCheck`, and `Ain_ProfInc` have hardcoded sizes and comments warning that emission and patching must stay coordinated. Changing instruction lengths without updating patch code or `evCheckSzB_AMD64()` will break chaining, unchaining, event checks, or profiling.

Several emitted forms are intentionally unsupported and reach `goto bad`, including some memory divide cases, selected accumulator immediate forms, some SSE compare widths, and disabled AVX load/store paths. New instruction-selection cases must either avoid these forms or add emitter support.

Address-mode encoding has AMD64 corner cases for `RSP`, `RBP`, `R12`, `R13`, index `RSP`, short displacements, and scale-index-base encoding. The file asserts many of these cases, but missed test coverage can still leave uncommon encodings unimplemented.

Atomic instructions rely on fixed ISA registers and allocator metadata matching that fixed-register contract. `ACAS` and `DACAS` are especially sensitive because expected and replacement values live in hardwired `RAX/RDX/RBX/RCX` combinations.

The real-register universe initialization is explicitly not thread-safe, so concurrent first use would be risky if this path were ever called in parallel.

## Test/build signals

No build or test suite was run for this research report. The source itself provides several validation signals:

- Constructor-level `vassert` checks reject invalid operand sizes, invalid shifts, impossible conditional forms, and unsupported return-location shapes.
- `RRegUniverse__check_is_sane()` validates the initialized AMD64 register universe.
- `emit_AMD64Instr()` asserts a minimum 64-byte output buffer, asserts the final emitted instruction length is no more than 64 bytes, and panics after printing the instruction for unsupported encodings.
- `Ain_EvCheck` asserts exact byte lengths and cross-checks `evCheckSzB_AMD64() == 8`.
- Chaining and profiling patch functions assert little-endian mode and verify the expected pre-patch byte pattern before modifying generated code.

Useful focused verification after changing this file would include disassembly checks for each `Ain_*` emission case, allocator stress tests that force spills and rematerialized direct reloads, block chaining/unchaining tests that exercise both short and long jump patch forms, event-check size tests, profile-counter patch tests, and instruction tests for x87, SSE, F16C, FMA, atomics, conditional loads/stores, calls with return-location fixups, and assisted exits.
