# Research: sources/rust/tests/ui/privacy/private-in-public.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `pub const C: Priv = Priv; //WARNING type...`, `pub static S: Priv = Priv; //WARNING type...`, `pub fn f1(arg: Priv) {} //WARNING `types::Priv` is...`. The file has 152 line(s) and 5697 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `f1`, `f2`, `f`, `f3`, `main`
- structs: `Priv`, `Pub`, `S1`, `S2`, `Pub1`, `Pub2`, `Pub3`, `Priv1`, `Priv2`, `Priv3`
- enums: `E`
- traits: `PubTr`, `PrivTr`, `PrivTr1`
- modules: `types`, `traits`, `traits_where`, `generics`, `impls`, `aliases_pub`, `m`, `aliases_priv`, `aliases_params`
- crate attributes: `feature(associated_type_defaults)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.
- Panic paths are intentional test stimuli for proc-macro panic reporting rather than application error handling.

## Dependencies
- Uses `self::m::Pub1 as PrivUseAlias`, `self::m::PubTr as PrivUseAliasTr`, `self::Priv1 as PrivUseAlias`, `self::PrivTr1 as PrivUseAliasTr`.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `pub const C: Priv = Priv; //WARNING type `types::Priv` is more private than the item `C``; `pub static S: Priv = Priv; //WARNING type `types::Priv` is more private than the item `S``; `pub fn f1(arg: Priv) {} //WARNING `types::Priv` is more private than the item `types::f1``; `pub fn f2() -> Priv { panic!() } //WARNING type `types::Priv` is more private than the...`; `pub struct S1(pub Priv); //WARNING type `types::Priv` is more private than the item...`; `pub struct S2 { pub field: Priv } //WARNING `types::Priv` is more private than the item...`; ... .
