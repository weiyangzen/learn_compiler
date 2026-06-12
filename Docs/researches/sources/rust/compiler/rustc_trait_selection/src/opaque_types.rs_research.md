# Research: sources/rust/compiler/rustc_trait_selection/src/opaque_types.rs

## Purpose
This file validates defining uses of opaque types and reports non-defining use errors. It enforces the rule that captured opaque generic arguments in defining scopes must be unique generic parameters, with special handling for lifetimes that are proven equal by bounds.

## Important APIs and Data Structures
- `NonDefiningUseReason` records why an opaque use is not defining: prior taint, non-parameter argument, or duplicate parameter argument.
- `NonDefiningUseReason::report` turns those reasons into diagnostics.
- `opaque_type_has_defining_use_args` performs the defining-use argument check for HIR typeck or MIR borrowck scopes.
- `LazyOpaqueTyEnv` lazily computes canonical opaque args where lifetime parameters known equal by explicit or implied bounds are folded together.
- `report_item_does_not_constrain_error` emits the error for a `#[define_opaque]` item that failed to constrain the target opaque.

## Control Flow
`opaque_type_has_defining_use_args` builds a lazy opaque environment, optionally suppresses duplicate MIR errors if HIR typeck already produced an error type, then iterates captured args. Type and const args must be generic params. HIR typeck lifetime args are skipped, while MIR borrowck lifetimes must be early/late params or `'static` only when the opaque environment proves that parameter equal to static. Valid params are recorded to catch duplicates unless the corresponding opaque parameters are proven equal. The lazy environment computes those equivalences by constructing identity/parent args, collecting assumed well-formed types, building an `OutlivesEnvironment`, and folding regions to canonical representatives.

## Dependencies
The module depends on `rustc_middle::ty` opaque type keys, args, typing modes, region folding, and opaque origins; HIR `OpaqueTyOrigin`; inference context creation; `OutlivesEnvironment`; and the typed diagnostic `NonGenericOpaqueTypeParam`.

## Integration Points
Opaque type definition checking calls `opaque_type_has_defining_use_args` to decide whether a use can define a hidden type. Diagnostics from this file feed into trait/inference error reporting, especially when no valid defining use remains. It relies on `regions::OutlivesEnvironmentBuildExt` to account for implied outlives bounds while comparing lifetimes.

## Risks
Lifetime equality for opaque args depends on correctly collecting explicit and implied bounds. The code has a FIXME about using `TypingMode::non_body_analysis` while in a body-like context. Incorrect duplicate or non-param classification can either reject valid defining uses or accept invalid hidden type captures. MIR/HIR differences are intentional and easy to regress.

## Test and Build Signals
UI tests for RPIT/TAIT defining-use restrictions, duplicate lifetime captures, `'static` capture exceptions, and `#[define_opaque]` errors are the main signal. Build checks catch API drift in opaque type metadata, outlives environments, and diagnostics.
