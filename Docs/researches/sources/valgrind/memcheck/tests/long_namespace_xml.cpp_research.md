# Research: sources/valgrind/memcheck/tests/long_namespace_xml.cpp

## Purpose
Checks that very long C++ namespace-qualified function names are preserved in Memcheck XML output.

## Important APIs/data structures
Defines very long namespace names `N1` and `N2`, helper `idem`, and `N1::N2::f`. Uses `malloc`, out-of-bounds write, `free`, and C++ iostream output.

## Control flow
`main` calls the deeply namespaced function. The function prints a message, allocates four bytes, writes through `idem(ptr)[5]`, then frees the allocation.

## Dependencies
Requires C++ compiler and standard library. Contains a Solaris-specific `fcloseall` path.

## Integration points
Targets Memcheck XML serialization of stack frames and long C++ symbol names.

## Risks
Name length and demangling can vary by compiler and platform. Optimizer behavior is constrained by `idem` to keep the invalid write visible.

## Test/build signals
Memcheck XML should show the complete long namespace-qualified frame rather than truncating it.
