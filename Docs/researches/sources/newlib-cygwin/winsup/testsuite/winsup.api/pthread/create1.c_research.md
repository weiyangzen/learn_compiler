# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/pthread/create1.c

## Purpose
create1.c is a pthread creation regression test that verifies a new thread starts and passes arguments/results as expected.

## Important APIs/Data Structures
Important API calls and families: `pthread_create`, `assert`.
Key functions in this file: `func`, `main`.
Notable file-scope state: `static int washere = 0`.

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
