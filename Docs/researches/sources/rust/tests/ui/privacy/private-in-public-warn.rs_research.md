# Research: sources/rust/tests/ui/privacy/private-in-public-warn.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `pub type Alias = Priv; //ERROR type `types::Priv` is...`, `V1(Priv), //ERROR type `types::Priv` is more private...`, `V2 { field: Priv }, //ERROR type `types::Priv` is...`. The file has 275 line(s) and 9533 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `f1`, `f2`, `ef1`, `ef2`, `f`, `g`, `h`, `required`, `provided`, `main`
- structs: `Priv`, `Pub`, `Pub1`, `Pub2`, `Pub3`, `Priv1`, `Priv2`, `Priv3`
- enums: `E`
- traits: `PubTr`, `Tr`, `PrivTr`, `Tr1`, `Tr2`, `Tr3`, `Tr4`, `Tr5`, `PrivTr1`
- modules: `types`, `traits`, `traits_where`, `generics`, `impls`, `impls_generics`, `aliases_pub`, `m`, `aliases_priv`, `aliases_params`
- crate attributes: `feature(associated_type_defaults)`, `deny(private_interfaces, private_bounds)`, `allow(improper_ctypes)`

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
- Expected diagnostics include: `pub type Alias = Priv; //ERROR type `types::Priv` is more private than the item...`; `V1(Priv), //ERROR type `types::Priv` is more private than the item `E::V1::0``; `V2 { field: Priv }, //ERROR type `types::Priv` is more private than the item...`; `const C: Priv = Priv; //ERROR type `types::Priv` is more private than the item `Tr::C``; `type Alias = Priv; //ERROR private type `types::Priv` in public interface`; `fn f1(arg: Priv) {} //ERROR type `types::Priv` is more private than the item `Tr::f1``; ... .
