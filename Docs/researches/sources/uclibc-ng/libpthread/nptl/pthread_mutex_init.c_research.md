# Research: sources/uclibc-ng/libpthread/nptl/pthread_mutex_init.c

## Purpose
Initializes `pthread_mutex_t` objects from optional mutex attributes, encoding type, process-sharing, robust, priority-inheritance, and priority-protect settings into the internal mutex layout.

## Important APIs/Data Structures
Exports `__pthread_mutex_init`, aliases `pthread_mutex_init`, and defines a default normal private mutex attribute. It uses `tpi_supported` probing when PI futex support is not assumed.

## Control Flow
The function selects default or provided attributes, validates priority protocol support, probes `FUTEX_UNLOCK_PI` when needed, rejects unsupported robust priority-protect combinations, clears the mutex storage, stores kind bits, maps robust and process-shared flags, initializes priority ceiling into `__lock`, and leaves count/owner/users/spins/list fields zeroed.

## Dependencies
Depends on `pthreadP.h` bit encodings, kernel futex feature macros, syscall wrappers, scheduler FIFO priority helpers, and public mutex object size macros.

## Integration Points
Defines the state consumed by all mutex lock/unlock/try/timed/consistent/getprioceiling/setprioceiling code. Robust behavior also relies on initialization in `init.c` and `pthread_create.c`.

## Risks
Encoding mistakes affect every mutex operation. Feature probes must distinguish unsupported PI futexes from expected errors, and process-shared robust support depends on kernel robust-list availability.

## Test/Build Signals
Build and runtime tests should initialize every mutexattr combination, verify expected `ENOTSUP`, validate priority ceilings, and then exercise lock/unlock behavior for the initialized type.
