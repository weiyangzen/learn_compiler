# Research: sources/valgrind/VEX/priv/host_x86_defs.c

## Purpose

`host_x86_defs.c` implements the 32-bit x86 host-instruction model declared in `host_x86_defs.h` for Valgrind VEX. It provides real-register universe construction, pretty-printers, constructors for address modes, operands, and instruction nodes, register-allocation metadata, register remapping, spill/reload generation, direct reload folding, x86 machine-code emission, event-check sizing, direct-jump chaining/unchaining, and profile-counter patching.

The file is not a parser or IR selector by itself; it is the backend support layer that lets x86 instruction-selection code build abstract `X86Instr` objects, lets generic register allocation inspect and rewrite those objects, and finally emits concrete 32-bit x86 bytes into a caller-provided buffer.

## Important APIs and Data Structures

- `getRRegUniverse_X86()` builds a static `RRegUniverse` containing allocable integer registers `%ebx`, `%esi`, `%edi`, `%eax`, `%ecx`, `%edx`, fake x87 registers `%fake0` through `%fake5`, and vector registers `%xmm0` through `%xmm7`; `%esp` and `%ebp` are present but non-allocable.
- `ppHRegX86()`, `showX86CondCode()`, `showX86UnaryOp()`, `showX86AluOp()`, `showX86ShiftOp()`, `showX86FpOp()`, and `showX86SseOp()` translate internal enum/register encodings to assembly-like diagnostic strings.
- `X86AMode_IR()` and `X86AMode_IRRS()` allocate address-mode nodes for displacement-plus-register and displacement-plus-base-plus-index-scale forms. `dopyX86AMode()` duplicates these nodes, while `ppX86AMode()` formats them.
- `X86RMI_*`, `X86RI_*`, and `X86RM_*` allocate operand variants for reg/mem/imm combinations and supply pretty-printers plus private register-usage and remap helpers.
- `X86Instr_*` constructors allocate tagged `X86Instr` objects and enforce local invariants with `vassert`, such as supported access sizes, disallowed bogus conditions for conditional moves, legal SSE shuffle immediates, legal hardware capability masks, and valid `RetLoc` values.
- `getRegUsage_X86Instr()` and `mapRegs_X86Instr()` are the main register allocator integration points. They report read/write/modify uses and rewrite virtual registers to allocated real registers.
- `genSpill_X86()`, `genReload_X86()`, `genMove_X86()`, and `directReload_X86()` are allocator helper APIs for stack spills, reloads, register-register moves, and replacing selected virtual-register reads with direct spill-slot memory operands.
- `emit_X86Instr()` encodes an abstract `X86Instr` into x86 machine bytes and returns the number of bytes emitted.
- `evCheckSzB_X86()`, `chainXDirect_X86()`, `unchainXDirect_X86()`, and `patchProfInc_X86()` define fixed-size runtime patch points used by block dispatch, chaining, and profiling.

## Control Flow

Most node creation follows a simple constructor pattern: allocate with `LibVEX_Alloc_inline`, set the tag, fill the matching union member, assert constraints, and return the node. Pretty-printers and register mappers are switch dispatches over the same tags.

Register-usage flow is more semantic. `getRegUsage_X86Instr()` first initializes `HRegUsage`, then switches on `X86InstrTag`. Simple ALU moves report write-only destinations and mark reg-reg moves for coalescing; comparisons read both operands and write only flags implicitly; arithmetic destinations are usually `HRmModify`. Calls model all allocator-visible caller-saved clobbers (`%eax`, `%ecx`, `%edx`, all XMM registers), read the `regparms` argument registers, and possibly clobber `%edi` as an address temporary for three-register-parameter calls. Fixed-register instructions explicitly report implicit uses: variable shifts read `%ecx`; multiply/divide use `%eax`/`%edx`; `ACAS` uses `%eax` and `%ebx`; `DACAS` uses `%edx:%eax` and `%ecx:%ebx`; `FpStSW_AX` and `FpCmp` write `%eax`.

Emission begins in `emit_X86Instr()`, which asserts `mode64 == False` and `nbuf >= 32`, then switches on `i->tag`. It handles common encodings directly, chooses compact immediate encodings with `fits8bits()`, emits ModR/M and SIB bytes through `doAMode_*`, expands pseudo-instructions such as conditional moves into short conditional jumps around moves, and routes unsupported forms to `bad`, where it pretty-prints and panics. `done` asserts no instruction exceeded 32 bytes.

