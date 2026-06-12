# Research: sources/rust/compiler/rustc_builtin_macros/src/cfg_eval.rs

## Purpose
Implements `#[cfg_eval]`, which eagerly evaluates nested `#[cfg]` and `#[cfg_attr]` inside a macro input or attribute target.

## Important APIs/Data Structures
- `expand` is the attribute entry point.
- `cfg_eval` constructs `CfgEval(StripUnconfigured)` and configures one `Annotatable`.
- `has_cfg_or_cfg_attr` cheaply detects whether reparsing is needed.
- `CfgEval` implements `MutVisitor` to configure items, statements, fields, variants, params, arms, and expressions.

## Control flow
The attribute entry validates usage and duplicate attributes, then calls `cfg_eval`. If the annotatable has no cfg/cfg_attr attributes, it is returned unchanged. Otherwise it is converted back to tokens, reparsed with `parser.capture_cfg = true`, and recursively configured with `StripUnconfigured` so both AST nodes and captured tokens reflect cfg stripping. Parse errors are emitted and the original annotatable is preserved.

## Dependencies
Uses rustc AST visitor/mut-visitor APIs, `StripUnconfigured`, parser force-collection modes, `Session`, `Features`, `configure!`, `smallvec`, `tracing`, and local utility checks.

## Integration points
Used directly by `#[cfg_eval]` and internally by derive expansion to evaluate cfgs before deriving. It bridges token-level attribute capture with AST-level configuration.

## Risks
Reparse must be lossless for proc-macro-visible tokens. Skipping reparse when cfg attributes exist would leave stale tokens. Visitor coverage must stay aligned with AST shapes where cfg can appear. Error recovery must avoid discarding user code after failed reparse.

## Test/build signals
Tests should cover nested cfg/cfg_attr in derive inputs, expressions, statements, generic params, fields, enum variants, and token preservation for proc macros. Parser or AST visitor changes are primary build-break signals.
