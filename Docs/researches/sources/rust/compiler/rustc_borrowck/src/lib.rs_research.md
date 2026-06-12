# Research: sources/rust/compiler/rustc_borrowck/src/lib.rs

## Purpose
This crate root implements the `mir_borrowck` query provider and the central MIR borrow checker driver. It coordinates MIR region renumbering, MIR type checking, NLL solving, optional Polonius facts/output, borrow dataflow, access/move/initialization checks, diagnostics, closure requirement propagation, opaque-type error handling, and `unused_mut` linting.

## Important APIs/Data Structures
- `provide` installs the `mir_borrowck` provider.
- `mir_borrowck` gates trivial/injected/tainted bodies and runs `BorrowCheckRootCtxt`.
- `ClosureRegionRequirements`, `ClosureOutlivesRequirement`, `ClosureOutlivesSubject`, and `ClosureOutlivesSubjectTy` encode constraints propagated from closures/coroutines to their creators.
- `CollectRegionConstraintsResult` packages the typeck/NLL inputs collected for a body.
- `borrowck_collect_region_constraints` clones MIR, renumbers regions, gathers moves, builds `BorrowSet`, creates Polonius location/fact state, and runs MIR typeck.
- `borrowck_check_region_constraints` solves regions, dumps NLL/Polonius state, runs borrow dataflow visitors, reports diagnostics, and stores consumer facts.
- `BorrowckInferCtxt` wraps `InferCtxt` and records region variable origins in debug builds.
- `MirBorrowckCtxt` is the main checking visitor state, holding MIR, dataflow, borrow set, diagnostics buffers, Polonius output, local/upvar metadata, and lint state.
- Access enums `AccessDepth`, `ReadOrWrite`, `ReadKind`, `WriteKind`, and initialization/mutation enums define the checker’s local access model.

## Control Flow
The query provider rejects non-root typeck children, skips trivial consts and injected bodies, and otherwise delegates to `BorrowCheckRootCtxt`. Collection creates a borrowck inference context, clones promoted/body MIR, replaces regions with NLL variables, constructs `PoloniusLocationTable`, `MoveData`, `BorrowSet`, location maps, optional `PoloniusFacts`, and then calls MIR type checking to collect constraints and deferred obligations.

Checking calls `nll::compute_regions`, emits requested dumps, handles region or opaque-type errors, gathers promoted move errors, builds `MirBorrowckCtxt`, computes combined borrow/uninit/ever-init dataflow via `get_flow_results`, and visits the body in reverse postorder. The visitor checks statement/terminator early effects for activations, rvalue consumption, mutations, drops, calls, yields, inline asm, and storage death; primary terminator effects handle coroutine yields and exit invalidations. After traversal, it reports move errors, propagates closure used-mut state, emits `unused_mut`, buffers errors, and optionally stores borrowck facts for consumers.

Within `MirBorrowckCtxt`, `access_place` first suppresses known duplicate errors, checks mutability permissions, then checks conflicts against borrows in scope. Scope borrows come either from Polonius output or standard dataflow. Initialization routines use `MoveData` and prefix iteration to detect moved/uninitialized full paths, subpaths, subslices, and illegal partial assignments.

## Dependencies
This file imports most local borrowck modules: `borrow_set`, `dataflow`, diagnostics, `path_utils`, `place_ext`, `places_conflict`, `polonius`, `prefixes`, `region_infer`, `renumber`, `root_cx`, `type_check`, and `universal_regions`. It depends heavily on rustc MIR, type inference, HIR, dataflow, query, lint, index, and diagnostic APIs.

## Integration Points
The `mir_borrowck` query is consumed by the compiler pipeline after MIR construction/typeck. Closure requirement outputs are read by parent bodies through `BorrowCheckRootCtxt`. Optional `BodyWithBorrowckFacts` supports compiler consumers. Polonius legacy and next paths are integrated through fact generation/output selection and `PoloniusContext`. Diagnostics modules supply reporting functions invoked from this central context.

## Risks
This is a soundness-critical coordinator with many duplicated semantics shared with legacy Polonius invalidation generation. MIR enum evolution requires updating statement/terminator handling and access classification. Polonius output can replace standard borrow dataflow in `borrows_in_scope`, so fact/index consistency matters. Partial initialization and union handling contain subtle exceptions. Error suppression sets must avoid hiding distinct real errors. `ClosureOutlivesSubjectTy` intentionally opts out of `TypeVisitable`/`TypeFoldable`; misuse could break query response invariants.

## Test/Build Signals
The entire borrowck UI suite, NLL tests, closure/coroutine tests, opaque type tests, move/partial-init tests, two-phase borrow tests, `unused_mut` lint tests, Polonius legacy/next tests, and MIR dump tests all signal this file. Build failures frequently arise from MIR/type/inference API changes or from new MIR variants not handled in visitor matches.
