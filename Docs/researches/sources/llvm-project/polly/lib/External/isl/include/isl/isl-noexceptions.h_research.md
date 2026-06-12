# Research: sources/llvm-project/polly/lib/External/isl/include/isl/isl-noexceptions.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c7970fbe661f_0001: lines 1-6891
- chunk_23665bd47440_0002: lines 6892-18225
- chunk_703339a620bd_0003: lines 18226-22987

## Synthesized Findings

### chunk_c7970fbe661f_0001 lines 1-6891

# Chunk Research: chunk_c7970fbe661f_0001

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/isl-noexceptions.h`
Line range: 1-6891

## Scope

This chunk is the opening 6,891 lines of a generated checked C++ binding header for isl. It starts the `ISL_CPP_CHECKED` include guard, introduces the `isl` namespace, defines lightweight status wrappers, imports the C isl headers used by the wrapper layer, forward-declares all wrapper classes, declares the full class surface for the generated bindings, and begins the inline method implementations.

The visible implementations cover `isl::aff`, `isl::aff_list`, `isl::ast_build`, `isl::ast_expr`, `isl::ast_expr_id`, `isl::ast_expr_int`, `isl::ast_expr_op`, and most small `ast_expr_op_*` subclasses through the start of `isl::ast_expr_op_le`. The range ends in the middle of `operator<<` for `ast_expr_op_le`, so the chunk is not a standalone syntactic unit.

## APIs And Types Defined

- Header setup: `ISL_CPP_CHECKED`, `ISLPP_STRINGIZE`, and `ISLPP_ASSERT` are defined. `ISLPP_ASSERT` reports to `stderr` and calls `abort()`.
- Error/status wrappers: `checker`, `boolean`, `ctx`, `stat`, `size`, and `enum class dim` wrap `isl_bool`, `isl_ctx *`, `isl_stat`, `isl_size`, and `isl_dim_type` values.
- Ownership helpers: each generated pointer wrapper has `manage(__isl_take T *)` and `manage_copy(__isl_keep T *)` declarations, with implementations visible for `aff`, `aff_list`, `ast_build`, and AST expression classes in this chunk.
- RAII object wrappers: declarations are visible for all generated wrapper classes, including affine expressions, AST nodes, maps, sets, spaces, schedules, union maps/sets, values, lists, and specialized schedule/AST subtypes.
- Subtype APIs: `ast_expr`, `ast_expr_op`, `ast_node`, and `schedule_node` declare template `isa<T>()` and `as<T>()` helpers. In this chunk, `ast_expr` and `ast_expr_op` implementations compare C enum type tags and construct subtype wrappers from copied pointers.
- Stream output APIs: `operator<<` implementations are visible for `aff`, `aff_list`, `ast_expr`, `ast_expr_id`, `ast_expr_int`, `ast_expr_op`, and `ast_expr_op_access` through `ast_expr_op_gt`; `ast_expr_op_le` output starts at the boundary.

The declared wrapper classes follow a common API pattern: default constructor, copying constructor, pointer-taking protected constructor, copy-and-swap assignment, destructor, `copy()`, `get()`, `release()`, `is_null()`, `ctx()`, plus object-specific methods that mirror C isl APIs. `copy() && = delete` prevents accidental copying from temporaries through a raw pointer.

## Control Flow

Most control flow is generated delegation to the C isl API:

- Methods that produce transformed isl objects call `copy()` on `*this`, call `release()` on consumed arguments, pass those raw pointers into the corresponding `isl_*` C function, and return `manage(res)`.
- Methods that expose borrowed data call `get()` and use `manage()` only when the C API returns a newly owned pointer.
- Many overloads promote narrower objects into richer wrappers before delegating, for example `aff` delegates many operations through `multi_aff` or `pw_aff`, and string overloads allocate `isl::id(ctx(), name)` before calling the id-based overload.
- List `foreach` methods use a local `fn_data` struct and a non-capturing lambda trampoline. The callback wraps the raw C element with `manage(...)`, invokes the user `std::function`, and returns `stat::release()` as `isl_stat`.
- `ast_build::set_at_each_domain` copies the build object, stores callback state in a `std::shared_ptr`, installs an isl C callback, and returns the modified copy. `ast_build::release()` refuses to release objects with persistent callbacks by calling `isl_die`.
- `as<T>()` checks `isa<T>().is_false()` and calls `isl_die(..., return T())` on subtype mismatch.
- String conversion and stream output call `isl_*_to_str` or `isl_ast_expr_to_C_str`, check for null in stream output, write to the `ostream`, and free the C string.

There is no exception-based control flow despite the file name. Error values are represented through checked wrapper objects, null object pointers, `isl_die`, `ostream` badbit, or aborting assertions.

## State And Data Effects

- Each RAII wrapper stores one raw `isl_*` pointer named `ptr`, initialized to `nullptr`. Destructors free non-null pointers with the matching `isl_*_free`.
- Copy construction increments isl references through the matching `isl_*_copy`; assignment swaps raw pointers with a by-value parameter.
- `release()` transfers ownership and nulls `ptr`; callers must not use the wrapper as an owning object afterward except for null-safe operations.
- `ctx` is a non-owning wrapper around `isl_ctx *`; its `release()` only returns and nulls the stored pointer, it does not free the context.
- `boolean`, `stat`, and `size` carry `std::shared_ptr<checker>` state intended to track whether error states were inspected. The destructor assertion in `checker` and the boolean unchecked-state assertion are commented out, but `size::operator unsigned()` still asserts that the value was checked and is not an error.
- `ast_build` adds persistent callback state with `std::shared_ptr<at_each_domain_data>`. Copies share that state, and `restrict()` preserves it via `copy_callbacks(*this)`.
- `dim` maps C++ enum values directly to isl's C dimension enum constants, and methods cast it back with `static_cast<enum isl_dim_type>(type)` where needed.

## Dependencies

- C headers: `<isl/set.h>` is included before the namespace setup, then `<isl/id.h>`, `<isl/space.h>`, `<isl/val.h>`, `<isl/aff.h>`, `<isl/map.h>`, `<isl/ilp.h>`, `<isl/constraint.h>`, `<isl/union_set.h>`, `<isl/union_map.h>`, `<isl/flow.h>`, `<isl/schedule.h>`, `<isl/schedule_node.h>`, `<isl/ast_build.h>`, and `<isl/fixed_box.h>`.
- C++ standard headers: `<stdio.h>`, `<stdlib.h>`, `<functional>`, `<memory>`, `<ostream>`, `<string>`, and `<type_traits>`.
- The generated wrappers depend on isl ownership annotations such as `__isl_take`, `__isl_keep`, and `__isl_give`, plus C functions like `isl_aff_add`, `isl_aff_free`, `isl_aff_to_str`, `isl_ast_build_set_at_each_domain`, `isl_ast_expr_get_type`, and `isl_ast_expr_op_get_type`.
- Many declarations in this chunk refer to wrapper classes whose method implementations occur in later chunks, including maps, sets, spaces, schedules, union objects, and values.
- Polly and LLVM consumers include this header as the no-exception C++ interface over the vendored isl C API.

## Risks And Invariants

- Ownership annotations are central. A wrapper method must use `copy()` for retained receivers, `release()` for consumed arguments, and `manage()`/`manage_copy()` according to whether the C API returns owned or borrowed pointers. A mismatch can leak, double-free, or leave dangling wrappers.
- Methods often accept arguments by value specifically to consume them. Passing a wrapper to such a method transfers its raw pointer into the C API and leaves the argument object null after `release()`.
- Null handling is uneven. `isa_type()` explicitly returns an error `boolean` for null objects, but many `ctx()`, `copy()`, `get()`, and C API calls assume a valid `ptr`.
- Error checking is deliberately lightweight. `boolean` and `stat` can carry isl error states; some enforcement assertions are commented out, so callers can accidentally ignore errors unless they explicitly check or convert.
- `size::operator unsigned()` requires the `size` object to have been checked first. Direct conversion without calling `is_error()` or `release()` can abort in debug/assert-enabled usage.
- Callback lifetime for `ast_build` is protected only by the wrapper-held `shared_ptr`; raw release is blocked when callbacks are installed. Any future method adding persistent callbacks must preserve this pattern.
- The subtype helpers rely on generated subtype classes exposing a private static `type` and befriending the base template. Adding a subtype without the friend/type pattern breaks `isa<T>()` and `as<T>()`.
- Stream output assumes the C `to_str` functions allocate with a compatible allocator freed by `free()`. The same pattern must be kept consistent across later operator implementations.
- The file is generated and very broad. Manual edits risk divergence from isl's C API signatures and from the overload-delegation structure used throughout this wrapper.

## Unresolved Cross-Chunk References

- The `operator<<` body for `isl::ast_expr_op_le` starts at line 6891 and continues after this chunk.
- Implementations for the remaining AST expression operator subclasses, all AST node wrappers, maps, sets, spaces, schedules, union objects, values, and the final include guard close are outside this range.
- Many declarations in this chunk call methods whose bodies are later, especially `pw_aff`, `multi_aff`, `multi_pw_aff`, `union_pw_aff`, `union_pw_multi_aff`, `map`, `set`, `space`, `val`, and schedule-related methods.
- The exact generator that produced this header is not visible here; naming, overload selection, and promotion/delegation choices should be treated as generated contracts.
- Runtime behavior of the C isl functions, including allocation failure behavior and `isl_die` policy, is defined in the isl library implementation outside this header chunk.


### chunk_23665bd47440_0002 lines 6892-18225

# Chunk Research: chunk_23665bd47440_0002

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/isl-noexceptions.h`
Line range: 6892-18225

