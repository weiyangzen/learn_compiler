# Research: sources/sparse/example.c

## Purpose

`example.c` demonstrates how to build a compiler backend on Sparse's linearized IR. It parses C files, expands and linearizes symbols, lowers SSA with `unssa()`, assigns inter-block storage, performs simple register/spill management, and prints pseudo i386-style output.

## Important APIs/Data Structures

- `main()` is the standalone driver.
- `compile(struct symbol_list *list)` expands symbols, linearizes them, and emits each entrypoint.
- `struct hardreg` tracks a physical register, contained pseudos, busy/dead state, and whether it was used.
- `struct bb_state` carries per-basic-block input/output/internal storage plus condition-code cache state.
- `struct operand` abstracts registers, immediates, memory addresses, and effective addresses.
- `opcodes[]` maps linearized `OP_*` instruction codes to printable mnemonics.

## Control Flow

The executable initializes Sparse, compiles initialization symbols, then parses and compiles each file. For each linearized function, `output()` calls `unssa()`, `set_up_storage()`, architecture-specific storage setup, and `output_bb()` from the entry block. `output_bb()` recursively emits parent blocks first, gathers storage, marks used registers, calls `generate()`, frees block state, and then emits children. `generate()` resets hard registers, marks inputs, labels the block, and dispatches each instruction through `generate_one_insn()`.

## Dependencies

The file includes `symbol.h`, `expression.h`, `linearize.h`, `flow.h`, `storage.h`, and `target.h`. It depends on Sparse linear IR opcodes, `struct instruction`, `pseudo_t`, basic blocks, storage hashes, SSA lowering, storage allocation helpers, symbol expansion, linearization, target bit sizes, and global debug/verbosity flags.

## Integration Points

This backend is a worked example for the linearization pipeline rather than the direct AST backend in `compile-i386.c`. It integrates after semantic evaluation and expansion through `linearize_symbol()`. It uses `storage.h` helpers to coordinate pseudo locations across block boundaries and emits calling convention/storage hints in `set_up_arch_entry()`, `set_up_arch_exit()`, and `set_up_arch_switch()`.

## Risks

The file is intentionally simple and incomplete. Switch output is explicitly unimplemented, phi/phisource and unknown instructions print unimplemented lines, and register allocation is local and heuristic. It assumes a small i386-like register set and simple calling convention. Some generated text is illustrative rather than real assembler, and condition-code caching depends on instruction ordering. Global hard-register state and stack offsets are reset per function, so parallel emission is not supported.

## Test/Build Signals

Smoke tests should build the example backend and run it on small functions covering arithmetic, loads/stores, branches, calls, returns, inline asm, casts, and simple control flow after SSA lowering. Expected signals include labeled basic blocks, register moves, storage comments when verbose, return values in `%eax`, and clear `unimplemented:` output for unsupported IR.
