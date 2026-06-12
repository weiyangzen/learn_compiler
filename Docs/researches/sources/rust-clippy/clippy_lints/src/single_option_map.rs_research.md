# Research: sources/rust-clippy/clippy_lints/src/single_option_map.rs

## Purpose
Implements the `SINGLE_OPTION_MAP` nursery lint. It flags functions or methods whose returned expression is just mapping over an `Option` parameter, suggesting that the caller could map or that the function could operate on the inner value.

## Important APIs/Data Structures
The pass is a `LateLintPass` named `SingleOptionMap`. It inspects `FnKind`, `FnDecl`, `Body`, return type syntax, HIR method calls, and type information for `Option`.

## Control Flow
`check_fn` only considers item functions and methods with explicit return types. It peels block wrappers from the body and looks for an outer `.map(...)` call on a local path whose adjusted type is the `Option` diagnostic item. It suppresses simple pass-through closures that just call a function or method with local path arguments. Remaining matches emit a help-only lint on the function span.

## Dependencies
The lint depends on `peel_blocks`, local resolution through `Res::Local`, `MaybeResPath`/`MaybeDef`, rustc HIR body lookup for closures, and diagnostic item recognition for `Option`.

## Integration Points
It runs as a late lint because it needs type checking to distinguish `Option::map`-like method names from unrelated `.map` methods. The report is attached to the whole function span to signal a signature-level design issue.

## Risks
This is a design/style heuristic: an option-mapping wrapper can still be useful for naming, API clarity, or future extension. The suppression for simple closures is narrow and may not capture every wrapper that should be allowed.

## Test/Build Signals
No inline tests are present. UI tests should cover item functions, methods, non-`Option` `.map`, closure suppression cases, explicit return requirements, and local-argument detection.
