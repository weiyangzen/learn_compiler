# Research: sources/valgrind/VEX/priv/host_ppc_defs.c

## Purpose

`host_ppc_defs.c` is the PowerPC host-instruction support implementation for VEX. It defines the real-register universe used by the register allocator, constructors and printers for PowerPC host operands and instructions, register-usage/remapping hooks, spill/reload/move generation, final binary emission, and runtime patch helpers for direct chaining and profiling.

The file is effectively the bridge between VEX's host-side PowerPC instruction representation and executable machine code. Earlier compiler stages can allocate and transform `PPCInstr`, `PPCAMode`, `PPCRH`, `PPCRI`, and `PPCVI5s` objects; this file later reports their register behavior and encodes them into PowerPC instruction words.

## Important APIs And Data Structures

The register API starts with `getRRegUniverse_PPC(Bool mode64)`, which initializes a static `RRegUniverse` for either 32-bit or 64-bit PowerPC mode. Allocable integer registers are mostly GPR14-GPR28 plus caller-saved argument registers, with fewer caller-saved GPRs in 64-bit mode. FPR14-FPR21 and VR20-VR27 are exposed as allocable floating/vector registers. GPR1, GPR29, GPR30, GPR31, and VR29 are present but not allocable because they serve stack, dispatcher, temporary, and guest-state roles.

`PPCCondCode`, created by `mk_PPCCondCode`, represents condition tests over selected CR7 bits or an unconditional `Pct_ALWAYS` state. `showPPCCondCode` and `invertCondTest` support diagnostics and conditional branch emission.

Addressing and operand helpers are small tagged unions allocated with `LibVEX_Alloc_inline`: `PPCAMode_IR` represents signed 16-bit displacement plus base register, while `PPCAMode_RR` represents indexed base-plus-register addressing. `PPCRH` holds either a register or 16-bit immediate for integer ALU/compare/shift style operands. `PPCRI` holds a register or 32/64-bit immediate for conditional moves and some vector/decimal controls. `PPCVI5s` holds either a vector register or signed 5-bit immediate for vector splat operations.

The main host instruction abstraction is `PPCInstr`. Constructor functions named `PPCInstr_*` populate the corresponding `Pin_*` union arm. Covered instruction families include integer ALU, shifts, carry add/subtract, comparisons, loads/stores, reservation load/store conditional, calls, VEX exits (`XDirect`, `XIndir`, `XAssisted`), conditional moves, CR/FPSCR/LR moves, floating-point scalar operations, VSX quad-precision floating-point, decimal floating-point, AltiVec vector operations, event checks, and profiling increments.

The file also exposes the codegen-facing helpers `getRegUsage_PPCInstr`, `mapRegs_PPCInstr`, `genSpill_PPC`, `genReload_PPC`, `genMove_PPC`, `emit_PPCInstr`, `evCheckSzB_PPC`, `chainXDirect_PPC`, `unchainXDirect_PPC`, and `patchProfInc_PPC`.

## Control Flow

Construction is simple and local: each `PPCInstr_*` function allocates one instruction and fills the relevant tag/fields, often asserting mode, size, signedness, or condition invariants. Pretty-printing flows through `ppPPCInstr`, a large switch on `i->tag`, using `showPPC*` mnemonic helpers plus operand printers.

Register allocation support follows the same tag switch. `getRegUsage_PPCInstr` initializes an `HRegUsage`, records each instruction's reads/writes/modifies, recognizes register-to-register moves for coalescing, and declares hardwired scratch clobbers such as GPR30 for AltiVec indexed-address emulation and event checks, VR29 for vector multiply emulation, and GPR29/GPR30 for profiling increments. `mapRegs_PPCInstr` walks the same instruction shape and remaps every allocatable `HReg` embedded in the instruction or nested operand/address object.

Spill and reload generation constructs guest-state-relative `PPCAMode_IR` addresses using `GuestStatePtr(mode64)`, then emits integer, floating, or vector load/store instructions according to register class. Integer moves use `or to,from,from`, FPR moves use `fmr`; vector moves are not implemented in `genMove_PPC`.

Binary emission is centered on `emit_PPCInstr`. It selects host endianness from `archinfo_host->endness`, switches on the `Pin_*` tag, encodes one or more 32-bit PowerPC words into `buf`, and returns the emitted byte count. Low-level helpers such as `mkFormD`, `mkFormX`, `mkFormXO`, `mkFormXL`, `mkFormVX`, `mkFormVA`, and DFP/VSX-specific forms compose fields for different PowerPC instruction formats before `emit32` writes endian-correct bytes.

Control-transfer instructions have special flow. `Pin_Call`, `Pin_XDirect`, `Pin_XIndir`, `Pin_XAssisted`, and conditional moves reserve a branch slot when conditional, emit the taken path, then backpatch the branch displacement to skip over the generated sequence when the condition fails. `Pin_XDirect` deliberately emits a fixed-size patchable sequence for chain-me dispatch; `chainXDirect_PPC` and `unchainXDirect_PPC` later verify and replace that exact sequence in place.

