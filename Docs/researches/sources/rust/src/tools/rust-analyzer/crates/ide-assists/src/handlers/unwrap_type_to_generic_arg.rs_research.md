# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/unwrap_type_to_generic_arg.rs

## Purpose

This handler implements `unwrap_type_to_generic_arg`, a type-level refactor that replaces a generic path type with its single type argument. For example, it rewrites `Option<i32>` to `i32` when the cursor is on the path type.

## Important APIs/Data Structures

- `unwrap_type_to_generic_arg(acc, ctx)` is the assist entry point.
- `ast::PathType`, `path.segment()`, and `generic_arg_list()` locate the generic argument list to inspect.
- `syntax::ast::GenericArg` distinguishes type arguments from lifetime and const arguments.
- `AssistId::refactor_extract("unwrap_type_to_generic_arg")` classifies the assist as an extraction-style refactor.
- The assist editor replaces the whole `PathType` syntax node with the selected generic type argument syntax node.

## Control Flow

The handler finds the `ast::PathType` at the cursor, then obtains the path segment and its generic argument list. It iterates over generic arguments, ignoring lifetime and const arguments, accepting exactly one type argument, and rejecting the assist if it sees a second type argument or any other unsupported generic argument shape. Once a single type argument is found, it registers the assist with a label that includes the argument text and replaces the original path type with that argument.

This is a purely syntactic assist. It does not resolve whether the outer type is `Option`, `Vec`, a user-defined generic, or any other generic type.

## Dependencies

The file uses `ide_db::assists::AssistId`, `syntax` AST nodes, `AstNode`, and local `AssistContext`/`Assists`. It has no direct dependency on HIR or semantic type inference.

## Integration Points

`lib.rs` registers this handler as `unwrap_type_to_generic_arg::unwrap_type_to_generic_arg`. The file includes focused unit tests through `crate::tests::{check_assist, check_assist_not_applicable}`. Its documentation example is included in `tests/generated.rs` as a generated doctest.

## Risks

Because the assist is syntax-only, it can apply to any generic path with one type argument, not only wrappers where unwrapping is semantically meaningful. Conversely, it rejects common multi-type wrappers such as `Result<T, E>` even if the user might want the first type argument. It ignores lifetimes and const arguments so types like `Foo<'a, T, 3>` can unwrap to `T`, but more complex generic argument forms may cause the assist to be unavailable. Replacement of the whole `PathType` may drop qualification, outer aliases, or context that was intentional.

## Test/Build Signals

Tests cover basic `Option<i32>`, non-generic non-applicability, multi-type-argument non-applicability, lifetime/const argument tolerance, and use in a `let` type ascription. The generated doctest covers the return-type example. Good validation commands are `cargo test -p ide-assists unwrap_type_to_generic_arg` or the generated assist doctest target. Additional useful cases would include qualified paths, nested generic arguments, and associated type paths.
