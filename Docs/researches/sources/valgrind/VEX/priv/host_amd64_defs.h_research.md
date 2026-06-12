# Research: sources/valgrind/VEX/priv/host_amd64_defs.h

## Purpose

`host_amd64_defs.h` declares the private AMD64 host back-end interface used inside VEX. It defines the AMD64 host register helpers, condition-code enums, address-mode and operand data structures, the tagged `AMD64Instr` instruction representation, instruction constructors, pretty-printers, register-allocation hooks, emitter entry points, instruction-selection entry point, event-check sizing, direct-chaining patch hooks, and profiling patch hook.

The file is a contract rather than executable implementation. Its declarations describe the data shapes that the AMD64 instruction selector creates, the generic register allocator understands, and the AMD64 emitter lowers to bytes.

## Important APIs/data structures

- Inline `hregAMD64_*()` helpers create real `HReg` values for AMD64 integer and vector registers. The ordering embeds allocator identity numbers: allocatable registers are listed first, followed by fixed or scratch registers.
- `ppHRegAMD64(HReg)` prints AMD64 registers.
- `AMD64CondCode` enumerates AMD64 condition encodings from `Acc_O` through `Acc_NLE`, plus the pseudo-condition `Acc_ALWAYS`.
- `AMD64AMode` represents memory address expressions:
  - `Aam_IR`: immediate displacement plus one base register.
  - `Aam_IRRS`: immediate displacement plus base register plus scaled index register.
- `AMD64RMI`, `AMD64RI`, and `AMD64RM` represent legal operand families: reg/mem/imm, reg/imm, and reg/mem.
- Operation enums define host instruction subfamilies: `AMD64UnaryOp`, `AMD64AluOp`, `AMD64ShiftOp`, `A87FpOp`, and `AMD64SseOp`.
- `AMD64InstrTag` enumerates all host instruction variants, including integer ALU, shifts, calls, exits, conditional moves, conditional loads/stores, sign/zero extension, stores, bit scans, fences, atomics, x87, MXCSR, SSE, AVX scalar FMA/F16C-related forms, event checks, and profile increments.
- `AMD64Instr` is the central tagged union. Its `tag` selects a payload under `Ain`, with fields tailored to each instruction family.
- `AMD64Instr_*` constructors are declared for every instruction tag.
- Back-end pipeline hooks include `ppAMD64Instr`, `getRegUsage_AMD64Instr`, `mapRegs_AMD64Instr`, `emit_AMD64Instr`, spill/reload/move helpers, `directReload_AMD64`, `getRRegUniverse_AMD64`, and `iselSB_AMD64`.
- Runtime patch hooks include `evCheckSzB_AMD64`, `chainXDirect_AMD64`, `unchainXDirect_AMD64`, and `patchProfInc_AMD64`.

## Control flow

As a header, this file has no runtime control flow beyond the inline register constructors. The declared control flow is architectural:

1. `iselSB_AMD64()` lowers an `IRSB` to an `HInstrArray` of `AMD64Instr` objects using the constructors declared here.
2. The register allocator queries `getRRegUniverse_AMD64()` for available real registers, calls `getRegUsage_AMD64Instr()` to classify register uses, inserts spill/reload/move instructions through the generator hooks, and calls `mapRegs_AMD64Instr()` to apply the final register mapping.
3. The emitter calls `emit_AMD64Instr()` to turn each allocated instruction into position-independent AMD64 machine code.
4. Runtime systems can later call the patch functions to chain or unchain direct exits and to fill profile-counter addresses.

The `AMD64Instr` union encodes per-tag control-flow obligations. Transfer tags such as `Ain_XDirect`, `Ain_XIndir`, and `Ain_XAssisted` carry guest-address and guest-RIP update information. Conditional operations carry `AMD64CondCode` values and explicitly disallow `Acc_ALWAYS` where the operation only makes sense conditionally. Event checks carry counter and failure-address amodes. `Ain_ProfInc` has no fields because its counter address is patched after translation.

