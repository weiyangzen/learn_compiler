# Research: sources/llvm-project/mlir/lib/Dialect/Transform/PDLExtension/PDLExtensionOps.cpp

## Purpose
This file implements PDL-backed Transform dialect operations. It compiles named PDL patterns on demand, matches them against payload IR, exposes hook registration, and scopes PDL patterns around a nested top-level transform op.

## Important APIs/data structures
- `PatternApplicatorExtension` is a `TransformState::Extension` that owns a symbol table of PDL patterns and lazily compiled `FrozenRewritePatternSet` objects.
- `PatternApplicatorExtension::findAllMatches` compiles one named `pdl::PatternOp` and walks a root operation to collect matches.
- `transform::PDLMatchHooks` stores extra PDL constraint functions in dialect extra data.
- `PDLMatchOp::apply` runs a named PDL pattern against mapped roots.
- `WithPDLPatternsOp::apply` installs `PatternApplicatorExtension`, maps block arguments, and applies the single nested top-level transform op.
- `WithPDLPatternsOp::verify` enforces body structure and disallows nesting.

## Control flow
`WithPDLPatternsOp` locates its non-pattern transform op, attaches a `PatternApplicatorExtension` to the state for the duration of its body, maps region block arguments, and applies the nested transform. `PDLMatchOp` retrieves that extension, asks it to match the named pattern against each root payload, and publishes all matched operations as the result. The extension clones the requested PDL pattern into a temporary module, registers dialect-provided constraint hooks and a no-op rewrite function, builds a `PatternApplicator`, then walks the payload root and records successful matches.

## Dependencies
The implementation depends on PDL ops, builders, rewrite pattern infrastructure, `FrozenRewritePatternSet`, `PatternApplicator`, transform state extensions, generated PDL extension op classes, and LLVM scope-exit utilities.

## Integration points
This file bridges Transform dialect interpretation with PDL pattern matching. It uses dialect extra data initialized in `PDLExtension.cpp`, transform region mapping from the core interfaces, and generated PDL extension operation definitions.

## Risks
- `PDLMatchOp` assumes a surrounding `WithPDLPatternsOp`; without the state extension, the assertion documents invalid use that verifier/structure should prevent.
- Patterns are compiled lazily per name, which is simple but may be inefficient for many patterns.
- Matching uses `matchAndRewrite` with a no-op rewrite function; PDL patterns must be structured to terminate with the registered rewrite.
- `WithPDLPatternsOp` allows exactly one non-pattern top-level transform op and cannot be nested, limiting composition shape.

## Test/build signals
Tests should cover successful named pattern matching, unknown pattern failure, hook registration, body verifier failures, nested `WithPDLPatternsOp` rejection, and no-match success. Build signals require rewrite infrastructure, PDL, PDLInterp, and generated extension op definitions.