## Scope

This chunk is a large generated implementation slice of isl's C++ no-exceptions wrapper header. It starts inside the tail of `operator<<` for `isl::ast_expr_op_le`, then covers complete implementations for many AST, set/map, affine, point, and schedule wrapper classes, and ends just after the beginning of `isl::schedule_node_filter`.

The code is almost entirely thin RAII forwarding around the C isl API. The repeated wrapper pattern is:

- `manage(__isl_take T *ptr)` and `manage_copy(__isl_keep T *ptr)` factory helpers.
- Default constructor initializes `ptr` to `nullptr`.
- Copy constructor calls `copy()`.
- `__isl_take` constructor adopts raw C ownership.
- Assignment uses copy-and-swap on `ptr`.
- Destructor frees the raw isl object when non-null.
- `copy()`, `get()`, `release()`, `is_null()`, and `ctx()` expose C ownership and context operations.
- Member functions call a corresponding `isl_*` C API and wrap the result with `manage`.
- `operator<<` functions call `isl_*_to_str`, stream the returned C string, and `free` it.

## APIs And Data Defined

AST expression operator subclasses in this chunk include `ast_expr_op_lt`, `ast_expr_op_max`, `ast_expr_op_member`, `ast_expr_op_min`, `ast_expr_op_minus`, `ast_expr_op_mul`, `ast_expr_op_or`, `ast_expr_op_or_else`, `ast_expr_op_pdiv_q`, `ast_expr_op_pdiv_r`, `ast_expr_op_select`, `ast_expr_op_sub`, and `ast_expr_op_zdiv_r`. Each is a subtype wrapper over `isl_ast_expr *` with constructors, assignment, `ctx()`, and stream output. The chunk starts with only the final stream-output body for `ast_expr_op_le`.

