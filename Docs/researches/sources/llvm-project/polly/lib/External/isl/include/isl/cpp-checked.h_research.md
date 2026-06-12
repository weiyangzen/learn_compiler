# Research: sources/llvm-project/polly/lib/External/isl/include/isl/cpp-checked.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_93656d109498_0001: lines 1-5945
- chunk_6e68df4cfd8b_0002: lines 5946-16251
- chunk_8248617426a4_0003: lines 16252-21206

## Synthesized Findings

### chunk_93656d109498_0001 lines 1-5945

# Chunk Research: chunk_93656d109498_0001

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/cpp-checked.h`
Line range: 1-5945

## Scope

This chunk is the front of isl's generated checked C++ binding header. It establishes the `isl::checked` namespace, checked error-state helper types, includes the required isl C headers, forward-declares all wrapper classes, declares the public wrapper API for the full file, and begins inline implementations. The implementation portion visible in this chunk covers `aff`, `aff_list`, `ast_build`, `ast_expr`, `ast_expr_id`, and `ast_expr_int`; line 5945 is only the marker for `ast_expr_op` implementations, whose bodies start in the next chunk.

The file is generated glue over isl's C API. The dominant pattern is a small RAII C++ object owning one `isl_*` pointer, plus overloads that either call the matching `isl_*` C function or convert/delegate to a wider wrapper type such as `pw_aff`, `multi_aff`, `set`, `map`, or union forms.

## APIs And Entry Points

- Header setup:
  - `ISL_CPP_CHECKED` include guard.
  - Standard headers for C allocation/printing, `std::function`, `std::shared_ptr`, streams, strings, and type traits.
  - C++17-only support for `std::any` and `std::optional`.
  - `ISLPP_STRINGIZE`, `ISLPP_ASSERT`, and the `checker` helper used by checked return-value wrappers.
- Checked scalar/status wrappers:
  - `boolean` wraps `isl_bool`, tracks whether the value has been checked, supports `error`, implicit construction from `bool`, `release`, `is_error`, `is_false`, `is_true`, explicit conversion to `bool`, and logical negation.
  - `stat` wraps `isl_stat` and similarly forces callers to inspect/release `ok` or `error` status.
  - `size` wraps `isl_size`, tracks error inspection, and only converts to `unsigned` after checked state has been acknowledged.
  - `ctx` wraps a borrowed/released `isl_ctx *`; under C++17 it provides `free_user` for deleting `std::any` userdata stored in isl IDs.
- isl C dependencies included here:
  - `isl/id.h`, `isl/id_to_id.h`, `isl/space.h`, `isl/val.h`, `isl/aff.h`, `isl/set.h`, `isl/map.h`, `isl/ilp.h`, `isl/union_set.h`, `isl/union_map.h`, `isl/flow.h`, `isl/schedule.h`, `isl/schedule_node.h`, `isl/ast_build.h`, and `isl/fixed_box.h`.
- Wrapper declarations:
  - `aff`, `aff_list`, `ast_build`, `ast_expr`, AST expression subtypes, `ast_node`, AST node subtypes, `basic_map`, `basic_set`, `fixed_box`, `id`, list and map containers, `map`, `multi_*`, `point`, `pw_*`, `schedule`, `schedule_constraints`, `schedule_node` and node subtypes, `set`, `space`, union access/flow/map/set/pw wrappers, `val`, and `val_list`.
  - Each owning wrapper declares `manage(__isl_take isl_X *)` and `manage_copy(__isl_keep isl_X *)` helpers when it maps directly to an owning isl C pointer type.
  - Every owning wrapper exposes the same core lifetime API: default constructor, copy constructor, optional parser/allocator constructors, copy-and-swap assignment, destructor, `copy() const &`, deleted rvalue `copy() &&`, `get()`, `release()`, `is_null()`, and `ctx()`.
- `aff` declarations and visible implementations:
  - Direct affine arithmetic and transforms: `add`, `sub`, `mul`, `div`, `neg`, `ceil`, `floor`, `mod`, `scale`, `scale_down`, `domain_reverse`, `gist`, `gist_params`, `pullback`, `unbind_params_insert_domain`, and `zero_on_domain`.
  - Conversion and widening helpers: `as_aff`, `as_map`, `as_multi_aff`, `as_pw_multi_aff`, `as_set`, `as_union_map`, `to_list`, `to_multi_pw_aff`, `to_union_pw_aff`, and related multi/union conversions.
  - Set construction and comparisons: `eq_set`, `ne_set`, `ge_set`, `gt_set`, `le_set`, `lt_set`, `plain_is_equal`, `plain_is_empty`, `is_cst`, `involves_*`, and `isa_*`.
  - Domain/range/product helpers: `bind`, `bind_domain`, `intersect_domain`, `subtract_domain`, `range_product`, `flat_range_product`, `product`, `range_factor_*`, `range_tuple_id`, `set_range_tuple`, and `reset_range_tuple_id`.
  - Many overloads convert `aff` to `pw_aff` or `multi_aff` and delegate to the broader wrapper implementation.
- `aff_list` declarations and visible implementations:
  - Allocation/parsing, construction from a single `aff`, list mutation (`add`, `clear`, `concat`, `drop`, `insert`, `set_at`), element access (`at`, `get_at`), `size`, and stream printing.
  - `foreach` and `foreach_scc` bridge C callback APIs to `std::function` callbacks returning checked `stat`/`boolean`.
- `ast_build` declarations and visible implementations:
  - Allocation from context, `from_context`, AST expression builders (`access_from`, `call_from`, `expr_from`), AST node builders (`node_from`, `node_from_schedule_map`), and schedule accessors.
  - Persistent callback support for `set_at_each_domain`, with callback storage copied through `copy_callbacks`.
- `ast_expr`, `ast_expr_id`, and `ast_expr_int` declarations and visible implementations:
  - Base `ast_expr` owns `isl_ast_expr *`, supports `to_C_str`, stream printing, and template-based subtype tests/conversions through `isa<T>()` and `as<T>()`.
  - `ast_expr_id` exposes `id()`/`get_id()`.
  - `ast_expr_int` exposes `val()`/`get_val()`.
- Declarations only in this chunk:
  - All `ast_expr_op_*` concrete operation subtypes are declared with static `type` tags but implemented later.
  - `ast_node` and concrete AST node subtypes are declared with traversal, subtype, and accessor APIs, but their bodies are later.
  - The large isl object families (`basic_map`, `basic_set`, `map`, `set`, `space`, `multi_*`, `pw_*`, `schedule*`, `union_*`, `val*`) are declared here but mostly implemented in later chunks.

## Control Flow

Most declarations in lines 222-4510 have no local control flow beyond overload surface and ownership contracts. The active implementation flow starts at line 4512.

Object lifetime flow is uniform. `manage` wraps an owned C pointer without copying. `manage_copy` calls the corresponding `isl_*_copy` before wrapping a borrowed pointer. Copy constructors call `copy()`, destructors free non-null pointers with `isl_*_free`, and assignment uses copy-and-swap so the old pointer is released when the temporary is destroyed. `release()` transfers ownership out and nulls the C++ wrapper pointer.

Checked scalar flow is intentionally fail-fast. `boolean`, `stat`, and `size` share a `checker` through copies. If a value is destroyed without `release()` or an explicit inspection method, `checker::~checker` triggers `ISLPP_ASSERT` and aborts. `boolean::operator bool()` and `size::operator unsigned()` also assert that the state has already been checked and is not an isl error sentinel.

`aff` method flow falls into two categories. Direct wrappers call an isl C function with `copy()` for the receiver and `release()` for consumed arguments, then wrap the result through `manage`. Widening overloads construct a temporary `pw_aff`, `multi_aff`, or another broader wrapper from `*this`, then call the equivalent method on that wrapper. This lets the generated API present rich overloads while centralizing many behaviors in later wrapper families.

`aff_list::foreach` creates stack-local callback data containing the user's `std::function`, defines a C-compatible lambda, converts callback arguments into checked wrappers, releases the checked `stat`, and passes the lambda/data into `isl_aff_list_foreach`. `foreach_scc` does the same for both a `follows` predicate and an SCC callback; its `follows` lambda uses `manage_copy` on borrowed `isl_aff *` arguments, while the SCC callback wraps the received list and releases the returned `stat`.

`ast_build` has the most stateful control flow visible in this chunk. Copy construction and assignment preserve callback storage via `copy_callbacks`. `set_at_each_domain` copies the build object, installs a new shared callback record, and calls `isl_ast_build_set_at_each_domain` with a static thunk. `release()` refuses to release an object with persistent callbacks and reports `isl_error_invalid` via `isl_die`, preventing a dangling C callback pointer into C++ state.

`ast_expr::isa_type` returns a checked error-like `boolean()` on null objects; otherwise it compares `isl_ast_expr_get_type(get())` to the subtype tag. `as<T>()` checks `isa<T>().is_false()` and calls `isl_die` if the wrapper does not hold the requested subtype, then returns the subtype wrapper around a copied pointer. Because `is_false()` marks the `boolean` checked, this path satisfies the checked-state discipline.

String output flow is repeated for implemented wrappers. `operator<<` calls the relevant `isl_*_to_str`, marks the stream bad if a null string is returned, writes the string otherwise, and frees the C allocation with `free`. `ast_expr::to_C_str` calls `isl_ast_expr_to_C_str`, copies into `std::string`, and frees the raw buffer.

## State And Data Structures

- `checker` stores one `bool checked` flag and is shared by copied checked scalar wrappers through `std::shared_ptr`.
- `boolean` stores an `isl_bool`; `stat` stores an `isl_stat`; `size` stores an `isl_size`. Their destructors indirectly enforce that result/error states were consumed.
- `ctx` stores an `isl_ctx *` without owning/freeing it in this chunk. `release()` just transfers the pointer and nulls the wrapper.
- Each object wrapper stores exactly one protected raw pointer member named `ptr`, initialized to `nullptr`, for the corresponding isl C object.
- Subtype wrapper classes such as `ast_expr_id`, `ast_expr_int`, `ast_expr_op_*`, `ast_node_*`, and `schedule_node_*` inherit the base wrapper's pointer and expose a static `type` tag used by the base template `isa`/`as` machinery.
- `ast_build` additionally stores `std::shared_ptr<at_each_domain_data> at_each_domain_data`, where `at_each_domain_data` owns a `std::function<ast_node(ast_node, ast_build)>`.
- Callback bridge functions use stack-local structs holding `std::function` instances for transient callbacks, and shared heap-backed state for persistent `ast_build` callbacks.
- String constructors use `isl_*_read_from_str` where declared/implemented. Numeric convenience overloads often construct `val(ctx(), long)` or `id(ctx(), string)` to reuse primary methods.

## Dependencies

This chunk depends directly on the isl C API and its ownership annotations:

- C object types and functions such as `isl_aff_*`, `isl_aff_list_*`, `isl_ast_build_*`, `isl_ast_expr_*`, `isl_id_*`, `isl_map_*`, `isl_set_*`, `isl_union_map_*`, `isl_schedule_*`, `isl_val_*`, and many more declared through included isl headers.
- isl scalar types and sentinels: `isl_bool`, `isl_bool_true`, `isl_bool_false`, `isl_bool_error`, `isl_stat`, `isl_stat_ok`, `isl_stat_error`, `isl_size`, and `isl_size_error`.
- isl error handling through `isl_die`, `isl_error_invalid`, and context accessors.
- isl ownership annotations such as `__isl_take`, `__isl_keep`, and `__isl_give`; the generated C++ API assumes these contracts are correct.
- Standard C allocation and output for `free`, `fputs`, `stderr`, and `abort`.
- C++ standard library components: `std::function`, `std::shared_ptr`, `std::make_shared`, `std::swap`, `std::ostream`, `std::string`, `std::enable_if`, `std::is_same`, and C++17 `std::any`/`std::optional`.

Declarations in this chunk also depend on later same-header definitions. For example, `aff` delegates many methods to `pw_aff` and `multi_aff`; those types are declared here, but their method bodies are outside this chunk.

## Risks And Edge Cases

- The checked scalar wrappers intentionally abort if users discard `boolean`, `stat`, or `size` values without checking or releasing them. This is useful for generated checked bindings but makes casual use of return values fail-fast.
- `boolean::operator bool()` and `size::operator unsigned()` assert that error state has already been checked; directly writing `if (obj.some_boolean())` without prior inspection may abort even if the underlying value is true/false.
- Most wrapper methods do not guard against `ptr == nullptr`. Calling C API functions through `get()` or `copy()` on null wrappers depends on isl behavior and may crash or propagate errors.
- Ownership correctness is critical. Methods commonly call `copy()` on `this` and `release()` on by-value arguments. Incorrectly reusing a released wrapper, passing the wrong overload, or changing generated ownership annotations would create use-after-free or leaks.
- `ast_build::release()` has a special guard for persistent callbacks. Code that expects to transfer such an object to raw C will receive an isl error instead of ownership transfer.
- `ast_build::operator=` swaps pointers with the by-value temporary and then copies callback state from the temporary. This matches the generated copy-and-swap style but is subtle because callback state must remain aligned with the copied/swapped underlying isl object.
- Callback bridges assume user callbacks return checked `stat`/`boolean` and call `release()`. Exceptions escaping through C callbacks are not handled in this code.
- `ast_expr::as<T>()` calls `isa<T>().is_false()` but does not explicitly handle an error/null result beyond that check. A null expression produces a default error `boolean`; if it is not false, the path may return a subtype wrapper around a copied null pointer or rely on `isl_die` in later operations.
- `to_C_str()` constructs `std::string tmp(res)` without checking for a null `res`, unlike the stream operators. If `isl_ast_expr_to_C_str` returns null, this can dereference a null C string.
- C++17-only `id` userdata APIs are declared here but not implemented in this line range, so ownership and type-safety details for `std::any` userdata need later chunks.
- The header is generated and very large. Manual edits risk breaking consistency between declarations, implementations, ownership annotations, and overload delegation patterns.

## Unresolved Cross-Chunk References

- Line 5945 starts `// implementations for isl::ast_expr_op`; all `ast_expr_op` and `ast_expr_op_*` method bodies are outside this chunk.
- `ast_node`, `ast_node_*`, `ast_node_list`, `basic_map`, `basic_set`, `fixed_box`, `id`, `id_list`, `id_to_ast_expr`, `id_to_id`, `map`, `map_list`, `multi_*`, `point`, `pw_*`, `schedule*`, `set`, `space`, `union_*`, `val`, and `val_list` are declared here but implemented after line 5945.
- Many visible `aff` methods delegate to `pw_aff`, `multi_aff`, `multi_pw_aff`, `union_pw_aff`, or related wrappers whose implementation details are later in the file.
- Template subtype declarations for `ast_node::isa/as` and `schedule_node::isa/as` are visible, but their implementations and exact error behavior are later.
- C++17 `id` userdata constructors and `try_user<T>()`/`user<T>()` are only declared in this chunk.
- Full callback behavior for `ast_node::map_descendant_bottom_up`, `schedule_node` traversal, set/map/list iteration, and other wrapper families must be documented by later chunks.
- The file-level namespace and include guard are not closed in this chunk; this report only covers the opening and first implementation segment.


