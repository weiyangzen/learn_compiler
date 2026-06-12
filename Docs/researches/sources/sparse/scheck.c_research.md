# Research: sources/sparse/scheck.c

## Purpose
`scheck.c` is a standalone symbolic checker client for Sparse IR. It translates a subset of integer IR into Boolector bit-vector formulas and checks custom builtins such as `__assume`, `__assert`, `__assert_eq`, and `__assert_const`.

## Important APIs/Data Structures
- `builtins_scheck[]` declares checker-specific builtins.
- Boolector helper functions map Sparse integer types and pseudos to sorts and nodes: `get_sort()`, `mkvar()`, `mktvar()`, `mkivar()`, and `get_arg()`.
- Translation helpers cover zero/sign extension, truncation slices, binary integer ops, integer comparisons, unary ops, and `OP_SEL`.
- Assertion helpers include `add_precondition()`, `check_btor()`, `check_assert()`, `check_equal()`, `check_const()`, and `check_call()`.
- `main()` initializes Sparse, registers builtins, defines `__SYMBOLIC_CHECKER__`, parses files, linearizes functions, and checks each entrypoint.

## Control Flow
`check_functions()` expands and linearizes each symbol, then `check_function()` creates a Boolector instance and scans basic blocks/instructions in order. Supported opcodes create Boolector nodes stored in pseudo `priv` fields. Calls to checker builtins update the accumulated precondition or assert solver obligations. On assertion failure, the checker prints Sparse IR, dumps the Boolector formula, and prints a model.

## Dependencies
Includes Boolector and Sparse headers `lib.h`, `expression.h`, `linearize.h`, `symbol.h`, and `builtin.h`. It relies on opcode range aliases, pseudo types, instruction fields, ptrlist access, Sparse initialization, parsing, expansion, and linearization.

## Integration Points
- Acts as an external tool/client over the Sparse frontend and IR pipeline.
- Uses parser/preprocessor option state via `sparse_initialize()` and `sparse(file)`.
- Relies on `opcode.def` ranges to choose supported instruction classes.

## Risks
- Only integer, selected unary/binary/comparison, select, call, return, nop, context, and deathnote instructions are supported; memory, float, and many control-flow constructs are ignored or unsupported.
- Pseudo `priv` is used to cache Boolector nodes and must not conflict with other clients.
- `rc` starts at 0 and is combined with `&=` in `OP_CALL`, which appears to keep the result false even if checks pass.
- Solver assertions are incremental in one Boolector context, so multiple checks share asserted negations unless the intended workflow accounts for that.

## Test/Build Signals
- Build requires Boolector headers and library.
- Tests should include passing/failing `__assert`, equality checks, preconditions with `__assume`, constant assertions, unsupported opcode diagnostics, and model output on failure.
