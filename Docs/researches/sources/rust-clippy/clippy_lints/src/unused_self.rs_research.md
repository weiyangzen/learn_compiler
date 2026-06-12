# Research: sources/rust-clippy/clippy_lints/src/unused_self.rs

## Purpose
Implements the `UNUSED_SELF` pedantic lint, warning on inherent methods that take `self` but never use that argument.

## Important APIs/Data Structures
`UnusedSelf` stores `avoid_breaking_exported_api` from `Conf`. The late pass uses `is_local_used` and `is_todo_unimplemented_stub` to decide whether the first parameter is meaningfully used.

## Control Flow
`check_impl_item` skips macro expansions, finds inherent impl methods, respects exported-API configuration, obtains the function body and first parameter, then lints if the self parameter is unused and the body is not a todo/unimplemented stub.

## Dependencies
Depends on `clippy_config`, `clippy_utils::usage`, `clippy_utils::visitors`, rustc HIR impl/item metadata, associated-item classification, and effective visibility.

## Integration Points
Runs in the late lint pipeline and uses Clippy configuration to avoid suggestions that would change public API by default.

## Risks
The lint does not rewrite call sites and can be unsuitable for public APIs unless configured. Usage analysis must stay aligned with HIR body shapes and may miss semantic uses hidden behind macros that are skipped.

## Test/Build Signals
Tests should cover inherent methods, trait impl exclusions, exported and private methods, todo stubs, macro expansions, and all self receiver forms. Build signal is successful late pass compilation with current associated-item APIs.