### chunk_6e68df4cfd8b_0002 lines 5946-16251

# Chunk Research: chunk_6e68df4cfd8b_0002

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/cpp-checked.h`  
Line range: 5946-16251

## Scope

This chunk is a large generated inline implementation region for `isl::checked` C++ wrappers around isl C handles. It starts mid-file in the AST expression operator area, then covers AST nodes/lists, `basic_map`, `basic_set`, ids and id maps, `map`, multi-affine/value types, points, piecewise affine types, schedule objects, and the beginning of `schedule_node`. The chunk ends inside `schedule_node::prefix_schedule_union_map()`, so schedule-node APIs continue in the next chunk.

## APIs Covered

### AST Expression Operator Wrappers

The beginning of the chunk completes `ast_expr_op` and then implements many operation subtype wrappers:

- `ast_expr_op`: copy/swap assignment, type predicates `isa_type<T>()`, `isa<T>()`, subtype cast `as<T>()`, context access, argument access via `arg()`/`get_arg()`, argument count via `n_arg()`/`get_n_arg()`, and stream printing through `isl_ast_expr_to_str`.
- Operator subtypes: `ast_expr_op_access`, `ast_expr_op_add`, `ast_expr_op_address_of`, `ast_expr_op_and`, `ast_expr_op_and_then`, `ast_expr_op_call`, `ast_expr_op_cond`, `ast_expr_op_div`, `ast_expr_op_eq`, `ast_expr_op_fdiv_q`, `ast_expr_op_ge`, `ast_expr_op_gt`, `ast_expr_op_le`, `ast_expr_op_lt`, `ast_expr_op_max`, `ast_expr_op_member`, `ast_expr_op_min`, `ast_expr_op_minus`, `ast_expr_op_mul`, `ast_expr_op_or`, `ast_expr_op_or_else`, `ast_expr_op_pdiv_q`, `ast_expr_op_pdiv_r`, `ast_expr_op_select`, `ast_expr_op_sub`, and `ast_expr_op_zdiv_r`.
- Each subtype is mostly a thin wrapper over the base `isl_ast_expr *`: constructors, assignment, `ctx()`, and `operator<<` using `isl_ast_expr_to_str`.

### AST Node Wrappers

`ast_node` is a full owning wrapper over `isl_ast_node *`, with:

- `manage()` and `manage_copy()` helpers.
- RAII state: default null construction, owning construction, copy construction through `copy()`, copy-and-swap assignment, destructor freeing with `isl_ast_node_free`, `copy()`, `get()`, `release()`, and `is_null()`.
- Type tests and subtype conversion through `isa_type<T>()`, `isa<T>()`, and `as<T>()`, using `isl_ast_node_get_type()` and `isl_die()` on invalid casts.
- Tree transformation with `map_descendant_bottom_up(std::function<ast_node(ast_node)>)`.
- String/code/list conversions: `to_C_str()` and `to_list()`.
- Stream printing with `isl_ast_node_to_str`.

Subtype wrappers in this chunk include:

- `ast_node_block`: `children()`/`get_children()`.
- `ast_node_for`: `body`, `cond`, `inc`, `init`, `iterator`, plus `is_degenerate()`.
- `ast_node_if`: condition, then/else nodes, and `has_else_node()`.
- `ast_node_mark`: marker `id()` and wrapped `node()`.
- `ast_node_user`: user expression `expr()`.

`ast_node_list` is a list container wrapper over `isl_ast_node_list *`, with allocation/from-element constructors, RAII ownership, `add`, `at`, `clear`, `concat`, `drop`, `insert`, `set_at`, `size`, `foreach`, `foreach_scc`, and stream output.

### Basic Map and Basic Set

`basic_map` wraps `isl_basic_map *` and exposes a very broad API. Some methods call basic-map-specific C functions, while many widen to `isl::checked::map(*this)` and delegate to the richer `map` overload set.

Main visible `basic_map` groups:

- Ownership/context/printing: RAII helpers, `ctx()`, `is_null()`, stream output via `isl_basic_map_to_str`.
- Algebra and shape: `affine_hull`, `polyhedral_hull`, `unshifted_simple_hull`, `detect_equalities`, `flatten`, `flatten_domain`, `flatten_range`, `reverse`, `sample`, `wrap`, `zip`, `curry`, `uncurry`.
- Domain/range operations: `domain`, `range`, `apply_domain`, `apply_range`, `domain_product`, `range_product`, factor/reverse variants, tuple id/dim access, tuple setters, range lattice/fixed-box helpers.
- Set/map composition: `intersect`, `unite`, `subtract`, `gist`, `gist_domain`, `gist_range`, `gist_params`, `intersect_domain`, `intersect_range`, `intersect_params`.
- Conversion and extraction: `as_map`, `as_pw_multi_aff`, `as_multi_union_pw_aff`, `to_union_map`, `to_list`, `map_list`, `domain_map`, `range_map`.
- Queries: emptiness, equality, subset, strict subset, disjointness, bijective/injective/single-valued checks, `isa_map`, `has_domain_tuple_id`, `has_range_tuple_id`, counts.
- Bounds and preimages: `eq_at`, lex comparisons, `lexmax`, `lexmin`, lower/upper bounds, preimage domain/range over affine and piecewise affine wrappers.

`basic_set` mirrors this style for `isl_basic_set *`, with direct basic-set operations and many delegations through `isl::checked::set(*this)`. Main groups include:

- Hulls/equality/emptiness/subset/disjointness/singleton/wrapping checks.
- `apply`, `bind`, `coalesce`, `complement`, `compute_divs`, `flatten`, `identity`, `indicator_function`, `insert_domain`.
- `intersect`, `unite`, `subtract`, `gist`, parameter operations, projections, bounds, lattice/fixed-box helpers, sampling, point/list conversion, wrapping/unwrapping, product, translation.
- Numeric helpers such as `dim_max_val`, `dim_min_val`, `max_val`, `min_val`, `stride`, and fixed-value conversions.

### Fixed Boxes, Ids, and Id Maps

`fixed_box` wraps `isl_fixed_box *` and exposes validity/equality queries plus `offset()`, `size()`, and `space()` accessors.

`id` wraps `isl_id *` with `name()`/`get_name()`, `to_list()`, and conditional C++ user-pointer helpers under `#if __cplusplus >= 201703L`:

