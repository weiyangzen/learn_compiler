# Research: sources/make/src/vms_export_symbol.c

## Purpose

`vms_export_symbol.c` exports selected environment-style values as OpenVMS DCL local symbols, saves previous symbol state, restores it after child execution or process exit, and creates DCL foreign-command symbols.

## Important APIs and Data Structures

- `struct dcl_symbol` stores a linked-list node with symbol name/value descriptors, fixed-size name and value buffers, and saved prior state.
- `vms_export_dcl_symbol(name, value)` creates or updates a local DCL symbol and records original state.
- `vms_putenv_symbol("NAME=value")` is a putenv-like wrapper that maps VMS status failures to `errno`/`vaxc$errno`.
- `vms_restore_symbol(string)` restores one saved symbol by name.
- `create_foreign_command(command, image)` creates a `$image` foreign command symbol, converting Unix paths to VMS specs when needed.
- Internal `clear_exported_symbols()` is registered with `atexit()`.

## Control Flow

On first export of a symbol, the file allocates a `struct dcl_symbol`, constructs descriptors, queries the previous local symbol with `LIB$GET_SYMBOL()`, records whether it existed, and links it into the restore list. It then truncates/copies the new value, collapses GNU Make's doubled dollar signs back to single dollars when appropriate, and calls `LIB$SET_SYMBOL()`. Restore paths either reset the old value or delete the local symbol if it did not exist before.

## Dependencies

The file depends on OpenVMS descriptor, status, CRTL, and CLI symbol APIs: `LIB$GET_SYMBOL`, `LIB$SET_SYMBOL`, `LIB$DELETE_SYMBOL`, `decc$to_vms`, `LIB$K_CLI_LOCAL_SYM`, and `EVMSERR`/`vaxc$errno`. Value limits vary by `__CRTL_VER` and architecture.

## Integration Points

`vmsjobs.c` exports each child environment entry through `vms_putenv_symbol()` before `lib$spawn()` and restores it afterward with `vms_restore_symbol()`. Program-name handling can request foreign-command symbols so child DCL contexts can invoke make-like commands.

## Risks

DCL symbol length limits can truncate long environment values. The dollar-sign collapse is Make-specific and can corrupt values if applied to strings not following Make's doubling convention. Restore correctness depends on case-insensitive lookup and saved local-symbol state. `atexit()` cleanup intentionally does not free memory, so long-running repeated exports depend on symbol reuse rather than allocation churn.

## Test and Build Signals

Signals include VMS builds across old and new CRTL limits, tests that child commands see exported DCL symbols, restoration of absent and pre-existing symbols, correct handling of `$$`, path conversion for foreign commands, and DEBUG-mode self-tests if compiled locally.
