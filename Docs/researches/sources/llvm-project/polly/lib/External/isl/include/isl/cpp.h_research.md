# Research: sources/llvm-project/polly/lib/External/isl/include/isl/cpp.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_43d632c7c13a_0001: lines 1-6761
- chunk_339f691a3eee_0002: lines 6762-15966
- chunk_370d0b418a8f_0003: lines 15967-24698
- chunk_1ebf9308cbae_0004: lines 24699-30890

## Synthesized Findings

### chunk_43d632c7c13a_0001 lines 1-6761

# Chunk Research: chunk_43d632c7c13a_0001

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/cpp.h`
Line range: 1-6761

## Scope

This chunk is the opening portion of isl's generated C++ binding header. It establishes the include guard, exception and context helpers, includes the underlying C isl headers, forward-declares all C++ wrapper types, declares a large set of RAII wrapper classes, and begins the inline implementations for `isl::aff`, `isl::aff_list`, `isl::ast_build`, `isl::ast_expr`, `isl::ast_expr_id`, and `isl::ast_expr_int`. The chunk ends at the first line of `ast_expr_op` implementation, so most method bodies for the declared classes are in later chunks.

## APIs and Types

The file begins with `ISL_CPP` include guards and includes C++ standard headers for callbacks, ownership, streaming, exceptions, strings, and type traits. Under C++17 it also includes `<any>` and `<optional>` for `isl::id` user payload helpers.

The initial `isl::ctx` wrapper is a very small owner-like adapter around `isl_ctx *`. It supports construction from a raw `isl_ctx *`, `get()`, `release()`, and, under C++17, a `free_user(void *)` deleter for dynamically allocated `std::any` values attached to isl ids.

Exception support is controlled by `ISL_USE_EXCEPTIONS`. With exceptions enabled, `isl::exception` derives from `std::exception`, stores its message in `std::shared_ptr<std::string>`, exposes `throw_error`, `throw_invalid`, and `throw_last_error`, and maps isl error codes to typed subclasses such as `exception_abort`, `exception_alloc`, `exception_internal`, `exception_invalid`, `exception_quota`, and `exception_unsupported`. With exceptions disabled, `isl::exception` is a small aborting shim that prints invalid-argument diagnostics and calls `abort()`. `ISL_CPP_TRY` and `ISL_CPP_CATCH_ALL` abstract try/catch blocks so callback wrappers compile both ways.

`options_scoped_set_on_error` temporarily sets the isl context `on_error` option and restores it in its destructor. Most generated method bodies use this to force isl errors into either recoverable errors for C++ exceptions or aborts when exceptions are disabled.

After the helper block, the header includes many C isl APIs: `id`, `id_to_id`, `space`, `val`, `aff`, `set`, `map`, `ilp`, union set/map, flow, schedule, schedule node, AST build, and fixed box headers. It then forward-declares wrapper classes for affine expressions, lists, AST expression and AST node subtypes, sets/maps, schedules, union types, spaces, ids, points, and values.

Declared wrapper classes in this range include:

- Affine and piecewise affine families: `aff`, `multi_aff`, `pw_aff`, `multi_pw_aff`, `pw_multi_aff`, `union_pw_aff`, `multi_union_pw_aff`, `union_pw_multi_aff`, plus their list forms where applicable.
- Set/map families: `basic_set`, `set`, `union_set`, `basic_map`, `map`, `union_map`, plus list forms.
- AST families: `ast_build`, `ast_expr`, `ast_expr_id`, `ast_expr_int`, `ast_expr_op` and concrete op subclasses, `ast_node` and concrete node subclasses, plus node lists.
- Schedule families: `schedule`, `schedule_constraints`, `schedule_node` and concrete node subclasses for band, context, domain, expansion, extension, filter, guard, leaf, mark, sequence, and set.
- Utility wrappers: `id`, `id_list`, `id_to_ast_expr`, `id_to_id`, `space`, `val`, `val_list`, `multi_val`, `fixed_box`, `point`, `union_access_info`, and `union_flow`.

For every C object wrapper, the generated API follows a common shape: protected raw `isl_* *ptr`, a protected `__isl_take` constructor, friend `manage` and `manage_copy` functions, default and copy constructors, assignment by copy-swap, destructor, `copy()`, `get()`, `release()`, `is_null()`, and `ctx()`. Most domain operations are thin inline declarations that return other wrapper objects and mirror the names of underlying C functions or generated convenience overloads.

Several type hierarchies expose runtime subtype checks through `template <class T> bool isa() const` and `template <class T> T as() const`. `ast_expr` dispatches on `isl_ast_expr_get_type`, `ast_expr_op` dispatches on `isl_ast_expr_op_get_type`, `ast_node` dispatches on `isl_ast_node_get_type`, and `schedule_node` similarly supports concrete schedule-node downcasts.

`isl::id` gains C++17-only APIs for attaching and retrieving typed `std::any` user data: an extra constructor with `(ctx, string, any)`, `try_user<T>()`, and `user<T>()`. Implementations for these methods are outside this chunk.

The implemented portion begins at line 4578. It defines `manage/manage_copy`, core RAII methods, printing, and many operations for `aff`; list operations and callback adapters for `aff_list`; persistent callback handling and AST generation entry points for `ast_build`; core RAII, subtype dispatch, C-code conversion, and printing for `ast_expr`; and accessors for `ast_expr_id` and `ast_expr_int`.

## Control Flow

The dominant control-flow pattern is generated wrapper forwarding:

1. Check `ptr` and consuming arguments for null.
2. Capture the current isl context with `ctx()` or a direct `isl_*_get_ctx`.
3. Construct `options_scoped_set_on_error` to configure isl error behavior for the call.
4. Call an underlying `isl_*` C function with either `copy()`, `get()`, or `release()` depending on ownership requirements.
5. If the C result is null or a negative status, call `exception::throw_last_error(saved_ctx)`.
6. Wrap successful returned pointers with `manage(res)`.

Many overloads do not call C directly. Instead, they convert a narrow object into a richer wrapper and delegate, for example `aff` operations often construct `isl::pw_aff(*this)` or `isl::multi_aff(*this)` and call the corresponding piecewise or multi operation. String overloads commonly allocate an `isl::id(ctx(), id)` or `isl::val(ctx(), value)` and delegate to the typed overload.

Copy construction for most wrappers is not nullable: copying a wrapper with a null `ptr` throws invalid input. Default construction creates a null wrapper, but almost every operation except `is_null()` and assignment rejects it.

`aff_list::foreach` and `aff_list::foreach_scc` adapt C++ callbacks to C callbacks. They store `std::function` and `std::exception_ptr` in stack data structs, call user functions through lambdas passed to isl, convert exceptions into `isl_stat_error` or `isl_bool_error`, and rethrow captured exceptions after the C call returns.

`ast_build` has more involved callback control flow. `set_at_each_domain()` copies the build object, stores the supplied callback in shared state, and registers a static C callback with `isl_ast_build_set_at_each_domain`. AST construction methods such as `access_from`, `call_from`, `expr_from`, `node_from`, and `schedule()` check the callback state after the isl call and rethrow any captured exception. `release()` is forbidden when persistent callbacks are installed because isl may retain the callback data pointer.

Streaming operators call isl `*_to_str`, write the returned C string to an `std::ostream`, then free it. `ast_expr::to_C_str()` similarly calls `isl_ast_expr_to_C_str`, constructs a `std::string`, and frees the C buffer, though it does not explicitly null-check the returned pointer in this chunk.

## State and Ownership

Each wrapper's primary state is its raw isl pointer. Ownership transfer is explicit:

- `copy()` returns a new owned C pointer without changing the wrapper.
- `get()` returns a borrowed C pointer.
- `release()` transfers the owned pointer out and nulls the wrapper.
- Destructors free non-null owned pointers with the matching `isl_*_free`.
- Methods taking wrapper arguments by value often consume them with `release()`.
- Methods taking `const &` generally call another wrapper method or use borrowed/copy semantics.

The error path depends on state stored in the isl context. Before most calls, the generated code changes `on_error`; after a failed call, `throw_last_error` reads `isl_ctx_last_error`, message, source file, and line, resets the isl context error, and throws a typed C++ exception when enabled.

Callback state is local for `aff_list` traversal, but persistent for `ast_build::set_at_each_domain` through `std::shared_ptr<at_each_domain_data>`. Copying an `ast_build` copies that shared callback state, so exceptions and callback lifetime can cross wrapper copies.

Under C++17, id user payload state is stored outside the wrapper in isl's user pointer slot as a heap-allocated `std::any`, with `ctx::free_user` intended as the cleanup hook.

## Dependencies

This chunk depends directly on the C isl API and its ownership annotations/macros, including `__isl_take`, `__isl_keep`, `__isl_give`, `isl_stat`, `isl_bool`, `isl_error`, `ISL_ON_ERROR_CONTINUE`, and `ISL_ON_ERROR_ABORT`. It requires a wide set of isl C headers so the generated wrapper declarations can name all pointer types and functions.

The C++ standard-library dependencies are `std::function`, `std::shared_ptr`, `std::exception`, `std::exception_ptr`, `std::current_exception`, `std::rethrow_exception`, `std::string`, `std::to_string`, `std::enable_if`, `std::is_same`, `std::ostream`, and, conditionally, `std::any` and `std::optional`.

The generated code also depends on C allocation routines for returned strings (`free`) and, in no-exception builds, `fprintf` and `abort`.

## Risks and Edge Cases

Null wrappers are easy to create through default construction, but nearly all meaningful operations reject them at runtime. This is intentional but means misuse is detected dynamically rather than by the type system.

Many overloads consume by-value arguments with `release()`. Callers must understand that passing an object by value creates a wrapper copy first, while passing a temporary transfers the temporary's pointer. Incorrect assumptions about copied versus consumed state can be subtle when reading generated code.

The header is very large and generated. Any manual edit risks breaking consistency between declarations and definitions, overload sets, ownership annotations, or C API naming conventions.

`options_scoped_set_on_error` mutates context-wide error handling. The RAII restore pattern is sound for simple call stacks, but it still means wrapper calls temporarily alter shared `isl_ctx` state and may be sensitive to concurrent use of the same context.

Callback adapters have exception bridging, but only where the generator added `exception_ptr` plumbing. Direct C calls returning strings or borrowed data need individual null/error checks; `ast_expr::to_C_str()` constructs `std::string` from the returned pointer before checking for null, so a null return would be unsafe in this chunk.

`ast_build` copies share callback data. This preserves callback lifetime for isl, but shared exception state can be surprising if several copied build objects are used around the same callback.

When exceptions are disabled, invalid input and unexpected error paths abort the process. Consumers compiling with `ISL_USE_EXCEPTIONS=0` get no recoverable error path from these bindings.

## Unresolved Cross-Chunk References

Most class declarations in this chunk have implementations after line 6761. This includes `ast_expr_op` methods and all concrete AST op subtype implementations, `ast_node` and AST node subtype implementations, set/map/schedule/union/value/space/id implementations, arithmetic operators or additional streaming helpers for later types, and the C++17 `id` user-data helpers.

Several declarations delegate to wrapper constructors and methods whose definitions are outside this chunk, such as conversions among `aff`, `multi_aff`, `pw_aff`, `pw_multi_aff`, `union_pw_aff`, and `union_pw_multi_aff`. The behavior described here is visible from declarations and early implementations, but full conversion details require later chunks.

The chunk starts at the file beginning, so there are no prior source chunks required to understand setup. It ends mid-implementation at `ast_expr_op::ast_expr_op(__isl_take isl_ast_expr *ptr)`, so the next chunk is needed to complete AST expression operator control flow and verify consistency of subtype casts and streaming operators.


### chunk_339f691a3eee_0002 lines 6762-15966

# Chunk Research: chunk_339f691a3eee_0002

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/cpp.h`
Line range: 6762-15966

