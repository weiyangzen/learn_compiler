# Research: sources/rust/compiler/rustc_attr_parsing/src/errors.rs

## Purpose
This file defines diagnostic structs and subdiagnostics used by attribute parsing, target checking, doc attribute parsing, diagnostic attributes, and check-cfg validation.

## Important APIs/Data Structures
- `InvalidAttrAtCrateLevel`, `InvalidTargetLint`, `InvalidAttrStyle`, and `UnsupportedAttributesInWhere` report placement problems.
- `IllFormedAttributeInput` builds a pluralized diagnostic for malformed attribute syntax with template-derived suggestions.
- Doc diagnostics cover aliases, `doc(auto_cfg)`, obsolete doc settings, doc tests, and crate-level restrictions.
- Diagnostic-attribute diagnostics cover `diagnostic::on_*`, duplicate options, invalid format placeholders, and malformed options.
- `UnexpectedCfgName`/`UnexpectedCfgValue` and nested modules encode check-cfg suggestions and Cargo/rustc invocation help.

## Control Flow
Most types are passive diagnostic payloads deriving `Diagnostic` or `Subdiagnostic`. Constructors or helper impls add lightweight logic, such as `IllFormedAttributeInput::new` formatting suggestion lists and `UnexpectedCfgCargoHelp`/`UnexpectedCfgRustcHelp` building command-line or Cargo configuration hints.

## Dependencies
The file relies on rustc diagnostic derives, `DiagArgValue`, `DiagSymbolList`, spans, symbols, `Applicability`, and crate-local unsafe-attribute suggestion types.

## Integration Points
`context.rs`, `target_checking.rs`, and individual attribute parser modules instantiate these diagnostics. Some diagnostics are emitted as lints through buffered callbacks, while others are direct errors through the session diagnostic context.

## Risks
Because this file centralizes many user-facing messages, changes can affect UI test baselines broadly. The check-cfg diagnostics encode suggestion heuristics and Cargo snippets; incorrect escaping or formatting would produce misleading remediation. Some diagnostics are transitional warnings for future hard errors, so severity policy must stay aligned with compiler compatibility plans.

## Test/Build Signals
Compilation validates diagnostic derive syntax and field usage. UI tests are the primary signal, especially tests for invalid attribute targets, malformed doc attributes, diagnostic attributes, and `unexpected_cfgs` suggestions.
