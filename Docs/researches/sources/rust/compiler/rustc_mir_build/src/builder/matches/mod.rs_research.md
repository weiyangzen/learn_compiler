# Research: sources/rust/compiler/rustc_mir_build/src/builder/matches/mod.rs

## Purpose
`matches/mod.rs` is the main MIR lowering implementation for Rust pattern matching. It handles `match` expressions, `if`/`while` condition lowering with `let` patterns, irrefutable `let` and argument patterns, match guards, or-pattern expansion, binding creation, type ascriptions, and static pattern matching for constant values.

## Important APIs/Data Structures
- `Builder::match_expr()` lowers a `match` expression by lowering the scrutinee, building a match tree, and then lowering arms.
- `Builder::lower_match_tree()` builds a decision tree from THIR patterns and returns `BuiltMatchTree`.
- `Builder::lower_match_arms()` binds selected candidates, evaluates guards, lowers arm bodies, and joins arm result blocks.
- `Builder::then_else_break()` and `then_else_break_inner()` lower boolean conditions and `let` expressions into branchy MIR.
- `Builder::lower_let_expr()`, `expr_into_pattern()`, and `place_into_pattern()` reuse the match-tree machinery for `if let`, `let else`, irrefutable lets, and function argument patterns.
- `Candidate` represents a match arm or or-pattern subcandidate while the decision tree is being built.
- `FlatPat`, `MatchPairTree`, `TestableCase`, `PatternExtraData`, `Binding`, and `Ascription` hold simplified pattern tests, bindings, and user type assertions.
- `Test`, `TestKind`, `TestBranch`, `SliceLenOp`, and `PatConstKind` define the runtime tests later emitted by `matches/test.rs`.
- `BuiltMatchTree`, `MatchTreeBranch`, and `MatchTreeSubBranch` are the output of decision-tree construction consumed by arm lowering.
- `DeclareLetBindings`, `ScheduleDrops`, `ArmHasGuard`, and `HasMatchGuard` carry lowering policy between match, guard, and let contexts.

## Control Flow
`match_expr()` first calls `lower_scrutinee()` to evaluate the scrutinee into a `PlaceBuilder` and emit a `PlaceMention` when possible. It creates one pattern/guard entry per arm and calls `lower_match_tree()`. The built tree then flows to `lower_match_arms()`, which declares bindings, binds the selected sub-branch, evaluates guards if present, lowers each arm body into the destination, and finally connects all arm end blocks to a common join block.

`lower_match_tree()` converts patterns into `Candidate`s, collects guard fake-borrow temps, and calls `match_candidates()`. `match_candidates_inner()` repeatedly handles four states: no candidates left, the first candidate fully matched, one or more candidates needing or-pattern expansion, or candidates needing another runtime test. Fully matched candidates receive `pre_binding_block` and `otherwise_block`. Or-patterns are expanded into subcandidates, optionally merged if trivial, filtered if they are never-pattern candidates, and recursively processed. For ordinary tests, `test_candidates()` chooses a test from the first candidate, partitions candidates into outcome buckets, lowers each outcome subtree, emits the chosen test, and returns unprocessed candidates for backtracking.

After the real CFG is built, `lower_match_tree()` inserts false edges between candidate starts and guard failure paths so borrow checking cannot rely on the precise optimized decision tree. In irrefutable contexts it also fake-reads uninhabited scrutinee places and terminates the final otherwise block as unreachable.

Binding flow is split around guards. `declare_bindings()` creates locals and debug info for primary bindings before arm lowering. `bind_and_guard_matched_candidate()` first emits type ascriptions, then, for guarded arms, creates guard-only reference locals and fake borrows before evaluating the guard. Only after the guard succeeds are by-value bindings moved into arm-body locals. Unguarded arms bind directly at the matched block. Multiple or-pattern sub-branches join at a target block, with drop scheduling restricted to the final lowered sub-branch where needed.

## Dependencies
- THIR pattern and expression forms from `rustc_middle::thir`.
- MIR types, blocks, statements, terminators, places, operands, fake reads, local declarations, debug info, and user type projection data from `rustc_middle::mir`.
- Type context, ADT metadata, user type annotations, valtrees, and variance from `rustc_middle::ty`.
- Pattern-analysis constructors and deconstructed patterns from `rustc_pattern_analysis`.
- Builder support modules: `matches::buckets`, `matches::match_pair`, `matches::test`, `matches::user_ty`, `matches::util`, expression place lowering, and scope/drop management.
- Compiler infrastructure for spans, HIR binding metadata, language items, tracing, stack growth protection, and indexed maps.

## Integration Points
- Called by expression lowering to translate `match` and conditional `let` constructs into MIR CFG fragments.
- Reuses the same match-tree algorithm for match arms, `let` bindings, function parameters, and `let` expressions.
- Cooperates with `matches/test.rs` for actual test emission and with `matches/buckets.rs` for candidate partitioning.
- Feeds `var_indices`, `local_decls`, `var_debug_info`, `canonical_user_type_annotations`, and drop scopes maintained by `Builder`.
- Uses `util::collect_fake_borrows()` and `false_edges()` to preserve borrow-checker-visible semantics around guards and optimized decision trees.
- Emits branch-coverage hooks for ordinary conditions and conditional lets.
- `static_pattern_match()` maps valtree constants to the precomputed match-tree success blocks for static dispatch cases.

## Risks
- The backtracking automaton avoids duplicating candidates, but or-pattern expansion can still create complex nested candidate trees; incorrect merge/removal logic can change reachability or binding order.
- False edges and fake borrows are semantic compatibility mechanisms for borrow checking; missing or misplaced edges can accept unsound code or reject valid code.
- Guard lowering deliberately delays by-value moves until after guard success. Reordering this path risks use-after-move or visible binding differences.
- Drop scheduling around multiple sub-branches is subtle, especially for guarded or-patterns and guard temporaries.
- `try_to_place()` may fail for closure capture cases; callers must tolerate absent scrutinee places when declaring match-place metadata.
- User type ascriptions are pushed even for binding-free patterns; dropping that side effect would lose MIR type-annotation information.
- Never-pattern candidates are pruned only for subcandidates; top-level behavior still relies on exhaustiveness and unreachable terminators.

## Test/Build Signals
- Build failures would surface as MIR construction type errors, missing terminators, broken imports from sibling match modules, or borrow-checker regressions.
- `Builder::finish()` later asserts every block has a terminator, which catches malformed match-tree lowering.
- Relevant runtime/compiler test signals include match guards, or-patterns, deref patterns, let-chains, conditional lets, let-else, uninhabited matches, user type ascriptions in patterns, and NLL false-edge behavior.
- Coverage-specific behavior is exercised when branch coverage instrumentation is enabled.