AST node wrappers include `ast_node`, subtype wrappers `ast_node_block`, `ast_node_for`, `ast_node_if`, `ast_node_mark`, `ast_node_user`, and `ast_node_list`. `ast_node` exposes annotation lookup, C-code string conversion, list conversion, and templated `isa`/`as` subtype checks. Subtypes expose block children, loop body/condition/increment/init/iterator/degenerate state, if condition/then/else/has-else state, mark id/node, and user expression. `ast_node_list` provides list allocation, singleton construction, add/at/clear/concat/drop/foreach/insert/size.

Set/map wrappers are a major part of the chunk:

- `basic_map` and `map` cover affine hull, parameter alignment, apply/domain/range composition, bind, coalesce, complement, curry/uncurry, deltas, equality detection, dimension queries, domain/range extraction, products, lexicographic min/max, gist/intersection/subtraction/union, tuple ids/names, projection, preimage, wrapping/zipping, sample/universe/equal constructors, and conversions to list/union/pw-multi-aff forms.
- `basic_set` and `point` cover similar set-domain APIs, including apply, hulls, bounds, divs, dimensions, identity/translation, intersection/gist, emptiness/equality/subset/boundedness tests, sample point, tuple metadata, wrapping, param operations, and conversion to set/list/union-set.
- `basic_map_list`, `map_list`, and `basic_set_list` implement the generated list wrapper API: allocation, singleton construction, add/at/clear/concat/drop/foreach/insert/size/streaming.

Small foundational wrappers include `constraint`, `fixed_box`, `id`, `id_list`, `id_to_ast_expr`, and `local_space`. `constraint` can allocate equalities/inequalities and set coefficients/constants. `fixed_box` exposes offset/size and related ownership helpers. `id` wraps allocation from string, copy/free, equality, user pointer, name, context, and streaming. `id_list` has the standard generated list API plus string overloads. `id_to_ast_expr` allocates and sets id-to-expression mappings. `local_space` wraps construction from `space` and basic ownership/context helpers.

Affine and piecewise affine wrappers include `multi_aff`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `pw_aff`, `pw_aff_list`, `pw_multi_aff`, and `pw_multi_aff_list`. These expose conversions among affine, multi-affine, piecewise, union, map, set, and list representations; arithmetic operations such as add/sub/union_add/product/min/max/neg/scale/scale_down/mod/div; domain/range products and pullbacks; domain/gist/intersect/subtract operations; tuple and range id operations; zero/identity/static constructors; and list access. Many overloads delegate through wider wrapper types such as `pw_multi_aff`, `multi_pw_aff`, `union_pw_aff`, `multi_union_pw_aff`, or `union_pw_multi_aff`.

Schedule wrappers include `schedule`, `schedule_constraints`, `schedule_node`, `schedule_node_band`, `schedule_node_context`, `schedule_node_domain`, `schedule_node_expansion`, and `schedule_node_extension`, with the first few constructor lines of `schedule_node_filter`. They cover schedule construction from domain, parameter alignment, domain/map/root access, partial schedule insertion, pullback, sequencing, schedule-constraint getters/setters and schedule computation, schedule-node traversal/navigation/grafting/insertion/order/prefix schedule queries, and band-specific transforms such as mod/scale/scale_down/shift/split/tile/coincidence/permutability/AST loop type options.

## Control Flow

There is no complex algorithm implemented directly in this chunk. Runtime behavior is mostly single-step forwarding:

1. Copy or adopt the current raw isl pointer depending on whether the C API consumes ownership.
2. Convert enum wrapper values with `static_cast<enum isl_dim_type>` where needed.
3. Release owned argument wrappers for `__isl_take` C parameters.
4. Call the `isl_*` C API.
5. Wrap the raw result with the matching C++ wrapper via `manage`.

Const wrapper methods that call consuming C APIs usually pass `copy()` so the C++ object remains logically immutable. Overloads for narrower types frequently construct a wider wrapper and delegate, for example `basic_map` to `map`, `basic_set` or `point` to `set`, `multi_aff` or `pw_aff` to `pw_multi_aff`, and `map` to `union_map` for union-level operations.

