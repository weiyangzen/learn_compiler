# Research: sources/llvm-project/polly/lib/External/isl/isl_ast_build_expr.h

## Purpose

`isl_ast_build_expr.h` is the private interface for expression construction during isl AST generation. It exposes the subset of expression-building helpers needed across AST-generation compilation units while keeping their implementations in `isl_ast_build_expr.c`.

The header bridges `isl_ast_build` context management and AST node/expression construction: it lets other files turn sets, affine expressions, piecewise affine values, and executed schedules into AST-level conditions, arithmetic expressions, or user nodes.

## Important APIs/Data Structures

- `isl_ast_build_expr_from_basic_set(build, bset)` creates a boolean AST expression for one basic set in the internal schedule space.
- `isl_ast_build_expr_from_set_internal(build, set)` creates a boolean AST expression for a set already in the internal schedule space.
- `isl_ast_build_expr_from_pw_aff_internal(build, pa)` creates an AST expression for a piecewise affine expression in the internal schedule space.
- `isl_ast_expr_from_aff(aff, build)` creates an AST arithmetic expression from an affine expression under the simplification context supplied by `build`.
- `isl_ast_expr_set_op_arg(expr, pos, arg)` is declared as an expression mutation helper for setting an operation argument.
- `isl_ast_build_call_from_executed(build, executed)` creates a user AST node from a single-valued executed schedule map.
- The header forward-uses public isl object types from `<isl/ast.h>` and `<isl/ast_build.h>` rather than defining new data structures.

## Control Flow

This header has no executable control flow. Its role in the AST-generation flow is to make internal constructors visible to other units:

1. Node-generation code derives loop bounds, guards, domains, or executed schedules.
2. It calls these helpers with the current `isl_ast_build`.
3. The implementation in `isl_ast_build_expr.c` consults the build domain, iterator ids, generated constraints, and schedule mapping.
4. The resulting `isl_ast_expr` or `isl_ast_node` is attached to guards, bounds, calls, accesses, or leaf user nodes.

The distinction between `*_internal` and non-internal APIs is important: declarations here are specifically for internal schedule-space inputs. Public wrappers in the C file handle external schedule-space pullbacks where needed.

## Dependencies

- Includes `<isl/ast.h>` for `isl_ast_expr` and `isl_ast_node`.
- Includes `<isl/ast_build.h>` for the public `isl_ast_build` type and ownership annotations used by callers.
- Depends on private implementation contracts in `isl_ast_build_expr.c` and state invariants from `isl_ast_build_private.h`, although it does not include the latter directly.

## Integration Points

- Used by AST node generation code that needs guard expressions, loop-bound arithmetic, or default leaf call nodes.
- Implemented by `isl_ast_build_expr.c`, which also provides public wrappers for external schedule-space expressions.
- Works with `isl_ast_build_private.h` helpers because the implementation needs build-domain simplification and iterator lookup.
- `isl_ast_build_call_from_executed` integrates with the `create_leaf` fallback path described by `isl_ast_build_private.h`.

## Risks

- The header exposes internal-schedule-space helpers. Passing external schedule-space objects to `*_internal` functions can bypass schedule-map pullbacks and produce wrong expressions.
- Ownership annotations are part of the ABI contract. Callers must pass taken objects where required and must not reuse them after the call.
- The declaration of `isl_ast_expr_set_op_arg` indicates mutable AST expression surgery; callers need to preserve operation arity and object ownership.
- Because this is a private header, changes can break internal compilation units even if public isl headers remain stable.

## Test/Build Signals

- Compilation of any AST-generation unit including this header validates type visibility and prototype consistency.
- Link tests should confirm that all declared symbols are implemented in the linked isl AST objects.
- Behavioral coverage comes indirectly from guard, affine expression, piecewise affine, and executed-call AST-generation tests.
- Static analysis should flag mismatches in `__isl_take`, `__isl_keep`, and `__isl_give` ownership usage at call sites.
