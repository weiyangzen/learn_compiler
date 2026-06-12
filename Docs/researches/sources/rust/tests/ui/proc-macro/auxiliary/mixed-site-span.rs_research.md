# Research: sources/rust/tests/ui/proc-macro/auxiliary/mixed-site-span.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests; expected diagnostics exercise `type A = $dollar_crate::ItemUse; // ERROR`, `$local_use; // ERROR`, `break $label_use; // ERROR`. The file has 92 line(s) and 2996 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `proc_macro_item`, `proc_macro_rules`, `with_crate`, `declare_macro`
- proc-macro entry points: `proc_macro_item`, `proc_macro_rules`, `with_crate`, `declare_macro`
- crate attributes: `feature(proc_macro_quote)`
- item attributes: `proc_macro`, `macro_export`

## Control Flow
- Compiler loads this auxiliary as a proc-macro crate, then invokes exported macro entry point(s) `proc_macro_item`, `proc_macro_rules`, `with_crate`, `declare_macro`.
- Panic paths are intentional test stimuli for proc-macro panic reporting rather than application error handling.

## Dependencies
- Uses `proc_macro`, `proc_macro::*`, `$dollar_crate::proc_macro_item as _`, `$krate::$$i as _`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Edition-gated syntax or resolver behavior may change the expected parse/resolve result.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `type A = $dollar_crate::ItemUse; // ERROR`; `$local_use; // ERROR`; `break $label_use; // ERROR`.