Callback-based control flow appears in generated `foreach` and traversal methods. List wrappers and `map::foreach_basic_map`, `pw_aff::foreach_piece`, and schedule-node traversal methods allocate a stack `fn_data`/`test_data` struct containing a `std::function`, pass a non-capturing C lambda to isl, wrap each C callback argument with `manage` or `manage_copy`, call the C++ callback, and return `stat`, `boolean`, or raw node results back to C via `release()`.

Subtype checks use templated `isa_type`, `isa`, and `as`. `as<T>()` checks the C node kind and calls `isl_die(..., isl_error_invalid, "not an object of the requested subtype", return T())` on mismatch rather than throwing a C++ exception.

Stream operators have a small error path: if `isl_*_to_str` returns null, they set `std::ios_base::badbit` and return without writing.

## State And Data Effects

The primary state is the owned raw isl pointer stored in each wrapper's `ptr` member. Constructors, assignment, `release()`, and destructors change only wrapper ownership state:

- Copy constructors and `copy()` increment or duplicate isl-side ownership through `isl_*_copy`.
- `release()` transfers ownership out and sets the wrapper `ptr` to `nullptr`.
- Destructors call the matching `isl_*_free` only when `ptr` is non-null.
- Assignment swaps pointers with a by-value temporary, allowing old state to be freed when the temporary destructs.

Most transformation/query methods do not mutate the C++ wrapper object, but they can allocate new isl objects, update isl refcounts, and record errors in the underlying isl context. Methods returning transformed objects often consume temporary argument wrappers through `release()`.

The no-exceptions wrapper surface uses `boolean`, `stat`, `size`, and wrapper objects to carry isl return states. Null raw results generally become null wrapper objects; there are few explicit null checks outside `is_null()`, subtype checks, and stream conversion.

Callbacks can transfer ownership of callback arguments differently depending on the C API contract. List `foreach` callbacks often wrap the callback argument with `manage(arg_0)`, while schedule traversal read-only callbacks use `manage_copy(arg_0)`. Bottom-up schedule mapping consumes the callback node with `manage(arg_0)` and expects the C++ callback to return a replacement node whose raw pointer is released back to isl.

## Dependencies

This chunk depends on the declarations and type aliases earlier in `isl-noexceptions.h`, including wrapper class declarations, `isl::boolean`, `isl::stat`, `isl::size`, `isl::dim`, subtype `type` constants, and overload declarations for types implemented outside the line range.

It depends heavily on the C isl headers and ABI for raw types and functions, including:

- AST APIs: `isl_ast_expr_*`, `isl_ast_node_*`, and `isl_ast_node_list_*`.
- Set/map APIs: `isl_basic_map_*`, `isl_map_*`, `isl_basic_set_*`, `isl_point_*`, and their list APIs.
- Constraint/id/local-space APIs: `isl_constraint_*`, `isl_fixed_box_*`, `isl_id_*`, `isl_id_list_*`, `isl_id_to_ast_expr_*`, `isl_local_space_*`.
- Affine APIs: `isl_multi_aff_*`, `isl_multi_id_*`, `isl_multi_pw_aff_*`, `isl_multi_union_pw_aff_*`, `isl_multi_val_*`, `isl_pw_aff_*`, `isl_pw_multi_aff_*`, and list APIs.
- Schedule APIs: `isl_schedule_*`, `isl_schedule_constraints_*`, `isl_schedule_node_*`, and schedule-node subtype APIs.

The implementation also relies on standard C/C++ facilities: `std::swap`, `std::function`, `std::string`, `std::ostream`, `std::ios_base::badbit`, and C `free`.

Cross-type dependencies are significant. Many methods in this chunk call constructors or methods on wrapper classes not fully present in the chunk, such as `set`, `space`, `val`, `aff`, `union_set`, `union_map`, `union_pw_aff`, `union_pw_multi_aff`, `union_pw_aff_list`, `set_list`, `val_list`, and `union_set_list`. Correct behavior requires those wrapper families' ownership semantics to match the patterns used here.

## Risks And Invariants

- Ownership annotations are the key invariant. Any mismatch between `copy()`, `get()`, `release()`, `manage`, and `manage_copy` can produce leaks, double frees, or use-after-free around raw isl pointers.
- `ctx()` and most C API calls dereference `ptr` without an `is_null()` guard. Calling them on default-constructed or released wrappers is unsafe unless the underlying isl API tolerates null for that specific function.
- Callback wrappers are sensitive to the C callback ownership contract. Replacing `manage` with `manage_copy`, or the reverse, in a generated callback can silently change ownership and lifetime.
- Callback exceptions are not caught. Since this is a no-exceptions wrapper over C callbacks, a thrown C++ exception crossing the C isl callback boundary would be undefined or at least outside the design contract.
- `as<T>()` uses `isl_die` and a default return value on subtype mismatch. Callers must not assume C++ exceptions or RTTI-style failure behavior.
- Many overloads delegate through wider wrapper types. A bug in `map`, `set`, `pw_multi_aff`, `union_map`, or union piecewise wrappers can affect apparently unrelated narrower wrappers such as `basic_map`, `basic_set`, `point`, `multi_aff`, and `pw_aff`.
- Stream operators allocate C strings and free them manually. The invariant is that every non-null `isl_*_to_str` result is released with `free`, not an isl-specific free or `delete`.
- String overloads construct temporary `isl::id` or `isl::val` using `ctx()`. They inherit the null-pointer risk of `ctx()` and require the current object's context to be valid.
- Generated repetition creates a high risk for mechanical inconsistencies: wrong C function prefix, wrong wrapper return type, wrong enum conversion, or forgetting `.as<schedule_node_band>()` after band-transform APIs would still be syntactically plausible.
- Schedule-node subtype methods returning `schedule_node_band` call `manage(res).as<schedule_node_band>()`, so they depend on the returned raw node actually having the expected subtype after isl transformation.

