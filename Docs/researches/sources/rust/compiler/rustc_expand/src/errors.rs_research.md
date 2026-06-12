# Research: sources/rust/compiler/rustc_expand/src/errors.rs

## Purpose

`errors.rs` is the structured diagnostic catalog for `rustc_expand`. It defines diagnostic and subdiagnostic structs/enums consumed by cfg stripping, macro expansion, macro-by-example checking/transcription, module loading, proc-macro execution, glob delegation, trace macros, and metavariable expression parsing.

## Important APIs/Data Structures

- Cfg and feature diagnostics: `CfgAttrNoAttributes`, `FeatureRemoved`, `FeatureRemovedReason`, `FeatureNotAllowed`, `InvalidCfg`, `RemoveExprNotSupported`, `CrateNameInCfgAttr`, and `CrateTypeInCfgAttr`.
- Macro expansion diagnostics: `RecursionLimitReached`, `WrongFragmentKind`, `UnsupportedKeyValue`, `IncompleteParse`, `RemoveNodeNotSupported`, `TraceMacro`, `TrailingMacro`, `UnusedBuiltinAttribute`, and `MacroCallUnusedDocComment`.
- Module diagnostics: `ModuleCircular`, `ModuleInBlock`, `ModuleInBlockName`, `ModuleFileNotFound`, and `ModuleMultipleCandidates`.
- Proc-macro diagnostics: `ProcMacroPanicked`, `ProcMacroPanickedHelp`, `ProcMacroDerivePanicked`, `ProcMacroDerivePanickedHelp`, `CustomAttributePanicked`, `CustomAttributePanickedHelp`, and `ProcMacroDeriveTokens`.
- Macro-by-example diagnostics: repetition, duplicate binding, missing/invalid fragment specifier, wrong repetition operator, unknown macro variable, and macro args delimiter diagnostics.
- Metavariable expression diagnostics are grouped in the nested `metavar_exprs` module and re-exported with `pub(crate) use metavar_exprs::*`.
- `InvalidIdentReason::new()` classifies invalid `${concat(...)}` identifier output as empty, invalid start, or invalid continuation.

## Control Flow

This file does not perform expansion. Its structs are instantiated by other modules and emitted through `Session` or diagnostic context handles. The `#[derive(Diagnostic)]` and `#[derive(Subdiagnostic)]` macros turn these Rust types and field annotations into localized compiler diagnostics with primary spans, labels, notes, help messages, suggestions, and error codes.

Cfg code emits `FeatureRemoved`, `FeatureNotAllowed`, `InvalidCfg`, and cfg_attr-specific diagnostics. Expansion code emits recursion-limit, wrong-fragment, incomplete-parse, unsupported attribute, removed-node, glob-delegation, unused doc-comment, and unused built-in attribute diagnostics. Module code uses the module-related diagnostics while resolving out-of-line modules. Proc-macro infrastructure reports panics and unparsable derive output. MBE checking, parsing, and transcription use the repetition and metavariable diagnostics.

`InvalidIdentReason::new()` is one of the few behavioral functions. It inspects the generated symbol's characters using `rustc_lexer` identifier predicates to choose the correct subdiagnostic for invalid identifiers produced by metavariable concatenation.

## Dependencies

The file depends on `rustc_errors` diagnostic codes and derive macro conventions, `rustc_macros::{Diagnostic, Subdiagnostic}`, `rustc_hir::limit::Limit`, `rustc_span` spans, identifiers, symbols, and normalized macro-rules identifiers, plus `rustc_lexer` for identifier classification inside `InvalidIdentReason::new()`.

## Integration Points

- `config.rs` imports cfg and feature diagnostics directly.
- `expand.rs` imports expansion, recursion, incomplete parse, glob delegation, and unused attribute diagnostics.
- `base.rs` uses `ResolveRelativePath`, `MacroBodyStability`, and trace diagnostics.
- `mbe` submodules use repetition, fragment, duplicate binding, metavariable, and delimiter diagnostics.
- `module.rs` uses the module path and circularity diagnostics.
- `proc_macro.rs` and related proc macro server code use panic and token diagnostics.

## Risks

- Diagnostic structs are part of compiler UI behavior. Renaming fields or changing messages can require updating many UI test baselines.
- Suggestions with `machine-applicable` applicability must be exact; inaccurate spans or code strings can produce invalid automated fixes.
- Some diagnostics encode policy, such as forbidden `crate_type` in cfg_attr or `pat` fragment edition migration. Behavior changes should be coordinated with feature gates and edition tests.
- `InvalidIdentReason::new()` assumes it is called only for invalid identifiers; it panics if it cannot find an invalid continuation after a valid start.
- Nested metavariable expression diagnostics have pluralization and argument-count metadata; callers must fill the note flags and counts consistently.

## Test/Build Signals

- Building `rustc_expand` validates diagnostic derive attributes, field names, and type compatibility.
- UI test suites are the primary signal; output changes in macro, cfg, module, and proc-macro tests indicate these definitions changed user-facing behavior.
- Rustfix tests should cover machine-applicable suggestions for missing fragment specifiers, cfg syntax, macro delimiter repair, removed trailing tokens, and unused attributes.
- Metavariable expression tests should cover invalid identifiers, extra tokens, missing parentheses, unrecognized expressions, and unrecognized variables.
