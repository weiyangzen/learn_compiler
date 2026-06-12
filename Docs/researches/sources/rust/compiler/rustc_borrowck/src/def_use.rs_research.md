# Research: sources/rust/compiler/rustc_borrowck/src/def_use.rs

## Purpose

This file provides a small classifier that maps MIR visitor `PlaceContext` values into borrow-checker-relevant place actions: definition, regular use, drop use, or no action. The classification is used by analyses that need to understand whether a local/place is being written, read, dropped, or ignored for non-lexical lifetime and coroutine-related reasoning.

## Important APIs/Data Structures

- `DefUse` is the central enum with three variants:
  - `Def` for writes or lifetime-boundary events that can make earlier values irrelevant.
  - `Use` for ordinary uses where lifetimes in the place must be live.
  - `Drop` for MIR drops, which have special lifetime behavior because `#[may_dangle]` can affect whether contained lifetimes must be live.
- `categorize(context: PlaceContext) -> Option<DefUse>` is the only function. It returns `None` for contexts that are intentionally ignored.

The function classifies `PlaceContext` from `rustc_middle::mir::visit`, including `MutatingUseContext`, `NonMutatingUseContext`, and `NonUseContext`.

## Control Flow

`categorize` is a single exhaustive `match` over `PlaceContext`.

Definition contexts include stores, call destinations, asm outputs, yields, and storage liveness markers. The comments note that treating call destinations as definitions on unwind edges is not fully precise, but current MIR generation makes that imprecision unobservable.

Regular uses include projections, borrows, raw borrows, place mentions, user type ascriptions, inspect/copy/move uses, and retags. Borrows are considered uses of their locals only at the borrow point; the comment explains this is acceptable for coroutine uses because borrows cannot cross suspension points.

Drop use is limited to `MutatingUseContext::Drop`. Debug info and backward-incompatible drop hints are ignored. `SetDiscriminant` triggers `bug!` because this MIR phase should not contain those statements.

## Dependencies

The file depends only on `rustc_middle::mir::visit` context enums and `rustc_middle::bug`. It has no stateful borrow-checker dependencies, which makes it a shared utility rather than a full analysis.

## Integration Points

This classifier is an integration point between MIR visitors and borrow-checker/NLL logic. MIR visitors report low-level place contexts; `categorize` converts them into the semantic categories expected by liveness, use, and coroutine suspension analyses. Any new `PlaceContext` variant added by MIR must be classified here or the match will fail to compile.

## Risks

The main risk is semantic drift between MIR context meanings and this classifier. Marking a context as `Def` can suppress earlier uses; marking one as `Use` can require lifetimes to be live and may make borrow checking stricter. Drop classification is especially sensitive because treating drops as ordinary uses would ignore `#[may_dangle]` behavior.

The call-destination comment is a known precision caveat. If MIR generation changes so unwind paths can observe call destinations differently, this file may need a more path-sensitive distinction.

## Test/Build Signals

The primary build signal is exhaustiveness against `PlaceContext` and its nested context enums. Compile failures after MIR context changes are expected and useful.

Test signals are NLL liveness tests, coroutine suspension tests, drop-check tests involving `#[may_dangle]`, and diagnostics for uninitialized or moved places. Cases involving calls that unwind, asm outputs, borrows across suspension points, and debug-only locals are useful regression coverage because their classifications are intentionally nuanced.
