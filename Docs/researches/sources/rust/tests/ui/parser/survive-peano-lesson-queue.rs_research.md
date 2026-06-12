# Research: sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_eaf244180823_0001: lines 1-1341
- chunk_0da235a928f5_0002: lines 1342-1562
- chunk_1718d8765059_0003: lines 1563-1729
- chunk_50389b49e556_0004: lines 1730-1869
- chunk_ddf6f076f744_0005: lines 1870-1992
- chunk_8c886aa153fd_0006: lines 1993-2103
- chunk_d8cb10c2554d_0007: lines 2104-2205
- chunk_0e87b6d24098_0008: lines 2206-2299
- chunk_a02fbe21b8e3_0009: lines 2300-2388
- chunk_46505bb53305_0010: lines 2389-2472
- chunk_df1dfe24cda5_0011: lines 2473-2552
- chunk_abd699b464f2_0012: lines 2553-2628
- chunk_0aa6232a4599_0013: lines 2629-2701
- chunk_ef47cd827261_0014: lines 2702-2771
- chunk_e1efb8a1115d_0015: lines 2772-2839
- chunk_aeb5fa05f8b4_0016: lines 2840-3246
- chunk_0411d19ac250_0017: lines 3247-3504
- chunk_9e5962ac9ccf_0018: lines 3505-3684
- chunk_c39ffdab009b_0019: lines 3685-3831
- chunk_2226be4229d5_0020: lines 3832-3959
- chunk_603206917fcc_0021: lines 3960-4073
- chunk_805fa871d76f_0022: lines 4074-4178
- chunk_b6159fd14ce7_0023: lines 4179-4275
- chunk_0155084366ab_0024: lines 4276-4366
- chunk_58541342eef8_0025: lines 4367-4451
- chunk_cee239021bfd_0026: lines 4452-4532
- chunk_c8525eec5a3d_0027: lines 4533-4609
- chunk_c8e6e54afd12_0028: lines 4610-4683
- chunk_ed3f4a03a69e_0029: lines 4684-4754
- chunk_56c64f8cb674_0030: lines 4755-4823
- chunk_24223e7d6c22_0031: lines 4824-4907

## Synthesized Findings

### chunk_eaf244180823_0001 lines 1-1341

# Chunk Research: chunk_eaf244180823_0001

Source: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 1-1341

## Scope

This chunk covers the prologue and the first 1341 lines of a generated Rust UI parser stress test. The file is marked `//@ build-pass` and uses `ignore-tidy-filelength`/`ignore-tidy-linelength`; comments state that it is lightly modified generated code from `rust-lang/rust#122715`, originally a Gallina/CertiCoq-style binomial queue whose Peano natural-number encoding creates intentionally extreme nested syntax. The chunk contains all local data-model definitions and the complete binomial-queue implementation through `CertiCoq_Benchmarks_lib_Binom_delete_max`. It then enters `CertiCoq_Benchmarks_lib_Binom_main` and stops in the middle of a deeply nested `__nat_succ(...)` expression.

## APIs And Entry Points

- File-level test configuration:
  - `//@ build-pass` declares that this parser stress fixture is expected to compile successfully.
  - Tidy ignores cover deliberate file length and line length.
  - `#![allow(...)]` suppresses dead code, non-CamelCase names, unused imports, non-snake-case names, and unused variables produced by code generation.
- Low-level generated helpers:
  - `__nat_succ(x: u64) -> u64` uses `checked_add(1).unwrap()` to encode Peano successor over `u64`.
  - `__nat_elim!` expands a natural-number eliminator into a zero case or predecessor-bound successor case.
  - `__andb!` and `__orb!` are direct boolean `&&`/`||` wrappers.
  - `__pos_onebit`, `__pos_zerobit`, and `__pos_elim!` model positive-number bit constructors/destructors over `u64`.
  - `__Z_frompos`, `__Z_fromneg`, and `__Z_elim!` model signed integer construction/deconstruction over `i64`.
  - `__N_frompos` and `__N_elim!` model natural-or-positive elimination over `u64`.
  - `__pair`, `__pair_elim!`, and `__mk_pair` model generated pair construction and destructuring.
  - `hint_app` is an identity shim for applying `&dyn Fn` values in generated continuation code.
- Data types:
  - `Coq_Init_Datatypes_list<'a, A>` is a generated immutable cons list with `nil(PhantomData<&'a A>)` and `cons(PhantomData<&'a A>, A, &'a list)`.
  - `CertiCoq_Benchmarks_lib_Binom_key<'a>` is a `u64` alias.
  - `CertiCoq_Benchmarks_lib_Binom_tree<'a>` is either `Node(PhantomData<&'a ()>, key, left_tree, right_tree)` or `Leaf(PhantomData<&'a ()>)`.
  - `CertiCoq_Benchmarks_lib_Binom_priqueue<'a>` is a borrowed list of borrowed binomial trees.
- Allocation and closure host:
  - `Program::new` constructs the zero-sized host.
  - `Program::alloc<T>` boxes and leaks any value, returning a reference with the program lifetime.
  - `Program::closure<TArg, TRet>` boxes and leaks a closure as `&dyn Fn`.
- Numeric comparison:
  - `Coq_Init_Nat_leb` recursively compares `n <= m` by eliminating both Peano-style `u64` values.
  - `Coq_Init_Nat_ltb` computes `n < m` by calling `leb(succ(n), m)`.
  - Curried wrappers are generated for both comparisons.
- Binomial-queue operations:
  - `CertiCoq_Benchmarks_lib_Binom_smash` links two singleton-shaped trees and keeps the larger key at the root.
  - `CertiCoq_Benchmarks_lib_Binom_carry` inserts/carries a tree through a digit list, using `Leaf` as an empty digit.
  - `CertiCoq_Benchmarks_lib_Binom_insert` wraps a key in a single-node tree and delegates to `carry`.
  - `CertiCoq_Benchmarks_lib_Binom_insert_list` folds `insert` over a generated list of keys.
  - `CertiCoq_Benchmarks_lib_Binom_make_list` recursively constructs a descending/ascending generated list shape by repeated natural elimination and consing numeric values.
  - `CertiCoq_Benchmarks_lib_Binom_empty` returns an empty priority queue.
  - `CertiCoq_Benchmarks_lib_Binom_join` merges two queues plus a carry tree, structurally similar to binary addition over queue digits.
  - `CertiCoq_Benchmarks_lib_Binom_merge` calls `join` with a `Leaf` carry.
  - `CertiCoq_Benchmarks_lib_Binom_find_max_` scans a queue with an existing current maximum.
  - `CertiCoq_Benchmarks_lib_Binom_find_max` finds an initial non-`Leaf` tree root and returns `Option<key>`.
  - `CertiCoq_Benchmarks_lib_Binom_unzip` converts the child chain of a heap root into a priority queue using continuation-passing style.
  - `CertiCoq_Benchmarks_lib_Binom_heap_delete_max` removes a root from a single binomial tree and returns a queue of its children.
  - `CertiCoq_Benchmarks_lib_Binom_delete_max_aux` partitions the queue around a target maximum key.
  - `CertiCoq_Benchmarks_lib_Binom_delete_max` combines `find_max`, `delete_max_aux`, and `join` to return the maximum and the remaining queue.
  - Each major operation in this chunk also has a `__curried` wrapper that allocates nested closures.
- Main entry visible in this chunk:
  - `CertiCoq_Benchmarks_lib_Binom_main` begins at line 864.
  - Lines 865-1341 start `let a = insert_list(make_list(<huge nested __nat_succ expression>, ...), ...)`.
  - The line range contains 474 visible `__nat_succ` calls inside this unfinished expression, but the full literal and the remainder of `main` are outside this chunk.

## Control Flow

- The generated helper macros encode source-language eliminators as ordinary Rust expression blocks:
  - `__nat_elim!` binds a predecessor only in the successor branch.
  - `__pos_elim!`, `__Z_elim!`, and `__N_elim!` branch on primitive numeric encodings and bind generated identifiers for branch bodies.
  - `__pair_elim!` destructures a tuple and evaluates a generated body expression.
- `Coq_Init_Nat_leb` is structurally recursive on two `u64` Peano values. It returns true for zero left operand, false for successor-left/zero-right, and recurses on both predecessors otherwise.
- `Coq_Init_Nat_ltb` is a thin control-flow wrapper over `leb`.
- `smash` performs nested pattern matching:
  - Non-singleton-looking trees, represented by a `Node` whose fourth field is itself a `Node`, return a fresh `Leaf` sentinel.
  - If either top-level input is `Leaf`, the result is a fresh `Leaf`.
  - For two singleton-shaped nodes, it compares `y < x`; true creates root `x` with child `y`, false creates root `y` with child `x`.
- `carry` walks the queue list recursively:
  - Empty queue plus a node produces a one-element queue.
  - Empty queue plus `Leaf` produces an empty queue.
  - A node digit plus node carry emits a `Leaf` digit and recursively carries `smash(t, u)` into the tail.
  - A node digit plus `Leaf` carry keeps the node and tail unchanged.
  - A `Leaf` digit consumes the incoming carry at that digit and preserves the tail.
- `insert` allocates a single-node tree with two `Leaf` children and calls `carry`.
- `insert_list` recursively consumes a list head-first, inserting each key into the accumulating queue.
- `make_list` uses nested `__nat_elim!`:
  - `n == 0` conses `0`.
  - `n == 1` conses `1`.
  - Larger values recurse on `n - 2`, consing `n` as `succ(succ(n2))`.
- `join` is the most complex local dispatcher. It recursively matches a digit from `p`, a digit from `q`, and the carry `c`, then chooses whether to emit a node digit, a `Leaf` placeholder, or a carry produced by `smash`. This is the queue merge path used by both `merge` and `delete_max`.
- `find_max_` and `find_max` scan the queue list, ignoring `Leaf` digits and comparing only node root keys with `ltb`.
- `unzip` is continuation-passing:
  - A `Node(x, t1, t2)` recurses on `t2` and wraps the continuation so that each returned queue receives a singleton node `Node(x, t1, Leaf)` consed in front.
  - `Leaf` invokes the accumulated continuation with an empty queue.
- `heap_delete_max` only unzips a node if its fourth field is `Leaf`; a node with a non-`Leaf` fourth field and a top-level `Leaf` both produce an empty queue.
- `delete_max_aux` recursively scans for the tree whose root key is not less than the known maximum:
  - Trees with root `x < m` are rebuilt onto the first returned queue while recursion continues.
  - The first tree whose root is maximal emits a queue with a `Leaf` placeholder at its digit position and a second queue containing its deleted-root children.
  - Existing `Leaf` digits are rebuilt into the first returned queue.
- `delete_max` first obtains the maximum key. If absent, it returns `None`; otherwise it destructures the pair from `delete_max_aux`, joins the retained queue with the deleted-root children, and returns `Some((m, merged_queue))`.
- `CertiCoq_Benchmarks_lib_Binom_main` has not reached an executable branch point inside this chunk. The visible control flow is parser-level nesting: a single enormous successor expression used as the first argument to `make_list`.

## State And Data Model

- The whole implementation uses immutable, shared, leaked data:
  - Lists and trees are never mutated after construction.
  - All constructed values live for `'a` because `Program::alloc` leaks boxes.
  - Closures also leak via `Program::closure`.
- `PhantomData` carries generated lifetime/type structure without runtime state.
- Queue state is represented as a linked list of tree digits:
  - `nil` is an empty queue/tail.
  - `cons(_, tree, tail)` stores a digit.
  - `Leaf` is overloaded as both an empty tree and an empty queue digit sentinel.
- Tree state is encoded in `Node(_, key, left, right)`:
  - The queue operations generally treat a valid root tree as a `Node` whose fourth field is `Leaf`.
  - Several operations return empty results when they encounter a `Node` with a non-`Leaf` fourth field, which appears to be a generated invariant check or unreachable-case translation rather than conventional Rust error handling.
- Key state is plain `u64`, but comparison is intentionally routed through recursive Peano eliminators.
- Pair state is plain Rust tuple state wrapped in generated helper names.
- Continuation state in `unzip` is a chain of leaked `Fn` trait objects. Each recursive step captures `self`, the current key/child fields, and the previous continuation.
- `main` state is only partially visible. It starts building a queue `a` from a generated list whose length/maximum input value is encoded as a massive nested chain of `__nat_succ` calls.

## Dependencies

- Standard library dependencies:
  - `std::marker::PhantomData` for generated lifetime/type markers.
  - `std::convert::TryFrom` inside signed integer conversion helpers.
  - `Box::new` and `Box::leak` for arena-like allocation by leaking.
  - `Option`, tuples, primitive integer checked arithmetic, and `Fn` trait objects.
- Internal helper dependencies:
  - All binomial operations depend on `Program::alloc`.
  - Curried APIs depend on `Program::closure`.
  - `smash`, `find_max_`, and delete paths depend on `Coq_Init_Nat_ltb`, which depends on `Coq_Init_Nat_leb` and `__nat_succ`.
  - `carry`, `join`, and `delete_max` depend on `smash`.
  - `insert` depends on `carry`.
  - `insert_list` depends on `insert`.
  - `merge` and `delete_max` depend on `join`.
  - `heap_delete_max` depends on `unzip`.
  - `delete_max_aux` depends on `heap_delete_max` and `__pair_elim!`.
  - `delete_max` depends on `find_max`, `delete_max_aux`, `join`, and `__pair_elim!`.
- Test harness dependencies outside this visible API:
  - Because this is a Rust UI test, the actual validation depends on rustc parsing, lowering, type checking, and build-pass behavior for this oversized generated source.
  - Later lines of the same file must close `main`, define the file-level benchmark wrapper, and provide `fn main()` for the build-pass test.

## Risks And Edge Cases

- Parser stress is the central risk: line 864 onward creates a huge nested expression with hundreds of visible `__nat_succ(` calls before this chunk ends. The test exists to ensure rustc handles such generated syntax gracefully.
- Runtime recursion is intentionally naive:
  - `Coq_Init_Nat_leb` recurses once per Peano predecessor.
  - `Coq_Init_Nat_ltb` performs a checked successor before comparing.
  - `make_list`, `insert_list`, queue scans, carries, joins, and unzip all recurse over generated structures.
  - Very large inputs can overflow the call stack at runtime even if parsing/building succeeds.
- Arithmetic helpers can panic:
  - `__nat_succ`, `__pos_onebit`, and `__pos_zerobit` unwrap checked arithmetic.
  - `__Z_frompos`/`__Z_fromneg` unwrap `i64::try_from`; `__Z_fromneg` also unwraps `checked_neg`.
- Memory is intentionally leaked. Every allocated list node, tree node, sentinel leaf, and closure is never freed. This is acceptable for a compile/build-pass stress test but would be unsuitable for repeated production execution.
- Several control paths silently return empty `Leaf`/`nil` structures for malformed tree shapes instead of signalling errors. These cases likely correspond to impossible Gallina constructors or generated exhaustiveness artifacts, but any caller that constructs invalid trees could get lossy results.
- `Leaf` has multiple roles, so correctness depends on callers preserving queue-digit and tree-shape conventions. Misusing a `Leaf` as a real tree value can cause insert/merge/delete operations to drop data.
- `hint_app` erases no behavior but can hide where dynamic dispatch occurs. Continuation application in `unzip` goes through `&dyn Fn`, which makes the generated control flow less direct than ordinary function calls.
- Lifetimes are tied to `&'a self`; because values are leaked, references can outlive ordinary lexical allocation expectations. The pattern relies on the `Program` receiver lifetime being broad enough for all returned structures.
- The curried wrappers allocate nested closures for APIs that are also directly callable. If used heavily, they compound the leak and dynamic-dispatch overhead.
- The chunk boundary itself is inside a parenthesized expression. Any per-chunk parser analysis must not assume line 1341 ends a complete Rust expression, statement, block, or function.

## Unresolved Cross-Chunk References

- `CertiCoq_Benchmarks_lib_Binom_main` starts at line 864 but is not complete by line 1341. The first argument to `CertiCoq_Benchmarks_lib_Binom_make_list` is still inside nested `__nat_succ(` calls at the chunk boundary, so the actual generated numeric value, the remaining `make_list` arguments, and the later `main` logic must be resolved in subsequent chunks.
- The visible `let a = ...` binding in `CertiCoq_Benchmarks_lib_Binom_main` has no visible initializer terminator or later uses in this chunk.
- The source file has 4907 lines, so file-level wrappers after `Program`'s large benchmark body are outside this chunk. The `CertiCoq_Benchmarks_tests_binom` wrapper and top-level Rust `main` are not visible here.
- Helper macros for positive integers, signed integers, naturals, boolean operators, and curried forms are defined in this chunk but have little or no visible use before line 1341. Their actual usage, if any, must be confirmed in later chunks or in generated code paths outside this range.
- The build-pass assertion depends on all parentheses from the huge `__nat_succ` chain closing correctly after this chunk. The correctness of that syntax cannot be proven from lines 1-1341 alone.


### chunk_0da235a928f5_0002 lines 1342-1562

# Chunk Research: chunk_0da235a928f5_0002

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 1342-1562

## Scope

This chunk is a narrow middle slice of a generated Rust UI parser stress test. The file is marked `//@ build-pass`, allows dead/generated-code noise, and exists to ensure rustc can gracefully parse and build an intentionally excessive CertiCoq/Gallina-derived Peano-number representation used in a binomial queue benchmark.

Lines 1342-1562 are not a standalone Rust item. They are 221 consecutive, deeply indented occurrences of:

```rust
__nat_succ(
```

These calls sit inside `Program::CertiCoq_Benchmarks_lib_Binom_main`, which starts at line 864. The visible chunk is part of a single enormous nested expression passed to `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)`, which is then fed into `self.CertiCoq_Benchmarks_lib_Binom_insert_list(...)` while constructing queue `a`.

## APIs

No new APIs, types, methods, macros, traits, or modules are declared in this chunk.

The only API referenced directly is the helper function `__nat_succ(x: u64) -> u64`, declared earlier in the file. Each visible line begins one call to that helper. In full-file context, the nested successor chain encodes a natural number in unary/Peano style over Rust `u64` values.

Relevant surrounding APIs outside this chunk include:

- `__nat_succ`, which performs `x.checked_add(1).unwrap()`.
- `Program::CertiCoq_Benchmarks_lib_Binom_make_list`, which consumes the resulting `u64` count and a list accumulator.
- `Program::CertiCoq_Benchmarks_lib_Binom_insert_list`, which inserts the generated list into a binomial priority queue.
- `Program::CertiCoq_Benchmarks_lib_Binom_main`, the containing method.

## Control Flow

This chunk has no completed control-flow construct of its own. It is a continuation of a left-deep expression:

1. Earlier lines open `CertiCoq_Benchmarks_lib_Binom_main`, bind `let a =`, call `insert_list`, call `make_list`, and begin the first part of the nested `__nat_succ` chain.
2. Lines 1342-1562 add 221 more open function-call frames to that chain.
3. Later lines continue opening more `__nat_succ(` calls until the innermost `0` appears around line 4877, followed by a very long run of closing parentheses.

At runtime, once the expression is fully parsed and evaluated, the nested calls conceptually compute `succ(succ(...succ(0)...))`. Because evaluation of function arguments proceeds inward, the actual numeric flow starts from the final `0` in a later chunk and returns through every `__nat_succ` frame, incrementing by one at each level.

The main control-flow significance is parser/build stress rather than algorithmic branching. This range contributes hundreds of nested call frames and extremely long indentation, testing rustc's ability to survive generated source with pathological expression depth and line length.

## State

The chunk introduces no bindings and mutates no local, heap, global, or queue state directly. Its state contribution is purely syntactic: it increases the eventual numeric argument to `make_list` by 221 relative to the expression at line 1341.

The only eventual value state involved is a `u64` flowing through the nested `__nat_succ` calls. Overflow behavior is delegated to `__nat_succ`, whose `checked_add(1).unwrap()` will panic if the complete successor depth exceeds `u64::MAX`. For this generated test, the chain depth is large for the parser but far below that numeric limit.

Memory allocation and queue construction happen in surrounding code, not in this chunk. The surrounding `make_list` and binomial queue methods allocate through `Program::alloc`, but none of those calls are visible in lines 1342-1562.

## Dependencies

Direct dependency visible in this chunk:

- `__nat_succ`: every line opens a call to this earlier helper.

Contextual dependencies required to interpret the chunk:

- The containing `impl<'a> Program` and `Program::CertiCoq_Benchmarks_lib_Binom_main` method.
- The earlier generated CertiCoq list and binomial queue definitions, including `Coq_Init_Datatypes_list`, `CertiCoq_Benchmarks_lib_Binom_tree`, and `CertiCoq_Benchmarks_lib_Binom_priqueue`.
- `CertiCoq_Benchmarks_lib_Binom_make_list`, which receives the final Peano-encoded count as a normal `u64`.
- `CertiCoq_Benchmarks_lib_Binom_insert_list`, which receives the generated list.
- Later lines containing the innermost `0` and the closing parentheses required to complete the expression.

