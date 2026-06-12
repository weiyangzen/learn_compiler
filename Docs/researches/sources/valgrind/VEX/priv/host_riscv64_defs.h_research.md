# Research: sources/valgrind/VEX/priv/host_riscv64_defs.h

## Purpose

`host_riscv64_defs.h` is the private interface for VEX's RISC-V64 host backend. It declares the allocatable/fixed host registers, all RISC-V64 host instruction tags and operation enums, the `RISCV64Instr` tagged-union representation, instruction constructors, register-allocation hooks, emission hooks, runtime patching hooks, and the top-level instruction selector entry point.

The header is the shared contract between the RISC-V64 instruction selector, register allocator, machine-code emitter, and VEX translation runtime.

## Important APIs/data structures

- Inline register constructors define the RISC-V64 real registers visible to this backend. Allocatable integer registers include saved registers `x18` through `x27` and argument registers `x10` through `x17`; allocatable FP registers include `f0` through `f7`, `f10` through `f17`, and `f28` through `f31`; fixed helpers define `x0`, `x2`, and `x8`.
- `RISCV64_N_ARGREGS` and `RISCV64_N_FARGREGS` define the integer and floating-point call argument register counts as eight each.
- Operation enums describe supported instruction subtypes: `RISCV64ALUOp`, `RISCV64ALUImmOp`, `RISCV64LoadOp`, `RISCV64StoreOp`, `RISCV64LoadROp`, `RISCV64StoreCOp`, FP unary/binary/ternary/move/convert/compare/load-store ops, and `RISCV64CASOp`.
- `RISCV64InstrTag` names every instruction or pseudo-instruction kind: integer/FP operations, loads/stores, atomics, fences, conditional selects, helper calls, direct/indirect/assisted exits, event checks, and profiler increments.
- `RISCV64Instr` is a tagged union. Each union arm stores the operands and immediates needed by one `RISCV64in_*` tag.
- `RISCV64Instr_*()` constructor declarations expose instruction creation to the selector and allocator.
- `get_baseblock_register()` fixes `x8/s0` as the guest-state baseblock register.
- `BASEBLOCK_OFFSET_ADJUSTMENT` defines the 2048-byte offset bias used to keep guest-state accesses inside signed 12-bit RISC-V load/store offsets.
- Backend hooks include `ppHRegRISCV64()`, `ppRISCV64Instr()`, `getRRegUniverse_RISCV64()`, register-usage/remap functions, spill/reload/move generation, `emit_RISCV64Instr()`, event-check sizing, chaining/unchaining, profile-counter patching, and `iselSB_RISCV64()`.

## Control Flow

The header starts with register definitions. Each inline function constructs a real `HReg` with an architectural encoding and a backend-specific universe index. The order and index assignments match the register universe built in the implementation file.

The instruction model is built in layers. First, operation enums define legal sub-operations for broad instruction families. Then `RISCV64InstrTag` defines the top-level tagged-union cases. Finally, `RISCV64Instr` maps each tag to a concrete payload structure containing `HReg` operands, immediates, offsets, call metadata, exit metadata, or no payload for fixed templates such as `FENCE` and `ProfInc`.

The constructor declarations mirror the `RISCV64Instr` union arms. Consumers are expected to allocate instructions through these functions rather than manually filling the union, preserving tag and field conventions used by printing, register allocation, and emission.

The interface section exposes the backend lifecycle. Instruction selection calls `iselSB_RISCV64()` to produce an `HInstrArray`. The allocator asks for the real-register universe, queries and remaps per-instruction register usage, and requests spill/reload/move instructions. The emitter later calls `emit_RISCV64Instr()` for each allocated instruction. Runtime patching uses the `chainXDirect`, `unchainXDirect`, and `patchProfInc` functions on emitted byte ranges.

## Dependencies

The header includes `libvex.h`, `libvex_basictypes.h`, and `host_generic_regs.h`. It depends on VEX-level types including `HReg`, `HInstr`, `HInstrArray`, `HRegUsage`, `HRegRemap`, `RRegUniverse`, `RetLoc`, `Addr`, `Addr64`, `IRJumpKind`, `IRSB`, `VexArch`, `VexArchInfo`, `VexAbiInfo`, `VexEndness`, and `VexInvalRange`.

It also depends on the generic register model's `mkHReg()` and register classes `HRcInt64` and `HRcFlt64`, because all RISC-V64 host temporaries and real registers exposed here are represented as integer or floating-point 64-bit host registers.

## Integration Points

`host_riscv64_isel.c` integrates through the constructors, `get_baseblock_register()`, `BASEBLOCK_OFFSET_ADJUSTMENT`, and `iselSB_RISCV64()` declaration. The selector emits the abstract host instructions represented here.

`host_riscv64_defs.c` implements nearly every declaration in this header: printing, constructors, allocator hooks, emission, and patching.

The generic register allocator integrates through the register-universe and per-instruction metadata hooks. The exact register list and instruction payload fields in this header determine what the allocator can map and spill.

The VEX dispatcher and generated-code runtime integrate through exit pseudo-instructions (`XDirect`, `XIndir`, `XAssisted`), event checks, and profile increments. Their fields store guest PC offsets, dispatcher conditions, trace-control jump kinds, and patchable counter locations.

Helper-call lowering integrates through `RISCV64Instr_Call`, which stores return-location metadata, target address, optional condition register, and argument-register counts needed by allocator clobber analysis.

## Risks

Any mismatch between enum values, union arms, constructors, and implementation switches can produce missing register usage, bad pretty-printing, or unimplemented emission. New instruction tags require synchronized changes across all backend hooks.

The `RISCV64Instr` size is constrained by the selector implementation, which asserts it stays at or below 32 bytes. Adding fields can break that assumption.

The backend assumes only `HRcInt64` and `HRcFlt64` host register classes. Adding vector or narrower register classes would require changes across the header, selector, allocator hooks, and emitter.

The baseblock adjustment contract is pervasive. Guest-state offsets are expected to become signed 12-bit RISC-V offsets after subtracting `BASEBLOCK_OFFSET_ADJUSTMENT`; code that violates this will hit assertions in selection or emission.

Call metadata must stay consistent with the RISC-V64 ABI. `RISCV64_N_ARGREGS`, `RISCV64_N_FARGREGS`, the `Call` payload, and allocator clobber rules are coupled.

Pseudo-instruction payloads for exits and profiling encode runtime patching assumptions. Changing their fields without updating the implementation's exact byte templates would break chaining or profile-counter patching.

## Test/Build Signals

No build or test command was run for this report. Header-level validation comes from implementation assertions that consume these declarations, including register class checks, instruction size checks, real-register universe sanity checks, immediate range checks, and emitted-template checks.

Useful verification after changing this header would include a full RISC-V64 VEX backend build, compile checks for every constructor declaration/definition pair, allocator tests that exercise all declared register classes, and generated-code tests for calls, exits, event checks, profiling, atomics, integer ops, FP ops, and spills.
