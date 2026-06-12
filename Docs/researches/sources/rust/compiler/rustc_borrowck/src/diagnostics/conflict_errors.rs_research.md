# Research: sources/rust/compiler/rustc_borrowck/src/diagnostics/conflict_errors.rs

## Purpose

This file contains most of the user-facing diagnostics for borrow-checker conflicts. It reports use of moved or uninitialized values, moves while borrowed, uses while mutably borrowed, conflicting borrows, values that do not live long enough, illegal mutation through active borrows, and reassignment of immutable places. It also produces many targeted suggestions: borrow instead of move, clone, add trait bounds or derives, use `split_at_mut` or `swap`, use a closure argument instead of capturing, add `move` to escaping closures/coroutines, introduce longer-lived bindings, or mark a binding mutable.

The file is diagnostics-focused, but it depends on MIR control-flow facts, move data, borrow data, HIR source reconstruction, type checking, and trait selection to keep messages precise.

## Important APIs/Data Structures

- `MoveSite` records the `MoveOutIndex` responsible for an error and whether the diagnostic path crossed a loop back edge.
- `StorageDeadOrDrop<'tcx>` classifies lifetime-ending accesses as local storage death, boxed storage death, or destructor access for a specific type.
- `MirBorrowckCtxt` methods are the primary API surface:
  - `report_use_of_moved_or_uninitialized`
  - `report_move_out_while_borrowed`
  - `report_use_while_mutably_borrowed`
  - `report_conflicting_borrow`
  - `report_borrowed_value_does_not_live_long_enough`
  - `report_illegal_mutation_of_borrowed`
  - `report_illegal_reassignment`
- Suggestion helpers include `suggest_ref_or_clone`, `suggest_reborrow`, `suggest_borrow_generic_arg`, `suggest_cloning`, `suggest_adding_bounds`, `suggest_adding_bounds_or_derive`, `suggest_slice_method_if_applicable`, `suggest_using_local_if_applicable`, and closure-specific capture helpers.
- Lifetime diagnostics use `BorrowExplanation`, `LaterUseKind`, `UseSpans`, `RegionName`, and `ConstraintCategory`.
- `AnnotatedBorrowFnSignature` represents signature annotations for local-borrow-return diagnostics, with variants for named functions, anonymous functions, and closures.
- HIR visitors at the bottom of the file (`ReferencedStatementsVisitor`, `BreakFinder`, `ConditionVisitor`) support branch, loop, and initialization explanations.

## Control Flow

Moved/uninitialized diagnostics start in `report_use_of_moved_or_uninitialized`. It collects use spans, asks `get_moved_indexes` whether the path was previously moved, suppresses duplicate move errors when an existing reported place is a prefix, detects partial moves, incorporates `#[diagnostic::on_move]`-style custom messages, and then either reports uninitialized use or emits a moved-value diagnostic. The move path includes reinitialization notes, closure/coroutine capture notes, clone/reborrow suggestions, `Copy` bound suggestions, and deref-coercion notes when applicable.

`get_moved_indexes` walks predecessor locations from the error point through the MIR CFG, tracking parent move paths, explicit move-outs, reinitializations, function arguments, and loop back edges. It stops at the closest explanatory moves to avoid overwhelming diagnostics, then filters reinitialization locations that are reachable from move locations.

Borrow conflict reporting branches by borrow kind. `report_move_out_while_borrowed` reports moving a borrowed value and explains why the earlier borrow still contains the move point. `report_use_while_mutably_borrowed` reports non-conflicting uses during mutable borrows, mostly for capture-style cases. `report_conflicting_borrow` compares the requested and issued borrow kinds, emits the appropriate E050x-style diagnostic, adds closure/coroutine capture labels, explains later use, handles union-field overlap wording, and appends targeted suggestions such as `split_at_mut`, closure argument replacement, local temporaries, or useless-clone notes.

Lifetime-too-short reporting starts in `report_borrowed_value_does_not_live_long_enough`. It suppresses duplicate access-place errors, special-cases thread-local references, redirects destructor conflicts to `report_borrow_conflicts_with_destructor`, and then chooses between local value, temporary value, escaping closure capture, or escaping data diagnostics based on `BorrowExplanation` and place describability. Local value diagnostics may annotate function signatures to show how argument and return lifetimes relate. Temporary diagnostics may suggest hoisting a temporary into a `let` binding and can suggest `into_iter` over `iter` for iterator temporaries.

