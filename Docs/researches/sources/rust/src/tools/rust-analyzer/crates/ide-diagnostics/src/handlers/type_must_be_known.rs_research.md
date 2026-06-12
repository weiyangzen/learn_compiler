# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/type_must_be_known.rs

## Purpose
This handler reports inference failures where rust-analyzer needs a concrete type or const value.

## Important APIs/data structures
It consumes `hir::TypeMustBeKnown<'db>`, uses `SpanAst`, `Either<hir::Type, String>`, `SyntaxNodePtr`, `HirDisplay`, and `stdx::format_to`. The diagnostic code is rustc hard error `E0282`.

## Control flow
The handler starts with `d.at_point` and `d.top_term`, then adjusts call-expression diagnostics when the expression type itself is known but the callable return type still contains unknowns. It formats a full-type message when the top term is available and not wholly unknown, otherwise falls back to a shorter type-annotations-needed message.

## Dependencies
It depends on semantic node conversion, expression type lookup, callable return-type inspection, and HIR type/const display.

## Integration points
The diagnostic mirrors rustc inference errors and is emitted at the syntax node where more type information is required. It has no fix, leaving annotation choice to the user.

## Risks
The local adjustment is marked as something that may belong at the emitting site. If the adjusted node is wrong, the diagnostic range can move from the true ambiguity. Full type display may be noisy for complex inferred terms.

## Test/build signals
Tests cover unknown callable/index receiver types, unannotated generic returns, container generic holes, function pointer inference, async spawn-like generics, and formatted full-type output.
