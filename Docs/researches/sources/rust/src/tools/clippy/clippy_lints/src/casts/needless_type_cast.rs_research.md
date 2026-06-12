# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/needless_type_cast.rs

## Purpose
This file implements `NEEDLESS_TYPE_CAST`, identifying numeric bindings declared with one type but used only through casts to a different type.

## Important APIs/data structures
`BindingInfo` records the original numeric type, source type span, and optional initializer. `UsageInfo` records whether a use is cast to a target type and whether it appears in a generic context. The main API is `check(cx, body)`.

## Control flow
The body walker collects explicitly typed numeric `let` bindings and let expressions, excluding macro expansions, unsafe initializers, and generic-return initializers. It then scans all uses of each binding. If every use casts to the same different target type and none are in generic contexts, it lints the original type annotation. If the initializer cannot naturally coerce to the target and there is more than one use, the suggestion also casts the initializer.

## Dependencies
It depends on rustc HIR body, let, pattern, expression, and unsafe-block forms; type visitation for generics; `FxHashMap`; Clippy expression visitors; and suggestion utilities.

## Integration points
`casts/mod.rs` invokes this from `LateLintPass::check_body`, making it broader than a single cast expression and allowing whole-body usage analysis.

## Risks
The lint must avoid changing inference or generic API selection. It suppresses generic contexts, unsafe initializers, single-use non-coercible initializers, and macro expansions to reduce semantic risk.

## Test/build signals
Tests should cover constants and locals always cast to one type, mixed cast targets, uncast uses, generic function/method contexts, unsafe blocks, coercible numeric literals, non-coercible initializers, and multipart suggestions.