## Dependencies

The header includes `libvex_basictypes.h`, `libvex.h`, and `host_generic_regs.h`. These provide VEX scalar types, architecture identifiers, `RetLoc`, `IRJumpKind`, `VexArchInfo`, `VexAbiInfo`, `VexEndness`, `VexInvalRange`, `IRSB`, `HReg`, `HRegUsage`, `HRegRemap`, `HInstr`, `HInstrArray`, and `RRegUniverse` through direct or transitive declarations.

The instruction representation depends on VEX-wide conventions for host registers, virtual-versus-real register classification, guest block translation, and generated-code patch invalidation ranges. It also depends on AMD64 ISA conventions such as condition-code numeric encodings, fixed registers for calls and atomics, and x87/SSE register classes.

## Integration points

Instruction selection integrates through `iselSB_AMD64()` and all `AMD64Instr_*` constructors. Any selector code that emits AMD64 host instructions must use these tags and payload shapes.

The generic register allocator integrates through the register universe, usage, remap, spill, reload, move, and direct-reload functions. The register helpers and comments define which real registers are allocatable and which are fixed scratch or ABI registers.

The code emitter integrates through `emit_AMD64Instr()`. Its parameters expose mode selection, host architecture information, and dispatcher addresses for chainable direct exits, indirect exits, and assisted exits.

VEX runtime chaining integrates through `chainXDirect_AMD64()` and `unchainXDirect_AMD64()`. These functions operate on the emitted byte range for an `Ain_XDirect` exit and return the invalidation range that needs instruction-cache handling.

Profiling integrates through `Ain_ProfInc` and `patchProfInc_AMD64()`. The instruction has no translation-time counter field because the counter location is installed later by patching generated code.

Diagnostics integrate through `ppHRegAMD64`, operand printers, operation-name functions, and `ppAMD64Instr`.

## Risks

The tagged union is an ABI between multiple private VEX components. Adding, removing, or changing fields in `AMD64Instr`, operand structs, or enum tags requires synchronized changes in constructors, printers, register-usage analysis, remapping, emission, and instruction selection.

The register helper ordering is significant. Comments state that the initial segment of the real-register universe is allocatable and later registers are not. Changing register constructors, identity numbers, or universe ordering can break allocator assumptions or ABI scratch-register handling.

Operand families encode ISA legality. Using `AMD64RMI`, `AMD64RI`, or `AMD64RM` incorrectly can create instruction forms the emitter cannot encode or the allocator cannot classify correctly.

Several instruction comments document size and condition restrictions, such as 32/64-bit conditional integer loads/stores, 128-bit SSE conditional loads/stores, 4-or-8-byte scalar float conversions, 1/2/4/8-byte atomics, and 4-or-8-byte doubleword CAS. Callers must honor these or hit assertions in the implementation.

Patch hooks are tightly coupled to emitted byte layouts. The header exposes only abstract patch functions, but their correctness depends on exact instruction lengths and immediate offsets in the implementation.

The AVX area is partial: some 256-bit AVX load/store and binary instruction declarations are commented out, while scalar AVX/FMA and F16C-related operations are present. Users of this interface must not assume general AVX coverage.

## Test/build signals

No build or test suite was run for this research report. For this header, strong build signals are successful compilation of all AMD64 host back-end users and successful linkage against the declared constructor, allocator, emitter, selector, and patch functions.

Focused behavioral signals should include successful AMD64 instruction selection for integer, x87, SSE, F16C, FMA, atomic, call, exit, event-check, and profile-increment paths; register-allocation tests that cover all declared operand forms; emitter tests that exercise every `AMD64InstrTag`; direct-chaining patch tests for `XDirect`; and profile-counter patch tests for `ProfInc`.

Because the file is primarily an interface, regressions usually appear as compile-time signature mismatches, allocator assertions, unsupported emitter forms, incorrect register clobbering, wrong generated code for fixed-register instructions, or failed runtime patch assertions.
