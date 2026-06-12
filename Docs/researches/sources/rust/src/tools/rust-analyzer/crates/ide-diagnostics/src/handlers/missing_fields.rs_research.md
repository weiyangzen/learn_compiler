# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/missing_fields.rs

## Purpose
This file reports record expressions or patterns that omit required struct fields and provides a fix to fill those fields.

## Important APIs/Data Structures
`missing_fields` consumes `hir::MissingFields`. `fixes` builds expression or pattern field insertions. Helpers include `make_ty` and `get_default_constructor`, which choose default fill expressions from type information.

## Control Flow
The diagnostic message lists each missing field. Fix generation skips tuple-index fields, maps the original range, checks field visibility from the current module, and branches between record expressions and record patterns. Expression fixes prefer local variables with compatible types for shorthand, then trivial constructors, then configured defaults (`todo!()`, `_`, or type-based defaults). Pattern fixes add shorthand binding fields. Text edits are produced via tree diff, except macro-origin edits replace the whole mapped range.

## Dependencies
The file uses HIR type, visibility, module, associated-item, and famous-def APIs; `ide_db` text edit, source change, tree diff, import path search, and trivial-constructor helpers; syntax `make` and `SyntaxEditor`; and diagnostic config `ExprFillDefaultMode`.

## Integration Points
It integrates semantic missing-field analysis with editor assists. It uses current scope locals, module path finding, visibility checks, `Default` trait detection, `Option::None`, `new()` constructors, builtin literals, and unit constructors.

## Risks
Fix generation is complex and sensitive to macro mapping, formatting preservation, visibility, type coercion, and path display. Macro replacements can discard whitespace because expansion loses original formatting. Default expression selection may be surprising for custom types or arrays.

## Test/Build Signals
Tests cover diagnostics for record patterns, no diagnostic with `..`, assignment contexts, macro range mapping, filling expression fields with defaults, pattern fixes, visibility/no-fix cases, local shorthand candidates, and default-constructor behavior.
