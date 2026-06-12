# Research: sources/valgrind/VEX/priv/host_ppc_defs.h

## Purpose

`host_ppc_defs.h` is the public private-header contract for VEX's PowerPC host backend. It defines the host-register model, PowerPC condition-code representation, memory addressing modes, immediate/register operand wrappers, the complete `PPCInstr` instruction-node tagged union, and the backend service functions used by instruction selection, register allocation, machine-code emission, chaining, profiling, spilling, reloading, and pretty printing. The file does not implement backend behavior; it provides the shared types and constructors that keep `host_ppc_isel.c`, `host_ppc_defs.c`, and the VEX backend dispatcher aligned for PPC32 and PPC64 targets.

## Important APIs and Data Structures

The register helpers are inline constructors around `mkHReg`: `hregPPC_GPR*`, `hregPPC_FPR*`, and `hregPPC_VR*` encode real PowerPC integer, floating-point, and vector registers with mode-dependent register classes and allocator indexes. `StackFramePtr(mode64)` aliases GPR1 and `GuestStatePtr(mode64)` aliases GPR31. `PPC_N_REGPARMS` records that PPC calls use eight integer parameter registers, matching GPR3 through GPR10.

Condition codes are represented by `PPCCondFlag`, `PPCCondTest`, and `PPCCondCode`. The backend uses CR7 bit fields for integer compares, with `Pcf_7LT`, `Pcf_7GT`, `Pcf_7EQ`, and `Pcf_7SO`; `Pcf_NONE` pairs with `Pct_ALWAYS` for unconditional branches or calls. The exposed helpers are `showPPCCondCode`, `mk_PPCCondCode`, and `invertCondTest`.

Addressing and operand forms are intentionally small tagged unions. `PPCAMode` supports `Pam_IR` for signed 16-bit displacement plus base register and `Pam_RR` for base plus index register. `PPCRH` models a register or 16-bit halfword immediate, including whether an immediate is interpreted as signed. `PPCRI` models a register or 32/64-bit immediate-like value. `PPCVI5s` models a vector register or signed 5-bit immediate for vector splat/shift-style operations. Each has constructors and pretty-printers, and `PPCAMode` also has a `dopyPPCAMode` copy helper.

Operation enums split the instruction space by semantic family: `PPCUnaryOp`, `PPCAluOp`, `PPCShftOp`, `PPCFpOp`, `PPCAvOp`, `PPCAvOpBin128`, `PPCAvOpTri128`, `PPCXFormUnary994`, and `PPCAvFpOp`. These enums give instruction selection symbolic choices before emission decides exact encodings. They cover scalar integer operations, floating-point and 128-bit floating-point operations, decimal floating-point, AltiVec/vector integer and floating-point operations, crypto/hash/BCD/vector ISA extensions, and specialized X-form instructions.

`PPCInstrTag` and `PPCInstr` are the central data structure. `PPCInstr` is a tagged union whose variants include integer literals, ALU/shifts, carry operations, compares, multiply/divide, calls, direct and indirect exits, assisted exits, conditional moves, scalar loads/stores, load-linked/store-conditional, condition materialization, CR access, memory fences, FP and DFP operations, link-register moves, AltiVec loads/stores and vector operations, event checks, and profile-counter increments. Constructor prototypes named `PPCInstr_*` allocate and initialize each variant; `ppPPCInstr` displays them.

Backend service APIs include `getRegUsage_PPCInstr` and `mapRegs_PPCInstr` for register allocation, `emit_PPCInstr` for machine-code emission, `genSpill_PPC`, `genReload_PPC`, and `genMove_PPC` for allocator support, `getRRegUniverse_PPC` for the real-register universe, `iselSB_PPC` for translating an IRSB to PPC host instructions, `evCheckSzB_PPC` for event-check sizing, `chainXDirect_PPC` and `unchainXDirect_PPC` for direct-branch patching, and `patchProfInc_PPC` for late profile-counter address patching.

## Control Flow

The header supports a pipeline rather than executing control flow itself. Instruction selection builds `PPCInstr` nodes via the constructors: simple IR expressions select register, immediate, addressing-mode, and operation-enum forms, while block exits select `PPCInstr_XDirect`, `PPCInstr_XIndir`, or `PPCInstr_XAssisted` with a `PPCCondCode` and guest-CIA `PPCAMode`.

After selection, the generic host-instruction pipeline asks `getRegUsage_PPCInstr` which operands are read or written, applies register allocation through `mapRegs_PPCInstr`, and requests spills, reloads, or moves through the PPC-specific helpers when required. Finally, `emit_PPCInstr` consumes the allocated `PPCInstr` nodes and writes encoded PPC instructions into the output buffer. Post-translation code may patch direct exits with `chainXDirect_PPC`/`unchainXDirect_PPC` and profiling increments with `patchProfInc_PPC`.

The instruction union encodes several PPC-specific control-flow constraints. Calls carry a condition, absolute target, argument-register bitmask, and return location. Direct exits update the guest CIA and may chain to fast or slow entry points. Indirect and assisted exits are non-chainable and carry runtime destination registers. Event checks and profiling increments are pseudo-instructions inserted around translated blocks and completed or interpreted by the emission/patching path.

