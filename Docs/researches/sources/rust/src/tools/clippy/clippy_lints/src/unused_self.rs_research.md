# Research: sources/rust/src/tools/clippy/clippy_lints/src/unused_self.rs

## Purpose
This file implements `UNUSED_SELF`, a pedantic lint for inherent methods that take `self` but do not use it.

## Important APIs/Data Structures
- `UnusedSelf` stores the `avoid_breaking_exported_api` config flag.
- `check_impl_item` inspects inherent implementation methods and their bodies.
- Clippy visitor utilities determine whether the self parameter is used and whether the body is a todo/unimplemented stub.

## Control Flow
For each impl item, the pass skips macro expansions, confirms the parent is an inherent impl, confirms the associated item is a method, checks exported API configuration, obtains the function body, and inspects the first parameter. If the self parameter is unused and the body is not a stub, it emits help to refactor to an associated function.

## Dependencies
The lint depends on `clippy_config::Conf`, `is_local_used`, `is_todo_unimplemented_stub`, rustc HIR impl/body APIs, associated item metadata, and effective visibility.

## Integration Points
It integrates with Clippy configuration and rustc visibility computation. It only analyzes inherent impl methods, leaving trait methods alone because `self` may be contractually required.

## Risks
The lint can imply breaking API changes, which is why exported API avoidance is configurable. It does not propose an automated rewrite because removing `self` can require call-site updates.

## Test/Build Signals
Tests should cover inherent methods, trait impl methods, exported methods under both config settings, macro expansions, and stub bodies. Build failures would point to associated item or effective visibility API changes.
