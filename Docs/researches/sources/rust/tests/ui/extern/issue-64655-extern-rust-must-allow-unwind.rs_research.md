# Research: sources/rust/tests/ui/extern/issue-64655-extern-rust-must-allow-unwind.rs

## Purpose
This report covers only the listed source file. The file regresses that extern Rust calls permit unwinding so destructors run across opt and LTO revisions.

## Important APIs/Data Structures
Key source-level items detected:
- `fn main() {`
- `static SHARED: AtomicUsize = AtomicUsize::new(0);`
- `struct Droppable;`
- `impl Drop for Droppable {`
- `fn drop(&mut self) {`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers. Runtime assertions validate the expected ABI, pointer, equality, or unwinding behavior.

## Dependencies
- needs-unwind
- needs-threads
- revisions: no0 no1 no2 no3 thin0 thin1 thin2 thin3 fat0 fat1 fat2  fat3
- [no0]compile-flags: -C opt-level=0 -C lto=no
- [no1]compile-flags: -C opt-level=1 -C lto=no
- [no2]compile-flags: -C opt-level=2 -C lto=no
- [no3]compile-flags: -C opt-level=3 -C lto=no
- [thin0]compile-flags: -C opt-level=0 -C lto=thin
- [thin1]compile-flags: -C opt-level=1 -C lto=thin
- [thin2]compile-flags: -C opt-level=2 -C lto=thin
- [thin3]compile-flags: -C opt-level=3 -C lto=thin
- [fat0]compile-flags: -C opt-level=0 -C lto=fat

## Integration Points
- Compiletest mode: run-pass.
- Revision-specific compile flags multiply this source into several compiletest cases.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.

## Test/Build Signals
- //@ run-pass
- //@ needs-unwind
- //@ needs-threads
- //@ no-prefer-dynamic
- //@ revisions: no0 no1 no2 no3 thin0 thin1 thin2 thin3 fat0 fat1 fat2  fat3
- //@[no0]compile-flags: -C opt-level=0 -C lto=no
- //@[no1]compile-flags: -C opt-level=1 -C lto=no
- //@[no2]compile-flags: -C opt-level=2 -C lto=no
- //@[no3]compile-flags: -C opt-level=3 -C lto=no
- //@[thin0]compile-flags: -C opt-level=0 -C lto=thin
- //@[thin1]compile-flags: -C opt-level=1 -C lto=thin
- //@[thin2]compile-flags: -C opt-level=2 -C lto=thin
- //@[thin3]compile-flags: -C opt-level=3 -C lto=thin
- //@[fat0]compile-flags: -C opt-level=0 -C lto=fat
- ... 4 more directive(s) omitted from this summary
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
