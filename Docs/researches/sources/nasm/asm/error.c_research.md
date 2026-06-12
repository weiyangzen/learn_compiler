# Research: sources/nasm/asm/error.c

## Purpose
`error.c` implements NASM assembler diagnostics: warning-state stack management, warning enable/disable parsing, error formatting, pass-sensitive buffering, held/tentative errors, listing-file diagnostics, fatal shutdown, and usage-format selection.

## Important APIs/Data Structures
- `error_init()`, `error_pass_start(bool final)`, and `error_pass_end()` initialize and reset diagnostic state across assembly passes.
- `push_warnings()` and `pop_warnings()` implement `[WARNING push|pop]`.
- `set_warning_status(const char *value)` parses `-w`, `-W`, and directive-style warning controls.
- `error_pfx(errflags severity)` maps severity flags to text prefixes.
- `nasm_verror()` is the common diagnostic backend for normal errors and warnings.
- `nasm_verror_critical()` handles critical/panic paths with minimal dependencies.
- `nasm_error_hold_push()` and `nasm_error_hold_pop()` support tentative diagnostics used by speculative assembly logic.
- `set_error_format()` selects GNU or MSVC line formatting.
- `struct warning_stack`, `struct nasm_errtext`, and `struct nasm_errhold` store warning snapshots and deferred diagnostics.

## Control Flow
Initialization resets `erropt.worst` and captures the command-line warning state as the unpoppable base. At each pass start, warnings are buffered on non-final passes; at pass end, buffered warnings are freed and the warning stack is unwound to the base state.

`nasm_verror()` computes the true severity, including warning promotion to error. Critical-or-worse diagnostics go to `nasm_verror_critical()` and terminate. Suppressed diagnostics return early. Otherwise a `nasm_errtext` object captures formatted message, source location, severity, true type, and `errno`. If an error hold is active and the true type is nonfatal or lower, the diagnostic is appended to the hold list; otherwise it is issued immediately.

`nasm_issue_error()` decides whether to buffer, print, list, or terminate. It applies pass filtering, constructs warning suffixes such as `[-w+...]`, writes buffered warnings before non-warning errors, sends diagnostics to `lfmt->error()`, updates `erropt.worst`, marks undead errors, and calls `die_hard()` for fatal-or-worse true severities.

## Dependencies
This file depends on `error.h`, `listing.h`, `srcfile.h`, `strlist.h`, global `erropt`, warning tables (`warning_alias`, `warning_state`, `warning_name`), preprocessor suppression/listing hooks, output cleanup hooks (`close_output()`, `print_final_report()`), and pass-state helpers.

## Integration Points
- Listing integration is direct: diagnostics are also sent to `lfmt->error()`.
- Source integration uses `src_where_error()`, `src_where()`, and global input/output names to format locations.
- Preprocessor integration can suppress diagnostics and request macro expansion context via `pp_suppress_error()` and `pp_error_list_macros()`.
- Code generation uses error holds for speculative operations such as instruction-size testing.
- Fatal diagnostics coordinate cleanup with listing and output backends.

## Risks
Diagnostics are pass-sensitive; emitting or suppressing a warning in the wrong pass can change user-visible output or convergence behavior. Warning promotion to errors is separate from warning enablement and can affect `erropt.worst`. Held diagnostics must be popped in stack order or assertions fire. Fatal paths deliberately minimize cleanup for critical/panic errors, so adding dependencies there can make recursive failure worse. There is a duplicated `warn_list` static declaration visible in the file, which is a build-risk area if not guarded by the broader source context.

## Test/Build Signals
Tests should cover GNU/MSVC formatting, no-file diagnostics, pass-two-only diagnostics, warning classes and aliases, `all`/`none`/`error=` controls, push/pop underflow, warning-as-error promotion, held errors issued and dropped, listing-file diagnostics, `ERR_PERROR`, fatal usage output, and preprocessor macro-listing diagnostics. A normal compile should catch duplicate static declarations or signature drift against `error.h`.
