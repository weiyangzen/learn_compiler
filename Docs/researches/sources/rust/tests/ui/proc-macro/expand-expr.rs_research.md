# Research: sources/rust/tests/ui/proc-macro/expand-expr.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `expand_expr_fail!("string"; hello); //ERROR:...`, `expand_expr_fail!($); //ERROR: expected expression,...`, `expand_expr_fail!(echo_tts!($)); //ERROR: expected...`. The file has 135 line(s) and 4172 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- macro_rules: `echo_tts`, `echo_lit`, `echo_expr`, `simple_lit`, `mac`
- crate attributes: `feature(concat_bytes)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.
- Panic paths are intentional test stimuli for proc-macro panic reporting rather than application error handling.

## Dependencies
- Uses `expand_expr`, `expand_expr::{ check_expand_expr_file, echo_pm, expand_expr_fail, expand_expr_is, recursive_expand,`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.
- Uses include machinery, tying the test to relative fixture paths and source-span preservation.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `expand_expr_fail!("string"; hello); //ERROR: expected one of `.`, `?`, or an operator,...`; `expand_expr_fail!($); //ERROR: expected expression, found `$``; `expand_expr_fail!(echo_tts!($)); //ERROR: expected expression, found `$``; `expand_expr_fail!(echo_pm!($)); //ERROR: expected expression, found `$``; `expand_expr_is!("string", echo_tts!("string"; hello)); //ERROR: macro expansion ignores...`; `expand_expr_is!("string", echo_pm!("string"; hello)); //ERROR: macro expansion ignores...`; ... .
