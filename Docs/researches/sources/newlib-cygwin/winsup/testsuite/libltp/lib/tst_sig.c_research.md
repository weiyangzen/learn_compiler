# Research: sources/newlib-cygwin/winsup/testsuite/libltp/lib/tst_sig.c

## Purpose
This file installs handlers for unexpected signals in LTP-style tests. It provides a default handler that reports a broken test, runs cleanup, and exits through the harness.

## Important APIs and Data Structures
- `tst_sig(int fork_flag, void (*handler)(int), void (*cleanup)())` installs handlers across signal numbers.
- `T_cleanup` is a global cleanup callback used by the default handler.
- `def_handler(int sig)` is the internal default unexpected-signal handler.
- `fork_flag` distinguishes `FORK` from `NOFORK`, controlling whether `SIGCLD` is expected.

## Control Flow
`tst_sig` stores the cleanup function, maps `DEF_HANDLER` to `def_handler`, then loops from signal 1 to `NSIG - 1`. It skips uncatchable or expected signals such as `SIGKILL`, `SIGSTOP`, `SIGCONT`, pthread-private signals, and several Cygwin fatal signals. For each remaining signal it calls `signal(sig, handler)` and emits `TWARN` on failure. The default handler reinstalls itself where appropriate, reports the signal with `tst_brkm(TBROK, ...)`, calls cleanup, and then calls `tst_exit`.

## Dependencies
- `<signal.h>`, `<errno.h>`, `<string.h>`, and `test.h`.
- Platform conditionals for CRAY, SGI, Cygwin, and optional signal macros.
- Uses LTP reporting APIs from `tst_res.c`.

## Integration Points
Tests call `tst_sig(FORK, DEF_HANDLER, cleanup)` or similar during setup. The cleanup callback is shared with custom handlers through `T_cleanup`.

## Risks
- The `signal` API has platform-specific semantics; the file defines `_BSD_SIGNALS` for non-CRAY but still depends on legacy behavior.
- The default handler calls result-reporting functions from signal context, which are not async-signal-safe.
- Cygwin deliberately skips several fatal synchronous signals, so those crashes will not be converted to harness `TBROK` results.
- Global `T_cleanup` supports only one active cleanup handler.

## Test/Build Signals
- No local unit-test block is present.
- Runtime validation occurs when tests receive unexpected signals and produce `BROK`/`WARN` output through the harness.