## Scope

This chunk covers a large generated-style section of the isl C++ wrapper implementation. It starts inside `isl::ast_expr_op` after the taking-pointer constructor that begins just before the chunk, then implements AST expression operation subtypes, AST node wrappers, list wrappers, map/set wrappers, ID wrappers, and multi-affine wrappers through the beginning of `isl::multi_pw_aff::list()`.

The implementation pattern is consistent: each C++ class owns a raw isl C handle, validates null inputs, temporarily switches isl error handling to the C++ exception mode, calls the corresponding `isl_*` C API, converts failures into `isl::exception`, and returns another RAII wrapper via `manage` or direct construction.

## APIs Covered

### AST expression operation wrappers

- `ast_expr_op` provides type-dispatch helpers `isa_type`, `isa`, and `as`, plus operation argument accessors `arg/get_arg` and `n_arg/get_n_arg`.
- The concrete `ast_expr_op_*` subtypes implemented in this chunk are `access`, `add`, `address_of`, `and`, `and_then`, `call`, `cond`, `div`, `eq`, `fdiv_q`, `ge`, `gt`, `le`, `lt`, `max`, `member`, `min`, `minus`, `mul`, `or`, `or_else`, `pdiv_q`, `pdiv_r`, `select`, `sub`, and `zdiv_r`.
- Each concrete subtype only supplies constructors, copy assignment, `ctx()`, and `operator<<`; operation-specific semantics are inherited from `ast_expr_op` and the underlying `isl_ast_expr` operator type.

