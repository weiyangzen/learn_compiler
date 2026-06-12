# Research: sources/sparse/builtin.c

## Purpose
This file declares, evaluates, and expands compiler builtins recognized by sparse, including GCC-style builtins, atomics, overflow checks, object-size/strlen folding, byte swaps, bit operations, and target-specific builtins.

## Important APIs/data structures
Core data structures are `struct builtin_fn`, `struct symbol_op`, and the `builtins_common` table. Public functions are `declare_builtins` and `init_builtins`; exported `generic_int_op` supports target or other builtin tables. Many static `symbol_op` instances attach `.args`, `.evaluate`, and `.expand` callbacks.

## Control flow
`init_builtins` declares common builtins, target builtins, and linearized builtins. `declare_builtin` creates a symbol and function type from a table row. Evaluation callbacks validate argument count/types and set expression types/flags; expansion callbacks replace calls with folded constant expressions when safe.

## Dependencies
It depends on sparse expression evaluation, expansion cost analysis, symbol/type machinery, target architecture data, string handling, and `compat/bswap.h`.

## Integration points
This is a front-end semantic integration point: parser-created builtin call expressions are evaluated and folded through `symbol_op` hooks. It also integrates with target-specific builtin tables via `arch_target->builtins`.

## Risks
Builtin signatures must match compiler expectations closely or sparse will misdiagnose real code. Dynamic-type handling for atomics and generic integer ops is subtle. Constant folding must respect side effects and incomplete information, especially for `object_size`.

## Test/build signals
Build success validates table references and symbol types. Sparse validation tests involving builtins, atomics, overflow, string/object size, and target builtins are the meaningful behavioral signals.