The chunk has no external crate dependency beyond what the full file already uses. It does not call standard library APIs directly.

## Risks And Invariants

- The line range is intentionally not syntactically balanced. Any chunk-only parser will report many unclosed `__nat_succ(` calls; this is expected and must be resolved by later chunks.
- The exact count of nested successor calls is semantically relevant to the generated benchmark input size. Removing, duplicating, or reordering any line changes the `u64` passed to `make_list`.
- The deep expression is the point of the test. Refactoring it into a literal, loop, or helper would likely defeat the parser-stress coverage even if runtime behavior stayed equivalent.
- The helper uses checked arithmetic and `unwrap`; numeric overflow would turn this generated expression into a runtime panic. That is not a local risk for these 221 lines alone, but it is a whole-expression invariant.
- Indentation and line length are intentionally extreme. Tidy allowances at the top of the file are required because this generated source violates normal style limits.
- Since this chunk only opens calls, merge/report logic must not infer a completed expression or independent runtime path from it.

## Unresolved Cross-Chunk References

- The beginning of the containing expression appears before line 1342, including `let a =`, calls to `insert_list` and `make_list`, and the earlier portion of the `__nat_succ` nesting.
- The continuation after line 1562 supplies many more `__nat_succ(` calls.
- The innermost base value `0` and the closing parentheses are later in the file, around line 4877.
- The subsequent construction of queue `b`, merge into `c`, delete-max operation, and final match result are outside this chunk.
- Whole-file research must combine this chunk with adjacent chunks to determine the complete successor depth, the final `make_list` argument, and the overall generated binomial queue test behavior.


### chunk_1718d8765059_0003 lines 1563-1729

# Chunk Research: chunk_1718d8765059_0003

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 1563-1729

## Overview

This chunk is a middle slice of a generated Rust UI parser stress test. It contains 167 consecutive lines, and every line is a single deeply indented call opener:

```rust
__nat_succ(
```

The range is not a standalone Rust item. It sits inside `Program::CertiCoq_Benchmarks_lib_Binom_main`, specifically inside the first argument to `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)`. The surrounding expression builds a very large Peano-style natural number by nesting thousands of `__nat_succ` calls around a final `0`; this chunk contributes one uninterrupted middle segment of that nesting.

## APIs

- No new public API, method, type, macro, trait, or module is declared in this chunk.
- The only callable symbol referenced here is `__nat_succ`, a top-level helper defined earlier as `fn __nat_succ(x: u64) -> u64 { x.checked_add(1).unwrap() }`.
- The enclosing API is `Program::CertiCoq_Benchmarks_lib_Binom_main(&'a self) -> CertiCoq_Benchmarks_lib_Binom_key<'a>`, which begins before this chunk. The nested successor expression is passed as the `n: u64` argument to `Program::CertiCoq_Benchmarks_lib_Binom_make_list`.

## Control Flow

Chunk-local control flow is purely expression nesting. Each line opens one more `__nat_succ` call, so evaluation will eventually proceed from the innermost `0` outward, applying `checked_add(1).unwrap()` once per successor layer.

The visible enclosing call chain is:

```text
CertiCoq_Benchmarks_lib_Binom_main
  -> CertiCoq_Benchmarks_lib_Binom_insert_list
     -> CertiCoq_Benchmarks_lib_Binom_make_list
        -> deeply nested __nat_succ(...__nat_succ(0)...)
```

This chunk starts after many already-open `__nat_succ(` calls and ends while the same nested literal is still opening. No branch, loop syntax, match arm, closure, or allocation site is present inside lines 1563-1729.

## State

- This chunk mutates no state directly and allocates no data directly.
- Its semantic contribution is numeric: it adds 167 successor layers to the generated Peano literal being used as `make_list`'s length/count input.
- The nesting depth and indentation are part of the parser stress surface. Lines in this range grow from 1,398 leading spaces at line 1563 to 1,730 leading spaces at line 1729, with line length increasing by two characters per line.
- Runtime state affected by the completed expression is indirect: once the whole literal is evaluated, `make_list` uses the resulting `u64` to produce a list, which `insert_list` later inserts into a binomial priority queue.

## Dependencies

- Depends on the earlier definition of `__nat_succ`, including its `u64` input/output type and checked-add overflow behavior.
- Depends on the start of `CertiCoq_Benchmarks_lib_Binom_main` before line 1563, where the `let a = self.CertiCoq_Benchmarks_lib_Binom_insert_list(self.CertiCoq_Benchmarks_lib_Binom_make_list(...` expression begins.
- Depends on later lines after 1729 to complete the nested call expression, provide the innermost `0`, close all parentheses, and supply the remaining `make_list`, `insert_list`, merge, and delete-max logic.
- The file-level test depends on Rust parser/typechecker handling extremely deep nesting and very long lines; the top comments mark it as `//@ build-pass`, `ignore-tidy-filelength`, and `ignore-tidy-linelength`.

## Risks

- Parser and formatter stress is intentional. Any tool that assumes modest line length, modest indentation, or shallow expression depth may become slow, overflow internal recursion, or produce unreadable output on this source.
- The expression is split across chunk boundaries. Editing, deleting, or rewrapping any line in this range could unbalance thousands of parentheses even though each local line looks identical.
- `__nat_succ` uses `checked_add(1).unwrap()`. The full literal appears far below `u64::MAX`, but overflow behavior is still part of the generated code contract.
- The generated code is semantically simple but structurally extreme. Automated refactors that collapse the literal to an integer constant would likely defeat the UI test's purpose, which is to ensure the compiler survives the pathological Peano representation.
- Because this chunk contains only opening calls, syntax validity cannot be validated from the chunk alone; validity depends on later closure of the expression.

## Unresolved Cross-Chunk References

- The exact starting depth and outer syntactic context are in earlier chunks. This chunk begins in the middle of the first large `__nat_succ` nest inside `CertiCoq_Benchmarks_lib_Binom_main`.
- The innermost base value `0` and the closing parentheses for this numeric literal occur after line 1729.
- The resulting numeric value is consumed by `CertiCoq_Benchmarks_lib_Binom_make_list`, whose definition is earlier in the file and not part of this chunk.
- The constructed list is subsequently passed through `CertiCoq_Benchmarks_lib_Binom_insert_list`, merged with another queue, and inspected by `CertiCoq_Benchmarks_lib_Binom_delete_max`; those behaviors are outside this line range.
- The test entrypoint `main` and `CertiCoq_Benchmarks_tests_binom` occur near the end of the file, outside this chunk.


### chunk_50389b49e556_0004 lines 1730-1869

# Chunk Research: chunk_50389b49e556_0004

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 1730-1869

## Scope

This chunk is a middle slice of the generated Rust parser stress test `survive-peano-lesson-queue.rs`. It sits inside `Program::CertiCoq_Benchmarks_lib_Binom_main`, specifically inside the first argument to `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)`.

The visible content is data-like expression syntax rather than standalone API code: every line in this range is another nested call to `__nat_succ(`. Lines 1730-1869 correspond to successor calls 863 through 1002 in a 4001-call Peano-style natural-number literal that starts at line 868 and closes at line 4877 with base value `0`.

## APIs And Symbols

- No new functions, methods, types, traits, macros, modules, constants, or imports are declared in this chunk.
- The only symbol referenced directly in the requested range is `__nat_succ`, a file-local helper defined near the top of the file as `fn __nat_succ(x: u64) -> u64 { x.checked_add(1).unwrap() }`.
- The enclosing API is `fn CertiCoq_Benchmarks_lib_Binom_main(&'a self) -> CertiCoq_Benchmarks_lib_Binom_key<'a>`, which builds two binomial priority queues, merges them, deletes the maximum element, and returns the extracted key or `0`.
- The expression being continued is the `n` argument to `CertiCoq_Benchmarks_lib_Binom_make_list(n, l)`. That helper recursively builds a list of `u64` values from the Peano-like numeric input and an initial list tail.

## Control Flow

There is no local branching, matching, looping, closure creation, allocation, or function body boundary in this line range. Control flow is inherited entirely from the enclosing expression evaluation:

1. `CertiCoq_Benchmarks_lib_Binom_main` evaluates a deeply nested expression shaped like `__nat_succ(__nat_succ(...0...))`.
2. This chunk contributes 140 nested successor calls in the middle of that expression.
3. After the full expression closes in a later chunk, the resulting `u64` value is passed as `n` to `CertiCoq_Benchmarks_lib_Binom_make_list`.
4. `make_list` uses `__nat_elim!` and recursive calls to build a Coq-style linked list, then `insert_list` inserts the generated values into a binomial queue.

Because Rust function arguments are evaluated before the callee runs, none of the `make_list`, `insert_list`, `merge`, or `delete_max` control flow can occur until all successor calls from this and surrounding chunks have finished evaluating.

## State And Data Effects

- The chunk itself creates no persistent state and performs no heap allocation.
- Each visible line represents a runtime call to `__nat_succ`, so the state effect is arithmetic transformation of an intermediate `u64` value by checked addition.
- The complete enclosing literal computes `4001` from `0`; this chunk contributes the segment that moves the nesting depth from successor 862 to successor 1002 when counted from the outer start at line 868.
- `__nat_succ` uses `checked_add(1).unwrap()`, so overflow would panic. In this generated test the total literal value is small enough for `u64`, making overflow impossible unless surrounding generated code is changed drastically.
- Allocation and leaked lifetime state enter only after this expression is supplied to `CertiCoq_Benchmarks_lib_Binom_make_list`, which uses `self.alloc(...)` to leak boxed list nodes.

## Dependencies

- Depends directly on the helper `__nat_succ` defined earlier in the file.
- Depends syntactically on preceding chunk content for the opening of `CertiCoq_Benchmarks_lib_Binom_main`, the `let a =` binding, the calls to `insert_list` and `make_list`, and the first 862 visible successor calls.
- Depends syntactically on following chunk content for the remaining successor calls, the terminal `0`, the closing parentheses, the initial list argument, and the rest of `CertiCoq_Benchmarks_lib_Binom_main`.
- The enclosing computation later depends on `Coq_Init_Datatypes_list`, `CertiCoq_Benchmarks_lib_Binom_priqueue`, `CertiCoq_Benchmarks_lib_Binom_make_list`, `CertiCoq_Benchmarks_lib_Binom_insert_list`, `CertiCoq_Benchmarks_lib_Binom_empty`, `CertiCoq_Benchmarks_lib_Binom_merge`, and `CertiCoq_Benchmarks_lib_Binom_delete_max`, but none of those are referenced by name in this slice.
- The file is a `//@ build-pass` UI test with `ignore-tidy-filelength` and `ignore-tidy-linelength`; its dependency of interest is the Rust parser/compiler's ability to survive very large generated expressions.

## Risks And Invariants

- This range is not independently parseable Rust. Any tool that analyzes chunks in isolation must carry enclosing-expression context from earlier and later chunks.
- The primary invariant is syntactic nesting: every `__nat_succ(` introduced here must be balanced by a corresponding close parenthesis later in the oversized expression. Removing or adding one call shifts the computed natural number and can also break parser balance.
- The test's purpose is to keep a pathological generated Peano expression in the parser test suite. Simplifying this region to a numeric literal, loop, iterator, or helper call would likely defeat the regression coverage even if the binomial-queue result stayed equivalent.
- Formatting is intentionally extreme. Line length and indentation are part of the generated stress shape; normal tidy or formatter rewrites could erase the oversized parse workload.
- Although the arithmetic value is safe for `u64`, evaluation creates thousands of nested function calls in source form. The relevant risk is compiler parser/lowering robustness, not business logic correctness in this chunk.

## Unresolved Cross-Chunk References

- The beginning of `CertiCoq_Benchmarks_lib_Binom_main` and the first 862 successor calls are outside this chunk, so this slice cannot identify the full call expression without preceding context.
- The terminal `0`, the closing parentheses for all successor calls, the list tail argument, and the subsequent queue operations are outside this chunk.
- The exact merged-file explanation should connect this successor literal to the later `let b`, `let c`, and `delete_max` flow near the end of `CertiCoq_Benchmarks_lib_Binom_main`.
- Any validation of balanced delimiters, final computed value, or parser regression intent must account for the full oversized expression across all chunks, not this range alone.


### chunk_ddf6f076f744_0005 lines 1870-1992

# Chunk Research: chunk_ddf6f076f744_0005

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 1870-1992

## Scope

This chunk is a middle slice of a generated Rust parser stress test. Every line in the requested range is a single nested call opener:

```rust
__nat_succ(
```

The chunk contains 123 consecutive `__nat_succ(` lines and no closing parentheses, arguments, declarations, macros, matches, blocks, or semicolon-terminated statements. It is part of the enormous Peano-style numeric literal used inside `Program::CertiCoq_Benchmarks_lib_Binom_main`.

## APIs

No APIs are declared in this chunk. The only API referenced is the helper function `__nat_succ`, defined earlier in the file as a `u64 -> u64` successor wrapper around checked addition.

The visible call shape implies this chunk contributes to one deeply nested expression of the form:

```rust
__nat_succ(__nat_succ(...))
```

Because the range contains only call openers, the callee's concrete argument and final expression value are outside this chunk.

## Control Flow

There is no independent local control flow. The parser sees a continuation of one expression, with each line increasing the parenthesis nesting depth by one. Runtime control flow, after parsing and type checking, would be linear evaluation through nested `__nat_succ` calls, but this chunk alone does not reach a call argument or any call return boundary.

The enclosing context starts before this chunk in `CertiCoq_Benchmarks_lib_Binom_main`, where `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)` is called as part of constructing a binomial-queue benchmark input. The expression continues after line 1992 with more `__nat_succ(` openers.

## State

This chunk introduces no bindings and mutates no state. Its only state effect is structural: it adds 123 pending function-call frames to the surrounding expression. At runtime, each frame would depend on the result of the innermost expression and pass that result to `__nat_succ`.

The line lengths increase steadily from 2023 characters at line 1870 to 2267 characters at line 1992, reflecting generated indentation for the growing nesting depth.

## Dependencies

Visible dependencies are:

- `__nat_succ`, defined earlier in the same file.
- The surrounding `Program::CertiCoq_Benchmarks_lib_Binom_main` method, which owns the containing expression.
- The larger generated binomial-queue benchmark path that later consumes the completed natural number through `CertiCoq_Benchmarks_lib_Binom_make_list`, `insert_list`, `merge`, and `delete_max`.

This chunk has no external crate dependency of its own. The file-level code uses standard-library facilities elsewhere, but none are referenced directly in lines 1870-1992.

## Risks

The main risk is parser and compiler resource pressure. This range intentionally contributes a large amount of unclosed nesting and very long physical lines, matching the file's purpose as a build-pass regression/stress test for generated Peano-style code.

Local semantic risk is low because the pattern is mechanically repetitive and contains no branching or names other than `__nat_succ`. Whole-expression risk remains tied to `__nat_succ` using checked arithmetic: if the total Peano count exceeds `u64::MAX`, the program would panic during evaluation. That cannot be determined from this chunk alone.

Formatting and tooling risk is higher than ordinary Rust source: line lengths exceed 2,000 characters in this range, and the full expression spans thousands of lines. Tools that assume modest nesting depth or line length may be slow or memory-intensive.

## Unresolved Cross-Chunk References

- The start of the enclosing expression is before this chunk, including the `CertiCoq_Benchmarks_lib_Binom_main` method and the outer `make_list` call.
- The innermost argument to these `__nat_succ` calls is after this chunk, so the actual base natural value is not visible here.
- The closing parentheses and completion of the `make_list` argument occur after this chunk.
- The runtime use of the generated list and queue result is outside this chunk, later in `CertiCoq_Benchmarks_lib_Binom_main`.


### chunk_8c886aa153fd_0006 lines 1993-2103

# Chunk Research: chunk_8c886aa153fd_0006

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 1993-2103

## Scope

This chunk is an interior slice of `Program::CertiCoq_Benchmarks_lib_Binom_main`, which starts at line 864. The visible lines are not a standalone Rust item; every line in the requested range is one nested call of the form `__nat_succ(` within the first `CertiCoq_Benchmarks_lib_Binom_make_list(...)` argument used to build `let a`.

The chunk contributes 111 consecutive successor wrappers. Lines before the chunk open the same numeric expression, and lines after the chunk continue it. Counting surrounding context shows the first `make_list` length literal is represented by 2000 nested `__nat_succ` calls around `0`; this chunk covers calls 1126 through 1236 of that literal.

## APIs And Data Surfaces

- `__nat_succ(x: u64) -> u64` is the only directly visible API call in this range. It increments its input with `checked_add(1).unwrap()`.
- The `__nat_succ` chain is an argument to `CertiCoq_Benchmarks_lib_Binom_make_list(n, l)`, visible from the surrounding function body. That API recursively constructs a `Coq_Init_Datatypes_list<'a, u64>` containing generated numeric values.
- The result of `make_list` flows into `CertiCoq_Benchmarks_lib_Binom_insert_list(...)`, which inserts the list into a binomial priority queue starting from `CertiCoq_Benchmarks_lib_Binom_empty()`.
- No new public type, trait, macro definition, enum variant, closure, allocation API, or module boundary is introduced inside this exact line range.

## Control Flow

The chunk itself has no branching, pattern matching, loops, or early returns. It is purely expression nesting:

- Each line opens one additional `__nat_succ(` call.
- Evaluation is innermost-first once the full expression closes later in the file.
- The control-flow effect is deferred until the complete literal is passed to `make_list`; then `make_list` uses `__nat_elim!` recursion to construct the list.
- Any runtime panic from this segment would only be possible through `__nat_succ` overflow, but the surrounding literal is far below `u64::MAX`.

## State And Allocation

This slice does not mutate program state and does not allocate directly. It contributes to a temporary `u64` expression used while binding `let a` in `CertiCoq_Benchmarks_lib_Binom_main`.

State changes associated with the completed expression occur outside the chunk:

- `make_list` allocates list nodes through `Program::alloc`.
- `insert_list` builds a binomial queue by repeatedly calling `insert`, `carry`, and tree allocation helpers.
- The resulting queue is stored in local variable `a`, later merged with `b` and consumed by `delete_max`.

## Dependencies

Direct dependency visible in this chunk:

- `__nat_succ`, defined near the top of the file.

Cross-context dependencies required to interpret this chunk:

- `CertiCoq_Benchmarks_lib_Binom_main`, which owns the surrounding expression.
- `CertiCoq_Benchmarks_lib_Binom_make_list`, which interprets the completed Peano-style number as a list length/control value.
- `CertiCoq_Benchmarks_lib_Binom_insert_list` and `CertiCoq_Benchmarks_lib_Binom_empty`, which receive the list and initial queue in the surrounding call.
- `Coq_Init_Datatypes_list`, `CertiCoq_Benchmarks_lib_Binom_tree`, and `CertiCoq_Benchmarks_lib_Binom_priqueue`, which define the generated list and queue structures used after the numeric expression completes.

## Risks

- Parser and formatter stress: the requested lines sit inside a thousands-deep parenthesized call chain with line lengths around 2269 to 2489 characters. This is intentional for the `//@ build-pass` parser stress test and should not be normalized casually.
- Chunk boundary risk: this range begins and ends in the middle of a single expression. Any analysis, rewrite, or extraction that treats it as complete Rust syntax will be wrong.
- Stack and recursion risk is primarily outside the chunk: the completed value drives recursive list construction and queue insertion. This slice contributes 111 to that recursion-driving constant but does not itself recurse at the Rust call stack level until the full expression is evaluated.
- Overflow risk is structurally present because `__nat_succ` unwraps `checked_add`, but the surrounding constant is approximately 2000 and therefore not practically near overflow.

## Unresolved Cross-Chunk References

- The start of the first `make_list` call and the first 1125 `__nat_succ` wrappers are before this chunk.
- The remaining 764 `__nat_succ` wrappers, the base `0`, and all closing parentheses for this first numeric literal are after this chunk.
- The construction of `let b`, the merge into `let c`, and the final `delete_max` match are outside the requested range and determine the observable return value of `CertiCoq_Benchmarks_lib_Binom_main`.
- Any per-file conclusion about why two large queues are built and merged requires adjacent chunks covering the rest of `CertiCoq_Benchmarks_lib_Binom_main`.


### chunk_d8cb10c2554d_0007 lines 2104-2205

# Chunk Research: chunk_d8cb10c2554d_0007

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 2104-2205

## Scope

This chunk is a middle slice of the giant Peano-style numeric literal inside `Program::CertiCoq_Benchmarks_lib_Binom_main`. Every visible line is an indented `__nat_succ(` call. The range does not include the start of the enclosing expression, the base `0`, any closing parentheses, or any statement boundary.