## Dependencies

The file includes `libvex_basictypes.h`, `libvex.h`, `libvex_trc_values.h`, `main_util.h`, `host_generic_regs.h`, and `host_ppc_defs.h`. From those headers it relies on VEX primitive types, assertions and panics (`vassert`, `vpanic`), allocation (`LibVEX_Alloc_inline`), printing (`vex_printf`), trace/jump constants, `HReg`/`HRegUsage`/`HRegRemap` utilities, PowerPC register constructors such as `hregPPC_GPR*`, `hregPPC_FPR*`, `hregPPC_VR*`, and all `PPCInstr`/enum/tag definitions.

It also depends on dispatcher contracts provided by function pointer parameters to `emit_PPCInstr`: `disp_cp_chain_me_to_slowEP`, `disp_cp_chain_me_to_fastEP`, `disp_cp_xindir`, and `disp_cp_xassisted`. Runtime patching depends on `VexEndness`, `VexArchInfo`, and `VexInvalRange` semantics.

## Integration Points

The instruction selector is expected to use the constructors in this file/header to build legal `PPCInstr` objects. The register allocator calls `getRRegUniverse_PPC`, `getRegUsage_PPCInstr`, `mapRegs_PPCInstr`, `genSpill_PPC`, `genReload_PPC`, and `genMove_PPC`. The final assembler path calls `emit_PPCInstr`, which must agree with all register-usage declarations and with any special scratch-register reservations.

Dispatcher integration is concentrated in `Pin_XDirect`, `Pin_XIndir`, `Pin_XAssisted`, `EvCheck`, and `ProfInc`. `XDirect` writes the guest CIA, emits a fixed-size call-through-count-register sequence, and is later patched by `chainXDirect_PPC` or restored by `unchainXDirect_PPC`. `ProfInc` emits a sentinel immediate load that `patchProfInc_PPC` replaces with the real profiling counter address. `EvCheck` has a fixed byte size reported by `evCheckSzB_PPC`.

Endianness is an integration boundary. 64-bit mode supports BE or LE in patch helpers, while 32-bit patch helpers assert BE. Every emitted instruction goes through `emit32`, and validation of existing code sequences goes through `fetch32`, so endianness must be consistent across emission and patching.

## Risks

Several correctness contracts are implicit and fragile. The non-thread-safe static register universe can be reinitialized for 32-bit versus 64-bit modes; concurrent use across modes would be unsafe. The comment in call register usage notes that FP and AltiVec caller-saved clobbers are not modeled, relying on the allocator only using callee-saved FP/vector registers.

Scratch-register assumptions are critical. GPR30 is hardwired for AltiVec address-immediate emulation, event checks, exits, and profiling; GPR29 is used for profiling; VR29 is used to synthesize vector floating multiply. Any allocator-universe or instruction-use change that makes these allocatable or fails to declare the clobber can corrupt generated code.

Patchable code size is another major risk. `mkLoadImm_EXACTLY2or5`, `isLoadImm_EXACTLY2or5`, `Pin_XDirect`, `chainXDirect_PPC`, `unchainXDirect_PPC`, and `patchProfInc_PPC` must remain byte-for-byte coordinated. Changing immediate-load encoding, branch sequences, or instruction counts can break runtime chaining/profiling unless all verifier and length assumptions are updated together.

Some sections contain likely copy/paste hazards visible from this file alone, such as AltiVec load/store emission checking `i->Pin.FpLdSt.isLoad` inside the `Pin_AvLdSt` case, and some DFP/FP128 emission cases reading sibling union fields. These may be intentional layout coincidences or latent bugs, but they are high-risk areas for maintenance because tag-specific union access is normally expected.

Mode and immediate constraints are enforced mostly with `vassert`. Invalid 64-bit operations in 32-bit mode, misaligned DS-form displacements, signed immediate `0x8000` negation cases, and unsupported conversion combinations fail late during construction or emission. Production builds or unchecked call paths could turn invalid host instruction objects into bad machine code.

## Test And Build Signals

There are strong internal assertions rather than standalone tests in this file. `RRegUniverse__check_is_sane` validates the register universe. Constructor assertions validate operand sizes, signedness, 32/64-bit mode constraints, and supported conversion combinations. Emission asserts instruction-form field widths and caps each emitted instruction sequence at 64 bytes.

Runtime patching has explicit byte-pattern checks: `chainXDirect_PPC`, `unchainXDirect_PPC`, and `patchProfInc_PPC` verify the existing fixed immediate-load and branch/load/store sequences before modifying code. `Pin_EvCheck` cross-checks emitted size against `evCheckSzB_PPC()`, currently 28 bytes.

Useful build/test coverage for this file should include both PPC32 and PPC64 code generation, BE and PPC64 LE emission paths, conditional and unconditional exits, direct chaining/unchaining, profiling-counter patching, integer and floating register allocation with spills/reloads, AltiVec operations that use GPR30/VR29 temporaries, and decimal/quad floating-point cases that use fixed FPR/VSR pairs.
