# Research: sources/rust/tests/ui/self-profile/pretty_print_no_ice.rs
## Purpose
This listed file exercises self-profile output pretty-printing behavior for `pretty-print-no-ice`. Source comments summarize the scenario as: Checks that when we use `-Zself-profile-events=args`, it is possible to pretty print paths using `trimmed_def_paths` even without producing diagnostics. Issue: <https://github.com/rust-lang/rust/issues/144457>.. In compiletest terms, the expected behavior is encoded by directives and inline annotations.

## Important APIs/Data Structures
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `std::sync::atomic::AtomicUsize`, `std::sync::atomic::Ordering::Relaxed`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Zself-profile={{build-base}} -Zself-profile-events=args`.

## Risks
- The main risk is accidental diagnostic drift: small parser, resolver, or lint changes can require updating expected UI output.

## Test/Build Signals
- Compiletest directives observed: `compile-flags: -Zself-profile={{build-base}} -Zself-profile-events=args`, `build-pass`.
- Inline diagnostic expectation markers: 0.
- Source size: 14 line(s), 448 byte(s), from the listed file only.