- `try_user<T>()` returns `std::optional<T>` only if the isl id has a user pointer, the free hook is `ctx::free_user`, and `std::any_cast<T>` succeeds.
- `user<T>()` raises isl errors via `isl_die()` if the user pointer is missing, not attached by this C++ interface, or not of the requested type.

`id_list` is a list wrapper with standard list operations and overloads that construct ids from `std::string`.

`id_to_ast_expr` and `id_to_id` are map-like wrappers with equality and `set()` operations. They include convenience overloads that convert string keys and values to `id` using the wrapper context.

### Map and Map List

`map` wraps `isl_map *` and is the central overload target for many `basic_map` calls. The visible API covers:

- Static constructors: `empty(space)` and `universe(space)`.
- Algebra/composition: apply domain/range, bind domain/range, coalesce, complement, compute divs, curry/uncurry, deltas, domain/range factorization, domain/range products, reverse, product, fixed powers, union, subtraction, hulls, equality detection.
- Domain/range access: `domain`, `range`, tuple ids/dims, tuple setters, range lattice/simple fixed boxes, domain/range maps, wrapping, zipping.
- Intersections: with map/basic_map/union_map, domain/range set-like constraints, wrapped-domain variants, factor-domain/range variants, params.
- Queries: empty/equal/subset/strict-subset/disjoint/bijective/injective/single-valued, tuple id presence, count, `isa_map`.
- Bounds/preimage/conversion: `eq_at`, lex comparisons, lexmin/lexmax, lower/upper bounds, preimage domain/range, `as_pw_multi_aff`, `as_multi_union_pw_aff`, `as_union_pw_multi_aff`, `to_union_map`, `to_list`, `map_list`.
- Iteration: `foreach_basic_map` and `foreach_map`.

