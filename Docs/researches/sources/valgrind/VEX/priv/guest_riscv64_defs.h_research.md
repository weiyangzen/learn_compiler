# Research: sources/valgrind/VEX/priv/guest_riscv64_defs.h

## Purpose

This private header declares the RISC-V 64-bit front-end interfaces shared by the RISC-V decoder, helper implementation, optimizer hooks, and guest-state layout registration. It is explicitly scoped to `guest_riscv64_*` implementation files, not to general LibVEX clients.

The file defines the external contract for translating one RISC-V instruction to VEX IR, specializing helper calls, describing guest-state precision needs, exposing the RISC-V guest layout, and calling runtime clean helpers used by generated IR for floating-point exception flags and floating-point classification.

## Important APIs/Data Structures

- `disInstr_RISCV64(...)`: the architecture-specific implementation of the generic `DisOneInstrFn` shape. It accepts the current `IRSB`, guest bytes, instruction address, architecture and ABI metadata, host endianness, and `sigill_diag`, then returns a `DisResult`.
- `guest_riscv64_spechelper(...)`: optimizer hook for specializing calls to RISC-V helper functions. The implementation currently returns `NULL`, but the declaration makes the hook available to the optimizer.
- `guest_riscv64_state_requires_precise_mem_exns(...)`: guest-state precision policy used by the optimizer when deciding which guest register updates require precise memory exception behavior.
- `riscv64guest_layout`: exported `VexGuestLayout` describing guest-state size, stack pointer, frame pointer, instruction pointer, and always-defined regions.
- `riscv64g_calculate_fflags_*`: clean helper declarations returning RISC-V `fflags` bits for single and double precision operations. The covered operations include square root, integer/float conversions, add/multiply/divide, min/max, comparisons, and fused multiply-add.
- `riscv64g_calculate_fclass_s` and `riscv64g_calculate_fclass_d`: clean helpers returning the 10-bit RISC-V `FCLASS` result in a 64-bit value.

The helper return conventions are part of the data contract: `fflags` helpers return a 32-bit value whose low five bits use RISC-V native `NV DZ OF UF NX` layout, while `FCLASS` helpers return a 64-bit value whose low ten bits contain the architectural class mask.

## Control Flow

This header has no executable control flow. Its role in control flow is declarative:

- `guest_riscv64_toIR.c` implements and exports `disInstr_RISCV64`, then calls helper functions declared here when constructing IR for floating-point operations.
- `guest_riscv64_helpers.c` implements the helper declarations and guest-state metadata declared here.
- Optimizer and guest-generic translation code can call the specialization and precise-exception hooks through these declarations.

## Dependencies

- `libvex_basictypes.h` supplies basic VEX scalar types such as `UInt`, `ULong`, `Float`, `Double`, `Bool`, `Addr`, and `HChar`.
- `guest_generic_bb_to_IR.h` supplies the instruction-disassembly contract and IR-related types such as `DisResult`, `IRSB`, `IRExpr`, and `IRStmt`.
- The declared functions depend implicitly on `libvex_guest_riscv64.h` for `VexGuestRISCV64State`, but this header avoids including it directly.

## Integration Points

- The translator emits CCall IR nodes naming `riscv64g_calculate_fflags_*` and `riscv64g_calculate_fclass_*`; those names and signatures must match this header and the implementation exactly.
- `riscv64guest_layout` is consumed by Valgrind/VEX guest-state infrastructure to identify SP/FP/IP fields and always-defined regions for tools such as Memcheck.
- `guest_riscv64_state_requires_precise_mem_exns` affects generated-code quality and correctness around stack traces and memory exceptions.
- The public-like `DisOneInstrFn` implementation is the RISC-V entry point used by the generic basic-block-to-IR machinery.

## Risks

- Helper signatures are ABI-sensitive for generated code. Changing argument order, return type, or naming must be synchronized with every `mkIRExprCCall` in the translator.
- The declarations expose many operation-specific helpers instead of a generic helper table, so adding or removing floating-point instruction support requires coordinated edits in this header, helper implementation, and translator.
- The header comments promise RISC-V-native flag/class layouts. Any mismatch in the helper implementation would silently corrupt guest `fcsr` behavior.
- Because this is a private header, accidental inclusion outside the RISC-V front-end family could couple unrelated code to unstable internals.

## Test/Build Signals

- A normal VEX build should fail at compile or link time if a declared helper is missing, has an incompatible signature, or is referenced by the translator without a declaration.
- Runtime tests that execute RISC-V floating-point operations should observe correct `fflags`, `fcsr`, and `fclass` behavior through the helper contract.
- Decoder smoke tests should validate that `disInstr_RISCV64` remains callable through the generic front-end path.
- Guest-state and tool tests that depend on stack unwinding or precise memory exceptions exercise the precision-policy and `riscv64guest_layout` declarations indirectly.
