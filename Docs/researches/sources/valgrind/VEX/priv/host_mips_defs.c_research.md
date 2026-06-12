# Research: sources/valgrind/VEX/priv/host_mips_defs.c

## Purpose

`host_mips_defs.c` implements the MIPS backend instruction model declared by `host_mips_defs.h`. It builds the real-register universe, formats registers and instructions, constructs MIPS host instructions, reports and remaps register uses for the allocator, generates spill/reload/move instructions, emits binary MIPS instructions, and patches translation-cache code templates for chaining and profiling.

The file is the concrete bridge from VEX's generic host-instruction abstraction to MIPS32/MIPS64 machine code. It handles integer, floating-point, MSA vector, dispatcher transfer, event-check, and profile increment instruction families, with many paths branching on `mode64` and MIPS ISA revision.

## Important APIs and Data Structures

- `getRRegUniverse_MIPS()` initializes the real-register universe for 32-bit or 64-bit mode. It marks allocatable integer, FP, vector, and 32-bit fake double registers first, then appends fixed/non-allocatable registers such as HI, LO, zero, argument/result, guest-state, stack, and link registers.
- `ppHRegMIPS()` formats real and virtual `HReg` values. It switches on register class (`HRcInt32`, `HRcInt64`, `HRcFlt32`, `HRcFlt64`, `HRcVec128`) and uses physical encodings to choose textual names.
- `showMIPSCondCode()`, `showMIPSFpOp()`, `showMIPSFpGpMoveOp()`, `showMIPSMoveCondOp()`, `showMIPSUnaryOp()`, `showMIPSAluOp()`, `showMIPSShftOp()`, `showMIPSMaccOp()`, `showRotxOp()`, and the `showMsa*()` helpers provide stable operation names for printing and diagnostics.
- Address and operand constructors include `MIPSAMode_IR()`, `MIPSAMode_RR()`, `dopyMIPSAMode()`, `nextMIPSAModeFloat()`, `nextMIPSAModeInt()`, `MIPSRH_Imm()`, and `MIPSRH_Reg()`. Static helpers add their register usage and apply register remaps.
- `MIPSInstr_*()` constructors allocate and initialize all supported `MIPSInstr` variants using `LibVEX_Alloc_inline()`, including integer, memory, call, exit, FP, FCSR, MSA, event-check, and profile increment pseudo-instructions.
- `ppMIPSInstr()` pretty-prints a `MIPSInstr` by tag. It expands pseudo-instructions textually enough to show call sequences, guest exits, CAS loops, event checks, and profiling templates.
- `getRegUsage_MIPSInstr()` records reads, writes, and modifies for each instruction tag. It is central to register allocation correctness, especially for calls, HI/LO users, conditional exits, LL/SC, CAS, and MSA instructions with modify semantics.
- `mapRegs_MIPSInstr()` remaps all allocatable operands in an instruction after register allocation.
- `genSpill_MIPS()`, `genReload_MIPS()`, and `genMove_MIPS()` create backend instructions used by the generic allocator for spills, reloads, and moves.
- Emission helpers such as `emit32()`, `fetch32()`, `mkFormI()`, `mkFormR()`, `mkFormS()`, `mkFormMI10()`, `mkFormELM()`, `mkForm2R()`, `mkForm3R()`, `mkFormVEC()`, `mkFormBIT()`, `mkForm3RF()`, and `mkForm2RF()` encode raw 32-bit MIPS instruction words.
- Higher-level emitter helpers handle address modes and literals: `doAMode_IR()`, `doAMode_RR()`, `mkLoadImm()`, `mkLoadImm_EXACTLY2or6()`, `isLoadImm_EXACTLY2or6()`, `do_load_or_store_machine_word()`, `do_load_or_store_word32()`, and `mkMoveReg()`.
- `emit_MIPSInstr()` is the main assembler. It switches on `MIPSInstrTag`, validates operand constraints, emits one or more MIPS words, marks profile increment templates through `is_profInc`, and asserts each encoded instruction sequence fits the fixed buffer bound.
- `evCheckSzB_MIPS()`, `chainXDirect_MIPS()`, `unchainXDirect_MIPS()`, and `patchProfInc_MIPS()` expose the exact sizes and patching behavior for generated event-check, direct-chain, and profile-increment templates.

## Control Flow

Register setup begins in `getRRegUniverse_MIPS()`. The function lazily initializes one static `RRegUniverse` for the requested mode, resets it with `RRegUniverse__init()`, appends allocatable GPRs, FP registers, MSA vector registers, optional 32-bit fake double registers, and then fixed registers. It records class-specific allocatable ranges before calling `RRegUniverse__check_is_sane()`.

Instruction construction is straightforward allocation and field filling. Each `MIPSInstr_*()` constructor sets `i->tag` and the corresponding `i->Min.*` union fields. These objects then pass through pretty-printing, register-usage analysis, remapping, and emission via tag-based switch statements.

Address modes and register-or-immediate operands have parallel flows. Constructors allocate them, pretty-printers format them, `addRegUsage_*()` helpers mark base/index/register uses, and `mapRegs_*()` rewrites contained `HReg` values. Immediate-only operands bypass register usage and remapping.

Register allocation control flows through `getRegUsage_MIPSInstr()` and `mapRegs_MIPSInstr()`. The usage pass records reads, writes, and modifies for every tag. Calls explicitly mark caller-saved registers as written and argument registers as read according to the `argiregs` mask. Conditional exits mostly report reads because successful exits do not continue with live modified registers.

