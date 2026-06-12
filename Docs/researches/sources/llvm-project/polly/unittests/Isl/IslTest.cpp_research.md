# Research: sources/llvm-project/polly/unittests/Isl/IslTest.cpp

## Purpose

`IslTest.cpp` is a GoogleTest regression suite for Polly's ISL C++ wrapper helpers and `polly/Support/ISLTools.h` algorithms. It checks integer conversion, operator overloads, iterator adapters, scatter-zone construction, DeLICM timepoint utilities, and ISL operation quota handling.

## Important APIs and Data Structures

Important APIs include `valFromAPInt()`, `APIntFromVal()`, `beforeScatter()`, `afterScatter()`, `betweenScatter()`, `singleton()`, `getNumScatterDims()`, `getScatterSpace()`, `makeIdentityMap()`, `reverseDomain()`, `shiftDim()`, `computeReachingWrite()`, `computeArrayUnused()`, `convertZoneToTimepoints()`, `distributeDomain()`, `liftDomains()`, `applyDomainRange()`, and `IslMaxOperationsGuard`. The main data structures are `isl::set`, `isl::map`, `isl::union_set`, `isl::union_map`, `isl::space`, `isl::val`, `isl::pw_aff`, `llvm::APInt`, and `isl_ctx`.

## Control Flow

Each `TEST` creates an ISL context, parses compact ISL strings through local macros, invokes one helper, and compares structural equality with expected ISL objects. The DeLICM tests enumerate boundary conditions with inclusivity flags, forward/backward traversal, empty maps, same-statement read/write cases, and multidimensional domains.

## Dependencies

The file depends on Polly support headers, LLVM `APInt`, isl no-exception C++ bindings, raw ISL stream parsing, and GoogleTest death-test support.

## Integration Points

It integrates with Polly unit-test CMake targets and protects helper behavior used by schedule manipulation, DeLICM, and code generation analyses.

## Risks

ISL string equality can hide representation changes but catches semantic changes. Quota tests intentionally trigger ISL errors and death checks, so they are sensitive to ISL error-mode behavior and gtest death-test availability.

## Test and Build Signals

Strong signals are successful `ISLTools`/`Isl`/`DeLICM` unit tests, no leaked ISL error state after `IslMaxOperationsGuard`, and correct behavior across empty, parametric, multidimensional, and union spaces.