### AST node wrappers

- `ast_node` defines `manage`, `manage_copy`, ownership operations (`copy`, `get`, `release`, destructor), runtime subtype helpers, `ctx()`, `map_descendant_bottom_up`, `to_C_str`, `to_list`, and stream output.
- `ast_node_block` adds construction from `ast_node_list` and exposes `children/get_children`.
- `ast_node_for` exposes loop structure: `body`, `cond`, `inc`, `init`, `iterator`, and `is_degenerate`.
- `ast_node_if` exposes `cond`, `then_node`, `else_node`, and `has_else_node`.
- `ast_node_mark` exposes marker `id` and wrapped `node`.
- `ast_node_user` constructs a user node from `ast_expr` and exposes `expr`.

### List wrappers

- `ast_node_list`, `id_list`, and `map_list` implement the standard isl list API pattern: allocation from context and size, construction from one element, optional string parsing, `add`, `at/get_at`, `clear`, `concat`, `drop`, `insert`, `set_at`, `size`, `foreach`, `foreach_scc`, and stream output.
- `id_list` additionally provides overloads that convert `std::string` to `isl::id` for `add`, `insert`, and `set_at`.
- The list callbacks wrap C callback protocols into `std::function` and preserve exceptions through `std::exception_ptr`.

### Basic map and basic set wrappers

- `basic_map` owns `isl_basic_map *` and exposes construction from a string plus a large map/set algebra surface.
- Direct `isl_basic_map_*` calls in this chunk include affine hull, domain/range application, deltas, equality detection, flattening, gist/intersections with basic objects, emptiness/equality/subset predicates, lexicographic min/max, reverse, sample, union with another `basic_map`, and stream output.
- Many `basic_map` overloads promote to `isl::map(*this)` or `isl::union_map(*this)` and delegate to wider-domain APIs. This covers conversions, domain/range products, factor operations, fixed power, tuple metadata, preimages, bounds, subtraction, wrapping, zipping, and union-map interactions.
- `basic_set` similarly owns `isl_basic_set *`, constructs from `point` or string, and directly wraps basic-set C APIs for affine hull, apply to `basic_map`, detect equalities, `dim_max_val`, flatten, gist/intersect/intersect_params with basic sets, emptiness/equality/subset predicates, sample/sample_point, conversion to `set`, union with another `basic_set`, and stream output.
- Many `basic_set` overloads delegate through `isl::set(*this)` or `isl::union_set` for broader set operations and conversions.

### Fixed boxes and IDs

- `fixed_box` wraps `isl_fixed_box *`, including string parsing, validity checks, `offset/get_offset`, `plain_is_equal`, `size/get_size`, `space/get_space`, and stream output.
- `id` wraps `isl_id *`, parses from string, exposes `name/get_name`, `to_list`, stream output, and C++17-only user payload support using `std::any`.
- The C++17 `id(ctx, str, any)`, `try_user<T>`, and `user<T>` APIs depend on `ctx::free_user` being registered as the isl free callback; they reject unrelated raw user pointers.

### ID maps

- `id_to_ast_expr` wraps `isl_id_to_ast_expr *`, supports allocation by context/min size or string parsing, equality, and `set` by `id` or by string key.
- `id_to_id` wraps `isl_id_to_id *`, supports allocation/string parsing, equality, and `set` overloads for `id` and `std::string` key/value combinations.

### Map wrappers

- `map` wraps `isl_map *` and provides direct C API bindings for parsing, affine hull, domain/range application, conversion to basic or union forms, bind operations, coalescing, complement, compute divs, curry/uncurry, deltas, detect equalities, domain/range extraction, domain/range maps and products, flatten variants, foreach over basic maps, gist variants, tuple-id metadata, intersections, bijective/injective/single-valued/equality/subset predicates, lexicographic comparisons and extrema, preimages, products, projections, range lattice/fixed-box queries, reverse, sample, tuple setting, space queries, subtract, list/union conversion, universe, bounds, wrapping, zipping, and stream output.
- Like `basic_map`, several overloads convert to `union_map` for union-domain operations or convert `basic_map`/`basic_set`/`point` arguments into broader `map`/`set` wrappers.

### Multi affine wrappers

- `multi_aff` wraps `isl_multi_aff *`, constructs from `aff`, `space + aff_list`, or string, and exposes arithmetic, constants, conversions, element access, bind operations, domain/identity helpers, range products, floor, gist, tuple metadata, local/nan/parameter predicates, list access, min/max, negation, pullbacks, products, range factorization, scaling, element replacement, tuple setting, size/space, subtraction, domain subtraction, conversions to piecewise/union forms, and zero constructors.
- `multi_id` wraps `isl_multi_id *`, constructs from `space + id_list` or string, and exposes element access, flat/range products, list access, equality, element replacement, size, space, and stream output.
- `multi_pw_aff` begins at line 15378. This chunk covers construction from `aff`, `multi_aff`, `pw_aff`, `space + pw_aff_list`, `pw_multi_aff`, and string, plus ownership operations and initial APIs through `list()`: arithmetic/add constants, conversions to map/multi-aff/set, element access, bind operations, coalesce, domain operations, flat range products, gist/gist_params, tuple-id checks, identity constructors, domain/parameter intersections, nan/parameter predicates, `isa_multi_aff`, and list access. Its implementation continues after this chunk.

## Control Flow

Most functions are straight-line wrappers:

- Validate `ptr` and any owning wrapper arguments with `is_null()`.
- Capture an isl context via `ctx()` or the argument's `ctx()`.
- Instantiate `options_scoped_set_on_error saved_on_error(saved_ctx, exception::on_error)`.
- Call an `isl_*` C function using `copy()` for non-consuming receiver inputs and `release()` for consumed arguments.
- Check the C result: null pointer returns trigger `exception::throw_last_error(saved_ctx)`, negative integer/bool returns trigger the same, and valid handles are returned with `manage(res)`.

The nontrivial control flow appears in callback adapters:

- `ast_node::map_descendant_bottom_up` builds a local `fn_data` with a `std::function` and `std::exception_ptr`; its C lambda wraps the incoming `isl_ast_node *` with `manage`, calls the C++ function, releases the returned wrapper, and stores any thrown exception for rethrow after the isl traversal returns.
- `*_list::foreach` follows the same pattern for void callbacks, returning `isl_stat_error` on C++ exceptions.
- `*_list::foreach_scc` has two callback bridges: a boolean `follows` predicate returning `isl_bool_true/false/error`, and a component callback that receives an owned list wrapper. Exceptions from either bridge are rethrown before checking the isl status code.

