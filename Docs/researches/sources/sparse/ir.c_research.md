# Research: sources/sparse/ir.c

## Purpose
`ir.c` validates sparse's linearized IR and CFG invariants when IR debugging is enabled. It checks phi nodes, pseudo users, branches, switches, and return values before aborting on detected inconsistencies.

## Important APIs/Data Structures
- Public API: `ir_validate(struct entrypoint *ep)`.
- Helpers include `nbr_phi_operands()`, `check_phi_node()`, `check_user()`, `check_branch()`, `check_switch()`, `check_return()`, and `validate_insn()`.
- Uses `struct entrypoint`, `struct basic_block`, `struct instruction`, `pseudo_t`, phi lists, parent lists, and multijump lists.

## Control Flow
`ir_validate()` exits early unless `dbg_ir` is set and no prior error exists. It iterates every basic block and live instruction, dispatches instruction-specific checks in `validate_insn()`, reports errors with `sparse_error()` and `info()`, and calls `abort()` if any validation error was found.

## Dependencies
It includes `ir.h`, `linearize.h`, `stdlib.h`, and `assert.h`. It relies on display helpers such as `show_instruction()`, `show_entry()`, `show_label()`, and `show_pseudo()`, and diagnostic state `has_error`.

## Integration Points
Optimizer/debug code can call `ir_validate()` after linearization or transformations. It verifies invariants maintained by `linearize.c`, `flow.c`, `memops.c`, and simplification passes.

## Risks
The validator intentionally ignores some call details, so it is not a complete verifier. Phi checks depend on parent-list order matching phi-list order. Because it aborts, enabling `dbg_ir` in normal runs can turn recoverable warnings into process termination.

## Test/Build Signals
Enable IR debug validation on known-good functions and after CFG optimizations. Negative tests can construct bad phi counts, branches to removed blocks, missing return values, and invalid pseudo definitions to confirm diagnostics.
