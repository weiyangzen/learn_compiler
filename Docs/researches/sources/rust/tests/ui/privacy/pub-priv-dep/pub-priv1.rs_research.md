# Research: sources/rust/tests/ui/privacy/pub-priv-dep/pub-priv1.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `ERROR crate `priv_dep` from private dependency...`, `ERROR type `OtherType` from private dependency...`, `ERROR type `OtherType` from private dependency...`. The file has 181 line(s) and 6941 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `pub_fn_param`, `pub_fn_return`, `priv_fn`, `required_impl_trait`, `provided_impl_trait`, `required_concrete`, `provided_concrete`, `in_bounds`, `private_return_impl_trait`, `private_return`, `private_in_generic`, `from`, `main`
- structs: `PrivateType`, `PublicType`, `PublicTuple`, `PublicGenericType`, `PublicGenericBoundedType`, `PrivateAssoc`, `PublicWithPrivateImpl`, `PublicWithStdImpl`, `AllowedPrivType`
- enums: `PublicEnum`
- traits: `MyPubTrait`, `WithSuperTrait`, `PubLocalTraitWithAssoc`, `PubTraitOnPrivate`
- crate attributes: `deny(exported_private_dependencies)`
- item attributes: `allow(exported_private_dependencies)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `pm`, `priv_dep::{OtherTrait, OtherType}`, `pub_dep::PubType`.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `ERROR crate `priv_dep` from private dependency 'priv_dep' is re-exported`; `ERROR type `OtherType` from private dependency 'priv_dep' in public interface`; `ERROR type `OtherType` from private dependency 'priv_dep' in public interface...`; `ERROR trait `OtherTrait` from private dependency 'priv_dep' in public interface`; `ERROR macro `m` from private dependency 'priv_dep' is re-exported`; `ERROR macro `fn_like` from private dependency 'pm' is re-exported`; ... .
