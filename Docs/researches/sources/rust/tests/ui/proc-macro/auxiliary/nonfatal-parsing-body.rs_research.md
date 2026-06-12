# Research: sources/rust/tests/ui/proc-macro/auxiliary/nonfatal-parsing-body.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests; expected diagnostics exercise `println!("### ERRORS");`. The file has 145 line(s) and 4031 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `parse`, `stream`, `lit`, `run`
- enums: `Mode`
- item attributes: `derive(PartialEq, Clone, Copy)`

## Control Flow
- The auxiliary crate exports supporting definitions or macro_rules/proc-macro helpers that downstream UI tests import.
- Panic paths are intentional test stimuli for proc-macro panic reporting rather than application error handling.
- Runtime or compile-time assertions check the expanded code/API behavior when the test is run.

## Dependencies
- Uses `std::fmt::Debug`, `std::panic::catch_unwind`, `std::str::FromStr`, `proc_macro::*`, `self::Mode::*`, `proc_macro`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `println!("### ERRORS");`.
