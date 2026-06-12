# Research: sources/rust/src/tools/rust-analyzer/crates/mbe/src/macro_call_style.rs

## Purpose
This small file defines the supported invocation styles for declarative macros and a bitflag set representation for macros that support one or more styles.

## Important APIs and data structures
- `MacroCallStyle` is an enum with `FnLike`, `Attr`, and `Derive`.
- `MacroCallStyles` is a `bitflags` set with `FN_LIKE`, `ATTR`, and `DERIVE`.
- `impl From<MacroCallStyle> for MacroCallStyles` converts a single style to its bitflag.

## Control flow
There is no runtime control flow beyond the conversion match. Macro parsers assign `MacroCallStyle` per rule, and `DeclarativeMacro::rule_styles` folds them into `MacroCallStyles`.

## Dependencies
The only external dependency is `bitflags`. Consumers are in `mbe/src/lib.rs` and `mbe/src/parser.rs`.

## Integration points
Rule parsing detects optional `attr()` and `derive()` prefixes and stores the corresponding style. Expansion callers pass a concrete `MacroCallStyle` so the expander can select compatible rules.

## Risks
Because this type gates rule selection, adding a new macro invocation style would require updating both the enum and bitflags conversion. The bit width is `u8`, which is sufficient for current styles.

## Test/build signals
Coverage is indirect through macro parsing and expansion tests that use rule styles. Build failures would be immediate if bitflag names or derives diverge from consumers.
