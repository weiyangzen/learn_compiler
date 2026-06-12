# Research: sources/valgrind/drd/drd_qtcore_intercepts.c

## Purpose
`drd_qtcore_intercepts.c` intercepts Qt4 `QMutex` operations so DRD can model Qt mutex synchronization as regular DRD mutex activity.

## Important APIs/Data Structures
`QT4CORE_FUNC` declares Valgrind wrappers for `libQtCore.so.4` mangled symbols. The local `qt_mutex_mode` enum maps Qt recursive/nonrecursive constructor arguments to DRD `MutexT` values. Wrapped symbols include both QMutex constructors, both destructors, `lock`, `tryLock()`, `tryLock(int)`, and `unlock`.

## Control Flow
Constructors emit pre/post mutex-init client requests around the real Qt constructor. Destructors emit pre/post mutex-destroy requests. Locking functions emit pre-lock requests, call the original function, then emit post-lock requests with `took_lock` derived from success. Unlock emits pre/post mutex-unlock requests around the real call.

## Dependencies
The file depends on `drd_clientreq.h` for request IDs and mutex types, plus Valgrind redirection/original-call macros from `pub_tool_redir.h`.

## Integration Points
Qt wrappers feed the same mutex core as pthread mutexes. This lets applications using Qt4 synchronization participate in DRD's vector-clock and misuse detection without needing pthread-level visibility.

## Risks
The code only targets Qt4 `libQtCore.so.4` symbols and hard-coded C++ mangled names. `mutex_type()` returns `mutex_type_unknown`, so post-construction type lookup depends on the earlier constructor request or core fallback behavior. The destructor wrapper signatures differ (`void*` versus `void**`), making ABI drift risky.

## Test/Build Signals
Build requires Qt4 symbol wrapping support when this file is included. Runtime tests should cover recursive and nonrecursive QMutex construction, lock, tryLock success/failure, timed tryLock, unlock, and destruction.