Spill and reload generation uses the guest-state pointer as the base address. Integer registers become regular load/store instructions, FP registers become FP load/store instructions, and vector registers become MSA load/store instructions with `offsetB >> 3` and doubleword format.

Emission starts in `emit_MIPSInstr()`. It sets a buffer cursor, switches on the instruction tag, converts `HReg` operands into physical register numbers with `iregNo()`, `fregNo()`, `dregNo()`, or `qregEnc()`, and emits raw instruction words through `mkForm*()` helpers. Pseudo-instructions such as load-immediate, compare, CAS, call, exits, event checks, and profile increments expand into multiple machine instructions.

Patchable templates have an additional lifecycle. `Min_XDirect` emission creates a recognisable load-immediate plus `jalr` plus `nop` sequence. `chainXDirect_MIPS()` and `unchainXDirect_MIPS()` later verify the expected bytes and rewrite only the embedded target address. `Min_ProfInc` emits a sentinel counter address, and `patchProfInc_MIPS()` verifies the template then patches the real counter address.

## Dependencies

The implementation includes `libvex_basictypes.h`, `libvex.h`, `libvex_trc_values.h`, `main_util.h`, `host_generic_regs.h`, and `host_mips_defs.h`. It relies on VEX allocation, assertion, panic, and printing helpers (`LibVEX_Alloc_inline()`, `vassert()`, `vpanic()`, `vex_printf()`), generic register-universe and allocator helpers (`RRegUniverse__init()`, `RRegUniverse__check_is_sane()`, `addHRegUse()`, `lookupHRegRemap()`), and translation-cache patching types (`VexInvalRange`, `VexEndness`).

Compile-time dependencies include target macros such as `VGP_mips32_linux` via the header and `__mips_isa_rev` for ISA-revision-specific FP and unary instruction encodings. Emission assumes 32-bit MIPS instruction words, host endian-aware `emit32()`/`fetch32()` behavior, and fixed template lengths for patching.

## Integration Points

The generic register allocator integrates through the real-register universe, usage/remap functions, and spill/reload/move generators. Any inconsistency between these paths directly affects allocation soundness.

The instruction selector integrates by calling the `MIPSInstr_*()` constructors and expecting `emit_MIPSInstr()` to support each constructed tag. The pretty-printer mirrors the same instruction model for diagnostics and trace output.

The dispatcher integrates through call and exit sequences. `Min_Call` materializes a target into `$25` and uses `jalr`; `Min_XDirect`, `Min_XIndir`, and `Min_XAssisted` update the guest PC and jump to dispatcher continuation helpers supplied to `emit_MIPSInstr()`.

Profiling and event logic integrate through `Min_EvCheck`, `Min_ProfInc`, `evCheckSzB_MIPS()`, and `patchProfInc_MIPS()`. These functions must stay byte-for-byte coordinated so runtime patching recognizes generated templates.

MSA vector support integrates with register allocation via `HRcVec128`, MSA register constructors, MSA instruction constructors, MSA-specific register-use rules, and `mkForm*()` encoders for MI10, ELM, 2R, 3R, VEC, BIT, 2RF, and 3RF formats.

## Risks

`getRRegUniverse_MIPS()` uses a shared static universe and comments that initialization is not thread-safe. Concurrent first use in different modes could race or produce a mode-inappropriate register universe.

The file depends on exact register encodings. HI and LO are represented through special encodings and handled specially in ALU emission; vector register encodings are odd-numbered physical values in the header. Any mismatch between `hregMIPS_*()`, pretty-printer tables, and emitter register extraction can generate invalid instructions.

Several operation-name and emission switches encode signedness or ISA-specific behavior manually. For example, some display strings and condition aliases are not one-to-one with enum names, and FP compare/min/max paths are split by `__mips_isa_rev`. Changes need cross-checking in both print and emit paths.

Immediate and addressing constraints are assertion-heavy. Invalid signedness, shift widths, unsupported `Mam_RR` variants, unaligned or out-of-range offsets, or mode-incompatible register classes will panic during emission rather than being recovered.

Patchable templates are brittle by design. `chainXDirect_MIPS()`, `unchainXDirect_MIPS()`, and `patchProfInc_MIPS()` verify exact emitted words and lengths. Any change to `mkLoadImm_EXACTLY2or6()` or the related emit cases must update the verifier and returned invalidation ranges together.

There are visible typo-like hazards in large switch code, including repeated or inconsistent pretty-printer name table entries and cases that refer to nearby union arms in FP/MSA emission. These warrant targeted regression tests before refactoring.

## Test/Build Signals

Build signals include compiling this backend for MIPS32 and MIPS64 targets, with MSA and ISA revision paths covered where the toolchain supports them. Warnings around switch coverage, enum handling, or pointer-size assertions are especially relevant.

Backend self-consistency signals include `RRegUniverse__check_is_sane()` succeeding, no `vassert()` or `vpanic()` in register formatting, register usage, remapping, spill/reload generation, pretty-printing, or emission, and emitted instruction sequences staying within the asserted 128-byte buffer limit.

Runtime signals include correct helper-call argument preservation and clobbering, valid direct/indirect/assisted exits, working chain and unchain patching, stable `evCheckSzB_MIPS()` cross-checks, successful profile-counter patching, correct CAS LL/SC behavior, and correct FP/MSA instruction behavior in both 32-bit and 64-bit modes.