There is also overload-control flow through wrapper promotion. For example, `basic_map` delegates many operations to `isl::map(*this)`, `map` delegates union-scope operations to `isl::union_map(*this)`, and `multi_aff` delegates piecewise or union behavior through `isl::pw_multi_aff(*this)` or `isl::multi_union_pw_aff`.

## State And Ownership

- Each wrapper stores one raw pointer member named `ptr`.
- Default constructors set `ptr` to `nullptr`; destructors free non-null handles with the matching `isl_*_free`.
- Copy constructors reject null source wrappers and use the matching `isl_*_copy`.
- Assignment uses copy-and-swap, so ownership changes atomically with respect to C++ exceptions.
- `get()` returns a borrowed pointer, `copy()` returns a new isl-owned copy, and `release()` transfers ownership out and nulls the wrapper.
- Methods declared `const` still often produce modified objects by passing `copy()` of the receiver into the consuming isl C API.
- Arguments passed by value are frequently consumed via `release()`. Arguments passed by const reference are normally inspected or copied by a delegated wrapper call.
- String overloads synthesize `isl::id` or `isl::val` objects using the receiver context, then call the primary owning overload.
- `operator<<` implementations allocate C strings with `isl_*_to_str`, write them to the stream, and free them with `free`.

## Dependencies

- This chunk depends on isl C APIs for AST expressions/nodes, basic maps/sets, fixed boxes, IDs, ID maps, maps, lists, multi-affine expressions, and multi-piecewise affine expressions.
- It depends on C++ wrapper types declared earlier or implemented in other chunks, including `ctx`, `exception`, `options_scoped_set_on_error`, `val`, `space`, `set`, `union_set`, `union_map`, `pw_aff`, `pw_multi_aff`, `multi_val`, `multi_union_pw_aff`, `union_pw_multi_aff`, `point`, `schedule`, and other wrapper classes used for conversions.
- It depends on helper macros `ISL_CPP_TRY` and `ISL_CPP_CATCH_ALL` around callback boundaries.
- It depends on standard C++ library facilities: `std::swap`, `std::function`, `std::exception_ptr`, `std::current_exception`, `std::rethrow_exception`, `std::string`, and, under C++17, `std::any` and `std::optional`.
- It depends on C allocation semantics for strings returned by isl, using `free`.

## Risks And Edge Cases

- `ctx()` methods generally call `isl_*_get_ctx(ptr)` without a local null check. Most public methods check first, but direct calls to `ctx()` on null wrappers can dereference null through the C API.
- Some methods construct `std::string tmp(res)` after C APIs that return `const char *` or `char *` without explicitly checking `res`; this assumes isl returns non-null on success or reports through the context.
- Callback adapters use `manage(arg_0)` when isl gives the callback an owning pointer and `manage_copy` where the C callback receives borrowed pointers. Correctness depends on the exact ownership contract of each isl callback API.
- Methods returning `bool` from isl integer/`isl_bool` results rely on checking `< 0` first, then converting nonzero to `true`.
- Overload delegation can hide failures in conversion constructors such as `isl::map(*this)`, `isl::set(*this)`, or `isl::multi_pw_aff(multi2)`. Those constructors live outside some visible subranges and must preserve the same null/error behavior.
- `id` user payload support only recognizes pointers installed by this C++ wrapper. Raw isl IDs with other user pointers intentionally fail `try_user`/`user`, which may surprise mixed C/C++ API consumers.
- The chunk ends mid-`multi_pw_aff`; any behavior after `list()` is not visible here.

## Unresolved Cross-Chunk References

- The opening of `ast_expr_op` is before this chunk; the taking-pointer constructor and section header start just above line 6762.
- Base declarations, class layouts, static `type` values for subtype checks, and many operator overload declarations are outside this implementation slice.
- `ast_expr`, `ast_expr_id`, and `ast_expr_int` are implemented before this chunk and are referenced by AST-node and expression-operation APIs here.
- `ctx`, `exception`, `options_scoped_set_on_error`, and `ctx::free_user` are defined earlier and are central to all error and user-pointer behavior in this chunk.
- `set`, `union_set`, `union_map`, `pw_aff`, `pw_multi_aff`, `multi_val`, `multi_union_pw_aff`, `union_pw_multi_aff`, and related list wrappers are either implemented before or after this chunk; many visible methods delegate to them.
- The `multi_pw_aff` implementation continues after line 15966, so the complete API surface and stream output for that class must be merged from the next chunk.


### chunk_370d0b418a8f_0003 lines 15967-24698

# Chunk Research: chunk_370d0b418a8f_0003

Source: `sources/llvm-project/polly/lib/External/isl/include/isl/cpp.h`
Line range: 15967-24698

## Scope

This chunk is a generated C++ wrapper implementation slice for isl objects. It starts inside the `isl::multi_pw_aff` implementation and ends inside `isl::set::unshifted_simple_hull()`, so both the opening and closing APIs are incomplete across chunk boundaries.

Major implementation blocks visible in this range:

- Tail of `isl::multi_pw_aff` methods at lines 15967-16472.
- Full `isl::multi_union_pw_aff` implementation at lines 16474-17000.
- Full `isl::multi_val` implementation at lines 17002-17470.
- Full `isl::point` implementation at lines 17472-18266.
- Full `isl::pw_aff` implementation at lines 18268-19679.
- Full `isl::pw_aff_list` implementation at lines 19681-19965.
- Full `isl::pw_multi_aff` implementation at lines 19967-21281.
- Full `isl::pw_multi_aff_list` implementation at lines 21283-21567.
- Full `isl::schedule` implementation at lines 21569-21733.
- Full `isl::schedule_constraints` implementation at lines 21735-22027.
- Full `isl::schedule_node` implementation at lines 22029-22707.
- Full typed schedule-node wrappers: `schedule_node_band`, `schedule_node_context`, `schedule_node_domain`, `schedule_node_expansion`, `schedule_node_extension`, `schedule_node_filter`, `schedule_node_guard`, `schedule_node_leaf`, `schedule_node_mark`, `schedule_node_sequence`, and `schedule_node_set` at lines 22709-23459.
- Beginning and most of `isl::set` implementation at lines 23461-24698.

## APIs And Behavior

### `multi_pw_aff` tail

The visible tail covers arithmetic and composition helpers: `max`, `min`, `neg`, `product`, `pullback`, `range_product`, `scale`, `scale_down`, `sub`, `union_add`, `zero`, tuple-id accessors, `set_at`, `set_range_tuple`, `size`, `space`, and stream output. Direct wrappers call `isl_multi_pw_aff_*` C APIs and return managed C++ objects. Overloads for `aff`, `multi_aff`, `pw_aff`, `pw_multi_aff`, `multi_union_pw_aff`, and `union_pw_multi_aff` usually convert through another wrapper type and delegate rather than calling a separate C API.

