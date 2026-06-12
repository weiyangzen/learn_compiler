# Research: sources/valgrind/coregrind/vgdb-invoker-none.c

## Purpose
This file provides a stub `vgdb` invoker backend for platforms where active invocation of Valgrind's embedded gdbserver is not implemented.

## Important APIs/Data Structures
- Implements `invoker_restrictions_msg`, printing a user-visible note that the invoker is unavailable on this platform.
- Implements `invoker_cleanup_restore_and_detach`, which only logs a debug message.
- Implements `invoker_invoke_gdbserver`, which logs that invocation is not implemented and returns `True`.
- Implements no-op `invoker_valgrind_dying`.

## Control Flow
When `vgdb.c` asks the invoker to wake a blocked Valgrind process, this backend does not attach or modify the process. It returns `True` so the caller avoids retrying too aggressively. Usage output can still describe the limitation.

## Dependencies
The file includes `vgdb.h`, `stdio.h`, and `sys/time.h`. It relies on `TSFPRINTF`, `DEBUG`, and `Bool` from the shared vgdb/core headers.

## Integration Points
This is selected by builds without a real platform invoker. It satisfies the common `vgdb.h` interface so the rest of `vgdb.c` can compile without platform-specific conditionals around every invoker call.

## Risks
Because it cannot wake a blocked Valgrind process, vgdb responsiveness depends on the target eventually entering gdbserver code on its own. Returning `True` suppresses repeated wake attempts, which is intentional but can hide the lack of actual progress if users do not notice the restriction message.

## Test/Build Signals
Build signal is successful linking of vgdb on unsupported invoker platforms. Runtime signal is the restriction message in help/usage and the absence of active ptrace/procfs invocation behavior.
