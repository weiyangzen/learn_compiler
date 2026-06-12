# Research: sources/valgrind/VEX/priv/host_nanomips_defs.c

## Purpose

`host_nanomips_defs.c` implements the nanoMIPS host backend instruction model declared in `host_nanomips_defs.h`. It allocates and prints `NANOMIPSInstr` nodes, reports and remaps register usage for the generic register allocator, generates spill/reload/move instructions, encodes pseudo-instructions into nanoMIPS machine code, patches translation chaining and profile-counter sequences, and builds the real-register universe.

## Important APIs/Data Structures

- Constructor functions `NANOMIPSInstr_Imm`, `NANOMIPSInstr_Alu`, `NANOMIPSInstr_Unary`, `NANOMIPSInstr_Cmp`, `NANOMIPSInstr_Call`, `NANOMIPSInstr_XDirect`, `NANOMIPSInstr_XIndir`, `NANOMIPSInstr_XAssisted`, `NANOMIPSInstr_Load`, `NANOMIPSInstr_Store`, `NANOMIPSInstr_Cas`, `NANOMIPSInstr_LoadL`, `NANOMIPSInstr_StoreC`, `NANOMIPSInstr_MoveCond`, `NANOMIPSInstr_EvCheck`, and `NANOMIPSInstr_ProfInc` allocate `NANOMIPSInstr` objects with `LibVEX_Alloc_inline`.
- `ppHRegNANOMIPS` and `ppNANOMIPSInstr` format physical/virtual registers and all instruction tags for tracing.
- `getRegUsage_NANOMIPSInstr` marks reads, writes, modifies, register-register moves, call-clobbered registers, and exit-instruction inputs for the register allocator.
- `mapRegs_NANOMIPSInstr` applies `HRegRemap` to all remappable operands inside each instruction variant.
- `genSpill_NANOMIPS`, `genReload_NANOMIPS`, and `genMove_NANOMIPS` provide allocator-directed stack-slot loads/stores and OR-based register moves.
- Encoding helpers such as `emit32`, `mkFormNano2Regs12imm`, `mkFormNano2Regs16imm`, `mkFormNano1Reg`, `mkFormNanoPShift`, `mkFormNanoP32A0`, `mkFormNanoPU12`, `mkFormNanoPBR1`, `mkFormNanoPBR2`, `mkFormNanoPLSS9`, `doMemAccess_IR`, `mkLoadImm32_EXACTLY2`, and `mkLoadImm` construct final instruction words.
- `emit_NANOMIPSInstr` is the main assembler hook. It lowers pseudo-instructions to bytes and returns the emitted length.
- `evCheckSzB_NANOMIPS`, `chainXDirect_NANOMIPS`, `unchainXDirect_NANOMIPS`, `patchProfInc_NANOMIPS`, and `getRRegUniverse_NANOMIPS` implement generic VEX backend services.

## Control Flow

The constructor layer simply fills tagged-union fields and asserts operand constraints. Tracing uses `ppNANOMIPSInstr` to switch on each tag and print an assembly-like representation. Register allocation first calls `getRegUsage_NANOMIPSInstr`, then `mapRegs_NANOMIPSInstr` remaps virtual registers to assigned registers; spill/reload helpers synthesize guest-state-relative word loads and stores.

Emission flows through `emit_NANOMIPSInstr`. It asserts a 32-bit host mode, switches by instruction tag, maps `HReg` operands to physical encodings with `iregNo`, and emits one or more 32-bit nanoMIPS instruction words. Basic ALU, immediate, compare, load/store, LL/SC, CAS, call, conditional move, event-check, profile-increment, and translation-exit pseudo-instructions each have dedicated lowering paths. Unsupported cases jump to `bad`, print the instruction, and panic.

Translation chaining is coordinated with the `NMin_XDirect` emission path. The emitted direct-exit sequence contains a fixed three-instruction patchable tail. `chainXDirect_NANOMIPS` verifies that tail still calls the expected chain-me dispatcher, then rewrites the two-instruction immediate load to the final destination. `unchainXDirect_NANOMIPS` performs the inverse. `patchProfInc_NANOMIPS` similarly verifies the placeholder profile-counter sequence and patches the first two instructions with the real counter address.

## Dependencies

- `libvex_basictypes.h`, `libvex.h`, and `libvex_trc_values.h` provide scalar types, ABI/jump metadata, invalidation ranges, and trace return codes for assisted exits.
- `main_util.h` provides allocation, assertions, panic, and printing helpers.
- `host_generic_regs.h` provides register usage, remapping, and real-register-universe APIs.
- `host_nanomips_defs.h` provides all instruction tags, operand enums, register aliases, and exported declarations.
- `common_nanomips_defs.h` is included transitively by the header and supplies encoding constants such as `PU12_ORI`, `_POOL32A0_ADDU32`, `PBR1_BEQC32`, and LL/SC opcodes.

## Integration Points

`host_nanomips_isel.c` creates the `NANOMIPSInstr` stream consumed here. The generic VEX register allocator depends on `getRegUsage_NANOMIPSInstr`, `mapRegs_NANOMIPSInstr`, `genSpill_NANOMIPS`, `genReload_NANOMIPS`, `genMove_NANOMIPS`, and `getRRegUniverse_NANOMIPS`. The dispatcher and code cache depend on `emit_NANOMIPSInstr`, event-check size stability, direct chaining patch/unpatch hooks, and profile-counter patching. `NMin_XAssisted` integrates IR jump kinds with VEX trace values before calling the assisted-exit dispatcher.

## Risks

- The implementation asserts `!mode64` in emission and spill/reload paths, so any generic caller attempting nanoMIPS 64-bit host mode will fail.
- Patchable sequences are size- and instruction-exact. Changing `mkLoadImm32_EXACTLY2`, `NMin_XDirect`, or `NMin_ProfInc` emission without updating patch helpers can break chaining or profiling.
- `getRegUsage_NANOMIPSInstr` checks `i->NMin.XDirect.cond` in the `NMin_XIndir` case instead of `i->NMin.XIndir.cond`, which risks missing an indirect-exit guard register or reading the wrong union field.
- `iregNo` asserts `n <= 32` even though physical register encodings should be below 32; this permissive bound could hide an invalid encoding until later emission assumptions fail.
- Memory emission asserts offsets as unsigned `< 0x1000`, so negative displacements and larger guest-state offsets are unsupported despite signed `Int` fields in the instruction representation.
- CAS lowering mutates/uses old and data registers through LL/SC sequences with branch offsets baked by hand; correctness depends on exact register-allocator usage metadata and instruction-count assumptions.
- The real-register universe names static variables with `MIPS`, which is harmless mechanically but can confuse future maintenance of nanoMIPS-specific allocation policy.

## Test/Build Signals

Build signals include compiling this file for both `_MIPSEL` and `_MIPSEB` paths and resolving all nanoMIPS encoding constants. Unit-style backend tests should emit every instruction tag and validate byte lengths and encodings for immediates, shifts, ALU ops, compares, calls, exits, loads/stores, LL/SC, CAS, conditional moves, event checks, and profile increments. Integration tests should run VEX register allocation with virtual-register remapping, spill/reload insertion, helper calls, direct/indirect/assisted exits, chaining and unchaining, and `patchProfInc_NANOMIPS`; `evCheckSzB_NANOMIPS()` must continue to match the emitted event-check length.