### `multi_union_pw_aff`

This block implements ownership helpers (`manage`, `manage_copy`, constructors, assignment, destructor, `copy`, `get`, `release`, `is_null`, `ctx`) and operations for union-valued multi piecewise affine expressions. APIs include arithmetic (`add`, `sub`, `neg`, `union_add`), domain/range operations (`bind`, `domain`, `flat_range_product`, `range_product`, `pullback`), simplification (`coalesce`, `gist`, `gist_params`, intersections), tuple metadata (`range_tuple_id`, `set_range_tuple`, reset), scaling, indexing, list conversion, `zero`, equality, NaN checks, and stream output.

### `multi_val`

`multi_val` mirrors the same RAII wrapper pattern for `isl_multi_val *`. It exposes vector-like value operations: `add`, `sub`, `min`, `max`, `neg`, `product`, `range_product`, element access and mutation, tuple-id metadata, scaling, `space`, `list`, `zero`, equality checks, NaN checks, and `operator<<`.

### `point`

`point` owns an `isl_point *`, but almost all semantic operations are implemented by converting the point to `isl::basic_set(*this)` and delegating to the corresponding `basic_set`, `set`, or `union_set` methods. Visible APIs cover set-like transformations and predicates: hulls, apply, bind, complement, gist, intersect, subset/equality predicates, lexmin/lexmax, lower/upper bounds, parameter projection, preimage, product, sample, stride, subtraction, union, unwrap/wrapping, and conversions to `multi_val`, `set`, `union_set`, list, and stream output. The direct C call in this block is mainly `isl_point_get_multi_val` for `multi_val()`.

### `pw_aff`

`pw_aff` is a large wrapper around `isl_pw_aff *`. It includes constructors from `aff` and string parsing, then many operations:

