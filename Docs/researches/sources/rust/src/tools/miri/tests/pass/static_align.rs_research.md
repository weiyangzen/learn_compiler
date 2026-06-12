# Research: sources/rust/src/tools/miri/tests/pass/static_align.rs

## Purpose
This pass test validates `static_align`, aligned statics, thread-local pointers, and destructor-bearing aligned statics.

## Important APIs/data structures
Important APIs/data structures are aligned statics `FOO`/`BAR`, `HasDrop`, `thread_local_ptr`, `Cell`, and const/static variants with custom alignment attributes. File-local definitions include `FOO`, `BAR`, `HasDrop`, `drop`, `LOCAL`, `CONST_LOCAL`, `HASDROP_LOCAL`, `HASDROP_CONST_LOCAL`, `more_attr_testing`, `thread_local_ptr`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `FOO`, `BAR`, `HasDrop`, `drop`, `LOCAL`, `CONST_LOCAL`, `HASDROP_LOCAL`, `HASDROP_CONST_LOCAL`, `more_attr_testing`, `thread_local_ptr`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::cell::Cell;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: the main risk is weakening assertions so the file still runs but no longer guards the original regression.

## Test/build signals
Build/test signals are embedded in the test header: `#![feature(static_align)]`, `#![deny(non_upper_case_globals)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