Runtime patch flow is tightly coupled with emitted byte patterns. `Xin_XDirect` emits a seven-byte patchable sequence `movl $disp_cp_chain_me_to_*EP,%edx; call *%edx`. `chainXDirect_X86()` validates that exact sequence and overwrites it with a same-length `jmp rel32; ud2`; `unchainXDirect_X86()` validates that chained form and restores the dispatch call. `Xin_ProfInc` emits a 14-byte counter-increment template with zero addresses, and `patchProfInc_X86()` validates and patches the two absolute counter addresses.

## Dependencies

The implementation includes `libvex_basictypes.h`, `libvex.h`, `libvex_trc_values.h`, `main_util.h`, `host_generic_regs.h`, and `host_x86_defs.h`. It depends on VEX allocation (`LibVEX_Alloc_inline`), diagnostics/assertions (`vex_printf`, `vassert`, `vpanic`), hardware capability constants, trace return values, register classes and remap/usage APIs (`HReg`, `HRegUsage`, `HRegRemap`, `RRegUniverse`), `RetLoc`, `IRJumpKind`, `VexArchInfo`, endian helpers, and misaligned little-endian read/write utilities.

Emission assumes 32-bit x86 code generation. Several places assert `mode64 == False`; `patchProfInc_X86()` additionally asserts `sizeof(ULong*) == 4`, so this implementation is not a 64-bit host emitter.

## Integration Points

- Instruction selection builds `X86Instr` trees through the constructor APIs and relies on the `vassert` checks to catch illegal abstract forms early.
- Generic register allocation calls `getRegUsage_X86Instr()`, `mapRegs_X86Instr()`, spill/reload/move helpers, and `directReload_X86()`.
- The final assembler calls `emit_X86Instr()` with dispatcher helper addresses for chaining, indirect exits, and assisted exits.
- The dispatch/chaining layer depends on `Xin_XDirect` patchable bytes staying byte-for-byte compatible with `chainXDirect_X86()` and `unchainXDirect_X86()`.
- Profiling depends on `Xin_ProfInc` emission and `patchProfInc_X86()` agreeing on the 14-byte placeholder layout.
- Event checking depends on `Xin_EvCheck` emission producing exactly `evCheckSzB_X86() == 8` bytes; the emitted form assumes short `%ebp`-relative address modes.
- The header-declared `iselSB_X86()` is not implemented here, but the instruction selector is the major producer of these host instruction objects.

## Risks

- `getRRegUniverse_X86()` uses static lazy initialization and comments that it is not thread-safe.
- The abstract fake x87 register file is mapped onto the x87 stack with carefully sequenced `ffree`, `fld`, `fstp`, and special cases for transcendental operations; off-by-one stack-index mistakes would be subtle and architecture-specific.
- Several pseudo-instructions have fixed byte lengths and patch contracts. Changing `Xin_XDirect`, `Xin_EvCheck`, or `Xin_ProfInc` emission without updating the patching/size functions will break runtime chaining, event checks, or profiling.
- x86 byte-register limitations require special handling for `Xin_Store` byte stores from `%esi`/`%edi` and for `Xin_Set32` destinations with encodings above 3. Changes to register allocation or allowed registers must preserve these constraints.
- `Xin_XAssisted` emission appears to reference `i->Xin.XIndir.dstGA` and `i->Xin.XIndir.amEIP` while in the `XAssisted` case. Because `XIndir` and `XAssisted` have matching initial field layout in the union, this may work by layout coincidence, but it is fragile and should be treated as a high-risk maintenance point.
- `emit_X86Instr()` asserts each emitted instruction fits in 32 bytes. Adding larger pseudo-instruction expansions requires revisiting the buffer-size contract.
- `directReload_X86()` only recognizes a narrow set of single-use patterns; unsupported patterns return `NULL` rather than being incorrect, but optimization coverage can be lower than expected.
- Memory-fence emission varies by hardware capabilities and uses fallback locked operations; capability-mask changes must preserve the semantic fence strength expected by VEX.

## Test and Build Signals

Useful build signals are successful compilation of this file with `host_x86_defs.h`, no unresolved constructor/prototype mismatches, and no assertion failures in backend initialization from `RRegUniverse__check_is_sane()`.

Runtime and backend tests should exercise integer ALU, memory addressing, variable shifts, calls with all `regparms` values, direct and indirect exits, assisted exits, byte/word stores, atomics, x87 loads/stores/arithmetic, SSE vector operations, event checks, block chaining/unchaining, and profile-counter patching. Particularly important smoke signals are successful VEX translation on 32-bit x86, stable register-allocation output around fixed registers, correct `evCheckSzB_X86()` agreement with emitted event checks, and successful patch validation in `chainXDirect_X86()`, `unchainXDirect_X86()`, and `patchProfInc_X86()`.