- Arithmetic and constants: `add`, `sub`, `mul`, `div`, `mod`, `neg`, `scale`, `scale_down`, `max`, `min`, `add_constant`.
- Conversions: `as_aff`, `as_map`, `as_multi_aff`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_set`, `as_union_map`.
- Domain/range manipulation: `bind`, `bind_domain`, `bind_domain_wrapped_domain`, `domain`, `domain_reverse`, `insert_domain`, `intersect_domain`, `intersect_domain_wrapped_domain`, `intersect_domain_wrapped_range`, `pullback`, `reset_range_tuple_id`, `set_range_tuple`, `unbind_params_insert_domain`.
- Comparisons and sets: `eq_set`, `ne_set`, `lt_set`, `le_set`, `gt_set`, `ge_set`, `plain_is_equal`, `plain_is_empty`.
- Analysis: `eval`, `foreach_piece`, `gist`, `gist_params`, `has_range_tuple_id`, `involves_locals`, `involves_nan`, `involves_param`, `isa_aff`, `isa_multi_aff`, `isa_pw_multi_aff`, `max_val`, `min_val`, `params`, `plain_get_val_if_fixed`, `space`, `zero_on_domain`.
- Cross-wrapper overloads delegate to `pw_multi_aff`, `union_pw_aff`, `union_pw_multi_aff`, `multi_pw_aff`, and `multi_union_pw_aff` when the requested type is broader than a scalar `pw_aff`.

### `pw_aff_list` and `pw_multi_aff_list`

The list wrappers manage `isl_pw_aff_list *` and `isl_pw_multi_aff_list *`. They expose list creation from context/count, singleton creation, string parsing, `add`, `at`, `clear`, `concat`, `drop`, `insert`, `set_at`, `size`, and `operator<<`.

Both list types implement callback-heavy `foreach` and `foreach_scc`. `foreach_scc` has two callbacks: a boolean `follows` relation and a component callback receiving a list. Exceptions thrown by C++ callbacks are captured in `std::exception_ptr`, the C callback returns an isl error sentinel, and the wrapper rethrows after the C API returns.

### `pw_multi_aff`

`pw_multi_aff` wraps `isl_pw_multi_aff *` and supports construction from `multi_aff`, `pw_aff`, and strings. Its APIs cover arithmetic, product/range-product/flat-range-product, pullback/preimage, domain operations, gist/intersection/subtraction of domains, piece iteration, list conversion, tuple metadata, scaling, `set_at`, space/size, conversions to `multi_pw_aff` and `union_pw_multi_aff`, and stream output. Many scalar-like overloads convert `aff`, `pw_aff`, or `multi_aff` into `pw_multi_aff` or delegate through `multi_pw_aff`/`multi_union_pw_aff`.

### Scheduling wrappers

`schedule` wraps `isl_schedule *` with construction/parsing, domain/map/root access, creation from domain, pullback by `union_pw_multi_aff`, and stream output.

`schedule_constraints` wraps `isl_schedule_constraints *` with accessors and setters for domain, context, validity, coincidence, proximity, conditional validity, conditional validity condition, and `compute_schedule()`.

`schedule_node` wraps `isl_schedule_node *`. It adds templated subtype helpers `isa_type`, `isa<T>()`, and `as<T>()`, then exposes tree navigation and mutation APIs: ancestor/child traversal, sibling/parent/root, `graft_after`, `graft_before`, inserts for context/filter/guard/mark/partial schedule/sequence/set, ordering, prefix schedule queries, schedule extraction, shared ancestor, depth/children queries, equality, subtree anchoring, and callback traversal/mapping.

Typed schedule-node classes are thin subclasses over `schedule_node`. `schedule_node_band` has meaningful band operations: AST build options, isolate option, member coincidence, `mod`, `n_member`, partial schedule, permutability, scaling, shifting, splitting, tiling, and AST loop type setters for default/atomic/unroll/separate. The other typed wrappers expose their node payloads: context, domain, expansion/contraction, extension, filter, guard, plus stream output for leaf/mark/sequence/set.

### `set` beginning

The `set` block wraps `isl_set *` with construction from `basic_set`, `point`, and string parsing. Visible methods cover most set operations: affine/polyhedral/simple hulls, apply, bind, coalesce, complement, equalities, param dropping/projection, empty/universe constructors, flattening, foreach basic sets and points, gist, identity, indicator function, insert domain, intersections, predicates, lattice tile, lexmin/lexmax and affine forms, lower bounds, min/max multi pw aff and values, params, fixed-value extraction, preimage, product, sampling, list/union conversions, stride, subtract, translation, tuple dimension, unbind params, union, and the start of `unshifted_simple_hull()`.

## Control Flow

Most methods follow a generated wrapper template:

1. Validate `ptr` and any owned arguments with `is_null()`.
2. Capture `ctx()` or the input object's context.
3. Install `options_scoped_set_on_error saved_on_error(saved_ctx, exception::on_error)`.
4. Call the corresponding C API with `copy()` for non-consuming receiver arguments and `release()` for consumed by-value arguments.
5. Check null pointer, negative integer, or isl boolean/stat error returns.
6. Return a C++ wrapper via `manage(res)` or the primitive result.

Delegating overloads are common. For example, a point delegates set-like work to `basic_set(*this)`, scalar `pw_aff` delegates multi-output operations through `pw_multi_aff(*this)`, and `set` delegates union-set-capable overloads through `union_set(*this)`.

Callback wrappers use local data structs containing `std::function` and `std::exception_ptr`. Lambdas translate C++ exceptions into isl error returns and rethrow the captured exception after the C function returns.

## State And Ownership

Every wrapper in this chunk stores a single raw isl pointer named `ptr`. Constructors either take ownership of an `__isl_take` pointer, copy from an existing wrapper, parse from a string, or convert from another wrapper by consuming that wrapper's pointer. Destructors free `ptr` with the matching `isl_*_free` routine. Assignment uses copy-and-swap.

`copy()` returns an owned duplicate, `get()` returns the borrowed raw pointer, and `release()` transfers ownership out and nulls the wrapper. This ownership state is the core invariant of the chunk.

Schedule-node subtype wrappers share the same underlying `isl_schedule_node *` state through inheritance from `schedule_node`; methods that transform band nodes call a generic C API and then use `manage(res).as<schedule_node_band>()` to verify the result still has the expected subtype.

## Dependencies

This chunk depends on:

- isl C APIs for `isl_multi_pw_aff`, `isl_multi_union_pw_aff`, `isl_multi_val`, `isl_point`, `isl_pw_aff`, `isl_pw_aff_list`, `isl_pw_multi_aff`, `isl_pw_multi_aff_list`, `isl_schedule`, `isl_schedule_constraints`, `isl_schedule_node`, and `isl_set`.
- Other C++ wrapper classes in this same header, especially `aff`, `basic_set`, `basic_map`, `ctx`, `fixed_box`, `id`, `id_list`, `map`, `multi_aff`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `set`, `space`, `union_map`, `union_pw_aff`, `union_pw_multi_aff`, `union_set`, `union_set_list`, `val`, and list wrappers.
- Wrapper support utilities defined outside this chunk: `exception::throw_invalid`, `exception::throw_last_error`, `exception::on_error`, `options_scoped_set_on_error`, `ISL_CPP_TRY`, `ISL_CPP_CATCH_ALL`, and `manage` overload declarations.
- Standard C++ library facilities: `std::function`, `std::exception_ptr`, `std::current_exception`, `std::rethrow_exception`, `std::ostream`, `std::string`, and `std::swap`; stream output also calls `free()` on C strings returned by isl.

## Risks And Edge Cases

- The chunk begins and ends mid-implementation. `multi_pw_aff` setup and the completion of `set::unshifted_simple_hull()` are outside this report's range.
- Null validation is generally explicit before C API calls, but `ctx()` methods themselves do not guard `ptr`; callers must pass through methods that validate first.
- Ownership correctness depends on the C API annotations matching the generated use of `copy()`, `get()`, `release()`, `manage()`, and `manage_copy()`. Callback wrappers are especially sensitive because some callbacks consume returned objects while others borrow and copy them.
- By-value wrapper parameters are consumed through `release()`. If a caller passes an object and an exception is thrown after partial ownership transfer, correctness depends on the isl C API and wrapper exception path not leaking or double-freeing.
- `operator<<` implementations allocate strings through `isl_*_to_str`, write them to the stream, and then call `free(str)`. Stream exceptions are not specially handled after string allocation, so exception settings on the stream could theoretically bypass `free`.
- Many overloads silently widen types by constructing `basic_set`, `set`, `union_set`, `pw_multi_aff`, `union_pw_aff`, or `union_pw_multi_aff`; behavior therefore depends on constructors and methods outside the immediate overload body.
- Callback wrappers intentionally rethrow user exceptions after the isl call returns. If isl also records an error, the user exception takes precedence where `eptr` is checked first.
- Schedule-node subtype methods rely on `as<T>()` runtime type checks. A C API behavior change that returns a different node type would become a thrown invalid-subtype exception.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `multi_pw_aff` and likely the class declarations and helper definitions used by this tail.
- The next chunk contains the rest of `set::unshifted_simple_hull()` and later `set` APIs not visible here.
- Delegated methods on `basic_set`, `union_set`, `union_pw_aff`, `union_pw_multi_aff`, `multi_aff`, `map`, and related wrapper classes are outside this chunk; this report records only that delegation occurs.
- Macro and utility behavior for exception bridging and error-option scoping is not defined in this range.


### chunk_1ebf9308cbae_0004 lines 24699-30890

# Chunk Research: chunk_1ebf9308cbae_0004

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/cpp.h`  
Line range: 24699-30890

## Scope

This chunk covers the end of the generated `isl::set` wrapper, complete implementations for several generated C++ RAII wrappers (`set_list`, `space`, `union_access_info`, `union_flow`, `union_map`, `union_pw_aff`, `union_pw_aff_list`, `union_pw_multi_aff`, `union_set`, `union_set_list`, `val`, `val_list`), and the closing `} // namespace isl` plus `#endif /* ISL_CPP */`. The chunk starts mid-`set` implementation and ends at the end of the header.

## APIs Covered

- `isl::set` tail methods:
  - `unshifted_simple_hull`, `unwrap`, `upper_bound(multi_pw_aff)`, `upper_bound(multi_val)`, `wrapped_reverse`, and `operator<<`.
  - These return `isl::basic_set`, `isl::map`, or `isl::set` wrappers after calling the corresponding `isl_set_*` C API.

- `isl::set_list`:
  - RAII basics: `manage`, `manage_copy`, constructors from raw pointer, empty, copy, `ctx`/capacity, single `set`, string; copy-swap assignment; destructor; `copy`, `get`, `release`, `is_null`, `ctx`.
  - List operations: `add`, `at`/`get_at`, `clear`, `concat`, `drop`, `foreach`, `foreach_scc`, `insert`, `set_at`, `size`, `operator<<`.

- `isl::space`:
  - RAII basics plus string constructor.
  - Tuple/parameter manipulation: `add_named_tuple`, `add_param`, `add_unnamed_tuple`, `drop_all_params`, `set_domain_tuple`, `set_range_tuple`.
  - Domain/range transformation: `curry`, `uncurry`, `domain`, `range`, `reverse`, `domain_reverse`, `range_reverse`, `wrap`, `unwrap`, `wrapped_reverse`, `map_from_set`, `product`.
  - Derived affine/map/set construction: `domain_map_multi_aff`, `domain_map_pw_multi_aff`, `range_map_multi_aff`, `range_map_pw_multi_aff`, identity/zero multi-affine and value factories, `param_aff_on_domain`, `universe_map`, `universe_set`, static `unit`.
  - Queries: tuple IDs, tuple ID existence, equality, wrapping.