`map_list` is the usual generated list wrapper for `isl_map_list *`, with RAII management, `add`, `at`, `clear`, `concat`, `drop`, `insert`, `set_at`, `foreach`, `foreach_scc`, `size`, and stream output.

### Multi Affine, Multi Id, Multi Piecewise Affine, Multi Union Piecewise Affine, Multi Val

`multi_aff` wraps `isl_multi_aff *`. It includes scalar/vector arithmetic, conversion to maps/sets/piecewise/union forms, access and replacement of elements, domain/range transformations, products, pullbacks, range tuple metadata, scale/scale_down, bind/unbind, identity and zero factories, piece iteration through delegated `pw_multi_aff`, and compatibility overloads for `aff`, `multi_pw_aff`, `pw_multi_aff`, `multi_union_pw_aff`, and `union_pw_multi_aff`.

`multi_id` wraps `isl_multi_id *` with element access/replacement, list conversion, flat/range products, equality, size, and space access.

`multi_pw_aff` wraps `isl_multi_pw_aff *` and provides many of the same operations as `multi_aff`, specialized for piecewise affine ranges: arithmetic, constants, map/set conversion, bind/domain operations, domain intersection/subtraction, gist, range products, pullbacks, min/max, tuple metadata, list conversion, and conversions to `multi_aff`, `multi_union_pw_aff`, and `union_pw_multi_aff`.

