# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/pthread/once1.c

## Purpose
once1.c is a pthread once-control test ensuring one-time initialization runs exactly once.

## Important APIs/Data Structures
Important API calls and families: `pthread_create`, `pthread_once`, `assert`.
Key functions in this file: `myfunc`, `mythread`, `main`.
Notable file-scope state: `pthread_once_t once = PTHREAD_ONCE_INIT`, `static int washere = 0`.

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