## Unresolved Cross-Chunk References

- Lines 6892-6902 are only the end of `operator<<` for `ast_expr_op_le`; the class implementation starts before this chunk.
- `schedule_node_filter` begins at line 18221 but is not implemented in this chunk beyond its first constructors. Its accessors and remaining behavior are in the next chunk.
- Declarations for all wrapper classes and many inline overload targets are outside this range, so this chunk cannot by itself verify API completeness or overload consistency.
- Several delegated wrapper families are referenced but not implemented in this range, including `set`, `space`, `val`, `aff`, `union_set`, `union_map`, `union_pw_aff`, `union_pw_multi_aff`, `union_pw_aff_list`, `set_list`, `val_list`, and `union_set_list`.
- The generated source or script that produced `isl-noexceptions.h` is not visible in this chunk, so generator-level invariants and why particular overloads delegate through specific wider wrapper types remain external.
- Error semantics are partly determined by earlier definitions of `boolean`, `stat`, `size`, `isl_die`, and isl context error handling outside this chunk.


### chunk_703339a620bd_0003 lines 18226-22987

# Chunk Research: chunk_703339a620bd_0003

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/isl-noexceptions.h`
Line range: 18226-22987

## Scope

This chunk is the final implementation slice of the generated C++ no-exceptions wrapper for isl. It begins in the implementation of schedule-node subclass wrappers, then covers complete wrapper implementations for `isl::set`, `isl::set_list`, `isl::space`, `isl::union_access_info`, `isl::union_flow`, `isl::union_map`, `isl::union_pw_aff`, `isl::union_pw_aff_list`, `isl::union_pw_multi_aff`, `isl::union_set`, `isl::union_set_list`, `isl::val`, and `isl::val_list`. It ends by closing `namespace isl` and the `ISL_CPP_CHECKED` include guard.

The chunk is mostly generated one-to-one glue from C++ value-like RAII classes to the underlying C isl API. The visible control model is consistent: copy the receiver for non-mutating C++ member calls that consume an isl object, release by-value arguments into C calls that take ownership, wrap returned C pointers or status values through `manage`, and free owned pointers in destructors.

## APIs And Classes

### Schedule Node Subclasses

The visible opening starts inside `schedule_node_filter` construction and then implements small derived wrappers for several `isl_schedule_node` kinds:

- `schedule_node_filter`: pointer constructor, copy-swap assignment, `ctx()`, `filter()`, `get_filter()`, and stream output via `isl_schedule_node_to_str`.
- `schedule_node_guard`: default/copy/pointer constructors, assignment, `ctx()`, `guard()`, `get_guard()`, and stream output.
- `schedule_node_leaf`: default/copy/pointer constructors, assignment, `ctx()`, and stream output.
- `schedule_node_mark`: default/copy/pointer constructors, assignment, `ctx()`, `id()`, `get_id()`, and stream output.
- `schedule_node_sequence` and `schedule_node_set`: default/copy/pointer constructors, assignment, `ctx()`, and stream output.

These subclasses do not own separate C pointer types. They inherit the `schedule_node` pointer state and call `isl_schedule_node_*` accessors against `get()`.

### `isl::set`

`isl::set` is the largest visible wrapper in this chunk. It defines `manage(isl_set *)`, `manage_copy(isl_set *)`, RAII constructors, copy construction through `copy()`, destructor through `isl_set_free`, `get()`, `release()`, `is_null()`, and `ctx()`.

Visible construction and conversion APIs include:

- Construction from `isl::basic_set`, `isl::point`, `isl::union_set`, and string parsing with `isl_set_read_from_str`.
- Static factories `empty(isl::space)` and `universe(isl::space)`.
- Conversion or extraction methods such as `as_pw_multi_aff()`, `as_set()`, `to_union_set()`, `to_list()`, `unwrap()`, `identity()`, `translation()`, `params()`, `space()`, and tuple accessors.

Visible set operations and transformations include:

- Constraint and dimension manipulation: `add_constraint`, `add_dims`, `insert_dims`, `drop_constraints_involving_dims`, `eliminate`, `remove_dims`, `project_out`, `project_out_all_params`, and `project_out_param`.
- Hull and simplification operations: `affine_hull`, `convex_hull`, `polyhedral_hull`, `simple_hull`, `unshifted_simple_hull`, `coalesce`, `detect_equalities`, `flatten`, `remove_divs`, `remove_redundancies`, and `sample`.
- Algebra and relational operations: `apply`, `bind`, `complement`, `gist`, `gist_params`, `intersect`, `intersect_params`, `product`, `subtract`, and `unite`.
- Bounds and optimization: `dim_min`, `dim_max`, `dim_min_val`, `dim_max_val`, `lexmin`, `lexmax`, `lexmin_pw_multi_aff`, `lexmax_pw_multi_aff`, `lower_bound`, `lower_bound_si`, `lower_bound_val`, `upper_bound`, `upper_bound_val`, `max_val`, `min_val`, `max_multi_pw_aff`, and `min_multi_pw_aff`.
- Preimages and affine construction: `preimage` overloads for `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, and `union_pw_multi_aff`, plus `pw_multi_aff_on_domain`.
- Metadata APIs: dimension ids/names, tuple ids/names, stride, fixed values, `simple_fixed_box_hull`, and `basic_set_list`.