- `isl::union_access_info` and `isl::union_flow`:
  - `union_access_info` wraps dependence-flow setup over `isl_union_access_info`: construction from sink `union_map`, `set_kill`, `set_may_source`, `set_must_source`, `set_schedule`, `set_schedule_map`, `compute_flow`, and stream output.
  - `union_flow` exposes flow result maps: `full_may_dependence`, `full_must_dependence`, `may_dependence`, `may_no_source`, `must_dependence`, `must_no_source`, with `get_*` aliases and output.

- `isl::union_map`:
  - RAII basics and constructors from `basic_map`, `map`, or string.
  - Transformations: `affine_hull`, `coalesce`, `compute_divs`, `curry`, `uncurry`, `detect_equalities`, `drop_unused_params`, `lexmax`, `lexmin`, `polyhedral_hull`, `reverse`, `universe`, `zip`.
  - Composition/product/factoring: `apply_domain`, `apply_range`, domain/range factor/product/reverse/map helpers, `product`, `range_product`, `domain_product`, factor intersection variants.
  - Conversion/extraction: `as_map`, `as_multi_union_pw_aff`, `as_union_pw_multi_aff`, `bind_range`, `deltas`, `domain`, `range`, `wrap`, `space`, `map_list`, `extract_map`, static `from*` and `empty`.
  - Set-like operations: `gist`, `gist_domain`, `gist_params`, `gist_range`, `intersect`, domain/range intersections, `subtract`, `subtract_domain`, `subtract_range`, `unite`.
  - Queries/iteration: `every_map`, `foreach_map`, `is_bijective`, `is_disjoint`, `is_empty`, `is_equal`, `is_injective`, `is_single_valued`, subset checks, `isa_map`.
  - Preimage/projection: domain/range preimages over `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, and `union_pw_multi_aff`; project all or selected parameters.

- `isl::union_pw_aff`:
  - RAII basics and constructors from `aff`, `pw_aff`, or string.
  - Direct C API methods include `add(union_pw_aff)`, `bind(id)`, `coalesce`, `domain`, `drop_unused_params`, `gist`, domain intersections, parameter intersection, `plain_is_equal(union_pw_aff)`, `pullback`, `space`, `sub(union_pw_aff)`, domain subtraction, `to_list`, and `union_add(union_pw_aff)`.
  - Many overloads delegate by temporarily promoting to `isl::multi_union_pw_aff` or `isl::union_pw_multi_aff`, including arithmetic with `aff`/`pw_aff`, `apply`, conversions, tuple binding, range products, tuple ID access/mutation, scaling, `size`, and equality helpers.

- `isl::union_pw_aff_list`:
  - Same generated list wrapper shape as `set_list`, specialized for `isl_union_pw_aff_list`.
  - Supports allocation, construction from element/string, mutation-like list operations, iteration, SCC traversal, size, and output.

- `isl::union_pw_multi_aff`:
  - RAII basics and constructors from `multi_aff`, `pw_multi_aff`, `union_pw_aff`, or string.
  - Operations: `add`, `apply`, conversions to `multi_union_pw_aff`, `pw_multi_aff`, `union_map`; `coalesce`, `domain`, `drop_unused_params`, static `empty`, `extract_pw_multi_aff`, `flat_range_product`, `gist`, domain/parameter intersections, local/shape queries, equality, wrapped-domain preimage, pullback, `pw_multi_aff_list`, range factoring/product, `space`, `sub`, domain subtraction, `union_add`, and output.

- `isl::union_set`:
  - RAII basics and constructors from `basic_set`, `point`, `set`, or string.
  - Set transformations: `affine_hull`, `apply`, `coalesce`, `compute_divs`, `detect_equalities`, `drop_unused_params`, static `empty`, `gist`, `gist_params`, `identity`, `intersect`, `intersect_params`, `lexmax`, `lexmin`, `polyhedral_hull`, preimages, parameter projection, `subtract`, `unite`, `universe`, `unwrap`.
  - Conversion/extraction/iteration: `as_set`, `every_set`, `extract_set`, `foreach_point`, `foreach_set`, `params`, `sample_point`, `set_list`, `space`, `to_list`, output.
  - Queries: disjointness, emptiness, equality, subset checks, `isa_set`.

- `isl::union_set_list`:
  - Same list wrapper pattern for `isl_union_set_list`, including allocation/string/element constructors, list operations, iteration/SCC traversal, size, and output.

- `isl::val`:
  - RAII basics and constructors from `long` or string.
  - Arithmetic and numeric transforms: `abs`, `add`, `ceil`, `div`, `floor`, `gcd`, `inv`, `max`, `min`, `mod`, `mul`, `neg`, `pow2`, `sub`, `trunc`.
  - Static constants/factories: `infty`, `nan`, `neginfty`, `negone`, `one`, `zero`.
  - Comparisons and predicates: `abs_eq`, `cmp_si`, `eq`, `ge`, `gt`, `is_divisible_by`, `is_infty`, `is_int`, `is_nan`, `is_neg`, `is_neginfty`, `is_negone`, `is_nonneg`, `is_nonpos`, `is_one`, `is_pos`, `is_rat`, `is_zero`, `le`, `lt`, `ne`, `sgn`.
  - Accessors/conversions: `den_si`/`get_den_si`, `num_si`/`get_num_si`, `to_list`, output.
  - Most binary operations have `long` overloads that construct temporary `isl::val(ctx(), value)`.

- `isl::val_list`:
  - Same generated list wrapper shape for `isl_val_list`.
  - Provides allocation/string/element constructors, `long` overloads for `add`, `insert`, and `set_at`, iteration/SCC traversal, size, and output.

## Control Flow and Error Handling

- The dominant control-flow pattern is:
  - Validate wrapper inputs for null raw pointers with `if (!ptr || arg.is_null()) exception::throw_invalid("NULL input", __FILE__, __LINE__)`.
  - Save the isl context, usually through `ctx()` or `*_get_ctx`.
  - Create `options_scoped_set_on_error saved_on_error(saved_ctx, exception::on_error)` to make isl C errors route into the C++ exception scheme.
  - Call the corresponding isl C API with `copy()`, `get()`, or `release()` depending on C ownership annotations.
  - Check returned pointers or negative `isl_bool`/`isl_stat`/integer sentinel values and call `exception::throw_last_error(saved_ctx)` on failure.
  - Wrap successful `__isl_give` results with `manage(res)`.

- Constructors from owning wrapper arguments consume the input with `release()` after deriving `saved_ctx` from the argument. Constructors from `ctx` consume the `isl::ctx` wrapper via `ctx.release()` but keep `saved_ctx` as a context handle for error reporting.

- Copy construction checks the source for null, derives context from the source raw pointer, calls `copy()`, and throws the last isl error if the copy fails.

- Assignment uses pass-by-value plus `std::swap(this->ptr, obj.ptr)`, relying on the temporary destructor to free the old pointer.

- Destructors check `if (ptr)` before calling the matching `isl_*_free`.

- Stream operators convert the wrapped object to an isl-allocated string with `isl_*_to_str`, write it to `std::ostream`, then release it with `free(str)`.

- Callback-based methods (`foreach`, `foreach_scc`, `every_map`, `every_set`, `foreach_point`, `foreach_set`) build local data structs holding `std::function` and `std::exception_ptr`. Lambda callbacks catch C++ exceptions through `ISL_CPP_TRY`/`ISL_CPP_CATCH_ALL`, stash the exception pointer, return an isl error code, and rethrow on the C++ side before checking the isl result.

## State and Ownership

- Each wrapper owns a single raw isl pointer field named `ptr`. `is_null()` is a simple `ptr == nullptr` check.

- `copy()` returns a new isl reference using the matching `isl_*_copy` function. It does not validate `ptr`; public callers generally validate before reaching it, but external direct calls to `copy()` on a null wrapper would pass null into the C API.

- `get()` exposes a borrowed raw pointer. It does not validate null.

- `release()` transfers ownership out of the wrapper and resets the wrapper to null. Many methods consume argument wrappers with `release()` because the underlying C API takes ownership.

- Operations are logically immutable at the C++ wrapper layer: most instance methods are `const`, call `copy()` for `this`, and return a new wrapper. Arguments passed by value may be consumed.

- List `foreach` callbacks receive managed ownership of callback arguments where the C callback signature provides an owned pointer; SCC and predicate callbacks often use `manage_copy` because the C callback provides borrowed elements.

## Dependencies

- C isl APIs for all wrapped types: `isl_set_*`, `isl_set_list_*`, `isl_space_*`, `isl_union_access_info_*`, `isl_union_flow_*`, `isl_union_map_*`, `isl_union_pw_aff_*`, `isl_union_pw_aff_list_*`, `isl_union_pw_multi_aff_*`, `isl_union_set_*`, `isl_union_set_list_*`, `isl_val_*`, and `isl_val_list_*`.

- Internal C++ wrapper infrastructure from earlier in `cpp.h`:
  - `isl::ctx`, `exception::throw_invalid`, `exception::throw_last_error`, `exception::on_error`, `options_scoped_set_on_error`.
  - `manage` and `manage_copy` overloads for all cross-referenced wrappers, including types defined outside this chunk such as `basic_set`, `basic_map`, `map`, `map_list`, `point`, `aff`, `aff_list`, `pw_aff`, `pw_aff_list`, `multi_aff`, `multi_id`, `multi_val`, `multi_pw_aff`, `multi_union_pw_aff`, `pw_multi_aff`, `pw_multi_aff_list`, `schedule`, `set`, and `id`/`id_list`.
  - `ISL_CPP_TRY` and `ISL_CPP_CATCH_ALL` callback exception bridge macros.

- Standard C++/C library pieces visible in use: `std::swap`, `std::ostream`, `std::string`, `std::function`, `std::exception_ptr`, `std::current_exception`, `std::rethrow_exception`, and `free`.

## Risks and Edge Cases

- Null checks are applied in public methods, but low-level accessors `copy()`, `get()`, `release()`, and `ctx()` do not guard against null. Calling them directly on default-constructed wrappers can pass null to isl C helpers or dereference through C APIs.

- Several methods derive `saved_ctx` from `this->ctx()` while consuming a second wrapper from a potentially different isl context. The underlying isl C API likely enforces context compatibility; this chunk does not perform explicit same-context validation before `release()`.

- By-value arguments are consumed with `release()` only after null validation and after `saved_ctx` is established. If the C API fails after consuming an argument, the wrapper no longer owns that argument; this follows isl ownership semantics but is important for callers expecting value-like behavior from passed objects.

- `operator<<` uses `free(str)` for strings returned from isl. This assumes all `isl_*_to_str` functions allocate with a compatible allocator, consistent with isl conventions.

- Methods returning `bool` from `isl_bool` use `if (res < 0) throw` and then `return res;`. This maps `isl_bool_false` to `false` and `isl_bool_true` to `true`, relying on the conventional integer values.

- Some numeric accessors (`val::cmp_si`, `den_si`, `num_si`, `sgn`) return C API integer results without checking an error sentinel. If the underlying C API can signal failure via a valid-looking numeric return, that is not surfaced here.

- Callback wrappers preserve C++ exceptions from user functions, but only one `exception_ptr` is stored. If both the relation callback and component callback in `foreach_scc` fail, only the first checked exception is rethrown.

- Callback ownership differs by API: plain `foreach` lambdas often wrap callback objects with `manage(arg_0)`, while predicate/SCC comparison lambdas use `manage_copy`. Incorrect assumptions about the C callback ownership contract would cause leaks or double frees, so this generated pattern depends on accurate isl annotations.

- `union_pw_aff` delegates many operations through temporary `multi_union_pw_aff` or `union_pw_multi_aff` wrappers. Behavior and performance of those methods depends on conversion constructors and delegated implementations outside or later in this chunk.

- The chunk ends the header, so any missing declarations, macros, includes, namespace opening, and earlier wrapper implementations are outside this chunk. Build correctness depends on those earlier sections matching these out-of-line implementations.

## Unresolved Cross-Chunk References

- The chunk begins in the middle of `isl::set`; earlier `set` constructors, member declarations, and most `set` methods are in prior chunks.

- Class declarations for all implemented methods are outside this line range. This chunk assumes declarations in the earlier generated header body exactly match these definitions and overload sets.

- Core support infrastructure (`ctx`, exception classes, scoped option setter, macros, annotations such as `__isl_take`/`__isl_keep`/`__isl_give`) is defined outside the chunk.

- Cross-wrapper conversion and delegation targets for `union_pw_aff` depend on `multi_union_pw_aff` and `union_pw_multi_aff` constructors/methods. `union_pw_multi_aff` is partly implemented in this chunk, while `multi_union_pw_aff` appears to be implemented earlier.

- The C isl function contracts are external to this generated C++ header. Semantics for operations such as flow computation, map composition, set hulls, preimages, tuple wrapping, and val special values are delegated entirely to the linked isl C library.

