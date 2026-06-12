# Research: sources/rust/tests/ui/const-generics/transmute-fail.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ normalize-stderr: "values of the type `[^`]+` are too big" -> "values of the type $$REALLY_TOO_BIG are too big"

## Important APIs/Data Structures
Primary declarations and items:
- `line 9: fn foo<const W: usize, const H: usize>(v: [[u32; H + 1]; W]) -> [[u32; W + 1]; H] {`
- `line 16: fn bar<const W: bool, const H: usize>(v: [[u32; H]; W]) -> [[u32; W]; H] {`
- `line 24: fn baz<const W: usize, const H: usize>(v: [[u32; H]; W]) -> [u32; W * H * H] {`
- `line 31: fn overflow(v: [[[u32; 8888888]; 9999999]; 777777777]) -> [[[u32; 9999999]; 777777777]; 8888888] {`
- `line 38: fn overflow_more(v: [[[u32; 8888888]; 9999999]; 777777777]) -> [[[u32; 9999999]; 777777777]; 239] {`
- `line 43: fn transpose<const W: usize, const H: usize>(v: [[u32; H]; W]) -> [[u32; W]; H] {`
- `line 50: fn ident<const W: usize, const H: usize>(v: [[u32; H]; W]) -> [[u32; H]; W] {`
- `line 54: fn flatten<const W: usize, const H: usize>(v: [[u32; H]; W]) -> [u32; W * H] {`
- `line 61: fn coagulate<const W: usize, const H: usize>(v: [u32; H * W]) -> [[u32; W]; H] {`
- `line 68: fn flatten_3d<const W: usize, const H: usize, const D: usize>(`
- `line 77: fn flatten_somewhat<const W: usize, const H: usize, const D: usize>(`
- `line 86: fn known_size<const L: usize>(v: [u16; L]) -> [u8; L * 2] {`
- Additional declarations are present (4 more), but the key surface is summarized above.
Compiler feature gates used: `generic_const_exprs`, `transmute_generic_consts`
Const-generic constructs worth tracking:
- array lengths: `[[u32; H + 1]`; `[[u32; W + 1]`; `[[u32; H]`; `[[u32; W]`; `[u32; W * H * H]`
- const generic arguments: `<const W: usize, const H: usize>`; `<const W: bool, const H: usize>`; `<const W: usize, const H: usize, const D: usize>`; `<const L: usize>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 12: ^ ERROR cannot transmute`
- `line 17: ^ ERROR: the constant `W` is not of type `usize``
- `line 20: ^ ERROR: the constant `W` is not of type `usize``
- `line 27: ^ ERROR cannot transmute`
- `line 34: ^ ERROR cannot transmute`
- `line 39: ERROR cannot transmute between types of different sizes`
- `line 46: ^ ERROR: cannot transmute between types of different sizes, or dependently-sized types`
- `line 57: ^ ERROR: cannot transmute between types of different sizes, or dependently-sized types`
- Additional expected diagnostics are present (7 more).

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 116 lines; expected diagnostic markers: 15; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.
