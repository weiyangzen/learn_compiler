# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/pthread/priority2.c

## Purpose
priority2.c is a pthread scheduling-priority regression test around policy/priority getters and setters.
Source comments identify this as: Test Synopsis:.

## Important APIs/Data Structures
Important API calls and families: `pthread_setschedparam`, `pthread_getschedparam`, `pthread_mutex_lock`, `pthread_mutex_unlock`, `pthread_create`, `pthread_join`, `pthread_self`, `assert`.
Key functions in this file: `func`, `doable_pri`, `main`.
Data structures: `struct sched_param`.
Notable file-scope state: `pthread_mutex_t startMx = PTHREAD_MUTEX_INITIALIZER`.

## Control Flow
`main` drives the scenario: it prepares local state, invokes the target API sequence, checks return values, and exits nonzero on failure.
Mutex cases initialize or use static mutexes, exercise lock/trylock/unlock semantics for the selected type, and destroy objects when expected.

## Dependencies
Local includes: `"test.h"`.

## Integration Points
Integrates with local testsuite headers for assertions, result reporting, option parsing, temporary directories, or failure exits.
Runs as a pthread testsuite executable where zero exit means success and assertion failure identifies the failing expression.

## Risks
Thread scheduling is nondeterministic; weak coordination can make state-based assertions intermittent.
Mutex-type expectations may be Cygwin-specific where default and nonportable initializer constants are checked directly.

## Test/Build Signals
Assertions are a primary signal; failed assertions abort with a nonzero status.