`multi_union_pw_aff` wraps `isl_multi_union_pw_aff *` and operates over union domains/ranges: add/sub/union_add, bind, coalesce, domain/gist/intersection, pullback, range product, scale/scale_down, range tuple metadata, element access, list conversion, and zero construction.

`multi_val` wraps `isl_multi_val *` for vector values: add/sub/max/min/product/range product, element access/replacement, range tuple metadata, equality, NaN query, scale/scale_down, list and space access, and zero construction.

### Point and Piecewise Affine Types

`point` wraps `isl_point *`, but most of its API delegates through `isl::checked::basic_set(*this)`. It therefore behaves like a singleton basic set for set algebra, hulls, bounds, conversion, sampling, wrapping, list conversion, tuple dimensions, and parameter operations. Direct point-specific access includes `multi_val()`/`get_multi_val()`.

`pw_aff` wraps `isl_pw_aff *` and exposes:

- Arithmetic and comparisons: add/sub/mul/div/tdiv/mod/min/max/neg/ceil/floor/cond, constants, union_add, equality and relational set builders.
- Conversion: `as_aff`, `as_map`, `as_set`, `as_multi_aff`, `as_pw_multi_aff`, union conversions, list conversions.
- Domain/range operations: bind, domain, domain reverse, intersection/subtraction, gist, params, pullback, preimage, range product/factors, tuple metadata, insert domain.
- Evaluation and analysis: `eval(point)`, min/max values, piece counts, NaN/local/parameter involvement, plain equality/emptiness, subtype checks.
- Overload widening to `pw_multi_aff`, `multi_pw_aff`, `union_pw_aff`, and `union_pw_multi_aff`.

`pw_aff_list` is the generated list wrapper for `isl_pw_aff_list *`.

`pw_multi_aff` wraps `isl_pw_multi_aff *` and mirrors `multi_pw_aff`/`pw_aff` behavior for multi-dimensional piecewise affine expressions. It covers arithmetic, constants, conversion, domain operations, gist, intersection/subtraction, piece iteration, subtype checks, min/max, products, pullbacks, range metadata, scaling, list conversion, and zero/factory helpers. `pw_multi_aff_list` is the corresponding list wrapper.

### Schedule and Schedule Constraints

`schedule` wraps `isl_schedule *` with:

- `domain()`/`get_domain()`.
- Static `from_domain(union_set)`.
- `map()`/`get_map()`.
- `pullback(union_pw_multi_aff)`.
- `root()`/`get_root()`.
- Stream output.

`schedule_constraints` wraps `isl_schedule_constraints *` with:

