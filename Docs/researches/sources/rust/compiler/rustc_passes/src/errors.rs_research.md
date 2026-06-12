# Research: sources/rust/compiler/rustc_passes/src/errors.rs

## Purpose
This file centralizes diagnostic and subdiagnostic types for `rustc_passes`. It gives attribute checking, lang item collection, entry discovery, dead-code linting, stability checking, EII validation, and related passes strongly typed diagnostic payloads.

## Important APIs/data structures
Most entries derive `Diagnostic` or `Subdiagnostic` from `rustc_macros`, using `#[diag]`, `#[label]`, `#[note]`, `#[help]`, and suggestion attributes. Manual `Diagnostic` implementations exist for `NoMainErr` and `DuplicateLangItem` because their messages depend on branching context. Important grouped enums include `MacroExport`, `UnusedNote`, `AttrApplication`, `MultipleDeadCodes`, `TraitConstStability`, `ImplConstStability`, `ChangeFields`, and `UnexportableItem`.

## Control flow
There is no compiler pass control flow here; the file defines structured payloads consumed by other modules. Derived diagnostics become `Diag` builders through macro expansion. `NoMainErr::into_diag` conditionally adds E0601 notes, labels, filename-specific help, non-root-main hints, and teach text. `DuplicateLangItem::into_diag` constructs E0152 with different wording for local duplicates, duplicate crates, and duplicates through dependency chains.

## Dependencies
The file depends on `rustc_errors`, `rustc_macros`, spans, symbols, HIR targets, `Ty`, main-definition metadata, pass-local types such as `ProcMacroKind`, and `lang_items::Duplicate`.

## Integration points
Every listed pass in this group imports selected diagnostics from this file. It is also shared by other `rustc_passes` modules outside the work item, such as attribute/export checks and ABI tests. Fluent-style strings embedded in attributes are the contract between the diagnostic type and emitted compiler messages.

## Risks
Changing field names or diagnostic attribute arguments can break macro expansion or downstream call sites. Manual diagnostics must keep arguments in sync with message fragments. Some diagnostics carry suggestions with `machine-applicable` applicability, so incorrect spans can cause bad automated fixes. The file is broad, so edits intended for one pass can accidentally affect unrelated diagnostics.

## Test/build signals
Build signals are successful diagnostic macro expansion and no unused or missing diagnostic arguments. UI tests across attribute validation, lang items, stability, dead code, EII, entry, and feature gates are the main behavioral signal because they snapshot emitted messages and suggestions.
