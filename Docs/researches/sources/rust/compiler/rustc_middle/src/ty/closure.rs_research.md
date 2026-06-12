# Research: sources/rust/compiler/rustc_middle/src/ty/closure.rs

## Purpose

`ty/closure.rs` defines closure and coroutine-closure capture metadata. It records upvar identities, capture places and kinds, closure signatures, and query plumbing used by lowering, borrow checking, diagnostics, and coroutine closure analysis.

## Important APIs/Data Structures

Important types include `CAPTURE_STRUCT_LOCAL`, `UpvarPath`, `UpvarId`, `UpvarCapture`, `MinCaptureInformationMap`, `RootVariableMinCaptureList`, `MinCaptureList`, `CapturedPlace`, `ClosureTypeInfo`, `CaptureInfo`, and `BorrowKind`. Public helpers include `UpvarId::new`, `CapturedPlace` formatting/span/root/closure helpers, `is_ancestor_or_same_capture`, `place_to_string_for_capture`, `BorrowKind::from_mutbl`, `BorrowKind::to_mutbl_lossy`, `analyze_coroutine_closure_captures`, and `provide`.

## Control Flow

`closure_typeinfo` queries typeck results for user-provided signatures, flattened minimum captures, and closure kind origins, then interns captures. `TyCtxt` methods expose those pieces and return an empty capture list for non-closure-like defs. `CapturedPlace::to_symbol` and `place_to_string_for_capture` walk HIR place projections to create stable field-like names and diagnostic strings. Span helpers prefer recorded capture-kind/path expression IDs, falling back to `upvars_mentioned`. `analyze_coroutine_closure_captures` matches each parent capture against one or more child captures by root and projection prefix, yielding caller-defined results and asserting no parent or child capture is unmatched.

## Dependencies

The module depends on HIR place projections and IDs, MIR locals, query providers, typeck results, `TyCtxt`, closure/coroutine type metadata, spans, symbols, and type kinds for tuple/ADT field names.

## Integration Points

Typeck and regionck compute capture information stored in typeck results. MIR lowering uses captures as fields of the closure environment. Diagnostics use capture strings and spans. Coroutine closures use parent/child capture matching to relate captures between outer closure environments and inner coroutine bodies. `provide` registers the `closure_typeinfo` query provider.

## Risks

Projection matching assumes both captures are sorted and prefix-related; assertion failures indicate mismatched capture analysis. `to_symbol` intentionally ignores derefs and supports only expected projection kinds, so new HIR place projections require updates. Unique immutable borrows have no direct surface mutability and are lossy when converted to HIR mutability.

## Test/Build Signals

Build signals include query provider registration and MIR closure lowering. Test signals should cover by-value/by-use/by-ref captures, disjoint field captures, tuple and ADT field names, unsafe binder and opaque-cast projections, fallback spans, unique immutable borrows, move/use closures, coroutine closure capture refinement, and parent/child capture mismatch assertions in debug tests.