Visible predicates include `contains`, `dim_has_any_lower_bound`, `has_equal_space`, `involves_dims`, `involves_locals`, `is_bounded`, `is_disjoint`, `is_empty`, `is_equal`, `is_params`, `is_singleton`, `is_strict_subset`, `is_subset`, `is_wrapping`, and `isa_set`.

Several overloads delegate through wider wrapper types instead of directly calling C APIs. For example `set::apply(const union_map &)`, `contains`, `compute_divs`, `every_set`, `foreach_set`, `identity_union_pw_multi_aff`, `set_list`, and `intersect`/`subtract`/`unite` overloads involving `union_set`, `basic_set`, or `point` convert to `isl::union_set` or `isl::set` and reuse those implementations.

### List Wrappers

`set_list`, `union_pw_aff_list`, `union_set_list`, and `val_list` follow the same generated list pattern:

- `manage` and `manage_copy`.
- Default, copy, raw-pointer, allocation, singleton-element, and string constructors.
- Copy-swap assignment, destructor, `copy()`, `get()`, `release()`, `is_null()`, and `ctx()`.
- `add`, `at`, `get_at`, `clear`, `concat`, `drop`, `insert`, `size`, `foreach`, and stream output.

`val_list` adds convenience overloads for `long` in `add(long)` and `insert(pos, long)`, creating `isl::val(ctx(), value)` before delegating.

### `isl::space`

`isl::space` wraps `isl_space *` and exposes the core space construction and metadata API:

- Constructors allocate map or set spaces through `isl_space_alloc` and `isl_space_set_alloc`.
- Dimension and tuple mutation APIs include `add_dims`, `add_named_tuple`, `add_unnamed_tuple`, `add_param`, `drop_dims`, `set_dim_id`, `set_domain_tuple`, `set_range_tuple`, `set_tuple_id`, and `set_from_params`.
- Domain/range transformations include `domain`, `range`, `curry`, `uncurry`, `wrap`, `unwrap`, `reverse`, `range_reverse`, `flatten_domain`, `flatten_range`, `product`, `map_from_set`, and `map_from_domain_and_range`.
- Constructors for affine/vector objects include `multi_aff`, `multi_aff_on_domain`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `param_aff_on_domain`, `identity_multi_aff_on_domain`, `identity_multi_pw_aff_on_domain`, `identity_pw_multi_aff_on_domain`, `zero_aff_on_domain`, `zero_multi_aff`, `zero_multi_pw_aff`, `zero_multi_union_pw_aff`, and `zero_multi_val`.
- Static factories include `params_alloc(ctx, nparam)` and `unit(ctx)`.
- Metadata and predicates include dimension count, dimension ids, tuple ids/names, `find_dim_by_id`, `has_*_tuple_id`, `has_equal_tuples`, `has_tuple_id`, `has_tuple_name`, `is_equal`, `is_params`, `is_set`, and `is_wrapping`.

String overloads construct `isl::id(ctx(), string)` and delegate to the id-taking overload.

### Dependence Analysis Wrappers

`union_access_info` wraps `isl_union_access_info *`:

- It can be built from a sink `isl::union_map`.
- `compute_flow()` produces `isl::union_flow`.
- Mutators `set_kill`, `set_may_source`, `set_must_source`, `set_schedule`, and `set_schedule_map` copy the receiver and release the new input into isl.

`union_flow` wraps `isl_union_flow *` and exposes accessors for `full_may_dependence`, `full_must_dependence`, `may_dependence`, `may_no_source`, `must_dependence`, and `must_no_source`, each with matching `get_*` aliases.

### `isl::union_map`

`union_map` wraps `isl_union_map *` and supports construction from `basic_map`, `map`, or string. Static factories include `empty(ctx)`, `from(multi_union_pw_aff)`, `from(union_pw_multi_aff)`, `from_domain`, `from_range`, and `from_domain_and_range`.

Visible operations cover:

- Conversions: `as_map`, `as_multi_union_pw_aff`, `as_union_pw_multi_aff`, `domain`, `range`, `deltas`, `params`, `space`, `map_list`, `wrap`, and stream output.
- Algebra and relation transformations: `apply_domain`, `apply_range`, `bind_range`, `coalesce`, `compute_divs`, `curry`, `uncurry`, `detect_equalities`, `domain_map`, `domain_product`, `eq_at`, `fixed_power`, `flat_range_product`, `gist`, `gist_domain`, `gist_params`, `gist_range`, `intersect`, `intersect_domain`, `intersect_range`, `intersect_params`, factor intersections, `lexmin`, `lexmax`, `polyhedral_hull`, `product`, `project_out_all_params`, `range_product`, `range_reverse`, `reverse`, `subtract`, `subtract_domain`, `subtract_range`, `unite`, `universe`, and `zip`.
- Preimage overloads for domain and range using `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, or `union_pw_multi_aff`.
- Predicates: `is_bijective`, `is_disjoint`, `is_empty`, `is_equal`, `is_injective`, `is_single_valued`, `is_strict_subset`, `is_subset`, and `isa_map`.

`every_map` and `foreach_map` adapt `std::function` callbacks to isl callback signatures.

### Union Piecewise-Affine Wrappers

`union_pw_aff` wraps `isl_union_pw_aff *` and supports construction from `aff`, `pw_aff`, string, or `union_set` plus `val`. It exposes direct C-backed operations such as `add`, `bind(id)`, `coalesce`, `domain`, `empty(space)`, `foreach_pw_aff`, `gist`, `intersect_domain`, `intersect_params`, `pullback`, `space`, `sub`, `subtract_domain`, `to_list`, and `union_add`.

Many `union_pw_aff` methods intentionally delegate to `multi_union_pw_aff` or `union_pw_multi_aff` by constructing a temporary wrapper from `*this`. This handles vector-like operations and conversions such as `add(multi_union_pw_aff)`, `add(union_pw_multi_aff)`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_map`, `at`, `bind(multi_id)`, `dim`, `extract_pw_multi_aff`, `flat_range_product`, `has_range_tuple_id`, `involves_locals`, `involves_nan`, `isa_pw_multi_aff`, `list`, `neg`, `plain_is_empty`, `plain_is_equal`, `preimage_domain_wrapped_domain`, `pw_multi_aff_list`, range factor/product methods, range tuple mutation, scaling, `set_at`, `size`, and union-add overloads.

`union_pw_multi_aff` wraps `isl_union_pw_multi_aff *` and supports construction from `union_set`, `multi_aff`, `pw_multi_aff`, `union_map`, `union_pw_aff`, or string. Visible APIs include `add`, `add_pw_multi_aff`, `apply`, conversions to `multi_union_pw_aff`, `pw_multi_aff`, and `union_map`, `coalesce`, `domain`, `empty(space)`, `empty(ctx)`, `extract_pw_multi_aff`, `flat_range_product`, `gist`, domain intersections, `intersect_params`, predicates for locals and single `pw_multi_aff` shape, `plain_is_empty`, preimage/pullback, `pw_multi_aff_list`, range factor/product, `space`, `sub`, `subtract_domain`, and `union_add`.

### `isl::union_set`

`union_set` wraps `isl_union_set *` and supports construction from `basic_set`, `point`, `set`, or string. It exposes standard union-set operations:

- `affine_hull`, `apply`, `as_set`, `coalesce`, `compute_divs`, `detect_equalities`, `empty(ctx)`, `gist`, `gist_params`, `identity`, `identity_union_pw_multi_aff`, `intersect`, `intersect_params`, `lexmin`, `lexmax`, `params`, `polyhedral_hull`, `preimage`, `sample_point`, `set_list`, `space`, `subtract`, `to_list`, `unite`, `universe`, and `unwrap`.
- Predicates include `contains`, `is_disjoint`, `is_empty`, `is_equal`, `is_strict_subset`, `is_subset`, and `isa_set`.
- `every_set`, `foreach_point`, and `foreach_set` adapt C callbacks to C++ `std::function`.

### `isl::val`

`val` wraps `isl_val *` and supports construction from `ctx` plus signed long or string. It exposes scalar arithmetic, comparisons, predicates, factories, and conversion:

- Arithmetic and normalization: `abs`, `add`, `ceil`, `div`, `floor`, `gcd`, `inv`, `max`, `min`, `mod`, `mul`, `neg`, `pow2`, `sub`, `trunc`, and `to_list`.
- Comparisons and numeric accessors: `abs_eq`, `cmp_si`, `den_si`, `num_si`, `sgn`, `eq`, `ne`, `ge`, `gt`, `le`, and `lt`.
- Predicates: `is_divisible_by`, `is_infty`, `is_int`, `is_nan`, `is_neg`, `is_neginfty`, `is_negone`, `is_nonneg`, `is_nonpos`, `is_one`, `is_pos`, `is_rat`, and `is_zero`.
- Factories: `infty`, `int_from_ui`, `nan`, `neginfty`, `negone`, `one`, and `zero`.

Most binary operations have `long` convenience overloads that create a same-context `isl::val` and delegate to the pointer-owning overload.

## Control Flow

The dominant control flow is straight-line wrapper forwarding:

1. A C++ member method is called on a wrapper object.
2. The receiver is either passed as `get()` for borrowed C APIs or `copy()` for C APIs that consume their first argument.
3. By-value wrapper parameters are released with `release()` when passed to C APIs that take ownership.
4. Raw C return values are wrapped with `manage`, returning a new C++ RAII object or status wrapper.

Copy assignment uses copy-swap across the visible wrappers: the parameter is taken by value, `ptr` is swapped, and the old pointer is freed when the temporary is destroyed. `release()` transfers ownership out and nulls the source pointer. Destructors guard `if (ptr)` before calling the matching `isl_*_free`.

