# Research: sources/valgrind/VEX/priv/host_arm64_defs.c

## Purpose

`host_arm64_defs.c` is the ARM64 host backend definition and emission file for VEX. It defines the concrete ARM64 host register universe, constructors for backend instruction and operand nodes, pretty-printers for diagnostics, register-allocation support hooks, spill/reload/move generation, and final machine-code emission for ARM64 host instructions.

The file sits at the point where VEX's architecture-neutral instruction selection has already chosen ARM64-specific `ARM64Instr` forms. Its job is to make those forms usable by later backend phases: register allocation can query and remap operands, the emitter can turn each instruction tag into one or more 32-bit AArch64 encodings, and Valgrind's dispatcher can later patch special sequences for chaining and profiling.

## Important APIs and Data Structures

The central data structures are the ARM64 backend node types declared elsewhere and populated here:

`RRegUniverse` is initialized by `getRRegUniverse_ARM64()`. The allocatable integer set is `x22` through `x28` plus `x0` through `x7`; `x8`, `x9`, `x21`, and `x31` are deliberately non-allocatable. `x21` is the guest-state/baseblock pointer, `x8` and `x9` are backend temporaries, and `x31` is represented as `XZR_XSP` because ARM64 overloads encoding 31 as zero register or stack pointer depending on instruction context. Vector allocation covers `q16` through `q20`; scalar floating-point allocation covers `d8` through `d13`.

`ARM64AMode` represents memory addressing forms. This file constructs and consumes three forms: signed 9-bit base plus byte offset (`ARM64AMode_RI9`), unsigned 12-bit scaled base offset (`ARM64AMode_RI12`), and base plus index register (`ARM64AMode_RR`). Each has pretty-printing, register-use collection, and register-remapping helpers.

`ARM64RIA`, `ARM64RIL`, and `ARM64RI6` model small operand alternatives: register or add/sub immediate, register or logical immediate bitfield encoding, and register or 6-bit shift amount. Their constructors validate immediate ranges and their helper functions allow register allocation to see only the register-bearing alternatives.

`ARM64Instr` is the main instruction union. This file provides many `ARM64Instr_*` constructors for integer arithmetic, comparisons, shifts, logical ops, loads/stores, calls, guest exits, stack-pointer adjustment, exclusive-load/store and CAS helpers, FP/scalar operations, vector operations, register moves, event checks, and profiling increments. Most constructors are thin allocation wrappers around `LibVEX_Alloc_inline()`, but several enforce important legality constraints such as load/store alignment, supported vector immediates, shift ranges, and register classes.

Key exported backend hooks include `ppARM64Instr()`, `getRegUsage_ARM64Instr()`, `mapRegs_ARM64Instr()`, `genSpill_ARM64()`, `genReload_ARM64()`, `genMove_ARM64()`, `emit_ARM64Instr()`, `evCheckSzB_ARM64()`, `chainXDirect_ARM64()`, `unchainXDirect_ARM64()`, and `patchProfInc_ARM64()`.

## Control Flow

The file's control flow is organized as a backend pipeline.

First, register-universe setup creates a singleton `RRegUniverse` and records the allocatable ranges per register class. Comments in this section are operationally important because call clobber behavior in `getRegUsage_ARM64Instr()` must remain synchronized with the allocatable caller-saved register set.

Second, operand and instruction constructors allocate typed nodes and validate constraints early. The constructors do not encode instructions directly; they preserve abstract ARM64 backend intent in tagged unions. The pretty-printers mirror those tags and provide human-readable diagnostics for VEX tracing and panic paths.

Third, `getRegUsage_ARM64Instr()` exposes read/write effects to the generic register allocator. Each instruction tag declares its destination writes, source reads, addressing-mode reads, fixed-register side effects, and move coalescing opportunities. Calls are treated specially: caller-saved allocatable registers are marked written, argument registers up to `nArgRegs` are marked read, and `x9` is noted as the target-address scratch register. Guest exit instructions are also subtle because they may leave the block; the file records the reads needed before the exit and generally does not model post-exit writes.

Fourth, `mapRegs_ARM64Instr()` mutates instruction nodes after allocation by replacing virtual registers with allocated real registers. It delegates to operand remappers for nested addressing and immediate/register operands. Fixed-register pseudo-instructions such as exclusive operations, CAS, fences, and profiling increments generally do not remap because their register conventions are hardwired.

Fifth, spill/reload/move helpers produce ordinary backend instructions for the allocator. Integer spills use `x21` plus scaled 64-bit `RI12` addressing. Floating-point spills use scalar `VLdStD`. Vector spills use `x9` to compute `x21 + offset` and then use `VLdStQ`, so vector spill/reload may return two instructions.

Finally, `emit_ARM64Instr()` converts a single allocated `ARM64Instr` into up to 40 bytes of little-endian ARM64 code. It uses local bitfield-composition helpers such as `X_3_8_5_6_5_5()` and constants like `X01010100` to construct 32-bit encodings. It emits directly into a caller-provided byte buffer, updates `is_profInc` for profiling increment sites, and panics on unsupported instruction forms.

## Dependencies

The file includes VEX base and tracing headers: `libvex_basictypes.h`, `libvex.h`, and `libvex_trc_values.h`. It also depends on backend utility and register abstractions from `main_util.h`, `host_generic_regs.h`, and its own ARM64 declarations in `host_arm64_defs.h`.