Mutation and reassignment diagnostics are separate. `report_illegal_mutation_of_borrowed` handles fake borrows for match guards/index expressions, ordinary borrowed assignment errors, deref-coercion explanations, and edition 2024 opaque capture notes. `report_illegal_reassignment` diagnoses assigning to immutable locals or arguments and suggests `mut` or `ref mut` when the local declaration can be made mutable, with special handling for `for` loop reference patterns.

## Dependencies

This file imports a broad slice of compiler infrastructure: HIR visitors and node forms from `rustc_hir`, MIR places, statements, terminators, borrow kinds, projections, move-path structures from `rustc_middle` and `rustc_mir_dataflow`, diagnostics from `rustc_errors`, spans and hygiene/desugaring metadata from `rustc_span`, trait solving and obligation evaluation from `rustc_trait_selection`, and borrow-checker helpers from sibling diagnostics modules.

It relies on `MirBorrowckCtxt` fields such as `body`, `move_data`, `regioncx`, `infcx`, `upvars`, duplicate-error sets, and dominator information. It also calls generated/session diagnostic builders exposed through `borrowck_errors` and methods on `MirBorrowckCtxt`.

## Integration Points

The file is called by the core borrow-checking traversal when it detects invalid access, conflicting borrow, move, or lifetime-ending events. It integrates MIR facts with HIR source recovery: MIR locations identify the failing operation, while HIR visitors reconstruct source expressions, patterns, closures, calls, loops, and desugarings for labels and suggestions.

Trait integration is used for suggestions rather than for deciding borrow-check correctness. Examples include checking whether a type implements `Clone`, whether adding a `Copy` or `Clone` bound is plausible, whether a generic argument can be borrowed without breaking callee predicates, and whether a returned iterator might need `.collect()`. Region integration appears through `explain_why_borrow_contains_point`, `ConstraintCategory`, universal region output types, and synthesized region names.

## Risks

The biggest risk is diagnostic code accidentally depending on fragile span shapes. Many suggestions require exact snippets, source accessibility, desugaring kinds, or containment relationships between HIR spans. Small changes in MIR lowering or HIR spans can suppress suggestions, produce wrong edits, or mislabel the cause.

The CFG walk in `get_moved_indexes` is correctness-sensitive for explanation quality. It must distinguish real user moves from `StorageDead`, avoid spurious loop-back-edge reports, and recognize reinitialization paths. Diagnostic suppression also depends on prefix relationships and recorded move errors, so changes can alter duplicate reporting.

Several helpers make heuristic trait or type checks for suggestions. These must remain conservative: an invalid machine-applicable suggestion is worse than a missing suggestion. Closure and coroutine diagnostics are particularly delicate because capture spans, `move` insertion locations, and argument-replacement suggestions depend on desugared or generated HIR.

Destructor and temporary lifetime paths are also sensitive. Misclassifying a drop as simple storage death can lose an important `Drop` explanation, while overzealous temporary hoisting suggestions can be misleading in nested blocks or macro-expanded code.

## Test/Build Signals

Build signals include compatibility with HIR/MIR enum changes, diagnostic builder APIs, move-data maps, trait-selection APIs, and span/hygiene helpers. Because this file touches many compiler crates, even small upstream shape changes will often surface as compile errors here.

Relevant test signals are Rust UI diagnostics for E0381, E0502, E0503, E0505, E0506, E0597, and related borrowck errors. Strong coverage includes partial moves, moves in loops, uninitialized variables across `if`/`match`/`for`, two mutable indexing borrows, closure and coroutine captures, escaping closure data, returned references to locals, temporary lifetime extension suggestions, `Drop` conflicts, thread-local borrows, immutable reassignment in normal and `for` patterns, generic argument borrow suggestions, and clone or `Copy` bound suggestions. Tests should assert both emitted messages and applicability-sensitive suggestions where the code marks edits as machine applicable.
