# Research: sources/valgrind/none/tests/pth_once.c

## Purpose
This pthread example verifies that `pthread_once` runs an initialization routine exactly once across multiple concurrent threads.

## Important APIs/data structures
`welcome_once_block` is a `pthread_once_t` initialized with `PTHREAD_ONCE_INIT`. `welcome()` prints the single initialization message. `NUM_THREADS` is ten.

## Control flow
`main()` allocates thread ids, creates ten threads running `identify_yourself`, then joins all of them. Each thread calls `pthread_once(&welcome_once_block, welcome)` and prints an identification message.

## Dependencies
The source uses POSIX threads, dynamic allocation, standard I/O, and `pthread_once`.

## Integration points
It tests Valgrind's one-time initialization synchronization semantics and thread creation/join interception. It also checks that concurrent calls do not duplicate the once body.

## Risks
Output ordering among thread identification lines is nondeterministic. The allocated `id_arg` is not freed, but the process exits immediately and the allocation is not the focus.

## Test/build signals
Expected output has exactly one `welcome: Welcome`, ten `identify_yourself` lines, and `main: Goodbye`. Multiple welcome lines or deadlock indicate `pthread_once` handling failure.
