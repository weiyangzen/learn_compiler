# Research: sources/rust/tests/ui/consts/const-mut-refs/mut_ref_in_final.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `mut ref in final`. It is scoped to `sources/rust/tests/ui/consts/const-mut-refs` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const NULL` is declared in `const NULL: *mut i32 = std::ptr::null_mut();`.
- `const A` is declared in `const A: *const i32 = &4;`.
- `const B` is declared in `const B: *mut i32 = &mut 4; //~ ERROR mutable borrows of temporaries`.
- `const B2` is declared in `const B2: Option<&mut i32> = None;`.
- `const B3` is declared in `const B3: Option<&mut i32> = Some(&mut 42); //~ ERROR mutable borrows of temporaries`.
- `fn helper` is declared in `const fn helper(x: &mut i32) -> Option<&mut i32> { Some(x) }`.
- `const B4` is declared in `const B4: Option<&mut i32> = helper(&mut 42); //~ ERROR temporary value dropped while borrowed`.
- `const IMMUT_MUT_REF` is declared in `const IMMUT_MUT_REF: &mut u16 = unsafe { mem::transmute(&13) };`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 16 named const item(s).
- defines 11 static item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::cell::UnsafeCell;`
- `use std::mem;`
- uses macro invocation `addr_of_mut!`.
- uses macro invocation `assert_eq!`.
- uses macro invocation `fine!`.
- uses macro invocation `println!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `//@ normalize-stderr: "( 0x[0-9a-f][0-9a-f] │)? ([0-9a-f][0-9a-f] |__ |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> " HEX_DUMP"`; `//@ normalize-stderr: "HEX_DUMP\s*\n\s*HEX_DUMP" -> "HEX_DUMP"`; `//@ dont-require-annotations: NOTE`; `const B: *mut i32 = &mut 4; //~ ERROR mutable borrows of temporaries`; `const B3: Option<&mut i32> = Some(&mut 42); //~ ERROR mutable borrows of temporaries`; `const B4: Option<&mut i32> = helper(&mut 42); //~ ERROR temporary value dropped while borrowed`; `//~^ ERROR pointing to read-only memory`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