## Dependencies

This header depends directly on `libvex_basictypes.h` for fundamental VEX integer, boolean, character, and address types; `libvex.h` for architecture and ABI-facing types such as `VexArch`, `VexArchInfo`, `VexAbiInfo`, `VexEndness`, `VexInvalRange`, and IR-related declarations; and `host_generic_regs.h` for `HReg`, register classes, register usage/remapping, real-register universes, and host-instruction array types.

The declarations also depend on VEX IR concepts exposed through included headers: `IRSB`, `IRJumpKind`, `RetLoc`, `VexArch`, host hardware capability information, and guest-address limits used by instruction selection and exits. Most constructor implementations, assertions, pretty-printers, register usage, remapping, emission, and patching live in the corresponding PPC backend implementation file, while instruction selection consumes the declarations to produce the `PPCInstr` stream.

## Integration Points

The most important integration point is with the generic VEX backend driver, which can install PPC32 or PPC64 function pointers for instruction selection, register usage, remapping, printing, and emission through the exported PPC functions. `iselSB_PPC` is the boundary from VEX IR into PPC host instructions, while `emit_PPCInstr` is the boundary from allocated host-instruction nodes into final machine code.

The register allocator integrates through `getRRegUniverse_PPC`, `getRegUsage_PPCInstr`, `mapRegs_PPCInstr`, `genSpill_PPC`, `genReload_PPC`, and `genMove_PPC`. The exact real-register helpers in this header matter because their allocator indexes define which registers are allocable, reserved, callee-saved, caller-saved, or mode-specific. GPR11 and GPR12 are only allocatable in 32-bit mode according to the comments and index layout, while GPR29, GPR30, GPR31, GPR1, and VR29 are exposed but reserved for backend roles.

Exit/chaining integration is explicit in the `XDirect`, `XIndir`, and `XAssisted` variants and in the patching functions. The guest-state integration uses `GuestStatePtr(mode64)` and CIA addressing modes to write the next guest address before leaving translated code. Profiling and event handling integrate through `PPCInstr_EvCheck`, `PPCInstr_ProfInc`, `evCheckSzB_PPC`, and `patchProfInc_PPC`.

## Risks

The largest correctness risk is drift between enum tags, `PPCInstr` union fields, constructor implementations, register-usage logic, remapping logic, pretty-printing, and emission. Adding a new instruction variant or operation enum requires synchronized updates in all of those places; a missing register-use case can corrupt generated code after allocation even if instruction selection appears correct.

Mode-specific register indexing is fragile. The GPR helpers encode different allocator indexes for PPC32 and PPC64, and comments note that r11/r12 do not advance the 64-bit index sequence because they are not allocatable in 64-bit mode. Any change here must preserve `getRRegUniverse_PPC` ordering, reserved-register assumptions, spill/reload expectations, and caller/callee-save ABI rules.

Operand constraints are partly documented in comments rather than represented by separate types. Examples include signed 16-bit ALU immediates, the `sub` immediate exclusion for `-32768`, unsigned 16-bit logical immediates, 5-bit shift immediates, load/store sizes, FP conversion combinations, and feature-gated vector operations such as 64x2 and later ISA extensions. Constructors and emitters must assert these constraints consistently, otherwise invalid PPC encodings or wrong fallback sequences can be produced.

Feature gating is another risk. The header lists operations from base PPC, AltiVec, DFP, crypto/hash/BCD, ISA 2.07, ISA 3.0, and ISA 3.1-era facilities, but the type system itself does not carry hardware capability requirements. Instruction selection and emission must continue checking `VexArchInfo` hardware capabilities before creating or emitting feature-specific instructions.

## Test and Build Signals

A basic build signal is that all translation units including this header compile for both PPC32 and PPC64 configurations: the declaration signatures must match constructor and backend implementations exactly, and all `PPCInstrTag` variants must remain handled by implementation-side switch statements. Compiler warnings around missing enum cases, incompatible prototypes, or incomplete type use would be high-value signals after changes here.

Runtime and validation signals should focus on VEX backend behavior: IR-to-PPC instruction selection for integer, floating-point, vector, DFP, compare, memory, atomic, exit, event-check, and profiling paths; register allocation with both real and virtual registers; spill/reload generation for integer, FP, and vector classes; and emission/patching of direct exits and profile increments. Because this is a header contract, failures may surface as assertion panics in constructors, register-universe sanity checks, register-usage/remapping paths, unsupported instruction emissions, or bad generated code in PPC guest/host tests.

Focused regression tests for changes should include both 32-bit and 64-bit host modes where supported, especially around r11/r12 availability, guest-state pointer usage in GPR31, stack-frame pointer usage in GPR1, load-linked/store-conditional sizes, conditional exits through CR7, and feature-gated vector/DFP instructions. Pretty-printer output is also a useful low-cost signal because `ppPPCInstr`, `show*Op`, and `showPPCCondCode` must stay aligned with the symbolic instruction forms defined here.