- Constraint getters: coincidence, conditional validity, conditional validity condition, context, domain, proximity, validity, plus `get_` aliases.
- Static `on_domain(union_set)`.
- `compute_schedule()`.
- Setters for coincidence, conditional validity, context, proximity, and validity.
- Stream output.

### Schedule Node Start

The chunk begins `schedule_node` implementation:

- RAII and subtype helpers: `is_null()`, `isa_type<T>()`, `isa<T>()`, `as<T>()`, `ctx()`.
- Tree navigation: `ancestor`, `ancestor_child_position`, `child`, `child_position`, `first_child`, parent/sibling/child presence checks, `next_sibling`, `parent`, `n_children`.
- Traversal/callback APIs: `every_descendant`, `foreach_ancestor_top_down`, `foreach_descendant_top_down`, `map_descendant_bottom_up`.
- Constructors/factories: `from_domain`, `from_extension`.
- Tree editing: `graft_after`, `graft_before`, `insert_context`, `insert_filter`, `insert_guard`, `insert_mark`, `insert_partial_schedule`, `insert_sequence`, `insert_set`, `order_after`, `order_before`.
- Queries and schedule extraction: `is_equal`, `is_subtree_anchored`, `prefix_schedule_multi_union_pw_aff()`/`get_prefix_schedule_multi_union_pw_aff()`.

The range ends at the declaration body of `prefix_schedule_union_map()`, so that method and subsequent schedule node subtypes are unresolved in this chunk.

## Control Flow

Most functions are one of four generated patterns:

- Direct C API wrapper: call an `isl_*` function with `copy()`, `get()`, or released arguments, then wrap the result with `manage(res)`.
- Delegating overload: convert `*this` to a more general wrapper, such as `map`, `set`, `pw_multi_aff`, `union_pw_aff`, or `union_pw_multi_aff`, and call the corresponding overload there.
- Convenience overload: convert `long` to `val`, `std::string` to `id`, or narrower objects such as `basic_set`/`point` to `set`, then call the primary overload.
- Callback adapter: store a `std::function` in a local data struct, pass a non-capturing lambda to isl C APIs, convert callback arguments with `manage()` or `manage_copy()`, and release wrapper return values back to isl.

There is very little branching. Branches appear in null/type checks for `isa_type()`/`as()`, stream operators on string allocation failure, `id::try_user()`/`id::user()`, and callback return handling through wrapper `release()`.

## State and Ownership

Each wrapper owns a raw isl pointer named `ptr`. The state model is consistent:

- Default constructors store `nullptr`.
- Owning constructors take `__isl_take` pointers.
- Copy constructors use C-level `isl_*_copy`.
- Assignment uses copy-and-swap.
- Destructors free non-null pointers through the matching `isl_*_free`.
- `copy()` returns a new owned C pointer, `get()` returns a borrowed pointer, and `release()` transfers ownership out and nulls the wrapper.

Many APIs are `const` but still return transformed copies by passing `copy()` to C functions. Parameters that are consumed by isl are accepted by value and passed with `release()`. Parameters that are not consumed are usually accepted by `const &` and forwarded through conversions or borrowed `get()` calls.

`boolean`, `stat`, and `size` are checked wrapper value types around isl result codes/counts. They are constructed through `manage(res)`, including null/error states from isl.

## Dependencies

Visible dependencies include:

- isl C APIs for AST expressions/nodes/lists, basic maps/sets, fixed boxes, ids, id maps, maps/lists, affine/multi-affine/value/piecewise types, points, schedules, schedule constraints, and schedule nodes.
- isl ownership annotations/macros such as `__isl_take`, `__isl_keep`, `__isl_give`, and error handling through `isl_die`, `isl_error_invalid`.
- C memory management for strings returned by isl: `free(str)` and `free(res)`.
- C++ standard library: `std::swap`, `std::ostream`, `std::ios_base::badbit`, `std::string`, `std::function`, and, under C++17, `std::any` plus `std::optional`.
- Earlier and later wrapper declarations in the same header for types heavily referenced here: `ctx`, `val`, `space`, `set`, `union_set`, `union_set_list`, `union_map`, `aff`, `pw_aff`, `pw_multi_aff`, `union_pw_aff`, `union_pw_multi_aff`, `multi_*` wrappers, and schedule node subtype declarations.

## Risks and Edge Cases

- Invalid subtype casts call `isl_die()` and return a default wrapper in the error expression. Callers relying on exceptions will not get them from this layer; behavior follows isl error handling.
- Callback adapters transfer ownership through `manage(arg)` for callback inputs supplied by isl. If an isl callback contract provides borrowed rather than owned pointers for a specific function, this generated pattern would be unsafe. In this chunk, list SCC comparators use `manage_copy()` where two borrowed comparison arguments are visible.
- Callback functions do not catch C++ exceptions. Throwing through an isl C callback boundary would be undefined or at least ABI-risky.
- `to_C_str()` constructs `std::string tmp(res)` before checking `res`; a null return from `isl_ast_node_to_C_str` would dereference null.
- Stream operators set `badbit` when `isl_*_to_str` returns null, but most other wrappers simply return managed null/error objects and rely on checked result propagation.
- String/id convenience overloads derive ids from `ctx()`. Calling them on null wrappers may call `ctx()` with null `ptr`, depending on the underlying isl API behavior.
- Many `const &` overloads widen to temporary general wrappers, e.g. `basic_map` to `map` or `pw_aff` to `union_pw_aff`. This is convenient but can obscure allocation, copying, and possible semantic widening from basic/single-space forms to union forms.
- Generated repetition means defects in ownership or overload generation would affect many wrappers uniformly.

