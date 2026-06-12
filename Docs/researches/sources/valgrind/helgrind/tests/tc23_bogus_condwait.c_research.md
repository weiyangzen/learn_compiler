# Research: sources/valgrind/helgrind/tests/tc23_bogus_condwait.c

## Purpose
This negative test passes invalid mutex arguments to `pthread_cond_wait` and verifies Helgrind reports bogus condition-wait usage without hanging.

## Important APIs/Data Structures
Global `mx[4]`, `cv`, `rwl`, and semaphore pointer `quit_now` coordinate the test. `rescue_me()` periodically signals the condition variable. `grab_the_lock()` holds `mx[2]` so main can wait with a mutex owned by another thread.

## Control Flow
`main()` initializes mutexes, condvar, rwlock, and a semaphore, starts the grabber and rescuer, then performs several bad waits: bogus mutex address, unlocked mutex, wrong lock type, and mutex held by someone else. It posts the semaphore twice to release helper threads and joins them.

## Dependencies
It depends on pthreads, semaphores, sleep, assertions, and OS-specific semaphore allocation for Darwin/Linux/Solaris/FreeBSD.

## Integration Points
This file exercises condition-variable misuse detection and semaphore helper code. Expected stderr has platform variants for FreeBSD and MIPS.

## Risks
Invalid wait calls can block indefinitely without the rescuer thread. Some platforms skip the bogus-address case because it is too unsafe.

## Test/Build Signals
Expected stderr reports several condition-wait errors and one exiting-with-lock-related error, matching comments near the top of the file.
