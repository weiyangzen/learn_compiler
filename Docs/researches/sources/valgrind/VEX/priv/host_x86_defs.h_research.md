# Research: sources/valgrind/VEX/priv/host_x86_defs.h

## Purpose

`host_x86_defs.h` is the public contract for VEX's 32-bit x86 host backend instruction representation. It defines the concrete host register constructors, condition-code and operation enums, operand/addressing data structures, the tagged `X86Instr` union, constructor/projection APIs, register-allocation hooks, machine-code emission entry points, spill/reload helpers, instruction selection entry point, event-check sizing, chaining/unchaining hooks, and profile-counter patching hook.

The header is the coordination point between x86 instruction selection, generic register allocation, the x86 emitter implementation in `host_x86_defs.c`, and runtime patching code that manipulates generated code after translation.

## Important APIs and Data Structures

- Inline real-register constructors create `HReg` values with fixed class, encoding, and register-universe index:
  - Integer: `hregX86_EBX`, `hregX86_ESI`, `hregX86_EDI`, `hregX86_EAX`, `hregX86_ECX`, `hregX86_EDX`, plus non-allocable `hregX86_ESP` and `hregX86_EBP`.
  - Floating fake x87 registers: `hregX86_FAKE0` through `hregX86_FAKE5`.
  - Vector registers: `hregX86_XMM0` through `hregX86_XMM7`.
- `X86CondCode` mirrors Intel condition-code encodings `0..15` and adds `Xcc_ALWAYS` as a pseudo-condition.
- `X86AMode` represents host memory addresses as either `Xam_IR` (`imm + reg`) or `Xam_IRRS` (`imm + base + (index << shift)`).
- Operand wrappers constrain legal instruction operand forms:
  - `X86RMI`: immediate, register, or memory.
  - `X86RI`: immediate or register.
  - `X86RM`: register or memory.
- Operation enums define the abstract operation spaces: `X86UnaryOp`, `X86AluOp`, `X86ShiftOp`, `X86FpOp`, and `X86SseOp`.
- `X86InstrTag` enumerates the backend's abstract instruction kinds, covering integer ALU, shifts, tests, calls, guest-control transfers, conditional moves, extension loads, partial stores, atomics, fake x87 floating point, SSE operations, event checks, and profile increments.
- `X86Instr` is a tagged union whose `Xin` member stores the fields for each instruction tag. The header comments document important implicit semantics, such as destinations being the second operand, `Xin_MulL` using `EDX:EAX`, `Xin_Div` modifying `EDX` and `EAX`, and `Xin_ACAS`/`Xin_DACAS` relying on fixed hardware registers.

## Control Flow

Code outside this file generally constructs instruction objects through the declared `X86Instr_*` functions rather than filling `X86Instr` directly. Those objects flow through three major backend phases:

1. Instruction selection creates `X86Instr` values, usually after lowering IR operations to x86-specific addressing, operand, FP, and SSE forms.
2. Generic register allocation queries each instruction with `getRegUsage_X86Instr()`, rewrites virtual registers with `mapRegs_X86Instr()`, and asks this backend for spill/reload/move forms through `genSpill_X86()`, `genReload_X86()`, `genMove_X86()`, and `directReload_X86()`.
3. Final emission calls `emit_X86Instr()` with an output buffer, host architecture info, and dispatcher continuation pointers. Later runtime services may call `chainXDirect_X86()`, `unchainXDirect_X86()`, or `patchProfInc_X86()` against emitted patch points.

The declared `iselSB_X86()` is the block-level entry point that converts an `IRSB` into an `HInstrArray` for an x86 host. Its parameters expose guest architecture, host/ABI info, event-counter offsets, chaining/profiling flags, and a maximum guest address.

## Dependencies

The header includes `libvex_basictypes.h`, `libvex.h`, and `host_generic_regs.h`. Its declarations depend on VEX-wide scalar types (`UInt`, `UChar`, `Addr32`, `Bool`, `HWord`, `ULong`), architecture and ABI descriptors (`VexArch`, `VexArchInfo`, `VexAbiInfo`), generic host-register abstractions (`HReg`, `HRegUsage`, `HRegRemap`, `HInstr`, `HInstrArray`, `RRegUniverse`), IR structures (`IRSB`, `IRJumpKind`), return-location metadata (`RetLoc`), endian and invalidation metadata (`VexEndness`, `VexInvalRange`), and hardware capability constants consumed by `X86Instr_MFence()`.

The header intentionally exposes concrete structures, not opaque handles. That lets backend code inspect instruction nodes directly, but it also couples all producers and consumers to the exact tag/union layout.

## Integration Points

- `host_x86_defs.c` implements the declared constructors, printers, register-allocator hooks, emitter, spill/reload helpers, and patching functions.
- x86 instruction selection includes this header to create `X86Instr` objects and to call `iselSB_X86()` as the backend lowering entry.
- Generic register allocation integrates through `getRegUsage_X86Instr()`, `mapRegs_X86Instr()`, `getRRegUniverse_X86()`, and the spill/reload/move/direct-reload helpers.
- The assembler/emitter pipeline integrates through `emit_X86Instr()` and must provide dispatcher helper addresses for direct chaining, indirect exits, and assisted exits.
- Runtime chaining integrates through `chainXDirect_X86()` and `unchainXDirect_X86()`, which require emitted `Xin_XDirect` bytes to keep a fixed patchable shape.
- Profiling integrates through `X86Instr_ProfInc()` plus `patchProfInc_X86()`, where the counter address is installed after translation.
- Event scheduling integrates through `X86Instr_EvCheck()` and `evCheckSzB_X86()`, with comments noting the dependence on small `%ebp`-relative host event-counter offsets.

## Risks

- Register constructor encodings and register-universe indices must remain synchronized with `getRRegUniverse_X86()` and emitter encoders. A mismatch can corrupt allocation or emit wrong machine registers.
- `X86CondCode` values deliberately match Intel low-nibble encodings; changing enum order would break condition encoding in the emitter.
- `X86Instr` is a large public tagged union. Adding or changing fields requires coordinated updates to constructors, pretty-printer, register usage, remapping, emission, spill/direct-reload logic if applicable, and tests.
- Several instruction comments describe implicit fixed registers not expressed directly in every struct field. Users of the API must know that multiply/divide, atomics, calls, shifts by `%cl`, `fstsw %ax`, and FP compare have hidden register effects handled by the implementation.
- The `Xin_MFence` comment documents multiple hardware-capability-dependent encodings; callers must pass the correct host capabilities.
- The profile increment and event-check APIs expose patching/size contracts that are fragile if backend emission changes.
- The header is explicitly for x86 host definitions; many APIs accept a `Bool mode64` only to assert false in the implementation, so treating it as a 64-bit-capable abstraction would be incorrect.

## Test and Build Signals

Compile-time signals include successful inclusion from x86 backend implementation and instruction-selection files, matching prototypes between this header and `host_x86_defs.c`, and no duplicate or stale `X86InstrTag`/constructor declarations.

Behavioral signals should cover construction and emission for each `X86InstrTag`, register usage for implicit-register instructions, remapping of nested address modes and operand wrappers, spill/reload generation for integer, fake FP, and vector classes, and direct-reload substitutions. Runtime tests should verify event checks have the size reported by `evCheckSzB_X86()`, direct chaining and unchaining can validate and rewrite their expected patch bytes, and profile increment patching installs both low and high 32-bit counter addresses correctly.