## Unresolved Cross-Chunk References

- The chunk begins after earlier `ast_expr` and first `ast_expr_op` context, so declarations and preceding implementations for AST expression wrappers are in prior chunks.
- `ast_expr_op` and `ast_node` subtype declarations, `type` constants, constructors from base wrappers, and conversion operators are declared earlier in the header.
- `set`, `union_set`, `union_map`, `union_pw_aff`, `union_pw_multi_aff`, `aff`, `val`, `space`, and many list wrappers are referenced here but implemented outside this line range.
- `ctx::free_user` and id construction with C++ user pointers are referenced by `id::try_user()`/`id::user()` but defined elsewhere.
- `schedule_node::prefix_schedule_union_map()` starts at the final line of this chunk and continues in the next chunk, along with the rest of `schedule_node` and its subtype/list wrappers.


### chunk_8248617426a4_0003 lines 16252-21206

# Chunk Research: chunk_8248617426a4_0003

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/cpp-checked.h`
Line range: 16252-21206

## Scope

This chunk is the final implementation slice of the generated checked C++ bindings for isl. It starts mid-method in `isl::checked::schedule_node`, completes schedule-node subtype wrappers, then implements RAII wrappers for `set`, `set_list`, `space`, `union_access_info`, `union_flow`, `union_map`, `union_pw_aff`, `union_pw_aff_list`, `union_pw_multi_aff`, `union_set`, `union_set_list`, `val`, and `val_list`. The chunk closes the `isl::checked` and `isl` namespaces and the `ISL_CPP_CHECKED` include guard.

The code is mostly mechanical forwarding from C++ methods to C isl functions. Each wrapper owns an underlying `isl_*` pointer, exposes copy/get/release/is-null/context helpers, and converts results through overloaded `manage(...)`/`manage_copy(...)` helpers into checked wrapper types.

## APIs And Entry Points

- `schedule_node` and schedule-node subtype methods expose tree navigation, schedule access, band operations, node payload getters, and stream output. The visible range includes `prefix_schedule_union_map`, `prefix_schedule_union_pw_multi_aff`, `previous_sibling`, `root`, `schedule`, `shared_ancestor`, `tree_depth`, plus subtype wrappers for band/context/domain/expansion/extension/filter/guard/leaf/mark/sequence/set nodes.
- `schedule_node_band` wraps band-specific mutation and inspection: AST build/isolate options, coincident flags, member count, partial schedule, permutability, scaling, shifting, splitting, tiling, and AST loop type setters.
- `set` wraps `isl_set` construction from `basic_set`, `point`, or string, ownership operations, set algebra, hulls, bounds, extrema, sampling, tuple/space queries, conversions to maps and union sets, preimages, parameter handling, and callback iteration over basic sets and points.
- `set_list`, `union_set_list`, `union_pw_aff_list`, and `val_list` expose common generated list APIs: allocate/read/construct-singleton, add, access, clear, concat, drop, foreach, foreach_scc, insert, set_at, size, and stream output.
- `space` wraps `isl_space` tuple/parameter construction, curry/uncurry, domain/range transformations, tuple-id getters/setters, identity/zero affine constructors, multi-object constructors, product/reverse/wrap/unwrap, and universe map/set creation.
- `union_access_info` and `union_flow` wrap dependence-analysis setup and results. `union_access_info` is built from a sink relation, can set kill/may/must source relations and schedule/schedule map, then computes an `union_flow`. `union_flow` returns full and filtered may/must dependences plus no-source relations.
- `union_map` wraps heterogeneous relation algebra: construction from maps/string, apply domain/range, hull/coalesce/div/equality simplification, domain/range extraction and factoring, curry/uncurry, product/reverse/wrap/zip, gist/intersect/subtract/unite, preimage, project params, list extraction, conversion to map or affine forms, and relational predicates.
- `union_pw_aff` and `union_pw_multi_aff` wrap heterogeneous piecewise affine expressions, including arithmetic, domain operations, conversions to maps/multi expressions, pullback/preimage, tuple/list queries, range products/factoring, and plain equality/emptiness predicates.
- `union_set` wraps heterogeneous set algebra: construction from basic/set/point/string, apply, hull/coalesce/div/equality simplification, extraction, iteration, gist/intersect/subtract/unite, identity, lex extrema, preimage, params, sampling, list conversion, universe, unwrap, and predicates.
- `val` wraps scalar isl values: construction from context/integer/string, arithmetic, comparisons, numeric predicates, infinities/NaN constants, numerator/denominator access, sign, rounding, conversion to `val_list`, and stream output.
- Every wrapper provides `operator<<` by calling the matching `isl_*_to_str`, writing the result, freeing it with `free`, and setting `std::ios_base::badbit` on null string conversion.

## Control Flow

Most methods follow one of a few generated patterns:

1. Copy-preserving transformation: call an owning C API with `copy()` for `this` and `release()` for owned arguments, then `return manage(res)`.
2. Borrowed getter/predicate: call a C API with `get()` and return `manage(res)` for wrappers, checked booleans, checked sizes, or raw scalar values where the C API returns `int`/`long`.
3. Alias overload: convert a narrower object to the canonical wrapper, or create an `id`/`val` from a string/long using `ctx()`, then delegate to the primary overload.
4. Union lifting: convert a `set` or `union_pw_aff` to a broader wrapper and delegate to the broader API when isl only exposes the operation at union or multi-union level.
5. Callback bridging: store the supplied `std::function` in a local struct, pass a non-capturing lambda and data pointer to the C callback API, convert callback arguments with `manage` or `manage_copy`, and return the callback's checked `stat`/`boolean` via `.release()`.

There is no application-specific branching beyond null handling in stream operators and callback bridge calls. Error handling is delegated to isl's checked wrappers: null C results become null wrapper objects, and `boolean`, `stat`, and `size` are wrapped through the local checked result machinery.

## State And Data Effects

- Each class owns exactly one raw `isl_*` pointer member named `ptr`. Constructors set it, copy constructors call `copy()`, assignment uses copy-and-swap, destructors free non-null pointers with the matching `isl_*_free`, and `release()` transfers ownership by nulling `ptr`.
- Methods marked `const` still create transformed isl objects by copying the underlying pointer before passing it to C APIs that consume ownership. Arguments passed by value are consumed with `release()`, leaving the callee-owned C API responsible for freeing or returning them.
- `ctx()` methods borrow context from the underlying object through `isl_*_get_ctx(ptr)` and wrap it in `isl::checked::ctx`; methods with `long` or string overloads use that context to allocate temporary `val` or `id` objects.
- Callback methods temporarily hold `std::function` state on the stack while the C API iterates synchronously. Callback arguments are either owned by the callback wrapper (`manage(arg_0)`) or borrowed and copied (`manage_copy(arg_0)`) depending on the C API's ownership contract.
- Stream operators allocate C strings inside isl, write them to the supplied stream, and explicitly free the string. They mutate only the stream state on allocation/conversion failure.

## Dependencies

- This chunk depends on the declarations and earlier wrapper definitions in the same header, including `manage`, `manage_copy`, `boolean`, `stat`, `size`, `ctx`, `id`, `id_list`, `basic_set`, `basic_map`, `map`, `map_list`, `multi_*`, `pw_*`, `schedule`, `point`, `fixed_box`, and related checked classes.
- It directly depends on isl C APIs with prefixes such as `isl_schedule_node_*`, `isl_set_*`, `isl_set_list_*`, `isl_space_*`, `isl_union_access_info_*`, `isl_union_flow_*`, `isl_union_map_*`, `isl_union_pw_aff_*`, `isl_union_pw_multi_aff_*`, `isl_union_set_*`, `isl_val_*`, and their list variants.
- Ownership annotations such as `__isl_take`, `__isl_keep`, and `__isl_give` are part of the isl C API contract and explain why this generated code alternates between `copy()`, `get()`, and `release()`.
- The callback APIs depend on `std::function`, non-capturing lambdas convertible to C function pointers, and checked wrapper result objects whose `.release()` returns `isl_stat` or `isl_bool`.
- Formatting depends on `std::ostream`, `std::ios_base::badbit`, and `free()`.
- Consumers are Polly/isl C++ users that include `isl/cpp-checked.h` and call the checked C++ API instead of raw isl C functions.

## Risks And Invariants

- The major invariant is ownership correctness. Passing `get()` to a C API that takes ownership, or `release()` to a borrowed API, would create use-after-free, leaks, or double frees. This chunk is generated specifically around the C API ownership annotations.
- Copy-and-swap assignment and `release()` depend on `ptr` being the only owned resource. Any future extra state would need matching ownership logic.
- Default-constructed wrappers have `ptr == nullptr`, but most methods do not guard before calling C APIs. Callers must avoid invoking ordinary operations on null wrappers unless the underlying isl API tolerates null.
- Callback bridges assume isl invokes callbacks synchronously before the stack-local function object and data structs go out of scope. Asynchronous storage of callback/data pointers by a C API would be unsafe.
- The callback argument ownership differs by API. For example, list `foreach_scc` relation callbacks use `manage_copy` for borrowed pair arguments, while some `foreach` callbacks use `manage` for callback-owned elements. A generator mistake here would be a subtle lifetime bug.
- Many overloads delegate through broader wrapper construction, such as `set` to `union_set` and `union_pw_aff` to `multi_union_pw_aff` or `union_pw_multi_aff`. These conversions are API behavior, not no-op casts, and may fail if the input does not satisfy isl's shape constraints.
- Methods returning raw `int`/`long`, such as `val::cmp_si`, `val::num_si`, `val::den_si`, and `val::sgn`, bypass checked wrapper result objects. Overflow or invalid-value behavior is determined by the underlying isl C API.
- `operator<<` must keep freeing strings with `free`, matching isl's allocation convention. Replacing this with `delete[]` or omitting the free would be incorrect.
- This chunk ends at the header guard close. Any syntax or namespace imbalance in earlier chunks would affect this closing section, but this chunk itself only shows the closures.

## Unresolved Cross-Chunk References

- Line 16252 starts inside the body of `schedule_node::prefix_schedule_union_map()`, so the function signature and earlier `schedule_node` implementation are in the previous chunk.
- Class declarations, method declarations, member layout, and overload sets for all wrappers are earlier in `cpp-checked.h`; this chunk only contains implementation bodies.
- The definitions of `boolean`, `stat`, `size`, `ctx`, `manage` overloads for earlier types, and checked error semantics are outside this line range.
- The implementation of `as<T>()` used for schedule-node subtype casts is outside this chunk, so the exact runtime validation for casts from `schedule_node` to subtype wrappers is not visible here.
- The raw isl C APIs called here are declared and implemented outside this header, so semantic details such as mathematical preconditions, null propagation, overflow policy, and callback ownership rules must be confirmed against isl itself.
- The generation script or source metadata that produced this wrapper section is not visible here. If an API signature seems inconsistent, the authoritative source is the generator and isl C API annotations outside this chunk.

