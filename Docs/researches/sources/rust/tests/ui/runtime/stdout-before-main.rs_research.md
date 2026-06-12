# Research: sources/rust/tests/ui/runtime/stdout-before-main.rs
## Purpose
This listed file exercises Rust runtime startup, shutdown, panic, stack, signal, and process behavior for `stdout-before-main`. Source comments summarize the scenario as: Regression test for #130210. .init_array doesn't work everywhere, so we limit the test to just GNU/Linux.. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- static `INIT`
- fn `main`
- Attributes present: `#[used]`, `#[link_section = ".init_array"]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- The test emits text through standard I/O macros or `Write`, making output ordering and pipe behavior relevant.
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- Imports: `std::ffi::c_int`, `std::thread`.
- Notable library paths referenced: `std::thread`.

## Integration Points
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- The main risk is accidental diagnostic drift: small parser, resolver, or lint changes can require updating expected UI output.

## Test/Build Signals
- Compiletest directives observed: `run-pass`, `check-run-results`, `only-gnu`, `only-linux`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#[used]`, `#[link_section = ".init_array"]`.
- Platform/configuration tokens seen in source: `linux`.
- Source size: 24 line(s), 549 byte(s), from the listed file only.
