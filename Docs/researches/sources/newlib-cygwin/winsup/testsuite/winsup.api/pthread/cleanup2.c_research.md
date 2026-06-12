# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/pthread/cleanup2.c

## Purpose
cleanup2.c is a pthread cleanup-handler regression test checking cleanup push/pop semantics.
Source comments identify this as: Test Synopsis: Test cleanup handler executes (when thread is not canceled)..

## Important APIs/Data Structures
Important API calls and families: `pthread_cleanup_push`, `pthread_cleanup_pop`, `pthread_create`, `pthread_join`, `pthread_self`, `assert`.
Key functions in this file: `increment_pop_count`, `mythread`, `main`.
Data structures: `struct bag_t_`.
Notable file-scope state: `static int pop_count = 0`.

## Control Flow
`main` drives the scenario: it prepares local state, invokes the target API sequence, checks return values, and exits nonzero on failure.

## Dependencies
Local includes: `"test.h"`.

## Integration Points
Integrates with local testsuite headers for assertions, result reporting, option parsing, temporary directories, or failure exits.
Runs as a pthread testsuite executable where zero exit means success and assertion failure identifies the failing expression.

## Risks
Thread scheduling is nondeterministic; weak coordination can make state-based assertions intermittent.

## Test/Build Signals
Assertions are a primary signal; failed assertions abort with a nonzero status.
