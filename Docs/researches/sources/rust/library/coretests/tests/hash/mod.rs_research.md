# Research: sources/rust/library/coretests/tests/hash/mod.rs

## Purpose
This module tests generic hashing interfaces and build-hasher behavior. It includes custom hashers, `RandomState` and `DefaultHasher` checks, indirect hasher use, object-safety coverage for `BuildHasher`, and auto-trait coverage.

## Important APIs/Data Structures
Key APIs are `Hash`, `Hasher`, `BuildHasher`, `DefaultHasher`, and `RandomState`. Local helper hashers record writes or expose controlled `finish` behavior. `Rc` and raw pointer utilities are used in tests that care about identity and indirection.

## Control Flow
The module declares `mod sip` and then defines unit tests around hasher write paths, typed integer writes, custom `BuildHasher` state creation, and dynamic dispatch through build-hasher trait objects. Most tests construct small values, hash them, and compare the observed write/finalization behavior.

## Dependencies
The file depends on `std::hash`, `std::rc::Rc`, pointer helpers, the panic auto-traits used in compile checks, and the sibling `sip` module.

## Integration Points
It sits at `coretests::hash` and connects the generic hash trait contract to the SipHash-specific regression tests in `hash/sip.rs`.

## Risks
Hashing regressions can involve prefix-free writes, typed write dispatch, dyn compatibility, or changed auto-trait behavior. Custom hashers also expose ordering and exact byte-feed assumptions.

## Test/Build Signals
Passing tests indicate that generic hash plumbing still supports direct, indirect, custom-state, and dynamic-dispatch use cases expected by downstream collections and user hashers.
