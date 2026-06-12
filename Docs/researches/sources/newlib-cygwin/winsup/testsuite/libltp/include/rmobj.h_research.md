# Research: sources/newlib-cygwin/winsup/testsuite/libltp/include/rmobj.h

## Purpose
Declares a recursive removal helper for test cleanup.

## Important APIs/data structures
Declares `rmobj(char *object, char **errmesg)`, returning 0 on success and -1 on failure.

## Control flow
Callers pass a file or directory; directories are removed recursively and failures are reported through the optional message pointer.

## Dependencies
Implementation is another `libltp` source; depends on filesystem traversal and removal APIs.

## Integration points
Supports temporary-directory cleanup for LTP tests.

## Risks
Recursive deletion is dangerous if called with an unintended path; callers must constrain paths to test-owned locations.

## Test/build signals
Build signal is `libltp.a`; runtime signal is cleanup after tests with nested temporary objects.