In the surrounding function, this constructor chain is the first argument to `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)`, which is then passed to `self.CertiCoq_Benchmarks_lib_Binom_insert_list(...)` to build the local queue `a`. Based on the wider expression, this range corresponds to successor calls 1237 through 1338 of the first large Peano literal that begins at line 868 and closes after the base case at line 2868.

## APIs And Data Referenced

- `__nat_succ(x: u64) -> u64`: the only visible API call in the chunk. It computes `x.checked_add(1).unwrap()`.
- `Program::CertiCoq_Benchmarks_lib_Binom_main`: the enclosing method, outside the chunk boundaries, returns `CertiCoq_Benchmarks_lib_Binom_key<'a>` and orchestrates generated binomial-queue benchmark setup.
- `Program::CertiCoq_Benchmarks_lib_Binom_make_list`: receives the fully evaluated Peano literal as its `n: u64` argument and builds a generated list.
- `Program::CertiCoq_Benchmarks_lib_Binom_insert_list`: consumes that generated list and inserts its values into a binomial priority queue.

The chunk defines no new functions, types, macros, constants, or standalone data objects. Its API significance is syntactic and expression-level: it contributes a deeply nested call chain to a numeric argument.

## Control Flow

There is no branch, loop, match, macro invocation, or complete function call sequence local to this range. Runtime evaluation, once the full expression is parsed and typechecked, proceeds from the innermost base `0` outside this chunk outward through each `__nat_succ` call. Each visible line adds one pending call frame in that outward evaluation.

The effective surrounding flow is:

1. `CertiCoq_Benchmarks_lib_Binom_main` begins constructing `let a = ...`.
2. `CertiCoq_Benchmarks_lib_Binom_make_list` is called with a deeply nested Peano literal.
3. This chunk contributes 102 consecutive `__nat_succ(` layers to that literal.
4. After the literal closes outside the chunk, `make_list` receives the resulting `u64`, builds a list using `alloc`, and `insert_list` folds it into a queue.

## State And Data Effects

The lines in this chunk do not mutate program state directly. They only add nested arithmetic calls to an expression. When evaluated as part of the complete program, each `__nat_succ` call produces a new `u64` value one greater than its argument.

The visible calls depend on the later base expression and closing parentheses to determine their actual input. In full context, the first large literal appears to be `2000`, and this chunk is an interior segment of that computation. The chunk by itself is not a syntactically complete Rust expression.

The broader state effects occur after this chunk's expression is evaluated: `make_list` allocates leaked cons cells through `Program::alloc`, and `insert_list` builds queue state through binomial-queue insertion helpers. Those mutations and allocations are outside the requested range.

## Dependencies

- Earlier file header attributes mark this as a `//@ build-pass` parser test and explicitly ignore tidy file length and line length.
- `__nat_succ` is defined near the top of the file and depends on `u64::checked_add` plus `Option::unwrap`.
- The enclosing generated benchmark depends on `Coq_Init_Datatypes_list`, `CertiCoq_Benchmarks_lib_Binom_priqueue`, `CertiCoq_Benchmarks_lib_Binom_key`, `Program::alloc`, and the binomial-queue helper methods defined earlier in the file.
- The chunk depends structurally on preceding `__nat_succ(` lines, especially the start of the first `make_list` argument at line 868.
- It also depends structurally on later lines that supply the base `0`, close the nested calls, and provide the remaining arguments to `make_list` and `insert_list`.

## Risks And Invariants

- Parser stress is the main purpose. This fragment intentionally creates extreme expression nesting and indentation, so parser, AST lowering, pretty-printing, and diagnostics must handle it without stack overflow or pathological behavior.
- The chunk is not independently parseable. Any analysis or transformation that operates per chunk must preserve the fact that these are unmatched opening calls whose matching argument and delimiters are later.
- Removing, adding, or reordering any visible `__nat_succ(` line changes the numeric literal passed to `make_list`, which changes list size and downstream queue contents.
- Although `__nat_succ` can panic on `u64` overflow, the full surrounding literal is far below the overflow boundary. The practical risk here is parser/resource handling, not arithmetic overflow.
- The enormous indentation and line widths are intentional. Formatting tools, line-wrapping, or generated-code cleanup could change the stress characteristics of this UI test even if semantic behavior remains similar.
- Because all visible lines are identical after trimming indentation, off-by-one errors are easy when counting or splitting chunks.

## Unresolved Cross-Chunk References

- The opening of `CertiCoq_Benchmarks_lib_Binom_main`, `let a`, `insert_list`, `make_list`, and the first 1236 visible successor calls are before line 2104.
- The remaining successor calls, the base `0`, and all closing parentheses for this Peano literal are after line 2205.
- The later arguments to `make_list`, including allocation of `Coq_Init_Datatypes_list::nil(PhantomData)`, are outside this chunk.
- The subsequent construction of queue `b`, merge into `c`, deletion of the maximum element, and final result selection are outside this chunk.
- The exact benchmark expectation is not stated locally; this source is a build-pass parser survival test, so correctness is primarily inferred from successful compilation of the complete file.


### chunk_0e87b6d24098_0008 lines 2206-2299

