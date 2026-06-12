# Research: sources/rust/compiler/rustc_hir_typeck/src/loops.rs

## Purpose

`loops.rs` validates `break` and `continue` placement before full expression type checking. It detects control-flow expressions outside loops, inside closures/coroutines, in labeled blocks, in while conditions, and in special `#[loop_match]`/`#[const_continue]` contexts, while collecting suggestions for unlabeled block breaks.

## Important APIs and Data Structures

- `check()` is the module entry point for a body owner.
- `CheckLoopVisitor` walks HIR bodies with a context stack and a map of delayed block-break diagnostics.
- `Context` models nesting: normal code, functions, loops, closures, coroutines, unlabeled blocks, if blocks, labeled blocks, anonymous constants, inline const blocks, and loop-match labeled blocks.
- `BreakContextKind` distinguishes `break` from `continue` for diagnostics.
- `BlockInfo` accumulates spans and suggestion spans for unlabeled block-break errors.
- Helper methods include `with_context()`, `require_break_cx()`, `require_label_in_labeled_block()`, `report_outside_loop_error()`, and `is_loop_match()`.

## Control Flow

`check()` creates a visitor with `Normal`, pushes either `Fn` or `AnonConst` based on the owner, visits the body, and then emits any accumulated outside-loop errors for unlabeled blocks. The visitor skips nested anonymous constants because they are type checked independently and uses `nested_filter::OnlyBodies` for nested body traversal.

During `visit_expr()`, loops push `Loop` or `LoopMatch`, closures push closure or coroutine contexts, labeled blocks push `LabeledBlock`, and unlabeled blocks/if blocks push special contexts so diagnostics can offer labels only where syntactically valid. `break` visits its value expression, rejects unlabeled breaks in labeled blocks, resolves target id errors, validates `#[const_continue]` labels against enclosing loop-match contexts, reports break-with-value in non-`loop` loops, computes the label span, and calls `require_break_cx()`. `continue` checks labeled-block misuse, while-condition errors, continuing to blocks, and then calls the same context validator.

## Dependencies

The visitor depends on HIR expressions, destinations and label resolution, definition kinds, nested HIR visiting, span hygiene for question-mark desugarings, source-map snippets, `TyCtxt`, and crate-local diagnostics such as `OutsideLoop`, `BreakInsideClosure`, `BreakInsideCoroutine`, `ContinueLabeledBlock`, and `ConstContinueBadLabel`.

## Integration Points

`lib.rs` calls `loops::check()` for both function-like and non-function bodies before expression checking. The results are diagnostics only; it does not write type information. It cooperates with HIR lowering label resolution through `Destination::target_id` and with later MIR construction for deeper `#[loop_match]` diagnostics.

## Risks

Context-stack ordering is the core correctness risk. A missed push/pop can allow illegal `break`/`continue` or report errors in valid code. Suggestions for unlabeled blocks must avoid contexts where labels are syntactically invalid, such as plain `if` blocks. Macro/desugaring spans require care, especially question-mark desugaring and `#[loop_match]` labels. `#[const_continue]` uses fatal diagnostics for bad labels, so false positives are high impact.

## Test and Build Signals

Signals include UI tests for `break`/`continue` outside loops, inside closures and async/gen blocks, unlabeled control flow in labeled blocks, labeled block `continue`, while-condition control flow, break values in `while`/`for`, unlabeled block break suggestions, inline const and anonymous const boundaries, and `#[loop_match]`/`#[const_continue]` cases.