Callback-based APIs have a repeated adapter pattern. A stack `fn_data` struct stores the `std::function`; a non-capturing lambda casts the `void *` user data back to that struct, wraps the isl callback argument, calls the C++ function, then returns `stat.release()` or `boolean.release()` to isl. This pattern appears in `set::foreach_basic_set`, `set::foreach_point`, all list `foreach` methods, `union_map::every_map`, `union_map::foreach_map`, `union_pw_aff::foreach_pw_aff`, `union_set::every_set`, `union_set::foreach_point`, and `union_set::foreach_set`.

Stream output has a repeated branch: call `isl_*_to_str`, set `std::ios_base::badbit` if the returned `char *` is null, otherwise write the C string and free it with `free`.

## State And Ownership

- Each wrapper owns a single raw isl pointer named `ptr`; the pointer may be null after default construction or `release()`.
- `copy() const &` calls the matching `isl_*_copy` and returns an owning `__isl_give` pointer.
- `get() const` returns a borrowed `__isl_keep` pointer.
- `release()` returns the owned raw pointer and sets the wrapper to null.
- Constructors from other wrapper objects generally consume their by-value argument with `release()`, preserving isl's ownership annotations.
- Methods marked `const` are value-style operations, not in-place mutation. They copy the receiver before calling consuming C functions.
- Status-like return types `boolean`, `stat`, and `size` are small wrapper types defined earlier in the same file. This chunk repeatedly returns them through `manage(res)`.
- Context-sensitive convenience overloads construct ids or values with `ctx()`, so they depend on the receiver having a non-null pointer and a valid isl context.

## Dependencies

- This chunk depends on the class declarations and helper wrappers defined earlier in `isl-noexceptions.h`, including `ctx`, `boolean`, `stat`, `size`, `id`, `basic_set`, `basic_map`, `map`, `union_map`, `union_set`, affine wrappers, list wrappers, and schedule-node base wrappers.
- It depends directly on the C isl API and ownership conventions exposed by included isl headers: `isl_set_*`, `isl_space_*`, `isl_union_map_*`, `isl_union_set_*`, `isl_union_pw_aff_*`, `isl_union_pw_multi_aff_*`, `isl_val_*`, and related list/dependence APIs.
- It uses C++ standard library pieces declared earlier in the header: `std::swap`, `std::string`, `std::function`, `std::ostream`, and `std::ios_base::badbit`.
- Stream output uses C allocation semantics from isl string APIs and releases with `free`.
- The entire chunk is inside the `ISL_CPP_CHECKED` conditional region and `namespace isl`, both opened before this range.

## Risks And Invariants

- Null-pointer risk is visible across the whole chunk. Most methods call `get()`, `copy()`, or `ctx()` without checking `is_null()`, so callers must not invoke ordinary operations on default-constructed or released wrappers.
- Ownership correctness is critical. Passing a borrowed pointer to `manage` where `manage_copy` is required, or failing to `release()` an owned by-value argument into a consuming C API, would cause leaks, double frees, or use-after-free. The generated patterns distinguish these cases carefully in callbacks such as `every_map`/`every_set`, which use `manage_copy`, versus `foreach_*`, which use `manage` for callback arguments supplied with transfer semantics.
- The no-exceptions contract means errors propagate as null isl pointers, `boolean`/`stat` values, or stream `badbit`; constructors and member functions do not throw C++ exceptions on isl failure.
- String getters such as `set::dim_name`, `set::tuple_name`, and `space::tuple_name` construct `std::string tmp(res)` without checking `res` for null. Invalid dimensions or unnamed tuples may therefore be unsafe unless the underlying isl API guarantees a non-null result in the caller's situation.
- `operator<<` calls `free(str)` after successful `isl_*_to_str`; this assumes all isl string APIs in this chunk allocate with the C allocator compatible with `free`.
- Callback adapters store the user `std::function` on the stack and pass its address to isl. This is safe only because the relevant isl callback APIs are synchronous and do not retain the callback data pointer after returning.
- Long convenience overloads use `ctx()` from the receiver. If the receiver is null, these overloads fail before reaching the underlying arithmetic or id-setting operation.
- The visible chunk ends the namespace and include guard. Any generated edit in this region must preserve the final `} // namespace isl` and `#endif /* ISL_CPP_CHECKED */`.

## Unresolved Cross-Chunk References

- The `schedule_node_filter` copy constructor begins before line 18226; this chunk starts inside that implementation.
- The base classes and declarations for all wrappers are earlier in the file. This chunk shows implementations but not the class declarations, overload sets, enum definitions, or helper types.
- Earlier wrapper families such as `aff`, `map`, `basic_set`, `multi_union_pw_aff`, `pw_multi_aff`, and `schedule_node` are referenced heavily but implemented outside this chunk.
- The `ISL_CPP_CHECKED` conditional and `namespace isl` opening are outside the requested range.
- The generated source of this header, if any, is not visible here. This report describes the checked-in generated output only.
- The underlying C isl function contracts determine details such as callback argument ownership and nullability of string getters; those contracts are referenced by naming the C functions but are not defined in this chunk.