# Chunk Research: chunk_0e87b6d24098_0008

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`  
Line range: 2206-2299

## Scope and Shape

This chunk is a generated Rust parser stress-test slice inside `Program::CertiCoq_Benchmarks_lib_Binom_main`. It contains no standalone item declarations, blocks, branches, bindings, or closing delimiters. Every visible line is another nested call of the form `__nat_succ(`, continuing a very large Peano-style natural number literal.

The range covers 94 consecutive successor-call openings. The leading indentation increases by two spaces per line, from 2684 spaces on line 2206 to 2870 spaces on line 2299, matching the monotonically deepening call nesting around it. Within the enclosing `CertiCoq_Benchmarks_lib_Binom_main` expression, these lines are part of the first argument to `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)`, which in turn feeds `self.CertiCoq_Benchmarks_lib_Binom_insert_list(...)` for local variable `a`.

## API Surface

The only API symbol directly invoked in this chunk is:

- `__nat_succ(x: u64) -> u64`: defined earlier in the file as `x.checked_add(1).unwrap()`.

This chunk does not define new public or private APIs. Its API relevance is call-site pressure: it contributes 94 nested invocations to a much larger generated call tree that depends on `__nat_succ` accepting and returning `u64`.

## Control Flow

There is no local branching or loop syntax in the visible range. Runtime control is purely expression evaluation:

- Evaluation eventually reaches the innermost base `0` outside this chunk.
- Each nested `__nat_succ` call then returns after its child expression has evaluated.
- Because this chunk contains only opening calls, it cannot be evaluated independently; it is structurally completed by later chunks containing the base literal and closing parentheses.

The broader enclosing flow, visible outside this range, creates a list via `CertiCoq_Benchmarks_lib_Binom_make_list`, inserts it into an empty binomial priority queue, later merges with a second generated queue, and deletes the maximum. This chunk only contributes part of the numeric size argument for the first list.

## State Model

No mutable state, heap allocation, or local binding is introduced in this range. The effective state contribution is numeric:

- Each line adds one pending `checked_add(1).unwrap()` computation through `__nat_succ`.
- The chunk therefore increases the eventual first `make_list` length by 94 relative to the expression immediately before line 2206.
- The nested expression is still inside local `a` construction; local variables `b` and `c` occur later and are not visible in this chunk.

The helper `__nat_succ` can panic on `u64` overflow, but the generated literal size in the surrounding test is far below `u64::MAX`; the practical purpose is parser and compiler survival under extreme nesting and line length, not arithmetic boundary behavior.

## Dependencies and Integration

This chunk depends on earlier file context for all semantic meaning:

- `__nat_succ` is defined near the top of the file and supplies the successor operation used here.
- `Program::CertiCoq_Benchmarks_lib_Binom_main` begins before this chunk and owns the enclosing expression.
- `CertiCoq_Benchmarks_lib_Binom_make_list` consumes the eventual `u64` value produced by the complete nested successor expression.
- `CertiCoq_Benchmarks_lib_Binom_insert_list` and `CertiCoq_Benchmarks_lib_Binom_empty` use the generated list to build priority queue `a`.

The file-level test directives mark this as a `build-pass` parser/compiler regression test with ignored tidy file length and line length. This chunk is one of the mechanically generated regions that makes those ignores necessary.

## Risks and Edge Cases

- Chunk-boundary incompleteness is the main risk: lines 2206-2299 are only opening delimiters. Any analysis that treats the slice as a complete Rust expression would be incorrect.
- Parser stress is intentional. The huge indentation, deeply nested calls, and very long eventual closing-parenthesis line are the behavior under test.
- Manual edits are risky because removing, adding, or reordering one `__nat_succ(` changes both delimiter balance and the numeric input to `make_list`.
- Formatting tools may be unable or unwilling to preserve this generated shape. The source explicitly disables tidy line-length/file-length expectations, and automated reformatting could destroy the stress-test characteristics.
- Runtime stack depth may be relevant if this expression were executed in an environment with aggressive non-optimized call behavior, but the test's primary contract is successful compilation/building.

## Unresolved Cross-Chunk References

- Previous chunks contain the start of `CertiCoq_Benchmarks_lib_Binom_main`, the `let a =` binding, the calls to `insert_list` and `make_list`, and the earlier `__nat_succ(` openings for this same numeric expression.
- The immediately preceding line 2205 is another `__nat_succ(` at the next shallower nesting level; this chunk continues that uninterrupted sequence.
- The immediately following line 2300 is another `__nat_succ(` at the next deeper nesting level; the expression continues well beyond this chunk before reaching the base `0` and closing delimiters.
- Later chunks close the first `make_list` call, allocate the empty list tail, build `a`, build a second queue `b`, merge both queues into `c`, and call `CertiCoq_Benchmarks_lib_Binom_delete_max`.


### chunk_a02fbe21b8e3_0009 lines 2300-2388

# Chunk Research: chunk_a02fbe21b8e3_0009

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`  
Line range: 2300-2388

## Scope

This chunk is a middle slice of the generated Rust test `survive-peano-lesson-queue.rs`. It sits inside `Program::CertiCoq_Benchmarks_lib_Binom_main`, specifically inside the first argument to:

`self.CertiCoq_Benchmarks_lib_Binom_make_list(<deep Peano number>, nil)`

The visible lines are 89 consecutive nested calls to `__nat_succ(`. They are not a complete Rust expression by themselves: the expression starts before line 2300 and continues after line 2388.

## APIs

The only API directly invoked in this chunk is:

- `__nat_succ(x: u64) -> u64`, defined near the top of the file. It computes `x.checked_add(1).unwrap()`.

The chunk is nested under these enclosing APIs from surrounding code:

- `Program::CertiCoq_Benchmarks_lib_Binom_main(&self) -> CertiCoq_Benchmarks_lib_Binom_key`, which builds two binomial priority queues, merges them, deletes the max, and returns the selected key or `0`.
- `Program::CertiCoq_Benchmarks_lib_Binom_make_list(&self, n: u64, l: &Coq_Init_Datatypes_list<u64>)`, which consumes the Peano-sized `u64` value created by the surrounding `__nat_succ` chain.
- `Program::CertiCoq_Benchmarks_lib_Binom_insert_list` and `Program::CertiCoq_Benchmarks_lib_Binom_empty`, which receive the list built from this giant numeric literal once the enclosing expression closes.

## Control Flow

There is no branching, matching, looping, allocation, or method dispatch in the visible lines. Control flow is purely expression evaluation through nested unary function calls.

At runtime, Rust evaluates the full nested expression from the innermost base `0` visible much later in the source, then returns outward through each `__nat_succ` frame. This chunk contributes 89 successive increments to that larger value. Because the slice starts and ends in the middle of the nest, control enters this chunk from a successor opened in a previous chunk and exits into successors opened in a later chunk.

## State

The visible code introduces no local bindings and mutates no state. Its state effect is value accumulation: each line wraps the not-yet-visible inner expression in one additional `checked_add(1).unwrap()` call.

The enclosing `main` method eventually stores the completed queue in local `a`, then builds another queue `b`, merges them into `c`, and deletes the maximum. This chunk only contributes to the numeric size argument used to generate the input list for `a`.

## Dependencies

This chunk depends on:

- The earlier definition of `__nat_succ`.
- The surrounding open expression beginning in `CertiCoq_Benchmarks_lib_Binom_main` around line 864.
- Later chunks that provide the innermost base value and closing parentheses for the giant `__nat_succ` chain.
- The Coq/CertiCoq-generated binomial queue support functions in the same `impl Program` block.
- The file-level test annotations `//@ build-pass`, `ignore-tidy-filelength`, and `ignore-tidy-linelength`, because this generated test intentionally contains enormous line counts, indentation depth, and expression nesting.

## Risks And Edge Cases

- Parser and AST-depth stress is the point of the test. This chunk alone reaches line lengths around 2,883 to 3,059 characters and indentation around 2,872 to 3,048 spaces.
- `__nat_succ` uses `checked_add(1).unwrap()`, so the full generated number would panic on `u64` overflow. The visible file appears to build a value in the low thousands, so overflow is not the intended risk here.
- Any formatter, tidy pass, or generated-code cleanup that rewrites or collapses these lines could change the parser stress profile this test is meant to preserve.
- The chunk boundary is syntactically unsafe in isolation: extracting only these lines would leave unmatched `__nat_succ(` calls.
- Compile-time behavior is more important than algorithmic clarity here. Replacing the nested Peano chain with a numeric literal would likely preserve runtime value but remove the regression coverage for deeply nested parser input.

## Unresolved Cross-Chunk References

- The previous chunk determines how many `__nat_succ` calls have already wrapped the value before line 2300.
- The next chunk continues the same constructor chain and is required to know the complete numeric argument passed to `make_list`.
- The innermost base `0` and closing parentheses appear much later in `CertiCoq_Benchmarks_lib_Binom_main`, outside this requested range.
- The report for the enclosing function should merge this fragment with adjacent chunks to describe the full construction of queues `a` and `b`, the `merge`, and the final `delete_max` result path.


### chunk_46505bb53305_0010 lines 2389-2472

# Chunk Research: chunk_46505bb53305_0010

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 2389-2472

## Visible Scope

This chunk is a continuation of a generated Rust parser stress test expression. Every visible source line is a deeply indented call head of the form `__nat_succ(`, with no local closings, literals, declarations, branches, or bindings in the requested range. The line lengths grow from roughly 3061 characters at line 2389 to roughly 3227 characters at line 2472 because each nested call adds another indentation level.

The surrounding visible context shows this range belongs to `Program::CertiCoq_Benchmarks_lib_Binom_main`, inside the first `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)` argument used to build a list before inserting it into an empty binomial priority queue. This chunk contributes 84 additional nested successor applications to that Peano-style numeric literal.

## APIs And Symbols

- `__nat_succ(x: u64) -> u64` is the only API invoked directly in this chunk. Earlier in the file it is defined as a checked increment via `x.checked_add(1).unwrap()`.
- No new public APIs, methods, types, traits, macros, imports, or modules are declared in this range.
- The chunk is syntactically dependent on the enclosing call chain that starts before line 2389 and on the eventual base expression and closing delimiters after line 2472.

## Control Flow

There is no independent control flow in this slice. The visible code is an expression spine: evaluating it would call `__nat_succ` once per visible line after evaluating the nested argument that appears in later chunks. Runtime evaluation proceeds from the innermost base value outward, so these visible calls execute only after the later base literal and later nested successors have produced a `u64`.

Parser control flow is the main concern: this range forces the Rust parser to survive an extremely deep, line-broken parenthesized call expression without stack overflow or unacceptable parser behavior.

## State And Data

- The visible expression carries no mutable state and introduces no locals.
- Data state is implicit in the accumulated `u64` value formed by repeated successor calls.
- Because `__nat_succ` uses checked addition, the full expression can panic at runtime if the total successor depth exceeds `u64::MAX`; this chunk alone adds only 84 increments and cannot determine total runtime safety without the surrounding chunks.

## Dependencies

- Depends on the earlier definition of `__nat_succ`.
- Depends on the enclosing `Program::CertiCoq_Benchmarks_lib_Binom_main` expression and the binomial queue helper calls around it.
- Depends on Rust parser handling of very long lines and extreme parenthesis nesting. The file-level comments mark this as a `//@ build-pass` UI test with tidy length ignores, so successful compilation/parsing is the intended behavior under test.

## Risks

- Deep nesting may expose parser recursion, stack usage, delimiter matching, or pretty-print/diagnostic performance issues.
- The huge indentation and long physical lines make tooling fragile: formatters, linters, diff viewers, and chunk readers may truncate or become slow even though the Rust syntax is simple.
- Any edit that removes or adds a parenthesis outside this chunk could invalidate all visible call heads. This slice cannot be syntax-validated independently.
- Runtime behavior is secondary for this parser test, but the checked arithmetic in `__nat_succ` means full-expression size still matters if the generated program is executed.

## Unresolved Cross-Chunk References

- The start of the nested expression occurs before line 2389, including the exact outer call stack and the original `make_list` invocation.
- The base literal, closing delimiters, and final argument list continuation occur after line 2472.
- The total Peano value represented by the first `make_list` argument requires counting the full nested chain across adjacent chunks.
- The relationship between this first generated list, the later `let b` list, and the final `merge`/`delete_max` result is visible only in surrounding chunks of `CertiCoq_Benchmarks_lib_Binom_main`.


### chunk_df1dfe24cda5_0011 lines 2473-2552

# Chunk Research: chunk_df1dfe24cda5_0011

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 2473-2552

## Scope

This chunk is a narrow continuation slice inside `CertiCoq_Benchmarks_lib_Binom_main`, which starts at line 864. The visible lines are not a complete Rust statement or expression by themselves. They are 80 consecutive nested calls to the helper function `__nat_succ`, each opening one additional parenthesis and closing none inside this range.

The surrounding function constructs two binomial priority queues from generated Peano-style natural numbers, merges them, then deletes the maximum. This chunk belongs to the first large natural-number argument passed to `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)`, which is then passed to `self.CertiCoq_Benchmarks_lib_Binom_insert_list(...)` to build local variable `a`.

## APIs

- No new API, type, trait, macro, or module item is defined in lines 2473-2552.
- The only API invoked in this chunk is `__nat_succ(x: u64) -> u64`, defined near the top of the file. It returns `x + 1`.
- The chunk is part of the call chain for `Program::CertiCoq_Benchmarks_lib_Binom_main(&self) -> CertiCoq_Benchmarks_lib_Binom_key<'a>`.
- The larger surrounding expression also depends on `CertiCoq_Benchmarks_lib_Binom_make_list`, `CertiCoq_Benchmarks_lib_Binom_insert_list`, `CertiCoq_Benchmarks_lib_Binom_empty`, `CertiCoq_Benchmarks_lib_Binom_merge`, and `CertiCoq_Benchmarks_lib_Binom_delete_max`, but those calls are outside this exact line range.

## Control Flow

There is no branch, loop, match, allocation, or function definition local to the chunk. Runtime control flow is a straight nested evaluation of successor calls:

1. Evaluation starts from a base `0` outside this chunk, later in the same huge expression.
2. Each `__nat_succ(...)` layer adds one to the result of the inner expression.
3. The 80 visible lines therefore contribute 80 increments to the first generated input size for `make_list`.
4. Control then continues through additional nested successor layers and closing parentheses in later chunks before the resulting `u64` is available to `make_list`.

The chunk starts and ends mid-expression. A parser or source consumer that treats this range in isolation should expect an intentionally unbalanced parenthesis count: 80 opening parentheses and 0 closing parentheses are visible here.

## State

- The chunk introduces no local bindings and mutates no program state.
- It contributes only value state: the arithmetic value represented by the enclosing Peano-style numeral is increased by 80 relative to the inner expression.
- The nested call structure is ordinary eager Rust function-call evaluation. Each visible call returns a `u64`.
- There is no heap allocation in this exact slice. Allocation associated with the surrounding list/queue construction happens through `self.alloc(...)` outside this chunk.

## Dependencies

- `__nat_succ` is the direct dependency. It is defined earlier in the same source file and uses primitive `u64` addition.
- The whole expression depends on Rust parser support for very deep nested function-call expressions and very long leading indentation. This is the purpose signaled by the file name `survive-peano-lesson-queue.rs`.
- The surrounding generated program depends on `Program`'s arena-like allocation helpers and the generated Coq/CeriCoq list and binomial-queue data types, but none of those are referenced by name inside lines 2473-2552.
- Later expression closure depends on downstream chunks that provide the base `0`, the matching closing parentheses, the nil list argument, and the empty priority queue argument.

## Risks And Invariants

- The main invariant is structural: every visible `__nat_succ(` must be matched by a closing `)` later in the same generated literal. Removing, duplicating, or moving any line changes both parser nesting and the numeric value passed to `make_list`.
- The line range has a deliberately extreme indentation profile. Tools that normalize, wrap, trim, or reflow generated Rust may change line lengths and make diagnostics or chunk offsets harder to correlate.
- Because `__nat_succ` uses `u64` addition, sufficiently large generated numerals could overflow at runtime in debug builds or wrap in optimized builds. The surrounding literal appears intended as a parser stress case, but numeric overflow remains a semantic risk if the generated depth grows beyond `u64::MAX`.
- Deeply nested calls can stress parser recursion, pretty-printers, syntax highlighters, formatters, and diagnostic span handling. This file is specifically useful for finding stack or performance issues in tooling that assumes ordinary expression depth.
- The chunk is not independently compilable. Any analysis that reports unclosed delimiters for this range alone is observing the chunk boundary, not necessarily a bug in the full source file.

## Unresolved Cross-Chunk References

- The beginning of the first large numeral, including the outer call to `CertiCoq_Benchmarks_lib_Binom_make_list`, starts before this chunk around lines 866-868.
- The base `0` and the closing parentheses for the first large numeral appear after this chunk, ending before the `self.alloc(Coq_Init_Datatypes_list::nil(...))` argument around lines 2868-2871.
- The second large numeral used to build local variable `b` starts after the first queue construction, around lines 2873-2876, and is outside this chunk.
- The final behavior of `CertiCoq_Benchmarks_lib_Binom_main` depends on later calls to merge queues and delete the maximum around lines 4882-4898, outside this chunk.


### chunk_abd699b464f2_0012 lines 2553-2628

# Chunk Research: chunk_abd699b464f2_0012

Source: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 2553-2628

## Scope

This chunk is a continuation-only slice inside `Program::CertiCoq_Benchmarks_lib_Binom_main`. Every visible source line in the requested range is a deeply indented call to `__nat_succ(`. The chunk does not define a new item, close an expression, or introduce a local binding; it extends the first large Peano-style natural-number literal used as the `n` argument to `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)` while building the priority queue bound to `let a`.

The surrounding function begins before this chunk at line 864. The first `make_list` call begins at lines 866-868 and does not close until after this chunk. The visible lines therefore function as parser stress input: they add 76 more nested function-call frames to an already open expression.

## APIs And Visible Calls

The only directly visible API symbol is `__nat_succ`, a helper function defined earlier in the same file as `fn __nat_succ(x: u64) -> u64`. In this chunk it is used as a normal function call, not as a macro or trait method.

No public APIs, enums, structs, traits, impl blocks, macros, or closures are introduced in this line range. The relevant enclosing APIs and helpers are outside the chunk:

- `Program::CertiCoq_Benchmarks_lib_Binom_main` owns the containing expression.
- `Program::CertiCoq_Benchmarks_lib_Binom_make_list` receives the completed Peano numeral and constructs a list of keys.
- `Program::CertiCoq_Benchmarks_lib_Binom_insert_list` later consumes that generated list and a queue.
- `Program::CertiCoq_Benchmarks_lib_Binom_empty` supplies the empty queue argument after the nested numeral closes.

## Control Flow

There is no complete control-flow construct in the chunk. At runtime, if the enclosing expression is evaluated, each nested `__nat_succ` call depends on the value returned by the next inner call. The effective flow is a long call stack of additions by one, with the innermost base value and closing parentheses located after this chunk.

Within the larger `main` benchmark flow, this nested numeral participates in:

1. Computing a large `u64` count through repeated `__nat_succ` calls.
2. Passing that count to `CertiCoq_Benchmarks_lib_Binom_make_list`.
3. Inserting the resulting list into an initially empty binomial priority queue for local `a`.
4. Later merging `a` with a second generated queue and deleting the maximum element.

Only step 1 is directly represented here, and even that step is incomplete inside this chunk.

## State And Data

This chunk introduces no mutable state and no new binding. It contributes only syntactic nesting and eventual numeric value to the still-open `let a = ...` initializer.

The indentation grows by two spaces per line across the range, from a leading width of 3378 spaces at line 2553 to 3528 spaces at line 2628. That confirms the lines are all successive nested callees rather than sibling calls. Each line increases the depth of the open expression by one.

The eventual value is a `u64` natural number encoded in Peano style. The exact numeric value of the full literal cannot be determined from this chunk alone because the start of the literal precedes line 2553 and the base case plus closing call chain follow line 2628.

## Dependencies

Local dependencies visible from the chunk and its immediate context:

- `__nat_succ(x: u64) -> u64`, defined near the top of the file, supplies the repeated successor operation.
- The enclosing `impl<'a> Program` methods provide the benchmark heap/list operations around the literal.
- The Rust parser and test harness must handle extremely deep nested call expressions and very wide indentation.
- Earlier and later chunks must preserve the syntactic balance of the open calls; this range is not independently parseable.

The file is a Rust UI parser test derived from CertiCoq-style output for a binomial queue benchmark. The important dependency for this chunk is therefore not an external crate but compiler parser robustness against generated code with thousands of nested calls.

## Risks

- This chunk has no standalone syntax boundary. Removing, reordering, or adding a comma/parenthesis in adjacent chunks could break the entire `make_list` call even though the visible lines are individually uniform.
- The depth of nested `__nat_succ` calls is intentionally extreme. Parser recursion, pretty-printer assumptions, editor tooling, or diagnostic rendering can become expensive or stack-sensitive.
- Runtime evaluation of the enclosing expression may also require many nested function calls unless optimized; however, the file's primary purpose appears to be parser survival rather than algorithmic clarity.
- The repeated visual pattern makes accidental off-by-one edits hard to review manually. A single missing line changes the generated list length and therefore the benchmark input.
- The very long leading whitespace makes naive tooling output unwieldy and can obscure meaningful syntax changes in diffs.

## Unresolved Cross-Chunk References

- The beginning of the enclosing `CertiCoq_Benchmarks_lib_Binom_main` expression and the first part of this Peano numeral are before line 2553.
- The innermost base literal, closing parentheses, and remaining arguments to `CertiCoq_Benchmarks_lib_Binom_make_list` are after line 2628.
- The final value passed to `make_list` requires counting the complete `__nat_succ` chain across multiple chunks.
- The corresponding second generated queue, local `b`, appears later in the same function and may mirror or contrast with the first queue's input size.
- The expected parser-test behavior is established by file-level comments and UI test metadata outside this chunk.


### chunk_0aa6232a4599_0013 lines 2629-2701

# Chunk Research: chunk_0aa6232a4599_0013

Source: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 2629-2701

## Scope

This chunk is a contiguous middle slice of a very large generated Peano-style numeric literal inside `Program::CertiCoq_Benchmarks_lib_Binom_main`. Every line in the requested range is:

```rust
__nat_succ(
```

with progressively increasing indentation. The chunk contributes 73 nested successor calls and does not contain the base value, any closing delimiters, a statement boundary, or a function boundary.

Within the enclosing expression, the visible surrounding context shows this line range is part of the first `let a = self.CertiCoq_Benchmarks_lib_Binom_insert_list(...)` setup in `CertiCoq_Benchmarks_lib_Binom_main`. The full nested value begins at line 868 as the first argument to `self.CertiCoq_Benchmarks_lib_Binom_make_list(`, bottoms out at `0` on line 2868, and then closes the deeply nested call stack before passing a nil list and `self.CertiCoq_Benchmarks_lib_Binom_empty()` into `insert_list`.

## APIs and Symbols

- `__nat_succ(x: u64) -> u64`: the only API directly invoked by this chunk. It is defined earlier in the file and returns `x.checked_add(1).unwrap()`.
- `Program::CertiCoq_Benchmarks_lib_Binom_make_list(&self, n: u64, l: &Coq_Init_Datatypes_list<u64>) -> &Coq_Init_Datatypes_list<u64>`: the larger enclosing call receives the final value produced by the nested `__nat_succ` chain.
- `Program::CertiCoq_Benchmarks_lib_Binom_insert_list(...)`: the result of `make_list` is used as the list argument for queue insertion in the enclosing `let a` initializer.
- `Coq_Init_Datatypes_list::nil(PhantomData)`: appears after the nested Peano expression as the starting list passed to `make_list`.
- `Program::CertiCoq_Benchmarks_lib_Binom_empty()`: supplies the initial priority queue for `insert_list` after `make_list` returns.

No new functions, types, macros, traits, impls, or public APIs are declared in this chunk.

## Control Flow

This chunk has no branches, loops, pattern matches, early returns, or local bindings. Evaluation is purely expression-driven:

1. Control is already inside the nested first argument to `CertiCoq_Benchmarks_lib_Binom_make_list`.
2. Lines 2629-2701 add 73 more pending calls to `__nat_succ`.
3. The calls cannot execute until later chunks provide the innermost expression, which visible context shows is `0` on line 2868.
4. At runtime, after the base value is reached, the nested calls unwind outward, adding one for each `__nat_succ` wrapper.

Relative to the full first numeric expression in `CertiCoq_Benchmarks_lib_Binom_main`, this chunk covers successor wrappers 1762 through 1834 of a 2000-call chain. The outer 1761 wrappers are before this chunk, and the remaining 166 wrappers plus the base `0` are after it.

## State and Data

- The chunk mutates no program state directly.
- It allocates no heap values directly.
- It introduces no local variables and captures no closures.
- Its only data effect is numeric: it increases the eventual `u64` value by 73 when the full nested chain is evaluated.
- Because the chunk is embedded in a generated Peano numeral, the semantic value depends on the missing outer and inner parts of the same expression. Isolated, these lines are syntactically incomplete.

## Dependencies

Direct dependency:

- `__nat_succ`, including its overflow behavior through `checked_add(1).unwrap()`.

Contextual dependencies from the enclosing expression:

- The parser must preserve a very deep parenthesized call expression across thousands of lines.
- `CertiCoq_Benchmarks_lib_Binom_make_list` must accept the final `u64` count and a list reference.
- `Program::alloc` and list constructors used after the nested expression provide the list argument and storage used by the enclosing `make_list`.
- `CertiCoq_Benchmarks_lib_Binom_insert_list` consumes the generated list and the queue returned by `CertiCoq_Benchmarks_lib_Binom_empty`.

## Risks

- Parser resilience is the primary risk. This file is a `//@ build-pass` UI parser test with `ignore-tidy-linelength`, and this chunk intentionally contributes to an unusually deep expression tree and extremely long indentation.
- Stack or recursion limits in parsing, AST construction, pretty-printing diagnostics, macro expansion bookkeeping, or later compiler passes could be stressed by this chain even though each individual line is simple.
- Runtime overflow is theoretically tied to `__nat_succ` using `checked_add(...).unwrap()`, but visible context shows this first chain represents 2000 successors from zero, so this particular expression is far below `u64::MAX`.
- The chunk has no independent syntactic validity. Any automated chunk analysis or transformation that tries to parse this range alone will fail because all opened calls are closed in later lines.
- Formatting or whitespace-sensitive tooling may behave poorly because line lengths grow into thousands of characters before the token; however, Rust semantics are not affected by the indentation itself.

## Unresolved Cross-Chunk References

- The outer expression begins before this chunk at line 868 and supplies the surrounding `make_list` / `insert_list` call structure. This chunk alone cannot identify the statement boundary without previous context.
- The inner base value and all closing delimiters appear after this chunk, with visible context showing `0` and the mass closure on line 2868. Those later lines are required to make these 73 calls syntactically complete.
- The actual queue behavior depends on earlier method definitions for binomial queue insertion, list construction, allocation, and empty queue creation. This chunk only contributes to the numeric argument that drives list size.
- Later chunks continue `CertiCoq_Benchmarks_lib_Binom_main` after `let a`, including the second `let b` setup visible immediately after line 2873. Any merged per-file report should connect this first generated list to the rest of the test's main benchmark flow.


### chunk_ef47cd827261_0014 lines 2702-2771

# Chunk Research: chunk_ef47cd827261_0014

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 2702-2771

## Scope

This chunk is a narrow middle slice of the generated Rust parser stress test `survive-peano-lesson-queue.rs`. The visible range contains exactly 70 lines, and each line is a single nested call opening:

```rust
__nat_succ(
```

No function, type, macro, module, trait, impl boundary, match arm, allocation call, or expression terminator is visible inside the requested range. The chunk is part of a very large Peano-style natural-number literal encoded as repeated `__nat_succ` calls inside `Program::CertiCoq_Benchmarks_lib_Binom_main`.

## APIs And Data Defined

This chunk defines no new API surface. It does not introduce names, type aliases, functions, methods, enums, structs, macros, constants, or local bindings.

The only API referenced directly is the helper function:

- `__nat_succ(x: u64) -> u64`, defined earlier in the file, computes `x.checked_add(1).unwrap()`.

Semantically, each visible line contributes one successor layer to a generated `u64` natural number. Because the base value and closing parentheses are outside this chunk, the chunk-local numeric value cannot be independently evaluated. Within the enclosing expression, these 70 calls add 70 to the final Peano-encoded integer.

## Control Flow

There is no local branching or loop syntax in this range. Control flow is expression evaluation only:

1. The enclosing expression, opened before this chunk, is evaluating an argument to `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)`.
2. Each visible `__nat_succ(` defers completion until its nested argument is evaluated in later lines.
3. After the base `0` and closing parentheses appear outside this chunk, evaluation unwinds outward through every `__nat_succ` call.
4. Each call performs checked `u64` addition by one and either returns the incremented value or panics on overflow.

The chunk therefore participates in a deeply nested call chain rather than in ordinary iterative control flow. Its main purpose in the test is syntactic and parser/compilation survivability under extreme generated nesting.

## State And Data Effects

The visible lines have no mutable local state, no allocations, no borrowing operations, and no direct writes. Their data effect is delayed until runtime evaluation of the enclosing expression:

- Each call will add one to the nested `u64` value using `checked_add`.
- If the final value were near `u64::MAX`, any overflowing successor call would panic via `unwrap()`.
- In the observed enclosing function, the full generated expression is finite and later feeds list construction for the binomial queue benchmark/test.

The range is inside the construction of `let a` in `CertiCoq_Benchmarks_lib_Binom_main`. The surrounding call structure is:

- `self.CertiCoq_Benchmarks_lib_Binom_insert_list(...)`
- containing `self.CertiCoq_Benchmarks_lib_Binom_make_list(<huge Peano number>, self.alloc(nil))`
- followed by insertion into `self.CertiCoq_Benchmarks_lib_Binom_empty()`

The chunk itself is only part of the huge Peano number argument to `make_list`.

## Dependencies

Direct dependency visible in the chunk:

- `__nat_succ`, defined near the top of the same file, uses `u64::checked_add` and `Option::unwrap`.

Dependencies established by the enclosing expression outside the chunk:

- `Program::CertiCoq_Benchmarks_lib_Binom_main`, the containing method.
- `Program::CertiCoq_Benchmarks_lib_Binom_make_list`, which consumes the resulting `u64` length/count and a list tail.
- `Program::CertiCoq_Benchmarks_lib_Binom_insert_list`, which consumes the generated list.
- `Program::CertiCoq_Benchmarks_lib_Binom_empty`, which provides the initial priority queue for insertion.
- `Coq_Init_Datatypes_list::nil`, `PhantomData`, and `Program::alloc`, which build the empty list tail after the nested number expression closes.

There are no external crate dependencies in this exact slice beyond standard-library behavior already required by the file.

## Risks And Invariants

- The range is syntactically incomplete by design. Any analysis or edit that treats these 70 lines as a standalone Rust expression will fail because all calls are opened here and closed later.
- Parenthesis balance across chunks is the key invariant. Removing, reordering, or adding one `__nat_succ(` line changes both syntax and the numeric value passed to `make_list`.
- The line range is intentionally extreme generated code. Formatter, parser, IDE, or tooling assumptions about line length, indentation depth, or expression nesting may be stressed.
- Runtime evaluation uses recursive-looking nested function calls in source form. Although each `__nat_succ` call is simple, the generated nesting may affect compiler parser lowering, type checking, MIR construction, optimization, or debug tooling more than normal hand-written code.
- `__nat_succ` panics on `u64` overflow. This chunk alone cannot prove the final enclosing value is safe because the base and total successor count are cross-chunk.
- The file is marked as a `//@ build-pass` UI test with `ignore-tidy-filelength` and `ignore-tidy-linelength`, so the abnormal shape is expected and should not be normalized casually.

## Unresolved Cross-Chunk References

- The start of `CertiCoq_Benchmarks_lib_Binom_main` and the opening of `let a` occur before this chunk, around lines 864-868.
- The nested Peano number for `let a` begins before line 2702 and continues after line 2771. This chunk is only a middle section of that number.
- The base `0`, the long run of closing parentheses, and the rest of the `make_list`/`insert_list` call for `let a` occur after this chunk, ending around lines 2868-2872.
- A second similar generated list construction for `let b` begins after `let a`, around line 2873, and is outside this chunk.
- The later merge/delete-max behavior using `let a` is outside this chunk, around lines 4882-4890.


### chunk_e1efb8a1115d_0015 lines 2772-2839

# Chunk Research: chunk_e1efb8a1115d_0015

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 2772-2839

## Scope

This chunk is a narrow middle segment of a generated Rust UI parser test. The visible lines are all part of a deeply nested Peano-style natural number literal, represented as repeated calls to `__nat_succ(`. The enclosing expression begins before this chunk and continues after it, so the chunk is syntactically incomplete when viewed alone.

## APIs and Symbols

- `__nat_succ(x: u64) -> u64` is the only directly visible API call in the requested range. Earlier in the file it is defined as `x.checked_add(1).unwrap()`, so every visible call increments a `u64` and panics if overflow occurs.
- The repeated `__nat_succ(` calls are part of an argument to `Program::CertiCoq_Benchmarks_lib_Binom_make_list`, which constructs a generated list of `u64` keys for the binomial queue benchmark.
- The surrounding call chain, visible just outside this chunk, is in `CertiCoq_Benchmarks_lib_Binom_main`: it builds list-backed priority queues with `CertiCoq_Benchmarks_lib_Binom_make_list`, inserts those lists with `CertiCoq_Benchmarks_lib_Binom_insert_list`, and later merges/deletes from the queues.

## Control Flow

- There is no local branching, loop, match, closure, macro invocation, or function definition in lines 2772-2839.
- Runtime evaluation, if reached, proceeds by evaluating the innermost numeric base value from a later line, then returning through the nested `__nat_succ` calls one by one.
- This chunk contributes a contiguous run of successor applications in the middle of the first large numeric argument to `CertiCoq_Benchmarks_lib_Binom_make_list`. The control-flow meaning is therefore "add this many more increments" to a numeric literal whose full count spans adjacent chunks.
- The chunk is also part of the parser stress surface: the source has extremely long indentation and deeply nested call syntax, forcing parsing and delimiter tracking across many lines.

## State and Data

- No variables are introduced or mutated in this chunk.
- The only data effect is construction of an intermediate `u64` value through nested pure calls to `__nat_succ`.
- Because `__nat_succ` uses checked arithmetic, the effective state risk is arithmetic overflow during evaluation if the full Peano numeral exceeds `u64::MAX`. The visible chunk alone does not determine the full value.
- The expression is fed into generated benchmark state outside the chunk: list construction allocates `Coq_Init_Datatypes_list::cons` nodes through `Program::alloc`, and those lists later populate binomial priority queues.

## Dependencies

- Depends on the earlier file-level definition of `__nat_succ`.
- Depends on the enclosing `Program` implementation and `CertiCoq_Benchmarks_lib_Binom_main` context for semantic purpose.
- Depends on adjacent chunks for the complete expression delimiters, base literal, and enclosing `make_list`/`insert_list` call.
- Indirectly participates in generated Gallina/CertiCoq-style helper code, including `__nat_elim!`, `Coq_Init_Datatypes_list`, and binomial queue operations, although none of those constructs are visible inside the exact line range.

## Risks

- Parser and tooling stress: each line adds another open parenthesis and indentation grows linearly, making this region sensitive to parser recursion limits, line-length handling, formatter behavior, and editor/indexer memory usage.
- Diagnostics risk: syntax errors or delimiter mismatches in adjacent chunks may be reported far from their origin because this chunk contains only opener calls and no closers.
- Runtime stack/codegen risk: if compiled and executed normally, the nested call expression may become a very large chain of function calls or inlined additions, depending on optimization and compiler handling.
- Overflow panic risk exists through `checked_add(...).unwrap()`, but the full numeric depth cannot be proven from this chunk alone.
- Maintainability is intentionally poor because the file is a generated regression test; hand-editing any individual successor call can unbalance the larger expression.

## Unresolved Cross-Chunk References

- The opening of the enclosing `CertiCoq_Benchmarks_lib_Binom_make_list(` call and the first part of this Peano numeral occur before line 2772.
- The base `0` and the closing parentheses for this numeric argument occur after line 2839; nearby context shows the first large literal closing around line 2868.
- The completed list construction, insertion into the queue, second list/queue construction, merge, and `delete_max` result handling all occur outside this chunk.
- The exact number represented by the full nested `__nat_succ` expression must be computed across neighboring chunks, not from this slice alone.


### chunk_aeb5fa05f8b4_0016 lines 2840-3246

# Chunk Research: chunk_aeb5fa05f8b4_0016

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 2840-3246

## Scope

This chunk is a boundary-crossing slice inside `Program::CertiCoq_Benchmarks_lib_Binom_main`, in a generated Rust UI parser stress test marked `//@ build-pass`. The file models a CertiCoq/Gallina-derived binomial queue benchmark and intentionally encodes natural numbers as enormous nested `__nat_succ(...)` expressions.

Lines 2840-2872 finish construction of local queue `a`: they contain the final 28 visible `__nat_succ(` openers for the first `make_list` count, the base literal `0` with a very long closing-parenthesis run, then the empty list tail and empty priority queue argument.

Lines 2873-3246 begin construction of local queue `b`: they bind `let b =`, open `CertiCoq_Benchmarks_lib_Binom_insert_list(...)`, open `CertiCoq_Benchmarks_lib_Binom_make_list(...)`, and then add 371 visible `__nat_succ(` openers for the second generated natural-number argument. That second expression continues beyond this chunk.

## APIs

No new APIs, types, traits, modules, or macros are declared in this chunk.

The directly referenced APIs are:

- `__nat_succ(x: u64) -> u64`, the file-local checked successor helper used to encode Peano-style natural numbers.
- `Program::alloc<T>(&'a self, t: T) -> &'a T`, used to allocate and leak the nil list node passed as the second argument to the first `make_list` call.
- `Coq_Init_Datatypes_list::nil(PhantomData)`, the empty list constructor for the generated Coq list type.
- `Program::CertiCoq_Benchmarks_lib_Binom_empty()`, which returns an empty binomial priority queue.
- `Program::CertiCoq_Benchmarks_lib_Binom_make_list(n, l)`, which consumes a generated `u64` count and list tail to build a list of numbers.
- `Program::CertiCoq_Benchmarks_lib_Binom_insert_list(l, q)`, which inserts the generated list into a priority queue.

The visible `PhantomData` value is from `std::marker::PhantomData`, imported at file scope and used by the generated enum constructors to preserve lifetimes/type parameters.

## Control Flow

The chunk has no branching, loops, match arms, or independent item-level control flow. Its behavior is expression-driven inside `CertiCoq_Benchmarks_lib_Binom_main`.

The first part closes the `a` construction:

1. Previous lines opened `let a = self.CertiCoq_Benchmarks_lib_Binom_insert_list(self.CertiCoq_Benchmarks_lib_Binom_make_list(` and most of a 2000-call `__nat_succ` chain.
2. Lines 2840-2867 add the final 28 successor-call openers.
3. Line 2868 supplies the innermost `0`, closes the successor calls, and leaves a comma for the second `make_list` argument.
4. Lines 2869-2871 allocate `Coq_Init_Datatypes_list::nil(PhantomData)` and close the `make_list` call.
5. Line 2872 passes `self.CertiCoq_Benchmarks_lib_Binom_empty()` as the second `insert_list` argument and terminates `let a`.

The second part starts the `b` construction:

1. Line 2873 starts `let b =`.
2. Lines 2874-2875 open `insert_list(make_list(`.
3. Lines 2876-3246 add 371 successor-call openers for the first `make_list` argument.
4. The base literal, closing delimiters, nil tail allocation, empty queue argument, and semicolon for `b` occur after this chunk.

At runtime, the nested successor expressions evaluate from their later innermost `0` outward, with each `__nat_succ` applying one checked increment. The main test value of this code is parser/build survival under extreme expression depth and line length.

## State

This chunk completes one local binding and begins another:

- `a` is completed as a `CertiCoq_Benchmarks_lib_Binom_priqueue<'a>` produced by inserting a generated list into an empty queue.
- `b` is introduced but not completed in this line range; its initializer remains syntactically open at line 3246.

Heap-like state is created through `Program::alloc`, which boxes and leaks values to obtain references with the program lifetime. In this chunk, the visible allocation is the nil list node used as the tail argument to the first `make_list` call. Additional allocations happen inside `make_list`, `insert_list`, and `empty`, but those implementations are outside this chunk.

The numeric state is structural:

- Lines 2840-2868 finish the first Peano-encoded count. In whole-expression context, the first count contains 2000 `__nat_succ` calls.
- Lines 2876-3246 contribute the first 371 `__nat_succ` calls visible for the second count, whose whole-expression total is determined by later chunks.

No mutable variables, global state, unsafe code, I/O, or external process state are touched in this chunk.

## Dependencies

Direct same-file dependencies:

- `__nat_succ`, for the generated unary numeric encoding.
- `Coq_Init_Datatypes_list<'a, A>` and its `nil` variant.
- `CertiCoq_Benchmarks_lib_Binom_priqueue<'a>`, the priority-queue alias used by `a` and `b`.
- `Program::alloc`, `CertiCoq_Benchmarks_lib_Binom_make_list`, `CertiCoq_Benchmarks_lib_Binom_insert_list`, and `CertiCoq_Benchmarks_lib_Binom_empty`.
- The surrounding `impl<'a> Program` and containing `CertiCoq_Benchmarks_lib_Binom_main` method.

External/library dependency visible here is limited to `PhantomData`, already imported from the Rust standard library near the top of the file.

The chunk depends on earlier lines for the beginning of the `a` expression and on later lines for completion of the `b` expression. It is not independently parseable as Rust.

## Risks And Invariants

- The line range intentionally straddles expression boundaries. Treating it as one standalone balanced Rust fragment would be incorrect.
- The exact number of `__nat_succ(` openers is semantically relevant. Adding or removing one changes the `u64` passed to `make_list` and also risks delimiter imbalance.
- `__nat_succ` uses `checked_add(1).unwrap()`. Whole-expression overflow would panic at runtime, although these generated depths are far below `u64::MAX`.
- The very long line 2868 is expected generated code and is part of the parser stress case. Reformatting, folding into literals, or replacing with loops would change the test's compiler-stress coverage.
- The allocation model leaks boxed values intentionally through `Program::alloc`; this is acceptable for the generated benchmark/test shape but is not ordinary production memory management.
- The file-level tidy ignores for file length and line length are necessary because this chunk contains pathological indentation and delimiter density.

## Unresolved Cross-Chunk References

- Lines before 2840 contain the start of `CertiCoq_Benchmarks_lib_Binom_main`, `let a =`, the outer `insert_list` and `make_list` calls, and most of the first successor chain.
- Lines after 3246 continue the successor chain for `b`, eventually supply its base `0`, close the expression, allocate the nil list tail, and pass an empty priority queue.
- Later lines also merge `a` and `b` into `c`, call `CertiCoq_Benchmarks_lib_Binom_delete_max(c)`, and return either the extracted key or `0`.
- Whole-file or merged per-file analysis must combine adjacent chunks to verify the final delimiter balance, the complete second successor depth, and the end-to-end queue behavior.


### chunk_0411d19ac250_0017 lines 3247-3504

# Chunk Research: chunk_0411d19ac250_0017

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 3247-3504

## Scope

This chunk is a continuation-only fragment inside `Program::CertiCoq_Benchmarks_lib_Binom_main`, not a standalone Rust item. Every visible line in the requested range is one nested call expression:

```rust
__nat_succ(
```

The range contributes 258 consecutive `__nat_succ(` layers to the second generated Peano-style numeric literal in `CertiCoq_Benchmarks_lib_Binom_main`. That literal begins before this chunk at line 2876, as the `n` argument to:

```rust
self.CertiCoq_Benchmarks_lib_Binom_make_list(...)
```

and does not close until after this chunk, at line 4877, where the innermost `0` and the accumulated closing parentheses appear.

The file is a `//@ build-pass` parser UI regression test derived from generated CertiCoq/Gallina binomial queue code. Its purpose is to ensure the compiler can gracefully parse and compile extremely deep, generated Peano-style expressions with very long lines and very deep parenthesization.

## APIs

No API is declared, defined, exported, or completed in lines 3247-3504. The chunk only references one existing helper:

- `__nat_succ(x: u64) -> u64`, defined near the top of the file, which computes `x.checked_add(1).unwrap()`.

The visible calls are part of a larger expression used by existing APIs outside this chunk:

- `CertiCoq_Benchmarks_lib_Binom_main(&self) -> CertiCoq_Benchmarks_lib_Binom_key<'a>` constructs two priority queues, merges them, deletes the maximum, and returns the selected key or `0`.
- `CertiCoq_Benchmarks_lib_Binom_make_list(&self, n: u64, l: &list<u64>) -> &list<u64>` consumes the generated Peano value and builds a list of numeric keys.
- `CertiCoq_Benchmarks_lib_Binom_insert_list` consumes that generated list and inserts each value into a binomial priority queue.

Because the range contains only expression continuation lines, it has no local visibility modifiers, generics, lifetimes, trait impls, associated items, macros, or type aliases.

## Control Flow

There is no local branching, looping, matching, early return, allocation, or I/O in the requested lines. The apparent control flow is a pure nested expression chain:

1. Surrounding code starts `let b = self.CertiCoq_Benchmarks_lib_Binom_insert_list(...)`.
2. Its first argument is `self.CertiCoq_Benchmarks_lib_Binom_make_list(n, nil)`.
3. The `n` argument is represented as thousands of nested `__nat_succ(` calls over `0`.
4. This chunk supplies a middle segment of that nesting.
5. Later lines close the nesting, provide the empty list seed, and pass `self.CertiCoq_Benchmarks_lib_Binom_empty()` as the queue argument.

At runtime, if reached normally, these calls evaluate from the innermost `0` outward. Each `__nat_succ` increments the result by one with checked arithmetic. This chunk therefore contributes 258 increments to the total value of the second generated list length. The full second literal contains 2001 visible `__nat_succ(` calls from lines 2876-4877, so the surrounding `make_list` call receives `2001` if all increments succeed.

The first generated list in `main` is separate and ends immediately before `let b`; it contains 2000 `__nat_succ(` calls. This chunk belongs only to the second list literal.

## State And Data Effects

The chunk has no direct state mutation. Its only semantic effect is value construction by nested function calls.

Relevant state is inherited from surrounding code:

- `__nat_succ` uses `u64::checked_add` and unwraps the result, so the expression is panic-capable if the Peano literal overflows `u64`. The visible total is far below that limit.
- The computed `u64` is passed as `n` to `CertiCoq_Benchmarks_lib_Binom_make_list`, which recursively allocates list nodes through `Program::alloc`.
- `Program::alloc` intentionally leaks boxed values to manufacture references with lifetime `'a`, so the later list/tree structures persist for the duration of the test process.
- The generated `b` queue state is not completed in this chunk; it is assembled after the expression closes outside the range.

There are no local variables introduced in this chunk. The only data dependency flowing through each visible line is the implicit pending argument to the next outer `__nat_succ` call.

## Dependencies

Direct dependency:

- `__nat_succ`, defined earlier in the same file, must remain a callable `fn(u64) -> u64`.

Surrounding dependencies needed to give this fragment meaning:

- `CertiCoq_Benchmarks_lib_Binom_main`, whose body owns this expression.
- `CertiCoq_Benchmarks_lib_Binom_make_list`, which expects the completed nested expression as a `u64` list length.
- `Coq_Init_Datatypes_list::nil(PhantomData)`, supplied after the nested expression as the seed list.
- `CertiCoq_Benchmarks_lib_Binom_empty`, supplied after the `make_list` call as the initial queue for `insert_list`.
- `CertiCoq_Benchmarks_lib_Binom_insert_list`, which consumes the generated list and returns the `b` priority queue.

The broader file depends only on `std::marker::PhantomData` plus standard integer checked arithmetic and conversion helpers. This chunk introduces no new crate, module, or macro dependencies.

## Risks And Invariants

- The syntax is intentionally fragile under manual editing. Removing, adding, or moving any `__nat_succ(` line changes the number represented by the generated Peano literal and can also unbalance parentheses that close much later.
- The chunk starts and ends mid-expression. Any parser, formatter, or research tooling that assumes chunk boundaries align with Rust items will misclassify this range unless it tracks surrounding context.
- The range has extreme indentation: line 3247 has 750 leading spaces and line 3504 has 1264 leading spaces. This is covered by the file-level `// ignore-tidy-linelength` and `// ignore-tidy-filelength` comments, and it is part of what the parser regression is exercising.
- The generated expression creates deep nested call structure rather than an ordinary integer literal. Compiler parser, AST lowering, type checking, borrow checking, and codegen must avoid stack overflows or pathological behavior while processing it.
- `__nat_succ` uses checked arithmetic. If future generated chunks raise the count close to `u64::MAX`, the expression would panic at runtime, although this test's current 2001-deep second literal is safe.
- Because this is a `build-pass` UI test, preserving compilability is more important than preserving readable style. Running rustfmt or normalizing the Peano expression would likely defeat the test's purpose.

## Unresolved Cross-Chunk References

- The beginning of the containing expression is outside this chunk. Lines 2873-2876 start `let b = self.CertiCoq_Benchmarks_lib_Binom_insert_list(self.CertiCoq_Benchmarks_lib_Binom_make_list(__nat_succ(...`.
- The base case and closing parentheses are outside this chunk. Line 4877 contains the innermost `0` and closes the accumulated `__nat_succ` calls for the second list length.
- The second `insert_list` call is completed after this chunk by the seed list allocation at lines 4878-4880 and `self.CertiCoq_Benchmarks_lib_Binom_empty()` at line 4881.
- The resulting `b` queue is merged with `a` after this chunk at lines 4882-4885, then passed to `CertiCoq_Benchmarks_lib_Binom_delete_max`.
- The helper definitions for `__nat_succ`, `make_list`, `insert_list`, queue construction, merging, and deletion all occur outside the requested line range.


### chunk_9e5962ac9ccf_0018 lines 3505-3684

# Chunk Research: chunk_9e5962ac9ccf_0018

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 3505-3684

## Chunk Summary

This chunk is a contiguous fragment of the oversized nested Peano-style numeric expression inside `Program::CertiCoq_Benchmarks_lib_Binom_main`. Every line in the requested range is exactly another `__nat_succ(` call opening. The chunk is part of the `n` argument passed to:

```rust
self.CertiCoq_Benchmarks_lib_Binom_make_list(
    <deep __nat_succ(...0...) expression>,
    self.alloc(Coq_Init_Datatypes_list::nil(PhantomData)))
```

That `make_list` result is then passed as the first argument to `self.CertiCoq_Benchmarks_lib_Binom_insert_list(..., self.CertiCoq_Benchmarks_lib_Binom_empty())` while constructing local variable `b`.

Within the larger expression, lines 3505-3684 correspond to 180 consecutive successor layers. Relative to the start of `b`'s `make_list` numeric argument at line 2876, these are successor layers 630 through 809.

## APIs And Symbols

- `__nat_succ(x: u64) -> u64`: the only API directly invoked by this chunk. Each line opens a nested call that will eventually receive the value built by deeper successor calls and the final base literal `0`.
- `Program::CertiCoq_Benchmarks_lib_Binom_make_list(&self, n: u64, l: &Coq_Init_Datatypes_list<u64>)`: not called directly within the chunk text, but this chunk is part of its first argument.
- `Program::CertiCoq_Benchmarks_lib_Binom_insert_list(...)`: the containing expression uses the list created from this numeric argument to populate a binomial priority queue.
- `CertiCoq_Benchmarks_lib_Binom_priqueue`, `Coq_Init_Datatypes_list`, and `CertiCoq_Benchmarks_lib_Binom_empty()` are visible dependencies from the containing expression outside this line range.

No new functions, types, macros, modules, imports, or trait implementations are declared in this chunk.

## Control Flow

There is no independent branch, loop, match, or early return in this range. The control flow contribution is purely expression evaluation:

1. Evaluation starts in the outer containing call in earlier lines.
2. The program enters this chunk as part of a left-associated tower of nested `__nat_succ(` call openings.
3. Evaluation continues into later chunks until the base literal `0` is reached.
4. Rust then unwinds the nested calls from innermost to outermost, incrementing the `u64` once per `__nat_succ`.
5. The resulting numeric value becomes the `n` argument to `CertiCoq_Benchmarks_lib_Binom_make_list`.

Because the chunk only contains call openings, none of these calls can complete within the chunk itself.

## State And Data

- The chunk mutates no state directly.
- It allocates no list nodes or trees directly.
- It captures no closures and creates no bindings.
- It contributes 180 increments to the eventual `u64` value used as a list length/count argument.
- The state effects occur later through the containing `make_list` and `insert_list` calls, which allocate list/queue structures via `Program` allocation helpers outside this chunk.

## Dependencies

Direct dependency:

- `__nat_succ`, defined near the top of the file as a simple `u64` successor helper.

Containing-expression dependencies:

- `CertiCoq_Benchmarks_lib_Binom_make_list`, which consumes the completed natural number.
- `Coq_Init_Datatypes_list::nil(PhantomData)`, used as the initial list argument after the nested numeric expression closes.
- `CertiCoq_Benchmarks_lib_Binom_insert_list`, which inserts the generated list into an initially empty binomial queue.
- `CertiCoq_Benchmarks_lib_Binom_empty`, which supplies that empty queue.

The chunk relies on the syntactic balance of thousands of parentheses across neighboring chunks.

## Risks And Notes

- Parser stress is the central risk and likely the purpose of this source file. The chunk has extremely deep expression nesting and very long indentation, stressing Rust parser recursion, token handling, formatting assumptions, and diagnostic survivability.
- Runtime stack depth may be relevant if this test is executed, because the nested `__nat_succ` calls create a deeply nested expression. However, this chunk itself contains only 180 of the surrounding successor layers.
- A single missing, added, or moved parenthesis in adjacent chunks would change or break the entire containing expression. This chunk cannot be validated syntactically in isolation.
- The line range has no semantic labels or local delimiters; automated chunking can easily split the expression in the middle, as happened here.

## Unresolved Cross-Chunk References

- The start of the containing `let b = self.CertiCoq_Benchmarks_lib_Binom_insert_list(self.CertiCoq_Benchmarks_lib_Binom_make_list(...` expression is before this chunk, beginning around lines 2873-2876.
- The base literal `0` and the closing parentheses for the nested `__nat_succ` chain are after this chunk, ending around line 4877.
- The subsequent initial list, empty priority queue, merge with `a`, and `delete_max` result extraction are all outside this chunk and determine how the numeric value built here affects the final return from `CertiCoq_Benchmarks_lib_Binom_main`.


### chunk_c39ffdab009b_0019 lines 3685-3831

# Chunk Research: chunk_c39ffdab009b_0019

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 3685-3831

## Scope

This chunk is a middle slice of a very large generated Peano-style numeric literal inside `Program::CertiCoq_Benchmarks_lib_Binom_main`. The visible lines are entirely nested calls to `__nat_succ(`. They sit within the construction of `let b`, specifically the first argument to `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)`, which is later inserted into an empty binomial priority queue.

The chunk does not start or end at a Rust item, statement, or complete expression boundary. It contributes 147 additional nested successor calls to a larger expression that begins before line 3685 and continues after line 3831.

## APIs and Data Shapes

- No new public API, type, enum, macro, trait, or impl block is declared in this line range.
- The only visible callable is `__nat_succ`, a file-local helper defined earlier as `fn __nat_succ(x: u64) -> u64`, implemented with `x.checked_add(1).unwrap()`.
- The enclosing API is `Program::CertiCoq_Benchmarks_lib_Binom_main(&self) -> CertiCoq_Benchmarks_lib_Binom_key`, where the generated benchmark creates binomial queues from large Coq/Gallina-derived Peano naturals.
- The eventual value represented by this expression is a `u64` natural-number argument to `CertiCoq_Benchmarks_lib_Binom_make_list`.

## Control Flow

The visible control flow is expression nesting only:

- Each line opens another `__nat_succ(` call.
- No call is closed inside this chunk.
- No branch, match, loop, macro invocation, closure, return, or allocation occurs in the visible range.
- Evaluation depends on the inner expression from later chunks reaching the base `0`, then unwinding through each `__nat_succ` call to compute a large `u64`.

Within the enclosing function, this nested value controls the size/count parameter passed to `CertiCoq_Benchmarks_lib_Binom_make_list` for queue `b`; after the full expression closes, the generated code passes the produced list to `CertiCoq_Benchmarks_lib_Binom_insert_list`.

## State and Side Effects

- This chunk introduces no local bindings and mutates no state.
- The visible calls are pure except for `checked_add(...).unwrap()` panic behavior on overflow.
- No heap allocation happens in this slice. Allocation is part of surrounding code, such as `self.alloc(Coq_Init_Datatypes_list::nil(...))`, outside the requested lines.
- The main state impact is structural: it deepens the enclosing AST/expression tree by 147 nested function-call nodes.

## Dependencies

Visible dependencies:

- `__nat_succ` from earlier in the same source file.
- Rust `u64` checked arithmetic semantics via the helper implementation.

Enclosing dependencies visible from nearby context:

- `Program` methods generated for the binomial queue benchmark.
- `CertiCoq_Benchmarks_lib_Binom_make_list`, which consumes the completed natural number and an initial list.
- `CertiCoq_Benchmarks_lib_Binom_insert_list`, which inserts the generated list into a priority queue.
- `CertiCoq_Benchmarks_lib_Binom_empty`, used as the starting queue for `b`.
- `Coq_Init_Datatypes_list::nil` and `PhantomData`, used after the large literal closes.

## Risks

- Parser and frontend robustness are the main purpose of this area. The file is a `build-pass` UI parser test with intentionally extreme generated nesting and long lines.
- This chunk is not independently syntactically valid. Any per-chunk tooling that expects balanced delimiters will fail unless it is aware of cross-chunk expression continuation.
- The nested call depth increases pressure on parser, AST lowering, pretty-printing, and diagnostic machinery. A regression in recursion handling could surface around chunks like this even though the code is semantically simple.
- Runtime overflow is theoretically possible for `__nat_succ` because it unwraps `checked_add`, but the surrounding generated literal is far below `u64::MAX`; the realistic risk is compile-time handling, not arithmetic overflow.
- Automated formatters or line-based processors may perform poorly because the surrounding generated expression has extreme indentation and delimiter depth.

## Unresolved Cross-Chunk References

- The complete `let b` expression begins before this chunk, around the call to `CertiCoq_Benchmarks_lib_Binom_insert_list` and `CertiCoq_Benchmarks_lib_Binom_make_list`.
- The base `0` and all closing delimiters for these visible `__nat_succ(` calls occur after line 3831, so the actual numeric value cannot be fully confirmed from this chunk alone.
- The first queue `a`, the later merge into `c`, and the final `delete_max` result handling are outside this chunk and are needed to explain the whole benchmark outcome.
- The helper definition of `__nat_succ` and the binomial queue data structures are outside this chunk, so their behavior is referenced from earlier file context rather than declared here.


### chunk_2226be4229d5_0020 lines 3832-3959

# Chunk Research: chunk_2226be4229d5_0020

Source: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 3832-3959

## Scope

This chunk is a contiguous middle slice of a generated Peano-style natural number expression in the Rust parser UI test `survive-peano-lesson-queue.rs`. Every line in the requested range is a single nested call opener:

`__nat_succ(`

There are 128 such calls in this chunk. The slice begins and ends inside the same deeply nested argument expression, so it is not syntactically complete on its own.

The nearest visible enclosing context is in `CertiCoq_Benchmarks_lib_Binom_main`, where `let b =` is assigned from:

`self.CertiCoq_Benchmarks_lib_Binom_insert_list(self.CertiCoq_Benchmarks_lib_Binom_make_list(<huge Peano number>, nil), empty())`

The `make_list` call for `b` starts before this chunk at line 2875, and the nested Peano numeral closes after this chunk at line 4877.

## APIs

The only API name directly present in this chunk is `__nat_succ`. Its file-local definition is:

`fn __nat_succ(x: u64) -> u64 { x.checked_add(1).unwrap() }`

This chunk contributes 128 nested invocations to a larger `u64` argument passed to `CertiCoq_Benchmarks_lib_Binom_make_list`. The chunk itself does not introduce or call binomial queue APIs directly, but the containing expression feeds:

- `CertiCoq_Benchmarks_lib_Binom_make_list(n, l)`, which recursively builds a Coq-style list of descending/generated `u64` keys.
- `CertiCoq_Benchmarks_lib_Binom_insert_list(l, q)`, which inserts every generated key into a binomial priority queue.
- `CertiCoq_Benchmarks_lib_Binom_empty()`, which supplies the initial queue.

## Control Flow

There is no local branching, matching, loop, declaration, macro expansion site, or statement boundary in lines 3832-3959. Control flow belongs entirely to the enclosing `CertiCoq_Benchmarks_lib_Binom_main` expression and to functions defined outside this range.

Evaluation of this slice is straight-line nested function-call evaluation. Each `__nat_succ(` waits for the result of the inner expression that appears in later chunks, then increments it by one with checked arithmetic. At runtime, this portion is part of constructing the size argument for `make_list` used by `let b`.

For the parser test's purpose, the more important control-flow property is syntactic: the Rust parser must survive an extremely deep expression stack and long generated lines/indentation without failing before type checking or build-pass completion.

## State and Data

This chunk introduces no named state. It contributes 128 levels of nesting to one Peano-encoded natural number represented operationally as repeated `checked_add(1)` calls over an eventual `0` literal.

The indentation width increases by two spaces per nested level. In this slice, trimmed line content is identical on every line, while raw line length grows from 1931 characters at line 3832 to 2185 characters at line 3959. That formatting is part of the stress profile covered by the test's `ignore-tidy-linelength` and `ignore-tidy-filelength` directives.

The cumulative numeric value cannot be determined from this chunk alone because the base literal and many surrounding `__nat_succ` calls are outside the requested range. Locally, the range adds exactly 128 to the larger nested numeral.

## Dependencies

Visible dependencies for this chunk are:

- The file-local `__nat_succ(u64) -> u64` helper, which uses `u64::checked_add` and `unwrap`.
- The surrounding `CertiCoq_Benchmarks_lib_Binom_main` function beginning at line 864.
- The `let b` initializer beginning at line 2873.
- The `CertiCoq_Benchmarks_lib_Binom_make_list` call beginning at line 2875.
- Later chunks that provide the innermost expression and the closing parentheses for this nested call chain.

The broader file depends on generated Coq/CertiCoq-style data structures, allocator methods such as `self.alloc`, `PhantomData`, and binomial queue operations. Those dependencies are not referenced directly inside lines 3832-3959 except through the enclosing expression.

## Risks

- The chunk is syntactically inseparable from adjacent chunks. Removing, reordering, or editing any single `__nat_succ(` here can unbalance parentheses or alter the generated numeric argument.
- Because `__nat_succ` uses `checked_add(1).unwrap()`, the full Peano numeral must remain within `u64::MAX`. This chunk alone adds 128 increments, but overflow risk can only be assessed across the complete nested expression.
- The extreme indentation and line length are intentional parser/tidy stressors. Formatting tools or manual cleanup that normalize indentation, wrap calls, or collapse the expression could reduce the test's coverage.
- The repetitive generated pattern makes off-by-one changes hard to spot in review. A syntactically valid deletion or duplication would silently change the length of the generated list for queue `b`.

## Unresolved Cross-Chunk References

- The start of the `let b` expression and the outer `__nat_succ(` calls are before this chunk.
- The base `0` literal, closing parentheses, list tail, and final `insert_list` call completion are after this chunk.
- The exact intended Peano value for `b` requires counting all `__nat_succ` calls from line 2876 through the closing line 4877, not just this slice.
- The relationship between `b` and the neighboring queues `a` and `c` is resolved outside this range: `a` is built earlier, and `c` is later produced by merging `a` and `b` before `delete_max`.


### chunk_603206917fcc_0021 lines 3960-4073

# Chunk Research: chunk_603206917fcc_0021

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 3960-4073

## Scope

This chunk is a middle segment of the oversized generated expression inside `Program::CertiCoq_Benchmarks_lib_Binom_main`. The enclosing function begins earlier and constructs two binomial priority queues, merges them, deletes the maximum, and returns the extracted key. Lines 3960-4073 are not a complete Rust statement or API boundary; every line in the requested range is one level of a deeply nested `__nat_succ(` call in the argument to the second `CertiCoq_Benchmarks_lib_Binom_make_list` invocation used for `let b`.

Within the full enclosing expression, `let b` is built as:

- `self.CertiCoq_Benchmarks_lib_Binom_insert_list(...)`
- over `self.CertiCoq_Benchmarks_lib_Binom_make_list(<large Peano numeral>, self.alloc(Coq_Init_Datatypes_list::nil(PhantomData)))`
- inserted into `self.CertiCoq_Benchmarks_lib_Binom_empty()`

The requested chunk contributes 114 consecutive successor applications. It begins after earlier chunks have already opened the outer `let b` call and more than one thousand preceding `__nat_succ(` calls. It ends while the same nested numeral remains open and continues into later chunks before eventually closing around base value `0`.

## APIs And Data Shapes

No public API, type, trait, module, macro, or helper function is declared in this chunk. The only referenced callable is the file-local helper:

- `__nat_succ(x: u64) -> u64`, defined near the top of the file, implemented as `x.checked_add(1).unwrap()`.

The surrounding expression feeds the resulting `u64` Peano-style numeral into:

- `Program::CertiCoq_Benchmarks_lib_Binom_make_list(&self, n: u64, l: &'a Coq_Init_Datatypes_list<'a, u64>)`
- `Program::CertiCoq_Benchmarks_lib_Binom_insert_list(&self, l: &'a Coq_Init_Datatypes_list<'a, u64>, q: CertiCoq_Benchmarks_lib_Binom_priqueue<'a>)`

Those APIs are outside this line range but are visible in the enclosing source. The chunk itself supplies only nested argument structure, not a separately reusable value binding.

## Control Flow

Runtime control flow in this chunk is linear function application. Each `__nat_succ(` awaits the value produced by its inner expression, so evaluation proceeds from the eventual inner `0` outward through all opened successors. There are no local branches, loops, matches, closures, early returns, allocations, or macro invocations inside lines 3960-4073.

The important control-flow property is parser stress rather than algorithmic logic. The chunk increases the depth of a single expression by 114 levels. Because the whole file is marked `//@ build-pass` and carries `ignore-tidy-linelength`, this source is intended to confirm that the Rust parser/compiler can survive generated, extremely deeply nested Peano-style code.

## State And Effects

This chunk has no mutable local state and performs no allocation directly. Its only semantic effect is to add 114 checked increments to the final `u64` argument of `CertiCoq_Benchmarks_lib_Binom_make_list` for `let b`.

Potential effects are inherited from `__nat_succ`:

- Each successor uses checked arithmetic.
- Overflow would panic through `unwrap()`.
- In this generated test, the total numeral size is small relative to `u64::MAX`, so overflow is not the practical risk for this chunk.

The surrounding `make_list` and `insert_list` calls allocate list and binomial queue nodes through `self.alloc`, but those allocations occur outside this exact chunk.

## Dependencies

Direct dependencies visible from this chunk:

- `__nat_succ`, the repeated helper invoked on every line.
- Rust expression parsing and parenthesis balancing across chunk boundaries.

Enclosing dependencies required to understand the eventual value's use:

- `CertiCoq_Benchmarks_lib_Binom_main`, which owns the `let b` binding.
- `CertiCoq_Benchmarks_lib_Binom_make_list`, which consumes the completed natural-number value.
- `Coq_Init_Datatypes_list::nil` and `PhantomData`, used after the nested numeral closes as the initial list tail.
- `CertiCoq_Benchmarks_lib_Binom_empty` and `CertiCoq_Benchmarks_lib_Binom_insert_list`, which turn the generated list into a priority queue.

## Risks

- The requested range is syntactically incomplete by itself. Any analysis or tooling that tries to parse this chunk in isolation will fail because all lines are unmatched `__nat_succ(` calls whose base value and closing parentheses appear in later chunks.
- The extreme indentation and line length are deliberate stress inputs. Formatters, linters, diff viewers, or chunk readers may truncate or misrepresent the nesting depth.
- Behavior depends on exact ordering and parenthesis count across adjacent chunks. Removing, reordering, or deduplicating any visually repetitive line changes the final numeric argument.
- Although integer overflow is theoretically guarded by `checked_add(...).unwrap()`, the generated numeral visible here is far below `u64` limits; parser stack/recursion and generated-code handling are the more relevant risks.

## Unresolved Cross-Chunk References

- The start of the `let b` binding, the call to `CertiCoq_Benchmarks_lib_Binom_insert_list`, and the opening of `CertiCoq_Benchmarks_lib_Binom_make_list` occur before line 3960.
- The base value `0`, the closing parentheses for the nested `__nat_succ` expression, and the list-tail argument `self.alloc(Coq_Init_Datatypes_list::nil(PhantomData))` occur after line 4073.
- The subsequent use of `b` in `let c = self.CertiCoq_Benchmarks_lib_Binom_merge(a, b)` and the final `delete_max` result handling are outside this chunk.
- The final per-file interpretation should merge this chunk with neighboring chunks to compute the exact full numeric literal represented by the entire nested successor chain.


### chunk_805fa871d76f_0022 lines 4074-4178

# Chunk Research: chunk_805fa871d76f_0022

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 4074-4178

## Scope

This chunk is a middle slice of a very large generated expression in `CertiCoq_Benchmarks_lib_Binom_main`. Every line in the requested range contains one additional nested call to `__nat_succ(`. The visible lines are not a standalone Rust statement or block; they are part of the first argument passed earlier to `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)`, which is then used as the list input for `self.CertiCoq_Benchmarks_lib_Binom_insert_list(...)`.

The chunk contributes 105 consecutive successor-call openings. Indentation increases by two spaces per line from line 4074 through line 4178, matching the generated nesting pattern around it. No closing parentheses, literals, branches, variable bindings, type declarations, or function boundaries occur inside this slice.

## APIs And Symbols

Visible API usage is limited to repeated calls of:

- `__nat_succ(x: u64) -> u64`, defined near the top of the file as `x.checked_add(1).unwrap()`.

The surrounding expression, visible from adjacent context, is inside:

- `Program::CertiCoq_Benchmarks_lib_Binom_main(&self) -> CertiCoq_Benchmarks_lib_Binom_key`
- `Program::CertiCoq_Benchmarks_lib_Binom_make_list(&self, n: u64, l: &Coq_Init_Datatypes_list<u64>)`
- `Program::CertiCoq_Benchmarks_lib_Binom_insert_list(...)`

This chunk does not define or export APIs. It supplies part of a deeply nested `u64` argument value.

## Control Flow

There is no local branching or looping in this chunk. Evaluation is expression-only and depends on the outer expression started before line 4074 and closed after line 4178.

At runtime, these calls would evaluate as nested function applications: the innermost literal, visible later outside this chunk, is incremented through the chain of `__nat_succ` calls. This chunk adds 105 increments to that chain, but it cannot determine the complete numeric value without the preceding and following chunks.

At parser and compiler-test level, this chunk is more important as a stress case than as business logic. It intentionally contributes to an extremely deep expression tree produced from a naive Peano-style encoding.

## State And Data

No mutable state is introduced or modified in this range. The only data transformation represented here is conceptual accumulation of a natural-number value through repeated successor calls.

State affected outside the chunk:

- The completed numeric expression becomes the `n` argument to `CertiCoq_Benchmarks_lib_Binom_make_list`.
- `make_list` recursively allocates list nodes using `self.alloc(...)`.
- The resulting list is consumed by `CertiCoq_Benchmarks_lib_Binom_insert_list`, eventually building a binomial priority queue used later in `CertiCoq_Benchmarks_lib_Binom_main`.

Those effects are all outside the requested line range; this chunk only contributes part of the numeric input that drives them.

## Dependencies

Direct dependency:

- `__nat_succ`, including its checked-add overflow behavior.

Structural dependencies visible from surrounding context:

- The outer `CertiCoq_Benchmarks_lib_Binom_main` expression started before this chunk.
- The eventual closing literal and parentheses after this chunk.
- The generated Peano representation described in the file header comments.
- Rust parser and type checker handling of deeply nested call expressions and very long generated source lines/indentation.

No external crates, imports, macros, traits, or heap allocation APIs are invoked directly in this slice.

## Risks

- Parser resilience: the chunk is part of a pathological nesting depth intended to verify that the parser survives generated Peano-style code.
- Formatting and tooling pressure: each line is thousands of characters wide due to indentation. Tools that assume reasonable line length or indentation depth may behave poorly.
- Runtime stack or compile-time recursion pressure: while the slice itself is expression-only, the complete call chain can stress compiler internals and runtime evaluation if executed normally.
- Overflow risk is governed by `__nat_succ` using `checked_add(1).unwrap()`. The complete value must remain within `u64`; this chunk alone cannot prove that.
- Local semantic opacity: because this slice contains only opening calls, it cannot be validated independently for balanced delimiters or final value.

## Unresolved Cross-Chunk References

- The expression begins before line 4074, so the caller context and the number of earlier `__nat_succ` calls must be resolved from earlier chunks.
- The innermost argument and the closing parentheses occur after line 4178, with the local context showing the chain continues through later lines and eventually closes around line 4877.
- The complete `make_list` call also depends on the second argument, visible after the closure of the large numeric expression: an allocated empty `Coq_Init_Datatypes_list::nil(...)`.
- Whole-function behavior depends on later statements in `CertiCoq_Benchmarks_lib_Binom_main`, including construction of `a`, construction of `b`, queue merge, and `delete_max` handling, all outside this chunk.


### chunk_b6159fd14ce7_0023 lines 4179-4275

# Chunk Research: chunk_b6159fd14ce7_0023

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`  
Line range: 4179-4275

## Scope

This chunk is a narrow slice of a generated Rust UI parser stress test. The requested range contains exactly 97 lines, and every line is a single nested call opener:

```rust
__nat_succ(
```

There are no function, type, macro, match, let, or control-flow boundaries inside this chunk. It is part of a much larger Peano-style natural-number literal in `Program::CertiCoq_Benchmarks_lib_Binom_main`, specifically the second generated literal used in the construction of local variable `b`.

Within the second literal, 1,303 `__nat_succ(` calls occur before this chunk, so these lines represent successor layers 1,304 through 1,400 of that literal. The expression continues past line 4275 and eventually bottoms out at a `0` followed by a long run of closing parentheses on line 4877.

## APIs And Data Contract

The only API referenced directly by this chunk is `__nat_succ(x: u64) -> u64`, defined near the top of the file. It increments a `u64` with `checked_add(1).unwrap()`, so the generated Peano literal is evaluated as repeated checked integer addition.

The surrounding call contract is outside this chunk but visible nearby:

- `CertiCoq_Benchmarks_lib_Binom_main` builds `b` by calling `self.CertiCoq_Benchmarks_lib_Binom_insert_list(...)`.
- The first argument to `insert_list` is `self.CertiCoq_Benchmarks_lib_Binom_make_list(<huge Peano literal>, nil)`.
- The current chunk contributes only to the `<huge Peano literal>` argument for `make_list`.

The data being represented is not a custom Peano enum at runtime. It is a plain `u64` value encoded syntactically as thousands of nested calls.

## Control Flow

There is no branching or runtime decision point inside lines 4179-4275. Evaluation is strictly nested expression evaluation:

1. Control enters this chunk only after the outer `make_list` argument expression has already opened many preceding `__nat_succ(` calls.
2. Each line in this chunk adds one more call frame around the same eventual base expression.
3. Control leaves the chunk still inside the same unfinished expression; later chunks provide additional nested calls, the base `0`, and the closing parentheses.

At runtime, once the entire expression is evaluated, the result becomes the `n` argument to `CertiCoq_Benchmarks_lib_Binom_make_list`, which recursively builds a list of generated keys before `insert_list` inserts them into the binomial priority queue.

## State

This chunk has no local variables or mutable state. Its only state effect is indirect and delayed: each `__nat_succ` call will add one to the final `u64` literal value if the full expression compiles and evaluates.

The indentation is part of the generated source shape rather than semantic state. It increases by two spaces per line, from 2,614 leading spaces at line 4179 to 2,806 leading spaces at line 4275, reflecting deeper call nesting.

## Dependencies

Direct dependencies visible or required for this chunk are:

- `__nat_succ`, whose checked addition defines the behavior of each visible call.
- The enclosing `CertiCoq_Benchmarks_lib_Binom_main` function, which owns the expression.
- `CertiCoq_Benchmarks_lib_Binom_make_list`, which consumes the final numeric value.
- Later source lines that provide the base `0` and closing delimiters needed to make these call openers syntactically complete.

The file-level test metadata also matters: this is a `//@ build-pass` parser/compiler survival test with `ignore-tidy-filelength` and `ignore-tidy-linelength`, so the oversized expression is intentional.

## Risks

- Parser stress risk: this chunk intentionally contributes 97 more levels of nested call syntax to an already oversized expression. Parser recursion, parser recovery, formatting tools, and diagnostics can be stressed by this shape.
- Delimiter fragility: every line in this chunk opens a parenthesis that is closed much later. Removing or adding one line requires a corresponding delimiter adjustment far outside the chunk.
- Overflow behavior: `__nat_succ` uses `checked_add(1).unwrap()`. The visible value is far below `u64::MAX`, but the generated pattern would panic if expanded past the checked arithmetic limit.
- Review/tooling risk: extreme indentation and long generated lines near the closing site make diffs hard to inspect and can overwhelm simple text-processing tools.
- Standalone invalidity: lines 4179-4275 are not valid Rust by themselves because they are only the middle of a larger expression.

## Unresolved Cross-Chunk References

- The start of the second `make_list` expression and the assignment to `b` occur before this chunk, beginning around lines 2873-2875.
- The base literal `0`, the closing parentheses for these calls, and the completion of the `make_list`/`insert_list` call occur after this chunk, ending around lines 4877-4881.
- The first generated list assigned to `a` is built in an earlier large Peano literal that closes around line 2868; this chunk does not show whether its size intentionally matches or differs from `b`.
- The final behavior of `CertiCoq_Benchmarks_lib_Binom_main` depends on later lines that merge `a` and `b`, delete the maximum, and return either the extracted key or `0`.


### chunk_0155084366ab_0024 lines 4276-4366

# Chunk Research: chunk_0155084366ab_0024

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 4276-4366

## Scope

This chunk is a middle slice of a very large generated expression inside `Program::CertiCoq_Benchmarks_lib_Binom_main`. The visible lines are 91 consecutive nested calls to `__nat_succ(`. They are not a standalone API, function, block, or statement; they are interior syntax for the second large Peano-style natural-number literal passed to `CertiCoq_Benchmarks_lib_Binom_make_list` while constructing `let b`.

Nearby context shows:

- `CertiCoq_Benchmarks_lib_Binom_main` starts at line 864.
- `let a` is built from a separate 2000-successor Peano literal, ending before line 2873.
- `let b` starts at line 2873 and calls `insert_list(make_list(<huge Peano literal>, nil), empty())`.
- The `let b` Peano literal starts at line 2876 and ends at line 4877.
- This chunk contributes 91 of the 2001 `__nat_succ(` calls in that second literal.

## APIs And Data Shapes

The only directly visible callee in this chunk is `__nat_succ(x: u64) -> u64`, defined earlier in the file. It wraps `x.checked_add(1).unwrap()`, so every nested frame represents one checked increment in a generated Peano encoding.

The surrounding expression feeds a `u64` argument into `CertiCoq_Benchmarks_lib_Binom_make_list(&self, n: u64, l: &Coq_Init_Datatypes_list<'a, u64>)`. That function recursively builds a list of numeric keys, which is then consumed by `CertiCoq_Benchmarks_lib_Binom_insert_list` to populate a binomial priority queue.

No new public symbols, methods, types, macros, or trait implementations are declared in this range.

## Control Flow

There is no branch, loop, match, closure, or function boundary in the requested range. Control flow is purely expression evaluation:

1. Evaluation is already inside the nested argument expression for `make_list`.
2. Each line opens another `__nat_succ(` call around the still-unseen inner expression.
3. The innermost value and all closing delimiters occur later, outside this chunk.
4. At runtime, once the literal is evaluated, the resulting `u64` is passed to `make_list`; that subsequent list-building and queue insertion logic is outside this range.

Because Rust evaluates function arguments before the outer call, these frames form a deep call chain of checked additions. The chunk itself cannot be evaluated independently because it has only opening calls.

## State And Allocation

This slice introduces no local bindings and performs no direct allocation. It contributes to the numeric value of the generated `n` argument for `make_list`.

Stateful effects are indirect and outside the chunk:

- `__nat_succ` can panic through `unwrap()` if `checked_add` overflows, though the surrounding generated literal size is far below `u64::MAX`.
- `make_list` later allocates list nodes through `Program::alloc`.
- `insert_list` later mutates no in-place state, but builds new queue/list/tree structures by leaking boxes through the `Program` allocator helper.

## Dependencies

This chunk depends on earlier definitions:

- `__nat_succ`, for checked successor construction.
- `Program::CertiCoq_Benchmarks_lib_Binom_main`, whose expression body contains this syntax.
- `Program::CertiCoq_Benchmarks_lib_Binom_make_list`, which receives the completed numeric literal.
- `Coq_Init_Datatypes_list` and `PhantomData`, visible after the huge literal when the nil list argument is allocated.

It also depends structurally on neighboring chunks because the requested range is an unterminated fragment of one expression. The opening calls before line 4276 and the remaining calls plus base value after line 4366 are required for parse balance.

## Risks

- Parser stress is the primary purpose of this area. The line range contains extremely deep nesting and very long lines, so it exercises parser stack behavior, delimiter tracking, and diagnostic resilience.
- The chunk is not syntactically self-contained. Any analysis, formatting, or transformation that treats this slice as an independent Rust fragment will fail because every line opens a call without closing it.
- Tooling risk is high for line-length-sensitive tools. The visible lines are about 2819 to 2999 characters long and are intentionally exempted by file-level tidy comments.
- Runtime stack depth may be significant if this test binary is executed, because the full literal is a nested chain of function calls rather than a simple numeric constant.
- Overflow risk exists in the helper API design (`checked_add(...).unwrap()`), but this particular generated value is small enough that overflow is not expected.

## Unresolved Cross-Chunk References

- The start of the enclosing `let b` expression is before this range at line 2873, and the second Peano literal starts at line 2876.
- The base `0`, closing parentheses, nil-list allocation, and `empty()` queue argument appear after this range, ending the literal at line 4877 and completing the call around lines 4878-4881.
- The merged report should connect this chunk with adjacent chunks covering lines 2876-4275 and 4367-4877, because together they form one 2001-successor argument to `CertiCoq_Benchmarks_lib_Binom_make_list`.
- The observable test behavior is completed later by merging queues `a` and `b`, deleting the maximum, and printing the result from `main`; none of that behavior is visible in this chunk.


### chunk_58541342eef8_0025 lines 4367-4451

# Chunk Research: chunk_58541342eef8_0025

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`  
Line range: 4367-4451

## Scope

This chunk is a narrow middle slice of a Rust parser stress test. It contains no item definitions, local bindings, match arms, closures, or completed statements. Every line in the requested range is one additional nested call to `__nat_succ(`, continuing a very large Peano-style natural-number expression inside `Program::CertiCoq_Benchmarks_lib_Binom_main`.

The visible chunk contributes 85 lines and each line opens one more function-call delimiter. There are 85 occurrences of `__nat_succ(`, 85 opening parentheses, and no closing parentheses in this range. The range therefore cannot be parsed or understood as a standalone Rust expression; it is a continuation of a call chain that begins before line 4367 and closes after line 4451.

## APIs

The only API directly referenced in this chunk is:

- `__nat_succ(x: u64) -> u64`: a helper defined near the top of the file as `x.checked_add(1).unwrap()`. The nested calls encode a large natural-number literal by repeatedly adding one to a final base value.

The enclosing API, visible from surrounding context, is:

- `Program::CertiCoq_Benchmarks_lib_Binom_main(&self) -> CertiCoq_Benchmarks_lib_Binom_key<'a>`: builds binomial-queue test data using `CertiCoq_Benchmarks_lib_Binom_make_list`, `CertiCoq_Benchmarks_lib_Binom_insert_list`, queue merge/delete helpers, and returns a `u64` key.

This chunk exports no new public surface. Its practical role is to exercise parser survival with an extremely deep expression tree generated from CertiCoq/Gallina-style Peano numerals.

## Control Flow

There is no branch or loop inside the requested lines. Evaluation, once the enclosing expression is compiled and run, is ordinary nested function-call evaluation:

1. Control enters `CertiCoq_Benchmarks_lib_Binom_main` before this chunk.
2. The first argument to `CertiCoq_Benchmarks_lib_Binom_make_list` is constructed as a deep nest of `__nat_succ(...)` calls.
3. Lines 4367-4451 add 85 more layers to that in-progress numeric construction.
4. The innermost base value and the matching close delimiters appear after this chunk.
5. The resulting `u64` value is passed onward to `CertiCoq_Benchmarks_lib_Binom_make_list`.

Because all lines are open calls, this chunk's control-flow meaning depends entirely on earlier and later chunks. By itself, it is syntactically incomplete.

## State

This chunk introduces no named state. It mutates no local variables, heap objects, list nodes, trees, queues, or fields.

The only runtime state effect is delayed until the enclosing expression evaluates: each `__nat_succ` layer adds one to the value returned by the deeper expression. Since `__nat_succ` uses `checked_add(1).unwrap()`, every layer also preserves an overflow panic point if the accumulated value exceeds `u64::MAX`. In the intended generated test, the total depth is finite and apparently chosen to remain within `u64`, so the more relevant state impact is parser/type-checker stack pressure rather than application data mutation.

## Dependencies

Direct dependencies visible from this range:

- The local `__nat_succ` helper.
- The still-open outer expression started before line 4367.
- The continuation after line 4451 that supplies the innermost argument and closes the nested calls.

Surrounding-file dependencies:

- `CertiCoq_Benchmarks_lib_Binom_main` uses the final numeric value as the length/count argument to `CertiCoq_Benchmarks_lib_Binom_make_list`.
- `CertiCoq_Benchmarks_lib_Binom_make_list` and `CertiCoq_Benchmarks_lib_Binom_insert_list` turn that value into input data for the binomial queue benchmark.
- The file-level test directive is `//@ build-pass`, so the compiler behavior under test is successful parsing/building of this oversized generated Rust source.

No external crates are involved in this chunk. The file intentionally strips a prior `bumpalo` dependency and uses local allocation helpers elsewhere.

## Risks

- Parser and formatter stress: the line range is part of a multi-thousand-line nested expression. Any tool that recursively parses, formats, pretty-prints, or analyzes expression nesting may hit recursion limits, stack pressure, or severe performance costs.
- Syntactic fragility: deleting or moving any one of these lines changes the final Peano numeral and may unbalance the surrounding expression if corresponding closing delimiters are not adjusted later.
- Runtime overflow is theoretically possible because `__nat_succ` unwraps `checked_add`; the total generated numeral must stay within `u64`.
- Diagnostic quality is the purpose of the test. If a compiler parser regression mishandles deep call nesting, errors may be reported far from the actual stress point because this chunk has no local semantic landmarks.
- Line length and indentation are intentionally extreme. Generic text processing that assumes normal line lengths can produce truncated output or high memory use.

## Unresolved Cross-Chunk References

- The start of the nested `__nat_succ` chain is before line 4367, inside the first argument to `self.CertiCoq_Benchmarks_lib_Binom_make_list(` in `CertiCoq_Benchmarks_lib_Binom_main`.
- The base value for this Peano numeral is not in the requested range. Surrounding context shows the chain eventually closes around a `0` after many more successor calls.
- The matching close parentheses for the 85 open calls in this chunk are after line 4451, with the large close run appearing near the end of the expression before the later `self.alloc(Coq_Init_Datatypes_list::nil(...))` argument.
- The semantic consumer of the completed numeric value is `CertiCoq_Benchmarks_lib_Binom_make_list`; its implementation and queue effects are outside this chunk.
- The final benchmark result flows through later calls to `CertiCoq_Benchmarks_lib_Binom_insert_list`, `CertiCoq_Benchmarks_lib_Binom_merge`, and `CertiCoq_Benchmarks_lib_Binom_delete_max`, all outside the requested range.


### chunk_cee239021bfd_0026 lines 4452-4532

# Chunk Research: chunk_cee239021bfd_0026

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 4452-4532

## Scope

This chunk is a contiguous middle segment of a deliberately oversized Rust parser test. Lines 4452-4532 contain 81 consecutive lines, each consisting of one nested `__nat_succ(` call. The chunk is not a standalone item; it is embedded inside `Program::CertiCoq_Benchmarks_lib_Binom_main`, in the first argument passed to `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)`, which is then passed into `self.CertiCoq_Benchmarks_lib_Binom_insert_list(...)` for the local binding `a`.

## APIs And Symbols

- `__nat_succ(x: u64) -> u64` is the only directly referenced API in this chunk. It is defined earlier in the file and returns `x.checked_add(1).unwrap()`.
- The surrounding expression belongs to `Program::CertiCoq_Benchmarks_lib_Binom_main(&'a self) -> CertiCoq_Benchmarks_lib_Binom_key<'a>`.
- The chunk contributes to the `n: u64` parameter of `CertiCoq_Benchmarks_lib_Binom_make_list(&'a self, n: u64, l: &'a Coq_Init_Datatypes_list<'a, u64>)`.
- No new functions, methods, types, traits, impls, modules, macros, or public exports are declared within this line range.

## Control Flow

There is no local branching, matching, looping, return, closure creation, or macro invocation visible inside the chunk. Its control flow effect is purely expression nesting:

- each line opens one more function-call frame around the expression that continues in later chunks;
- evaluation at runtime will enter these `__nat_succ` calls only after the innermost expression at the tail of the much larger nested expression has been evaluated;
- each outer call then performs one checked increment while unwinding the nested call chain.

The increasing indentation from 3160 spaces at line 4452 to 3320 spaces at line 4532 confirms this is an opening-call region, not a closing-call region.

## State And Data

The chunk introduces no variables and mutates no state. Its only data contribution is numeric: it adds 81 Peano successor layers to a larger compile-time-written `u64` expression. Because `__nat_succ` uses `checked_add(1).unwrap()`, each layer is overflow-checked at runtime. The resulting numeric value is used by the enclosing `make_list` call to determine the size/content generation path for a Coq-style linked list allocated through `Program::alloc` outside this chunk.

The chunk also contributes substantial syntactic state for the parser: 81 open parentheses remain unresolved at line 4532 and must be closed by later chunks.

## Dependencies

- Depends on the earlier top-level helper `__nat_succ`.
- Depends on the outer `CertiCoq_Benchmarks_lib_Binom_main` expression started before this chunk.
- Indirectly affects later calls to `CertiCoq_Benchmarks_lib_Binom_make_list`, `CertiCoq_Benchmarks_lib_Binom_insert_list`, and the binomial queue workflow that computes `a`, merges it with another queue, and deletes the maximum.
- Depends on Rust parser/type-checker support for extremely deep function-call nesting and extremely long physical lines/indentation in a UI test marked `//@ build-pass`.

## Risks

- Parser and AST construction stress: this chunk adds 81 nested calls within a much larger expression, increasing recursion/stack pressure in parsing, lowering, formatting diagnostics, and later compiler phases.
- Runtime overflow risk is theoretically present because `__nat_succ` unwraps `checked_add`; whether it can panic depends on the full number of successor layers across all chunks. This chunk alone is far below `u64::MAX`.
- The chunk has no semantic guardrails of its own. Any missing open or close parenthesis in adjacent chunks would make this region invalid, but the local lines cannot be validated independently.
- Tooling risk is high for naive line-based tools because the indentation is thousands of spaces wide and the full source intentionally ignores tidy line length/file length constraints.

## Unresolved Cross-Chunk References

- The start of the nested expression is before line 4452, beginning in `CertiCoq_Benchmarks_lib_Binom_main` around the `make_list(__nat_succ(...` call.
- The innermost base value and the long closing-parenthesis sequence appear after this chunk; nearby later context shows the expression eventually reaches `0` and closes the successor chain before passing a nil list allocation and `self.CertiCoq_Benchmarks_lib_Binom_empty()` into the enclosing calls.
- The exact total numeric argument to `make_list` cannot be determined from this chunk alone; it requires counting all `__nat_succ` layers across the surrounding chunks.


### chunk_c8525eec5a3d_0027 lines 4533-4609

# Chunk Research: chunk_c8525eec5a3d_0027

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 4533-4609

## Scope

This chunk is a middle segment of the generated Rust parser stress test `survive-peano-lesson-queue.rs`. The visible lines are all nested calls to `__nat_succ(`, with indentation increasing by two columns per line. The chunk does not begin or end at an expression boundary; it is embedded inside the large numeric argument passed by `CertiCoq_Benchmarks_lib_Binom_main` into `CertiCoq_Benchmarks_lib_Binom_make_list`.

## APIs

No new APIs, types, traits, impl blocks, macros, or functions are declared in lines 4533-4609.

The only directly referenced API in this range is:

- `__nat_succ(x: u64) -> u64`: defined near the start of the file, implemented as `x.checked_add(1).unwrap()`.

From surrounding context, this expression is inside:

- `Program::CertiCoq_Benchmarks_lib_Binom_main(&'a self) -> CertiCoq_Benchmarks_lib_Binom_key<'a>`
- The first argument of `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)`
- The broader call chain `make_list(..., nil) -> insert_list(..., empty)`, later followed by a second similar list construction, merge, and delete-max operation.

## Control Flow

The chunk contributes a straight-line expression only. Each line opens one more `__nat_succ(` call, so evaluation is conceptually a long chain of checked increments once the innermost base value is reached in a later chunk.

There is no branching, matching, looping, early return, closure creation, allocation, or macro expansion visible within lines 4533-4609 themselves. Runtime control flow through this slice is therefore just nested function-call evaluation.

## State

No local variables are introduced or mutated in this chunk. No fields are read or written. The relevant state is implicit in the expression stack:

- Each line adds one pending successor application.
- Lines 4533-4609 add 77 additional successor layers to the enclosing Peano-style natural-number literal.
- The effective numeric value cannot be finalized from this chunk alone because both the preceding successor layers and the later base value/closing parentheses are outside the requested range.

Because `__nat_succ` uses checked arithmetic, each layer depends on the accumulated `u64` value not exceeding `u64::MAX`. For this generated test, the practical concern is compiler/parser survival rather than ordinary business-state mutation.

## Dependencies

Visible dependency:

- `__nat_succ`, which depends on `u64::checked_add` and `Option::unwrap`.

Contextual dependencies from the enclosing expression:

- `Program::CertiCoq_Benchmarks_lib_Binom_make_list`, which consumes the completed `u64` count after all successor calls close.
- `Program::alloc`, `Coq_Init_Datatypes_list::nil`, and `PhantomData`, visible after the huge expression closes in a later range as construction of the list seed.
- Binomial-queue helpers used by `CertiCoq_Benchmarks_lib_Binom_main`, including `insert_list`, `empty`, `merge`, and `delete_max`, are downstream consumers of the list created from this count.

## Risks

- Parser and frontend stress: every line in this chunk deepens a single nested call expression. This is likely the intended regression coverage for gracefully handling extremely deep generated Peano-style code.
- Formatting and line-length pressure: indentation reaches thousands of spaces in this range, and the file explicitly opts out of tidy file-length and line-length checks. Tooling that assumes normal line widths may truncate, wrap poorly, or consume excessive memory.
- Stack/recursion pressure: compiler parsing, AST construction, pretty-printing, diagnostics, or later analysis passes may be stressed by the deeply nested expression even though the runtime behavior is simple.
- Runtime overflow is theoretically possible through `checked_add(...).unwrap()` if the full successor chain exceeds `u64::MAX`, but the visible chunk alone cannot establish the final count.

## Unresolved Cross-Chunk References

- The beginning of the enclosing `__nat_succ` chain is before line 4533, starting in `CertiCoq_Benchmarks_lib_Binom_main` near the call to `CertiCoq_Benchmarks_lib_Binom_make_list`.
- The base literal and the closing parentheses for this expression are after line 4609; nearby later context shows the chain eventually closes around a `0` literal before the list seed argument.
- The exact numeric count represented by the full Peano chain requires summing successor layers across neighboring chunks.
- The semantic effect on the binomial queue result is determined by the complete `main` function body outside this chunk, especially the second generated list construction, merge, and delete-max handling.


### chunk_c8e6e54afd12_0028 lines 4610-4683

# Chunk Research: chunk_c8e6e54afd12_0028

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 4610-4683

## Chunk Summary

This chunk is a contiguous middle segment of a generated Peano-style numeric literal inside `Program::CertiCoq_Benchmarks_lib_Binom_main`. Every line in the requested range is a nested call opener of the form `__nat_succ(`. The chunk does not introduce a new item, binding, match arm, branch, or closing delimiter; it extends a larger expression that begins before line 4610 and ends after line 4683.

The enclosing expression is the second workload construction in `CertiCoq_Benchmarks_lib_Binom_main`: `let b = self.CertiCoq_Benchmarks_lib_Binom_insert_list(self.CertiCoq_Benchmarks_lib_Binom_make_list(<large nat>, nil), empty());`. The visible lines contribute 74 additional successor applications to the `<large nat>` argument passed to `CertiCoq_Benchmarks_lib_Binom_make_list`.

## APIs And Symbols

- `__nat_succ(x: u64) -> u64`: the only directly visible API in this chunk. Each line opens one call and passes the result of the next nested expression as its argument.
- `Program::CertiCoq_Benchmarks_lib_Binom_main(&self) -> CertiCoq_Benchmarks_lib_Binom_key`: the enclosing method, visible from surrounding lines, owns the `let b` construction that contains this chunk.
- `Program::CertiCoq_Benchmarks_lib_Binom_make_list`: the larger call receiving the fully evaluated nested `__nat_succ(...0...)` value as its `n` argument.
- `Program::CertiCoq_Benchmarks_lib_Binom_insert_list`: the larger call consuming the generated list and inserting it into an empty priority queue.

No type definitions, traits, macros, closures, or public interfaces are declared in lines 4610-4683.

## Control Flow

There is no local control-flow decision in the chunk. The only runtime behavior represented by these lines is straight-line nested function application. Evaluation will eventually start from the innermost base value in a later line, then unwind outward through every `__nat_succ` call, incrementing a `u64` once per level.

Because the chunk contains only opening calls, its executable meaning depends on previous chunks for the outer call context and later chunks for the innermost base value and closing delimiters. Locally, the parser state is an increasingly deep expression stack.

## State And Data

The chunk mutates no program state directly. It contributes to a temporary `u64` value that becomes the `n` argument of `CertiCoq_Benchmarks_lib_Binom_make_list`. In the enclosing method, that generated list is inserted into the priority queue bound to `b`.

The broader method uses allocator-backed list/tree values through `self.alloc`, but none of those allocations occur inside this exact line range. The visible state effect is therefore indirect: increasing the eventual size/count used by the later list-building call.

## Dependencies

- Depends on the top-level helper `__nat_succ`, which is defined earlier in the file and performs successor arithmetic for natural numbers represented as `u64`.
- Depends on the enclosing `Program` implementation and `CertiCoq_Benchmarks_lib_Binom_main` expression that began before this chunk.
- Depends on later lines to provide the innermost `0` value and all closing parentheses needed to complete the nested calls.
- The resulting value feeds binomial queue benchmark helpers (`make_list`, `insert_list`, and later `merge`/`delete_max`) outside this chunk.

## Risks

- Parser stress is the main purpose and risk: the chunk is part of thousands of deeply nested function calls with extremely long indentation and delimiter depth.
- Any missing, inserted, or reordered line in this range would change the numeric literal by one successor per line and could also unbalance the surrounding expression if delimiters are edited nearby.
- The runtime expression is deeply nested. Although each `__nat_succ` call is simple, the source shape stresses compiler parsing, formatting, diagnostics, and potentially recursion/stack handling in frontend passes.
- The final value is a `u64`; overflow risk depends on the total successor count in the complete expression and the behavior of `__nat_succ`, not on this chunk alone.

## Unresolved Cross-Chunk References

- The `let b` statement and calls to `insert_list`/`make_list` begin before line 4610, so this chunk cannot by itself identify all arguments or the left-hand binding without neighboring context.
- The innermost base literal and closing delimiter sequence appear after line 4683, so the numeric expression is incomplete within this chunk.
- The later use of `b` in `let c = self.CertiCoq_Benchmarks_lib_Binom_merge(a, b)` and the subsequent `delete_max` call are outside the requested range.
- The exact intended benchmark size for `b` requires the full successor count from the entire enclosing expression; this chunk accounts only for 74 visible `__nat_succ` layers.


### chunk_ed3f4a03a69e_0029 lines 4684-4754

# Chunk Research: chunk_ed3f4a03a69e_0029

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 4684-4754

## Scope

This chunk is a narrow middle slice of the generated Rust UI parser stress test `survive-peano-lesson-queue.rs`. The file is a `//@ build-pass` test derived from CertiCoq/Gallina output for a binomial queue benchmark, with intentionally pathological Peano-style natural-number encoding.

Lines 4684-4754 are not a standalone Rust item. They are 71 consecutive, deeply indented occurrences of:

```rust
__nat_succ(
```

The line range sits inside `Program::CertiCoq_Benchmarks_lib_Binom_main`, which begins earlier in the file. In surrounding context, this range is part of one enormous nested expression passed through `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)` and then into `self.CertiCoq_Benchmarks_lib_Binom_insert_list(...)` while constructing priority queue `a`.

## APIs

No new APIs, methods, traits, types, modules, or macros are declared in this chunk.

The only directly referenced API is `__nat_succ(x: u64) -> u64`, defined near the top of the file. Each visible line opens another call to this helper. In the complete expression, those nested calls encode a Peano natural number over `u64`: the eventual value is computed by starting from a later base `0` and applying `__nat_succ` once for every open successor frame.

Relevant surrounding APIs outside the line range include:

- `__nat_succ`, which uses `x.checked_add(1).unwrap()`.
- `Program::CertiCoq_Benchmarks_lib_Binom_make_list`, which consumes the final `u64` count and a list accumulator.
- `Program::CertiCoq_Benchmarks_lib_Binom_insert_list`, which inserts the generated list into a binomial priority queue.
- `Program::CertiCoq_Benchmarks_lib_Binom_main`, the containing method.

## Control Flow

This chunk has no completed branch, loop, match, function body, or balanced expression of its own. Its control-flow role is to extend a left-deep function-call expression:

1. Earlier chunks open `CertiCoq_Benchmarks_lib_Binom_main`, bind `let a =`, call `insert_list`, call `make_list`, and begin the nested successor chain.
2. Lines 4684-4754 add 71 more `__nat_succ(` frames.
3. Later chunks continue the same chain until the innermost `0` appears, followed by the closing parentheses that complete all pending calls.

At runtime, after the complete expression is parsed, argument evaluation proceeds from the innermost base value outward. Each `__nat_succ` call increments the previous result by one. The local chunk therefore contributes additional call depth and additional numeric increments, but no independent runtime path.

The main behavioral purpose is parser/build stress: this range adds substantial nesting and very long generated indentation, helping exercise rustc's ability to parse and lower extremely deep generated source without crashing.

## State

The chunk introduces no local bindings and performs no visible mutation. It does not allocate directly, update the binomial queue directly, or touch global state.

Its state contribution is syntactic and numeric:

- Syntactically, it adds 71 unclosed function-call frames to the surrounding expression.
- Numerically, assuming the full expression is completed normally, it adds 71 successor increments to the eventual `u64` argument passed to `make_list`.

The only value flowing through the visible calls is the `u64` handled by `__nat_succ`. Overflow behavior is inherited from `checked_add(1).unwrap()`: a whole-expression successor depth above `u64::MAX` would panic. This test is pathological for parser depth and line length, not for the numeric range.

## Dependencies

Direct dependency visible in this chunk:

- `__nat_succ`: every line opens one call to this helper.

Contextual dependencies required to interpret the chunk:

- The containing `impl<'a> Program` and `Program::CertiCoq_Benchmarks_lib_Binom_main`.
- Earlier generated list and binomial-queue definitions, including `Coq_Init_Datatypes_list`, `CertiCoq_Benchmarks_lib_Binom_tree`, and `CertiCoq_Benchmarks_lib_Binom_priqueue`.
- `Program::CertiCoq_Benchmarks_lib_Binom_make_list`, which receives the final successor-chain result.
- `Program::CertiCoq_Benchmarks_lib_Binom_insert_list`, which receives the list generated from that count.
- Later chunks containing the innermost base `0` and the closing delimiters for the nested calls.

The chunk has no direct standard-library or external-crate calls. The full file uses `std::marker::PhantomData` and generated allocation helpers elsewhere, but those are not touched directly by lines 4684-4754.

## Risks And Invariants

- The range is intentionally syntactically incomplete. A chunk-only parser should see many unclosed `__nat_succ(` calls; balance is restored only in later chunks.
- The exact number of successor frames is semantically relevant to the generated benchmark input. Removing, duplicating, or collapsing these lines changes the argument to `make_list`.
- Replacing the chain with a numeric literal, loop, constant, or helper would likely defeat this UI test's parser-stress purpose even if it preserved the computed runtime value.
- The line lengths and indentation are intentionally extreme. The file-level tidy exemptions are part of the test setup, not accidental style debt.
- Since every line opens a call and none closes one, merge logic must not treat this chunk as an independent expression, statement, or control-flow unit.
- Runtime stack or compile-time recursion/depth concerns belong to the whole successor expression, not to these 71 lines in isolation.

## Unresolved Cross-Chunk References

- The start of the containing expression is before this range, including `let a =`, `insert_list`, `make_list`, and thousands of earlier `__nat_succ(` calls.
- The immediately preceding chunk `chunk_c8e6e54afd12_0028` ends at line 4683 and is the direct predecessor in the same successor chain.
- The immediately following chunk `chunk_56c64f8cb674_0030` starts at line 4755 and continues the same successor chain.
- The innermost `0` and the closing parentheses that complete the expression appear later, near the end of `CertiCoq_Benchmarks_lib_Binom_main`.
- Subsequent queue construction, merge, `delete_max`, and final match result are outside this chunk and must be summarized from later chunks during the per-file merge.


### chunk_56c64f8cb674_0030 lines 4755-4823

# Chunk Research: chunk_56c64f8cb674_0030

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 4755-4823

## Scope

This chunk is a middle slice of a single oversized Rust expression in `CertiCoq_Benchmarks_lib_Binom_main`. The visible lines are 69 consecutive, deeply indented calls to:

```rust
__nat_succ(
```

No function, type, macro, module, trait, impl boundary, match arm, variable binding, or closing delimiter is introduced or completed inside this range. The chunk is part of the generated Peano numeral used as the first argument to `self.CertiCoq_Benchmarks_lib_Binom_make_list(...)`.

## APIs And Data Defined

This chunk defines no new API surface. It does not export symbols, bind locals, declare data structures, or add trait/type implementations.

The visible API dependency is `__nat_succ(x: u64) -> u64`, defined earlier in the same file. Each visible line applies one more successor layer to the nested numeric expression. In context, the full expression is a compile-time-written, runtime-evaluated Peano-style literal that eventually bottoms out at `0` after later lines and becomes a `u64` count passed to `CertiCoq_Benchmarks_lib_Binom_make_list`.

## Control Flow

There is no branch, loop, match, early return, or closure in the chunk itself. Runtime control flow is straight-line evaluation of nested function calls:

1. Evaluation proceeds from the innermost `0` outside this chunk upward through many `__nat_succ` frames.
2. This chunk contributes 69 outer successor frames in that call chain.
3. The computed `u64` value flows into `CertiCoq_Benchmarks_lib_Binom_make_list`, which recursively builds a Coq-style list.
4. The resulting list is later inserted into a binomial priority queue by `CertiCoq_Benchmarks_lib_Binom_insert_list`.

Because this is nested syntax rather than a loop, the Rust parser must preserve delimiter depth and expression nesting across chunk boundaries.

## State And Data Effects

The chunk has no direct mutable state, allocation, borrowing operation, or side effect beyond calling `__nat_succ` at runtime. The helper uses `x.checked_add(1).unwrap()`, so each successor layer performs checked `u64` addition and can panic if the value overflows.

In the enclosing function, the final numeric value influences how many list nodes `CertiCoq_Benchmarks_lib_Binom_make_list` allocates through `self.alloc`, which leaks boxed values intentionally for the generated benchmark runtime. This chunk is therefore part of the input size driver for later allocation and queue-building work, but it does not allocate directly.

## Dependencies

- `__nat_succ` is defined near the top of the same file and is required for every visible line in this chunk.
- The enclosing function is `Program::CertiCoq_Benchmarks_lib_Binom_main`, which constructs lists and binomial queues.
- The successor expression is the `n: u64` argument to `CertiCoq_Benchmarks_lib_Binom_make_list`.
- `CertiCoq_Benchmarks_lib_Binom_make_list` depends on `__nat_elim!`, `Coq_Init_Datatypes_list::{cons,nil}`, `PhantomData`, and `Program::alloc`.
- Later consumers of the computed list include `CertiCoq_Benchmarks_lib_Binom_insert_list`, `CertiCoq_Benchmarks_lib_Binom_empty`, `CertiCoq_Benchmarks_lib_Binom_merge`, and `CertiCoq_Benchmarks_lib_Binom_delete_max`, all outside this chunk.

## Risks And Invariants

- Delimiter balance is the key invariant. Removing, adding, or moving any visible `__nat_succ(` line would change nesting depth and must be matched by closing delimiters outside the chunk.
- The chunk is intentionally hostile to parser and formatting tools: each successive line is extremely long because indentation grows with nesting depth. Tidy is disabled at file level with `ignore-tidy-linelength` and `ignore-tidy-filelength`.
- Runtime behavior depends on `checked_add(1).unwrap()`. The current generated literal is far below `u64::MAX`, but the pattern would panic if expanded beyond the integer range.
- This code is generated-style benchmark/test input. Manual reformatting could reduce the parser stress value of the test even when semantics appear unchanged.
- The expression spans thousands of lines, so chunk-local inspection cannot prove the full call is balanced or that the final argument list remains intact.

## Unresolved Cross-Chunk References

- Lines before 4755 contain the start of `CertiCoq_Benchmarks_lib_Binom_main`, the `let a =` binding, the call to `CertiCoq_Benchmarks_lib_Binom_insert_list`, the call to `CertiCoq_Benchmarks_lib_Binom_make_list`, and thousands of earlier `__nat_succ(` layers.
- Lines after 4823 continue the same nested successor expression through line 4876, then close it with `0))))...` on line 4877.
- The second argument to `make_list`, visible after the successor expression, is a freshly allocated `Coq_Init_Datatypes_list::nil(PhantomData)`.
- The remaining body of `CertiCoq_Benchmarks_lib_Binom_main` builds `b`, merges queues into `c`, deletes the maximum, and returns either the extracted key or `0`; those semantics are outside this chunk.
- The file-level purpose and parser-test directives are outside this range but explain why this unusually deep Peano expression is preserved.


### chunk_24223e7d6c22_0031 lines 4824-4907

# Chunk Research: chunk_24223e7d6c22_0031

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`  
Line range: 4824-4907

## Scope

This chunk is the final physical slice of the Rust parser UI test `survive-peano-lesson-queue.rs`. It closes the generated `CertiCoq_Benchmarks_lib_Binom_main` benchmark body, defines the public wrapper `CertiCoq_Benchmarks_tests_binom`, closes the `impl<'a> Program` block, and defines the crate `main`.

The first part of the range, lines 4824-4877, is still inside an oversized generated Peano-natural expression. It consists of 53 visible nested `__nat_succ(` calls followed by the terminal `0` and a long run of closing parentheses. This is the tail of a much larger argument passed from the previous chunk into the binomial queue setup. The chunk then allocates an empty `Coq_Init_Datatypes_list::nil`, completes a call to `CertiCoq_Benchmarks_lib_Binom_insert_list`, merges the two generated queues `a` and `b`, deletes the maximum element from the merged queue, and returns that maximum key or `0`.

## APIs And Entry Points

- `CertiCoq_Benchmarks_lib_Binom_main(&'a self) -> CertiCoq_Benchmarks_lib_Binom_key<'a>` is not introduced in this range, but this chunk owns its return path and closing brace. The function returns the key extracted from `delete_max`, where `CertiCoq_Benchmarks_lib_Binom_key<'a>` is an alias for `u64`.
- `CertiCoq_Benchmarks_tests_binom(&'a self) -> CertiCoq_Benchmarks_lib_Binom_key<'a>` is defined entirely in this range. It is a thin wrapper that calls `self.CertiCoq_Benchmarks_lib_Binom_main()`.
- `main()` is defined entirely in this range. It constructs `Program::new()`, invokes `CertiCoq_Benchmarks_tests_binom()`, and prints the result with `println!("{:?}", ...)`.
- The chunk directly invokes or references `__nat_succ`, `self.alloc`, `Coq_Init_Datatypes_list::nil`, `PhantomData`, `CertiCoq_Benchmarks_lib_Binom_empty`, `CertiCoq_Benchmarks_lib_Binom_merge`, `CertiCoq_Benchmarks_lib_Binom_delete_max`, and `__pair_elim`.

No new data types, traits, modules, or macros are defined in this line range.

## Control Flow

The local control flow is straight-line until the final `match`:

1. Finish evaluating a deeply nested Peano literal ending in `0`; each `__nat_succ` increments the inner `u64` with checked arithmetic.
2. Allocate a nil list via `self.alloc(Coq_Init_Datatypes_list::nil(PhantomData))`.
3. Complete construction of queue `b` by passing the generated list and `self.CertiCoq_Benchmarks_lib_Binom_empty()` into an enclosing `CertiCoq_Benchmarks_lib_Binom_insert_list(...)` call whose beginning is outside this chunk.
4. Bind `c` to `self.CertiCoq_Benchmarks_lib_Binom_merge(a, b)`.
5. Call `self.CertiCoq_Benchmarks_lib_Binom_delete_max(c)`.
6. If `delete_max` returns `Some(p)`, destructure the pair with `__pair_elim!(p0, k, { p0 }, p)` and return the first element, the maximum key. The second element `k`, the residual queue, is intentionally ignored by the generated expression.
7. If `delete_max` returns `None`, return `0`.
8. `CertiCoq_Benchmarks_tests_binom` delegates to `CertiCoq_Benchmarks_lib_Binom_main`.
9. `main` prints the delegated result.

The visible branch behavior therefore depends entirely on whether the merged queue `c` is empty. Given the preceding generated list construction, the intended benchmark path is the `Some` arm, but the `None` fallback is present because `delete_max` returns an `Option`.

## State And Data

- All heap-like state is allocated through `Program::alloc`, which leaks `Box<T>` values and returns references with lifetime `'a`. This chunk allocates at least the final nil list node visible at lines 4878-4880; many earlier allocations from the same enclosing expression are outside the range.
- The data being manipulated is a CertiCoq-extracted binomial priority queue represented as `&Coq_Init_Datatypes_list<&CertiCoq_Benchmarks_lib_Binom_tree>`.
- Lines 4824-4877 are data construction rather than algorithmic branching. The 53 visible `__nat_succ` calls are only the end of a much larger Peano-style numeric literal. Each line is intentionally extremely wide and deeply indented to stress parser survival on generated code.
- The queue variables `a` and `b` are local bindings from `CertiCoq_Benchmarks_lib_Binom_main`. `a` is created before this chunk, while `b` is completed here.
- `c` is a local merged queue. It is consumed by `delete_max`, but ownership is reference-based, so this is logical consumption rather than Rust move-based mutation of queue nodes.
- The final observable program state is stdout output from `println!("{:?}", ...)` in `main`.

## Dependencies

This chunk depends on definitions from earlier in the same file:

- `Program`, `Program::new`, and `Program::alloc`.
- The generated list enum `Coq_Init_Datatypes_list` and tree enum `CertiCoq_Benchmarks_lib_Binom_tree`.
- Type alias `CertiCoq_Benchmarks_lib_Binom_key<'a> = u64`.
- Macros `__pair_elim` and `__nat_elim`, plus helper `__nat_succ`.
- Binomial queue functions `CertiCoq_Benchmarks_lib_Binom_insert_list`, `CertiCoq_Benchmarks_lib_Binom_empty`, `CertiCoq_Benchmarks_lib_Binom_merge`, and `CertiCoq_Benchmarks_lib_Binom_delete_max`.
- `std::marker::PhantomData` imported at file top.
- The standard `println!` macro and `Debug` formatting for `u64`.

The chunk also relies on the earlier part of `CertiCoq_Benchmarks_lib_Binom_main` for the declarations of `a` and `b` and for the beginning of the enormous `make_list`/`insert_list` expression that this range closes.

## Risks And Edge Cases

- Parser stress is the point of the test. The visible lines are extremely long, deeply nested, and close a huge expression that began thousands of lines earlier. Formatting, wrapping, or mechanically refactoring this chunk could invalidate the test's intended coverage.
- `__nat_succ` uses `checked_add(1).unwrap()`. If a generated Peano literal exceeded `u64::MAX`, evaluation would panic, but the visible literal is intended to remain in range.
- The many nested calls can create heavy parser and type-checker work even though runtime logic is simple. The file explicitly carries `ignore-tidy-filelength` and `ignore-tidy-linelength` comments at the top.
- `Program::alloc` leaks every allocation. This is acceptable for a short UI test executable but is not a reusable memory-management pattern.
- The `Some(p)` arm ignores the second pair element after `delete_max`; this is correct for a benchmark that only reports the removed maximum key, but it means the resulting queue is not observed.
- The `None` arm returns `0`, which is also a valid key value. Callers cannot distinguish an empty queue from a maximum key of zero by return value alone.
- Because `main` constructs a temporary `Program` and calls methods borrowing `&'a self`, the leaked allocations avoid ordinary ownership complexity. Any attempt to remove leaking allocation would require careful lifetime redesign across the generated data structures.

## Unresolved Cross-Chunk References

- The beginning of `CertiCoq_Benchmarks_lib_Binom_main` is outside this chunk, including the construction of `a` and most of the construction of `b`.
- The opening of the nested Peano expression closed at lines 4824-4877 is outside this range. This chunk can count the visible 53 trailing `__nat_succ` calls, but not the full numeric literal without earlier chunks.
- Definitions and semantics of `insert_list`, `make_list`, `merge`, `delete_max`, `join`, `find_max`, and related binomial queue helpers are earlier in the file.
- The test attributes and comments explaining that this is generated CertiCoq code from a Rust parser issue are at the top of the file, outside this range.
- There is no next source chunk for this file: line 4907 is the final line.

