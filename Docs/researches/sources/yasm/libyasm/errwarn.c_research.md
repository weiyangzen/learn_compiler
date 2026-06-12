# Research: sources/yasm/libyasm/errwarn.c

## Purpose

`errwarn.c` implements libyasm's process-wide error and warning indicators plus the collected `yasm_errwarns` list used to report diagnostics later in source-line order. It also supplies default fatal/internal-error handlers, warning-class enablement, gettext hook storage, and the printable representation helper for unprintable characters.

## Important APIs/Data Structures

- Global hooks: `yasm_internal_error_`, `yasm_fatal`, and `yasm_gettext_hook` default to local handlers but are externally replaceable through the declarations in `errwarn.h`.
- Current error indicator: `yasm_eclass`, `yasm_estr`, `yasm_exrefline`, and `yasm_exrefstr` hold one active error plus optional cross-reference text until fetched or cleared.
- Pending warnings: `warn` entries are stored in the static `STAILQ` `yasm_warns`; warning classes are controlled by the `warn_class_enabled` bitmask.
- Deferred diagnostics: `errwarn_data` records type, virtual line, optional xref line, message, and xref message inside `struct yasm_errwarns`, which tracks total error/warning counts and `previous_we` for faster ordered insertion.
- Public operations include initialization/cleanup, `yasm_error_set/fetch/clear/matches`, `yasm_warn_set/fetch/clear/enable/disable`, `yasm_errwarns_create/destroy`, `yasm_errwarn_propagate`, `yasm_errwarns_num_errors`, and `yasm_errwarns_output_all`.

## Control Flow

Initialization sets default warning classes, clears the current error/xref state, and initializes the warning queue. Error setters are first-error-wins: if `yasm_eclass` is already set, new error or xref text is ignored. Warning setters append queue entries only when the class bit is enabled.

`yasm_errwarn_propagate()` is the central bridge from process-wide indicators to a per-assembly collection. It fetches the current error, inserts it at the requested virtual line with parser-error replacement enabled, classifies parser errors separately, then drains all queued warnings into the same sorted list.

`errwarn_data_new()` maintains line-sorted order. It starts from `previous_we`, falls back to the head when needed, and inserts at the head or after a found predecessor. When replacement is requested and the insertion point is a parser error, it overwrites the existing entry instead of allocating a new one.

`yasm_errwarns_output_all()` walks the collected list, maps virtual lines through `yasm_linemap_lookup()`, and delegates formatting to caller-provided print callbacks. When warnings are treated as errors, it emits one additional error message after the first warning.

## Dependencies

- `util.h` provides allocation wrappers, queue macros, assertions, `N_()`, and standard utility includes.
- `coretype.h` supplies the opaque `yasm_errwarns` and related core type declarations.
- `linemap.h` is used only at output time to translate virtual lines.
- Standard C dependencies include `ctype.h`, `stdarg.h`, `stdio`, and process termination APIs via included utilities.

## Integration Points

This file is a common diagnostic service for parser, expression, numeric, file, and instruction code. Other modules set process-wide errors/warnings and later call `yasm_errwarn_propagate()` with the current virtual line. Front ends integrate by installing custom fatal/internal-error/gettext hooks and by passing print callbacks to `yasm_errwarns_output_all()`.

## Risks

- The current error and warning queues are static global state, so callers must initialize, propagate, fetch, and clear in disciplined order; this is not thread-safe.
- Error messages are capped at `MSG_MAXSIZE`; the fallback `vsprintf` path is unsafe if `HAVE_VSNPRINTF` is unavailable.
- `yasm__conv_unprint()` returns a static buffer, so callers must not retain it across calls.
- The warning enable bitmask assumes warning enum values fit in `unsigned long` shifts.
- Parser-error replacement depends on insertion-location behavior and same-line ordering; changes to sorted insertion can affect diagnostic suppression.

## Test/Build Signals

Relevant signals are parser and assembler tests that compare `.errwarn` output ordering and wording, especially duplicate labels, parser errors replaced by later semantic errors, and warnings-as-errors behavior. Build coverage should ensure both default handlers and external hook declarations link cleanly. The file has no standalone test in the listed subset.
