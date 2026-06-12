# Research: sources/rust/tests/ui/sanitize-attr/invalid-sanitize.rs
## Purpose
This listed file exercises sanitize attribute validation for `invalid-sanitize`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- fn `multiple_consistent`
- fn `multiple_inconsistent`
- fn `wrong_value`
- fn `name_value`
- fn `just_word`
- fn `wrong_value_realtime`
- fn `async_nonblocking`
- fn `test`
- Attributes present: `#![feature(sanitize)]`, `#[sanitize(brontosaurus = "off")]`, `#[sanitize(address = "off")]`, `#[sanitize(address = "on")]`, `#[sanitize(address = "bogus")]`, `#[sanitize = "off"]`, `#[sanitize]`, `#[sanitize(realtime = "on")]`, `#[sanitize(realtime = "nonblocking")] //~ WARN: the async executor can run blocking code, without realtime sanitizer catching it [rtsan_nonblocking_async]`, `#[sanitize(realtime = "nonblocking")]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Async syntax or future construction is present, so edition parsing and lowered async forms participate in the test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`.
- Inline diagnostic expectation markers: 10.
- Crate/item attributes influencing the build: `#![feature(sanitize)]`, `#[sanitize(brontosaurus = "off")]`, `#[sanitize(address = "off")]`, `#[sanitize(address = "on")]`, `#[sanitize(address = "bogus")]`, `#[sanitize = "off"]`, `#[sanitize]`, `#[sanitize(realtime = "on")]`, `#[sanitize(realtime = "nonblocking")] //~ WARN: the async executor can run blocking code, without realtime sanitizer catching it [rtsan_nonblocking_async]`, `#[sanitize(realtime = "nonblocking")]`.
- Source size: 45 line(s), 1525 byte(s), from the listed file only.