Allocation and diagnostics depend on VEX support APIs and macros such as `LibVEX_Alloc_inline()`, `vassert()`, `vpanic()`, `vex_printf()`, `LIKELY()`, `ppRetLoc()`, `ppIRJumpKind()`, and `is_sane_RetLoc()`.

Runtime dispatcher integration depends on external dispatcher entry points referenced by emitted code: `disp_cp_chain_me_to_slowEP`, `disp_cp_chain_me_to_fastEP`, `disp_cp_xindir`, and `disp_cp_xassisted`. Jump-kind handling maps selected `IRJumpKind` values to `VEX_TRC_JMP_*` constants from the tracing-value header.

The emitter assumes a little-endian ARM64 host for patching APIs. `chainXDirect_ARM64()`, `unchainXDirect_ARM64()`, and `patchProfInc_ARM64()` all assert `VexEndnessLE`.

## Integration Points

The register allocator integrates through `getRRegUniverse_ARM64()`, `getRegUsage_ARM64Instr()`, `mapRegs_ARM64Instr()`, `genSpill_ARM64()`, `genReload_ARM64()`, and `genMove_ARM64()`. These functions define which physical registers may be assigned, what each instruction reads and writes, how virtual registers are rewritten, and how allocator-generated spills and moves become legal ARM64 instructions.

The diagnostic and tracing layer integrates through `ppHRegARM64()` and `ppARM64Instr()`. These are also used on failure paths before panics, so they are part of debuggability rather than merely cosmetic output.

The final code generator integrates through `emit_ARM64Instr()`. It is position-independent and avoids assuming that the temporary emission buffer is the final code address. Most ARM64 instructions emit one 32-bit word; some pseudo-instructions emit sequences, especially 64-bit immediates, calls, guest exits, CAS loops, event checks, and profiling increments.

The dispatcher and translation cache integrate through fixed-size patchable sequences. `ARM64in_XDirect` emits an exactly four-instruction load of a dispatcher helper address into `x9` followed by `blr x9`. `chainXDirect_ARM64()` verifies and replaces that sequence with a direct target load followed by `br x9`; `unchainXDirect_ARM64()` reverses it. `ARM64in_ProfInc` emits a sentinel immediate sequence for the counter address, and `patchProfInc_ARM64()` later replaces the sentinel with the actual counter pointer.

Event checks integrate through `ARM64in_EvCheck`, which emits a fixed 24-byte sequence that decrements the event counter and branches to a failure address when negative. `emit_ARM64Instr()` cross-checks this size against `evCheckSzB_ARM64()`.

## Risks

The register universe is lazily initialized by static state and the file explicitly notes that this initialization is not thread-safe. It is probably acceptable in current backend setup flows, but it is a real assumption.

Several fixed-register conventions are fragile. `x21` is the baseblock pointer, `x8` and `x9` are scratch temporaries, exclusive/CAS pseudo-instructions hardwire specific argument/result registers, and call handling assumes that the allocatable caller-saved set is `x0` through `x7` plus `q16` through `q20`. Changing the register universe without updating register-usage logic would cause allocator corruption.

Patchable code sequences have strict size and encoding contracts. `imm64_to_ireg_EXACTLY4()` must keep producing exactly four instructions, and the XDirect patching routines assume the following instruction is either `blr x9` or `br x9`. Any emitter change in this area must be coordinated with `chainXDirect_ARM64()` and `unchainXDirect_ARM64()`.

The emitter encodes many instructions by hand using bitfield constants and raw opcodes. This is compact and fast, but high-risk for maintenance: a single field mistake can silently produce a different valid instruction. The frequent `vassert()` checks catch ranges and some structural assumptions, but not semantic opcode mistakes.

There are explicit unsupported or partially implemented cases. Conditional `XIndir` emission asserts false, conditional calls returning a value fall through to `bad`, and some FP/vector operation variants are rejected unless they are already handled. Instruction selection must avoid constructing unsupported forms.

There are suspicious copy/paste hazards in complex switch bodies. For example, in the `mapRegs_ARM64Instr()` handling of `ARM64in_Test`, the remapper delegates through the `Logic` union arm rather than the `Test` arm. If the union layout does not make that benign, it would remap the wrong operand. This should be checked before related changes.

## Test and Build Signals

This file contains many internal consistency checks that act as local build/runtime signals: constructor range assertions, register-class assertions in emit helpers, `RRegUniverse__check_is_sane()`, the final `emit_ARM64Instr()` bound that each instruction emits no more than 40 bytes, and the event-check size cross-check against `evCheckSzB_ARM64()`.

The most relevant validation for changes is an ARM64-enabled Valgrind/VEX build plus runtime tests that exercise integer ALU, memory addressing, calls, block exits, profiling, exclusive/CAS operations, scalar FP, and vector operations. Because much of the file is hand-encoded machine code, assembler/disassembler comparison tests or generated-code execution tests are especially valuable.

Patch-path validation should specifically cover direct block chaining and unchaining, because those routines inspect emitted instruction words before overwriting them. Profiling tests should cover `ARM64in_ProfInc` and `patchProfInc_ARM64()` to prove the sentinel address is replaced and the invalidation range is correct.

No build or test command was run for this research item; the signals above are derived from the source file's own assertions, comments, and emitted-code contracts.
