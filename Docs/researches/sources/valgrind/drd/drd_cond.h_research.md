# Research: sources/valgrind/drd/drd_cond.h

## Purpose
`drd_cond.h` declares the internal condition-variable model interface and exposes the platform-specific `PTHREAD_COND_INITIALIZER` representation to condition handling code.

## Important APIs/Data Structures
It forward-declares `struct cond_info`, declares `DRD_(pthread_cond_initializer)` and `DRD_(pthread_cond_initializer_size)`, and exposes condition functions for trace/report configuration, lookup, initialization, destruction, wait, signal, and broadcast.

## Control Flow
The header defines no runtime behavior. The declared functions are called as pre/post hooks around pthread condition operations from `drd_clientreq.c`.

## Dependencies
It includes `drd_thread.h` for DRD thread-related declarations and Valgrind basics for `Addr` and `Bool`. The initializer variables are defined by `drd_cond_initializer.c`.

## Integration Points
`drd_cond.c` implements this interface. `drd_clientreq.c` dispatches internal condition client requests to it, and `drd_main.c` uses the configuration functions for command-line options.

## Risks
The initializer globals must be available on platforms that need lazy static condition variable recognition. If the size or address is wrong, `cond_pre_signal()` and `cond_pre_broadcast()` can misclassify uninitialized condition variables.

## Test/Build Signals
Build signals include successful linkage with `drd_cond_initializer.c`. Runtime signals include correct handling of condition variables initialized through `PTHREAD_COND_INITIALIZER`.
