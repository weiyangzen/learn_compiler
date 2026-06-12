# Research: sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ff23cf35c4f0_0001: lines 1-4368
- chunk_e02450e37d4b_0002: lines 4369-8608
- chunk_729397bfd55d_0003: lines 8609-13088
- chunk_37aa42134fa2_0004: lines 13089-19447
- chunk_889cd6c137f2_0005: lines 19448-26325
- chunk_072e397e5b78_0006: lines 26326-32710
- chunk_cc01434bb593_0007: lines 32711-39642
- chunk_0b1f68c570ea_0008: lines 39643-46354
- chunk_bf74e143fbc2_0009: lines 46355-52544
- chunk_28384bdbb911_0010: lines 52545-52760

## Synthesized Findings

### chunk_ff23cf35c4f0_0001 lines 1-4368

# Chunk Research: chunk_ff23cf35c4f0_0001

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`  
Line range: 1-4368

## Scope

This chunk is the opening portion of an automatically generated C++ typed binding layer for isl. It starts the `isl::typed` namespace, introduces compile-time domain/range marker machinery, forward-declares all typed wrapper templates, and declares wrapper specializations through the first part of `map<pair<T1, T2>, pair<T1, T2>>`.

The chunk is declaration-heavy. Method bodies are not present here; most APIs are declared `inline` and are expected to be defined later in the same header after the class declarations.

## APIs Declared

### Common Type Machinery

- `template <typename Domain, typename Range> struct pair {};` models wrapped tuple/domain-range product types at the C++ type level.
- `struct Anonymous;` is the sentinel used for untyped or unnamed dimensions.
- Forward declarations cover the generated typed wrappers:
  `aff`, `aff_list`, `basic_map`, `basic_set`, `fixed_box`, `id`, `id_list`, `map`, `map_list`, `multi_aff`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `point`, `pw_aff`, `pw_aff_list`, `pw_multi_aff`, `pw_multi_aff_list`, `set`, `set_list`, `space`, `union_map`, `union_pw_aff`, `union_pw_aff_list`, `union_pw_multi_aff`, `union_set`, `union_set_list`, `val`, and `val_list`.
- Alias templates add an `Anonymous` range/domain endpoint:
  `aff_on`, `aff_list_on`, `pw_aff_on`, `pw_aff_list_on`, `union_pw_aff_on`, and `union_pw_aff_list_on`.

### Wrapper Construction Pattern

Every wrapper in this chunk publicly derives from the corresponding untyped `isl::*` C++ wrapper, for example:

- `typed::aff<...> : public isl::aff`
- `typed::basic_map<...> : public isl::basic_map`
- `typed::basic_set<...> : public isl::basic_set`
- `typed::map<...> : public isl::map`

The repeated construction pattern is:

- Default constructor.
- Conversion/copy constructors constrained by `std::enable_if` and `std::is_base_of`, allowing typed wrappers with derived marker types to convert to less-derived marker types.
- A private constructor from the underlying `isl::*` base type, enabled only for the exact base class.
- Public `static from(const isl::* &obj)` factory, which uses the private base constructor.
- Constructors from `isl::ctx` plus textual representation for most value classes/lists.
- Large friend lists giving all typed wrappers access to private base constructors.

### `aff` and `aff_list`

The chunk declares:

- `aff<Anonymous>`
- `aff<Domain, Anonymous>`
- `aff<pair<Domain2, Range2>, Anonymous>`
- `aff_list<Anonymous>`
- `aff_list<Domain, Anonymous>`

`aff` exposes arithmetic and conversion APIs around affine expressions:

- Arithmetic: `add`, `sub`, `neg`, `scale`, `scale_down`, `mod`, `add_constant`, `ceil`, `floor`, `min`, `max`, `union_add`.
- Conversions: `as_aff`, `as_multi_aff`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_set`, `as_map`, `as_union_map`, `to_multi_pw_aff`, `to_multi_union_pw_aff`, `to_pw_multi_aff`, `to_union_pw_aff`, `to_union_pw_multi_aff`.
- Domain and parameter operations: `domain`, `params`, `gist`, `gist_params`, `drop_unused_params`, `intersect_domain`, `intersect_params`, `subtract_domain`, `insert_domain`, `bind`, `bind_domain`, `unbind_params_insert_domain`.
- Relational set builders where type-compatible: `ge_set`, `gt_set`, `le_set`, `lt_set`.
- Composition/product APIs: `apply`, `pullback`, `product`, `range_product`, `set_range_tuple`, `set_at`.
- Wrapped-domain special cases for `pair<...>` domains: `domain_reverse`, `bind_domain_wrapped_domain`, `intersect_domain_wrapped_domain`, `preimage_domain_wrapped_domain`.

`aff_list` exposes list construction and mutation APIs:

- `add`, `at`, `drop`, `set_at`
- iteration callbacks: `foreach`, `foreach_scc`
- generated `get_at` aliases are explicitly deleted.

### `basic_map`

The chunk declares these `basic_map` specializations:

- `basic_map<Domain, Range>`
- `basic_map<pair<Domain, Range>, Range2>`
- `basic_map<Domain, Domain>`
- `basic_map<Domain, pair<Range, Range2>>`
- `basic_map<pair<T1, T2>, pair<T1, T2>>`
- `basic_map<pair<T1, T2>, pair<Range, Range2>>`

The core API surface covers:

- Composition: `apply_domain`, `apply_range`.
- Conversion: `as_map`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_pw_multi_aff`, `to_union_map`, `wrap`, `reverse`.
- Domain/range extraction and binding: `domain`, `range`, `bind_domain`, `bind_range`, `domain_map`, `range_map`, `domain_map_union_pw_multi_aff`.
- Simplification: `coalesce`, `detect_equalities`, `drop_unused_params`, `gist`, `gist_domain`, `gist_params`, `project_out_*`.
- Intersection/subtraction/union: `intersect`, `intersect_domain`, `intersect_range`, `intersect_params`, `subtract`, `subtract_domain`, `subtract_range`, `unite`.
- Lexicographic and bounds helpers: `lexmax`, `lexmin`, `lexmax_pw_multi_aff`, `lexmin_pw_multi_aff`, `lower_bound`, `upper_bound`, `max_multi_pw_aff`, `min_multi_pw_aff`.
- Product and preimage helpers: `domain_product`, `range_product`, `product`, `preimage_domain`, `preimage_range`.
- Traversal: `foreach_basic_map`, `foreach_map`, `every_map`, `map_list`.
- Shape-specific tuple operations: `curry`, `uncurry`, `flatten_domain`, `flatten_range`, `domain_factor_domain`, `domain_factor_range`, `range_factor_domain`, `range_factor_range`, `domain_reverse`, `range_reverse`, `intersect_*_wrapped_domain`.

Specializations with paired domain/range types selectively enable wrapped tuple operations. For example, `basic_map<pair<Domain, Range>, Range2>` enables `curry`, `domain_factor_domain`, `domain_factor_range`, `domain_reverse`, and `intersect_domain_wrapped_domain`, while a plain `basic_map<Domain, Range>` deletes those operations.

### `basic_set`

The chunk declares:

- `basic_set<>`
- `basic_set<Domain>`
- `basic_set<pair<Domain, Range>>`

Key APIs include:

- Construction from `point` and string.
- Conversion/application: `apply`, `as_set`, `as_pw_multi_aff`, `to_set`, `to_union_set`.
- Set operations: `coalesce`, `detect_equalities`, `drop_unused_params`, `gist`, `gist_params`, `intersect`, `intersect_params`, `subtract`, `unite`.
- Domain-valued helpers: `identity`, `indicator_function`, `insert_domain`, `translation`, `unwrap`, `wrapped_reverse`.
- Bounds and extrema: `lexmax`, `lexmin`, `lexmax_pw_multi_aff`, `lexmin_pw_multi_aff`, `lower_bound`, `upper_bound`, `max_multi_pw_aff`, `min_multi_pw_aff`, `plain_multi_val_if_fixed`.
- Parameter and projection helpers: `params`, `project_out_all_params`, `project_out_param`, `param_pw_aff_on_domain`, `pw_aff_on_domain`, `pw_multi_aff_on_domain`, `unbind_params`, `unbind_params_insert_domain`.
- Iteration: `foreach_basic_set`, `foreach_set`, `foreach_point`, `every_set`, `set_list`.

`basic_set<>` represents parameter-only or anonymous shape and deletes most dimension-sensitive APIs. `basic_set<Domain>` enables ordinary domain set behavior. `basic_set<pair<Domain, Range>>` additionally enables `unwrap()` to `typed::map<Domain, Range>` and `wrapped_reverse()`.

### `fixed_box`

The chunk declares:

- `fixed_box<Domain>`
- `fixed_box<Domain, Range>`

The API is small:

- `offset()`
- `size()`
- `space()`

Generated `get_offset`, `get_size`, and `get_space` aliases are deleted. For `fixed_box<Domain, Range>`, `offset()` is typed as `multi_aff<Domain, Range>`, while `size()` returns `multi_val<Range>`.

### `id` and `id_list`

The chunk declares:

- `id<Anonymous>`
- `id_list<Anonymous>`

`id<Anonymous>` is constructible from `isl::id` or from context/string, with `get_name()` deleted in the typed layer.

`id_list<Anonymous>` exposes:

- constructors from context/count, single id, or string;
- `add` overloads for typed id and string;
- `at`, `drop`, `set_at`;
- `foreach` and `foreach_scc`;
- generated `get_at` deleted.

### `map`

The chunk declares complete or partial declarations for:

- `map<Domain, Range>`
- `map<pair<Domain, Range>, Range2>`
- `map<Domain, Domain>`
- `map<Domain, pair<Range, Range2>>`
- beginning of `map<pair<T1, T2>, pair<T1, T2>>` through line 4368

The `map` APIs mirror `basic_map` but include additional overloads that accept `basic_map` as input and include static universe creation:

- Composition: `apply_domain`, `apply_range`.
- Conversion: `as_map`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_pw_multi_aff`, `to_union_map`, `wrap`, `reverse`, `universe`.
- Domain/range operations: `domain`, `range`, `bind_domain`, `bind_range`, `set_domain_tuple`, `set_range_tuple`, `space`.
- Simplification and restrictions: `coalesce`, `detect_equalities`, `drop_unused_params`, `gist`, `gist_domain`, `gist_params`, `intersect`, `intersect_domain`, `intersect_range`, `intersect_params`, `subtract`, `subtract_domain`, `subtract_range`, `unite`.
- Products/preimages: `domain_product`, `range_product`, `product`, `preimage_domain`, `preimage_range`.
- Lexicographic/bound operations: `eq_at`, `lex_ge_at`, `lex_gt_at`, `lex_le_at`, `lex_lt_at`, `lexmax`, `lexmin`, `lower_bound`, `upper_bound`, `max_multi_pw_aff`, `min_multi_pw_aff`.
- Traversal: `foreach_basic_map`, `foreach_map`, `every_map`, `map_list`.
- Pair-shape operations: `curry`, `uncurry`, `flatten_domain`, `flatten_range`, `domain_factor_*`, `range_factor_*`, `domain_reverse`, `range_reverse`, and wrapped-domain intersection variants.

`map<Domain, Range>` deletes pair-only APIs such as `curry`, `uncurry`, `flatten_domain`, `flatten_range`, wrapped-domain intersection, and factor/reverse operations. `map<pair<Domain, Range>, Range2>` enables domain-pair operations and deletes range-pair-only operations. `map<Domain, pair<Range, Range2>>` does the reverse. `map<Domain, Domain>` enables `eq_at` and lexicographic comparisons against compatible affine/multi-affine expressions because the domain and range marker types match.

The line range ends inside `map<pair<T1, T2>, pair<T1, T2>>`, after declarations for `preimage_range(...)`. The remainder of this specialization is outside the chunk.

## Control Flow

There is no runtime control flow in this chunk. The control behavior is almost entirely compile-time:

- Template partial specializations choose API signatures based on whether a domain/range is plain, anonymous, equal to the other side, or represented as `pair<...>`.
- SFINAE constructors allow implicit typed upcasts when marker types satisfy `std::is_base_of`.
- Inapplicable methods are intentionally declared as `= delete`, making invalid shape operations fail at compile time.
- Callback APIs (`foreach`, `foreach_scc`, `every_map`, `foreach_set`, `foreach_point`, etc.) declare future runtime traversal behavior but provide no implementation here.

Runtime behavior, ownership behavior, exception/null semantics, and actual calls into isl are unresolved in this chunk because method bodies are later in the file.

## State and Ownership

The typed wrappers do not introduce new data members in this chunk. Their state is inherited from the underlying `isl::*` C++ wrapper classes.

Important state/ownership implications visible here:

- The private constructors from `isl::*` bases imply typed wrappers are thin views/wrappers around existing isl C++ wrapper objects.
- `from(const isl::* &obj)` is the main escape hatch from untyped isl objects back into the typed layer.
- The generated friend lists allow all typed wrappers to construct each other from underlying isl objects, bypassing public base constructors while keeping external users on typed APIs.
- There is no explicit validation in the declarations that an `isl::*` object's runtime space actually matches the compile-time marker type. That must be handled by generation discipline, later method bodies, or the underlying isl operations.

## Dependencies

Direct includes:

- `<type_traits>` for `std::enable_if`, `std::is_base_of`, and `std::is_same`.
- `<isl/cpp.h>` for all underlying `isl::*` wrapper classes and supporting types such as `isl::ctx`.

Transitive or implied dependencies:

- `std::string` and `std::function` are used in declarations and are likely provided by `isl/cpp.h` or its includes.
- All method bodies depend on later inline definitions in this generated header.
- The API shape depends on isl concepts: sets, maps, affine expressions, piecewise affine expressions, multi-affine expressions, union maps/sets, tuple spaces, parameters, wrapped domains/ranges, lexicographic extrema, and polyhedral products/preimages.

## Risks and Sharp Edges

- This is generated code with extensive repetition. A generator bug in one specialization can silently create type-inconsistent APIs across many wrappers.
- The typed layer enforces static shapes but still wraps untyped `isl::*` state. `from(const isl::*&)` can attach an arbitrary compile-time type to an arbitrary runtime isl object unless later code validates it.
- Many methods are `= delete` to prevent invalid shape operations. Consumer code may need non-obvious type transformations, such as wrapping, unwrapping, flattening, or using `pair<...>`, before an operation becomes available.
- `Anonymous` is used both as a sentinel and as a real type parameter in generated signatures. Misreading `Anonymous` as an ordinary user marker can obscure whether a method is parameter-only, untyped, or flattened.
- Equality-specialized wrappers such as `map<Domain, Domain>` and `basic_map<Domain, Domain>` expose more `eq_at` and lexicographic APIs than generic `Domain, Range` wrappers. Overload resolution may change substantially when a type parameter becomes equal to another.
- The line range cuts through a class declaration, so any per-file analysis needs to merge with the next chunk before reasoning about the full `map<pair<T1, T2>, pair<T1, T2>>` API.

## Unresolved Cross-Chunk References

- Inline method definitions for every declaration in this chunk appear later in `typed_cpp.h`; actual calls into `isl::*` are not visible here.
- The remainder of `map<pair<T1, T2>, pair<T1, T2>>` continues after line 4368, including later product/projection/range/space/subtract/unite/universe/bounds/wrap declarations and the closing brace.
- Later wrapper declarations not included in this chunk include `map<pair<T1,T2>, pair<Range,Range2>>`, `map_list`, `multi_aff`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `point`, `pw_aff`, `pw_aff_list`, `pw_multi_aff`, `pw_multi_aff_list`, `set`, `set_list`, `space`, `union_map`, `union_pw_aff`, `union_pw_aff_list`, `union_pw_multi_aff`, `union_set`, `union_set_list`, `val`, and `val_list`.
- The source generator for this file is not visible in this chunk, so the origin of deleted overload choices and specialization coverage cannot be confirmed here.


### chunk_e02450e37d4b_0002 lines 4369-8608

# Chunk Research: chunk_e02450e37d4b_0002

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`
Line range: 4369-8608

## Scope

This chunk is a declaration-heavy segment of isl's generated typed C++ wrapper header. It lives inside `namespace isl::typed` and declares template specializations that wrap untyped `isl::map`, `isl::map_list`, `isl::multi_aff`, `isl::multi_id`, `isl::multi_pw_aff`, `isl::multi_union_pw_aff`, `isl::multi_val`, `isl::point`, `isl::pw_aff`, `isl::pw_aff_list`, and `isl::pw_multi_aff`.

The range starts in the middle of `map<pair<T1, T2>, pair<T1, T2>>`, then fully declares `map<pair<T1, T2>, pair<Range, Range2>>`, `map_list<Domain, Range>`, several `multi_aff` and `multi_pw_aff` specializations, `multi_id`, `multi_union_pw_aff`, `multi_val`, the three visible `point` specializations, three `pw_aff` specializations, two `pw_aff_list` specializations, and most of `pw_multi_aff<Domain>` / `pw_multi_aff<Domain, Range>`. It ends immediately after opening `pw_multi_aff<pair<Domain2, Range2>, Range>`, so that specialization is continued in the next chunk.

## APIs And Exported Surface

- Every wrapper struct publicly derives from the corresponding untyped isl C++ value type, such as `isl::map`, `isl::multi_aff`, `isl::point`, or `isl::pw_aff`.
- Each struct repeats a broad `friend struct` list for every typed wrapper family. This allows typed wrappers to use each other's private base-object constructors while preventing arbitrary external construction from raw isl objects.
- Most wrappers expose a default constructor, a covariant typed copy constructor guarded by `std::enable_if` and `std::is_base_of`, a private raw-base constructor, and a public `static from(const isl::<type> &obj)` factory.
- String/context constructors are declared for most concrete isl value families, for example `map(ctx, str)`, `multi_aff(ctx, str)`, `multi_pw_aff(ctx, str)`, `multi_union_pw_aff(ctx, str)`, `multi_val(ctx, str)`, and `pw_aff(ctx, str)`.
- Common typed algebra APIs include `add`, `sub`, `union_add`, `neg`, `scale`, `scale_down`, `min`, `max`, `min_multi_val`, `max_multi_val`, `product`, `range_product`, `pullback`, and `preimage` or `preimage_domain_wrapped_domain`.
- Common conversion APIs include `as_map`, `as_set`, `as_multi_aff`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_map`, `to_multi_pw_aff`, `to_multi_union_pw_aff`, `to_pw_multi_aff`, `to_union_pw_multi_aff`, `to_set`, and `to_union_set`.
- Common domain/range/context APIs include `domain`, `range`, `params`, `gist`, `gist_domain`, `gist_params`, `intersect`, `intersect_domain`, `intersect_params`, `subtract_domain`, `drop_unused_params`, `coalesce`, `identity`, `space`, `list`, `at`, and `set_at`.
- Map-specific APIs in this chunk include typed `apply_domain`, `apply_range`, `bind_domain`, `bind_range`, `curry`, `uncurry`, `domain_factor_domain`, `domain_factor_range`, `range_factor_domain`, `range_factor_range`, `domain_map`, `range_map`, `domain_product`, `range_product`, `domain_reverse`, `range_reverse`, `lexmin`, `lexmax`, bounds, `wrap`, `unite`, and `subtract`.
- List APIs are small and container-like: `map_list` supports construction, `add`, `at`, `drop`, `foreach`, `foreach_scc`, and `set_at`; `pw_aff_list` similarly supports construction, `add`, `at`, `drop`, `foreach`, and `set_at`.
- Point APIs expose point-as-set behavior: `apply`, `as_set`, `coalesce`, `detect_equalities`, `foreach_*`, `gist`, `intersect`, `product`, parameter projection, conversion to set/union set, `translation`, bounds, `multi_val`, and `plain_multi_val_if_fixed` where meaningful.
- `= delete` declarations are part of the public API contract. They intentionally remove untyped, ambiguous, or shape-invalid operations while leaving the generated name visible for diagnostics.

## Control Flow

There is no executable control flow in this chunk. It contains declarations only: constructors, factories, member functions, templates, deleted overloads, and private/public access sections.

The effective "control" is compile-time overload resolution:

- Template parameter shapes encode domain and range structure. Examples include plain domain wrappers, two-argument domain/range wrappers, wrapped-domain forms such as `pair<Domain2, Range2>`, wrapped-range forms such as `pair<Range, Range2>`, and fully wrapped map forms such as `pair<T1, T2> -> pair<Range, Range2>`.
- SFINAE copy constructors allow conversion from wrappers with derived tag types to wrappers with base tag types, but not the reverse.
- Private raw-base constructors force raw `isl::*` objects to enter the typed layer only through `from` or through friend wrappers.
- Deleted methods steer callers away from invalid shape combinations, for example anonymous-domain operations that require a typed domain, `get_*` aliases that are intentionally unavailable, and tuple-changing calls that would lose the encoded C++ type.

The actual runtime behavior of declared methods is unresolved here because inline definitions appear later in the file, outside this chunk.

## State And Data Effects

- The structs add no data members in this chunk; state is inherited from the underlying value-semantic isl C++ wrapper object.
- Methods are declared `const` and return new typed wrapper values. This follows isl's functional style where operations produce transformed objects rather than mutating the visible wrapper in place.
- Typestate is carried entirely by C++ template parameters such as `Domain`, `Range`, `pair<Domain, Range>`, and `Anonymous`. These parameters describe tuple shape and are not runtime storage.
- The private raw-base constructors are a key state boundary: they preserve the invariant that a typed wrapper's C++ type matches the isl space shape promised by the generator.
- Callback APIs such as `foreach_map`, `foreach_basic_map`, `foreach_set`, `foreach_point`, `foreach`, and `foreach_scc` accept `std::function` callbacks over typed wrappers. Their runtime traversal behavior depends on definitions outside the chunk.

## Dependencies

- This chunk depends on earlier declarations in the same header for `typed::pair`, `Anonymous`, and all wrapper forward declarations.
- It depends on `<type_traits>` for `std::enable_if`, `std::is_base_of`, and `std::is_same`.
- It depends on `<isl/cpp.h>` for the untyped base classes and related types: `isl::map`, `isl::map_list`, `isl::multi_aff`, `isl::multi_id`, `isl::multi_pw_aff`, `isl::multi_union_pw_aff`, `isl::multi_val`, `isl::point`, `isl::pw_aff`, `isl::pw_aff_list`, `isl::pw_multi_aff`, `isl::ctx`, and other isl value wrappers.
- It depends on `std::string` and `std::function`, which are expected to be available through included headers or the broader isl C++ header surface.
- Many return and argument types refer to wrapper classes declared in other portions of the file, including `basic_map`, `basic_set`, `fixed_box`, `id`, `id_list`, `set`, `set_list`, `space`, `union_map`, `union_set`, `union_pw_aff`, `union_pw_multi_aff`, `val`, and `val_list`.
- Implementations for these inline declarations are not in this chunk. The declarations must match later definitions exactly or template instantiation/linkage will fail.

## Risks And Failure Modes

- This is generated overload code with a very large API surface. Small signature drift between declarations and later inline definitions can produce hard-to-read template diagnostics or ODR/linkage failures.
- The type encoding is precise but easy to break manually. Swapping `Domain`, `Range`, `Anonymous`, or nested `pair<>` positions can compile in one overload while silently representing the wrong isl tuple shape.
- The private raw-base constructor plus friend-list pattern is central to type safety. Adding public raw constructors would allow arbitrary `isl::*` objects to masquerade as typed wrappers.
- Deleted overloads are intentional guardrails. Removing them can make invalid operations selectable through implicit conversions or anonymous overloads, weakening compile-time checks.
- Several APIs return a less precise or different family by design, such as `multi_aff` operations returning `pw_multi_aff`, `multi_pw_aff`, `multi_union_pw_aff`, or `union_pw_multi_aff` after operations that may introduce piecewise or union behavior. Consumers must not assume closure in the original wrapper type.
- Many operations have multiple overloads across `aff`, `multi_aff`, `pw_aff`, `pw_multi_aff`, `multi_pw_aff`, `multi_union_pw_aff`, and `union_pw_multi_aff`. Ambiguous call sites are possible when values are implicitly constructible across families.
- `std::is_base_of` tag conversions assume user domain/range tag classes form a meaningful inheritance hierarchy. Misusing inheritance in tag types can permit broader conversions than intended.
- `multi_union_pw_aff<Domain, Range>::space()` is declared as returning `typed::space<Range>` while `get_space()` is deleted with `typed::space<Domain, Range>`. This may be intentional generator behavior for multi-union objects, but it is a visible shape oddity that should be checked against the later definition and generated API expectations.
- The chunk starts and ends mid-struct. Per-file reasoning must merge with neighboring chunks before drawing conclusions about the complete APIs of `map<pair<T1, T2>, pair<T1, T2>>` and `pw_multi_aff<pair<Domain2, Range2>, Range>`.

## Unresolved Cross-Chunk References

- Lines before 4369 contain the beginning of `map<pair<T1, T2>, pair<T1, T2>>`, including its constructors, friend list, and earlier map operations.
- Lines after 8608 contain the rest of `pw_multi_aff<pair<Domain2, Range2>, Range>` and later specializations such as wrapped-range and fully wrapped `pw_multi_aff`.
- Later chunks contain the inline definitions for the member functions declared here. This chunk alone cannot confirm which isl C++ base method each wrapper calls.
- Earlier chunks define the full wrappers used as argument and return types here, notably `aff`, `aff_list`, `basic_map`, `basic_set`, `fixed_box`, `id`, and `id_list`.
- Later chunks define or complete wrappers referenced here, notably `set`, `set_list`, `space`, `union_map`, `union_set`, `union_pw_aff`, `union_pw_multi_aff`, `val`, and `val_list`.
- The generator source or script that produced `typed_cpp.h` is outside this chunk, so naming conventions and deleted-overload policy can only be inferred from the declarations visible here.


### chunk_729397bfd55d_0003 lines 8609-13088

# Chunk Research: chunk_729397bfd55d_0003

Source: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`
Line range: 8609-13088

## Scope

This chunk is a generated typed C++ wrapper section for isl C++ objects. It contains template specializations and declarations for `typed::pw_multi_aff`, `typed::pw_multi_aff_list`, `typed::set`, `typed::set_list`, `typed::space`, `typed::union_map`, `typed::union_pw_aff`, `typed::union_pw_aff_list`, and the beginning of `typed::union_pw_multi_aff<Domain>`. The chunk starts in the middle of a `pw_multi_aff` specialization and ends in the middle of `union_pw_multi_aff<Domain>`.

The wrappers all publicly inherit the corresponding untyped isl C++ wrapper (`isl::pw_multi_aff`, `isl::set`, `isl::space`, `isl::union_map`, etc.) and expose type-directed overloads whose return types encode domain/range shape at compile time.

## APIs

### `pw_multi_aff` and `pw_multi_aff_list`

Lines 8609-9214 cover the tail of `pw_multi_aff<pair<Domain2, Range2>, Range>`, plus complete specializations for `pw_multi_aff<Domain, pair<Range, Range2>>` and `pw_multi_aff<pair<T1, T2>, pair<Range, Range2>>`.

Visible API families include:

- Construction from matching or covariant typed wrappers using `std::enable_if<std::is_base_of<...>>`, private construction from `isl::pw_multi_aff`, and `static from(const isl::pw_multi_aff &)`.
- Implicit conversion constructors from `typed::multi_aff` and `typed::pw_aff`; string parsing constructors from `isl::ctx` and `std::string`.
- Arithmetic and union arithmetic: `add`, `sub`, `union_add`, `add_constant`, `scale`, `scale_down`, `neg`, `min`, `max`, `min_multi_val`, `max_multi_val`.
- Conversion and extraction: `as_map`, `as_multi_aff`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_map`, `to_multi_pw_aff`, `to_union_pw_multi_aff`, `extract_pw_multi_aff`, `space`, `domain`, `list`, and `pw_multi_aff_list`.
- Domain/range manipulation: `bind`, `bind_domain`, `bind_domain_wrapped_domain`, `domain_reverse`, `intersect_domain`, `intersect_domain_wrapped_domain`, `subtract_domain`, `preimage_domain_wrapped_domain`, `pullback`, `product`, `range_product`, and range factorization for pair ranges.
- Element access/update: `at`, `set_at`, and `set_range_tuple`.

Lines 9215-9399 define `pw_multi_aff_list<Domain>` and `pw_multi_aff_list<Domain, Range>`, wrappers over `isl::pw_multi_aff_list`. They provide list construction, `add` overloads accepting `pw_multi_aff`, `multi_aff`, or `pw_aff`, indexed `at`, `drop`, `foreach`, `foreach_scc`, and typed `set_at`.

### `set` and `set_list`

Lines 9400-9927 define `set<>`, `set<Domain>`, and `set<pair<Domain, Range>>`.

The untyped `set<>` specialization mainly models parameter-only sets and deletes many tuple/domain/range operations. The typed specializations add operations over domain spaces:

- Construction from `basic_set`, `point`, string, and raw `isl::set` through `from`.
- Application to maps: `apply(map/basic_map/union_map)`.
- Normalization and simplification: `coalesce`, `detect_equalities`, `drop_unused_params`, `gist`, `gist_params`, parameter projection, and equality extraction.
- Traversal callbacks: `every_set`, `foreach_basic_set`, `foreach_point`, `foreach_set`.
- Set operations: `intersect`, `subtract`, `unite`, `to_union_set`, `universe`.
- Optimization and bounds: `lexmax`, `lexmin`, `lexmax_pw_multi_aff`, `lexmin_pw_multi_aff`, `lower_bound`, `upper_bound`, `max_multi_pw_aff`, `min_multi_pw_aff`, fixed-box hull queries.
- Conversion helpers: `as_pw_multi_aff`, `as_set`, `bind`, `identity`, `insert_domain`, `params`, `plain_multi_val_if_fixed`, `preimage`, `product`, `pw_aff_on_domain`, `pw_multi_aff_on_domain`, `translation`, `unbind_params_insert_domain`, `unwrap`, `wrapped_reverse`.

Lines 9928-10106 define `set_list<>` and `set_list<Domain>`, wrapping `isl::set_list`. The typed list supports construction, `add` overloads for `set/basic_set/point`, `at`, `drop`, `foreach`, `foreach_scc`, and `set_at`; the parameter-only specialization deletes indexed access/update.

### `space`

Lines 10107-11059 define `space<>`, `space<Domain>`, `space<Domain, Range>`, `space<pair<Domain, Range>>`, `space<pair<Domain, Range>, Range2>`, `space<Domain, pair<Range, Range2>>`, and `space<pair<T1, T2>, pair<Range, Range2>>`.

The API is a typed facade over `isl::space` for constructing, transforming, and querying set/map spaces:

- Construction from `ctx`/string, raw `isl::space`, and covariant typed `space` wrappers.
- Tuple and parameter mutation through `add_param`, `add_named_tuple`, `add_unnamed_tuple`, `set_domain_tuple`, and `set_range_tuple` where meaningful for the specialization.
- Space transformations: `domain`, `range`, `params`, `product`, `reverse`, `curry`, `uncurry`, `wrap`, `unwrap`, `domain_reverse`, `range_reverse`, `flatten_domain`, `flatten_range`, `drop_all_params`.
- Constructors for typed objects on a space: `multi_aff`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `multi_id`, `param_aff_on_domain`, `multi_aff_on_domain`.
- Canonical maps and zero values: `domain_map_multi_aff`, `domain_map_pw_multi_aff`, `range_map_multi_aff`, `range_map_pw_multi_aff`, `identity_*_on_domain`, `universe_map`, `universe_set`, `zero_aff_on_domain`, `zero_multi_aff`, `zero_multi_pw_aff`, `zero_multi_union_pw_aff`, and `zero_multi_val`.

Specializations use `= delete` heavily to prevent invalid operations, such as treating parameter-only spaces as maps, constructing set universes from map spaces, or manipulating tuple ids on wrapped/paired shapes that cannot be represented by the requested type.

### `union_map`

Lines 11060-12338 define several `union_map` specializations:

- `union_map<Domain, Range>`
- `union_map<pair<Domain, Range>, Range2>`
- `union_map<Domain, Domain>`
- `union_map<Domain, pair<Range, Range2>>`
- `union_map<pair<T1, T2>, pair<T1, T2>>`
- `union_map<pair<T1, T2>, pair<Range, Range2>>`

The API covers:

- Construction from `basic_map`, `map`, string, raw `isl::union_map`, and covariant typed wrappers.
- Composition via `apply_domain` and `apply_range`.
- Conversion to `map`, `multi_union_pw_aff`, and `union_pw_multi_aff`.
- Domain/range operations: `domain`, `range`, `bind_range`, `intersect_domain`, `intersect_range`, `subtract_domain`, `subtract_range`, `gist_domain`, range/domain factorization, domain/range products, domain/range maps, reverse, curry/uncurry/wrap.
- Set-like operations over maps: `coalesce`, `detect_equalities`, `drop_unused_params`, `empty`, `every_map`, `foreach_map`, `extract_map`, `gist`, `gist_params`, `intersect`, `lexmax`, `lexmin`, `project_out_*`, `subtract`, `unite`, `universe`.
- Preimage and product overloads for `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, `union_pw_multi_aff`, `basic_map`, `map`, and `union_map`.

The equal-domain specialization `union_map<Domain, Domain>` enables `deltas` and typed `eq_at` overloads. Pair-domain and pair-range specializations enable `domain_reverse`, `range_reverse`, `domain_factor_*`, `range_factor_*`, `curry`, and `uncurry` where the pair structure makes those transformations typeable.

### `union_pw_aff` and `union_pw_aff_list`

Lines 12339-12806 define `union_pw_aff<Anonymous>`, `union_pw_aff<Domain, Anonymous>`, and `union_pw_aff<pair<Domain, Domain2>, Anonymous>`.

Visible API families include:

- Construction from `aff`, `pw_aff`, string, raw `isl::union_pw_aff`, and covariant typed wrappers.
- Arithmetic and union arithmetic: `add`, `sub`, `union_add`, `neg`, `scale`, `scale_down`.
- Conversion and decomposition: `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_map`, `at`, `list`, `pw_multi_aff_list`, `space`, `extract_pw_multi_aff`.
- Domain binding and filtering: `bind`, `domain`, `gist`, `gist_params`, `intersect_domain`, `intersect_domain_wrapped_domain`, `intersect_params`, `subtract_domain`, `drop_unused_params`, `coalesce`.
- Composition and type reshaping: `apply`, `pullback`, `preimage_domain_wrapped_domain`, `range_product`, and `set_range_tuple`.

Lines 12807-12980 define `union_pw_aff_list<Anonymous>` and `union_pw_aff_list<Domain, Anonymous>`, wrapping `isl::union_pw_aff_list` with construction, `add`, `at`, `drop`, `foreach`, `foreach_scc`, and `set_at`.

### `union_pw_multi_aff`

Lines 12981-13088 begin `union_pw_multi_aff<Domain>`. The visible portion declares construction from `multi_aff<Domain>`, `pw_multi_aff<Domain>`, and `union_pw_aff<Domain>`, plus `add`, `apply`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `coalesce`, `domain`, `drop_unused_params`, `empty`, `extract_pw_multi_aff`, `gist`, and deleted domain-intersection variants for the parameter-only domain shape.

## Control Flow

This chunk has almost no runtime control flow. Most methods are declarations only, and their behavior is implemented later in the same generated header or in included isl C++ wrapper definitions. The only visible executable bodies are thin constructors and `from` factories that forward an existing raw isl wrapper to the base class.

Compile-time control flow is central:

- `std::enable_if` and `std::is_base_of` constrain covariant conversions between typed wrappers.
- Private raw-base constructors limit direct construction from untyped isl wrappers to friends and `from` factories.
- `= delete` selectively removes methods whose typed shape would be ambiguous or invalid.
- Template return types encode how each operation transforms domain/range structure, especially for `pair<...>` domains/ranges.

Callback APIs (`foreach`, `foreach_scc`, `foreach_map`, `foreach_set`, `every_map`, `every_set`) are declared here but their callback invocation logic is outside this chunk.

## State

The wrappers introduce no visible data members. Object state is inherited from the underlying isl C++ wrapper base, which owns or references the corresponding isl object handle. Type parameters (`Domain`, `Range`, `Anonymous`, `pair<...>`) are compile-time state only and guide overload selection, return types, and deleted operations.

The repeated friend declarations allow all typed wrapper specializations to access private raw-base constructors. This is necessary because many operations need to wrap an untyped isl result in a typed facade without exposing arbitrary untyped construction to users.

## Dependencies

This chunk depends on:

- isl C++ wrapper classes: `isl::pw_multi_aff`, `isl::pw_multi_aff_list`, `isl::set`, `isl::set_list`, `isl::space`, `isl::union_map`, `isl::union_pw_aff`, `isl::union_pw_aff_list`, and `isl::union_pw_multi_aff`.
- Typed wrapper templates declared elsewhere in `typed_cpp.h`: `aff`, `aff_list`, `basic_map`, `basic_set`, `fixed_box`, `id`, `id_list`, `map`, `map_list`, `multi_aff`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `point`, `pw_aff`, `pw_aff_list`, `pw_multi_aff`, `pw_multi_aff_list`, `set`, `set_list`, `space`, `union_map`, `union_pw_aff`, `union_pw_aff_list`, `union_pw_multi_aff`, `union_set`, `union_set_list`, `val`, and `val_list`.
- Standard C++ library facilities: `std::enable_if`, `std::is_base_of`, `std::is_same`, `std::string`, and `std::function`.
- The local type markers `Anonymous` and `pair<...>`, which drive many specialization choices.

## Risks

- The generated API surface is highly repetitive. A wrong return type in one specialization can silently encode an incorrect domain/range transformation while still compiling for many call sites.
- The many `= delete` declarations are part of the type-safety contract. Removing or misplacing one can make invalid isl operations available through typed wrappers.
- Pair-structured domains and ranges are easy to transpose incorrectly. The highest-risk declarations are `domain_reverse`, `range_reverse`, `curry`, `uncurry`, `wrap`, `unwrap`, `domain_factor_*`, `range_factor_*`, and `preimage_*`.
- The raw-base constructors are intentionally private. Making them public would weaken type checking by allowing arbitrary `isl::*` objects to be wrapped as any typed specialization.
- The chunk includes declarations only for most methods, so ABI/API consistency depends on matching out-of-line inline definitions elsewhere in the header.

## Unresolved Cross-Chunk References

- The chunk begins at line 8609 inside an already-open `pw_multi_aff` specialization. Its template header and initial friend declarations are in the previous chunk.
- The definitions for nearly all declared inline methods are outside this chunk. This report only covers the visible declarations and trivial forwarding bodies.
- The chunk ends at line 13088 inside `union_pw_multi_aff<Domain>`, before the rest of that specialization's API is visible.
- Types used throughout (`Anonymous`, `pair`, the typed wrapper templates, and the underlying `isl::*` wrappers) are declared outside this range.
- Friend access patterns imply private constructors are consumed by methods in later chunks that wrap raw isl operation results.


### chunk_37aa42134fa2_0004 lines 13089-19447

# Chunk Research: chunk_37aa42134fa2_0004

Source: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`
Line range: 13089-19447

## Scope

This chunk covers the tail of typed `union_pw_multi_aff` declarations, typed `union_set`, `union_set_list`, `val`, and `val_list` declarations, then a long inline implementation block for typed wrappers around `aff`, `aff_list`, and `basic_map`. The file is a generated C++ typed facade over isl's untyped C++ wrapper classes; most methods directly forward to the base `isl::...` method and wrap the returned untyped object in the corresponding `typed::...` class.

The range starts in the middle of a `union_pw_multi_aff<Domain>` declaration and ends in the middle of the `basic_map<Domain, pair<Range, Range2>>::preimage_domain` overload group.

## APIs Declared In This Chunk

### `typed::union_pw_multi_aff`

The chunk declares several specializations:

- `union_pw_multi_aff<Domain, Range>` at lines 13125-13279.
- `union_pw_multi_aff<pair<Domain, Domain2>, Range>` at lines 13281-13440.
- `union_pw_multi_aff<Domain, pair<Range, Range2>>` at lines 13442-13597.
- `union_pw_multi_aff<pair<T1, T2>, pair<Range, Range2>>` at lines 13599-13759.

These classes derive from `isl::union_pw_multi_aff`, expose a private constructor from the base type, and provide a static `from(const isl::union_pw_multi_aff&)`. They accept implicit construction from typed `multi_aff`, `pw_multi_aff`, and `union_pw_aff` with matching typed domains/ranges, plus an explicit string parser constructor.

Important method families include:

- Arithmetic and union-like combination: `add`, `sub`, `union_add`.
- Composition and preimage-like operations: `apply`, `pullback`, `preimage_domain_wrapped_domain`.
- Conversion: `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_map`.
- Domain/range shaping: `domain`, `intersect_domain`, `intersect_domain_wrapped_domain`, `intersect_params`, `subtract_domain`, `range_product`, `range_factor_domain`, `range_factor_range`.
- Extraction and metadata: `extract_pw_multi_aff`, `pw_multi_aff_list`, `space`, `empty`, `coalesce`, `drop_unused_params`, `gist`.

The specializations use deleted overloads to prevent invalid type relationships. For example, non-wrapped-domain variants delete `intersect_domain_wrapped_domain` and `preimage_domain_wrapped_domain`, while pair-domain variants expose wrapped-domain methods over the first pair component. Pair-range variants expose `range_factor_domain` and `range_factor_range`; non-pair ranges delete those factor methods.

### `typed::union_set`

The chunk declares:

- Untyped `union_set<>` at lines 13761-13886.
- Typed `union_set<Domain>` at lines 13888-14024.
- Wrapped-domain `union_set<pair<Domain, Range>>` at lines 14026-14163.

The typed variants derive from `isl::union_set`, use private base constructors and `from`, and allow implicit construction from matching `basic_set`, `point`, and `set`.

Major method groups:

- Application: typed `apply` maps a union set through `union_map`, `basic_map`, or `map`, with return range type inferred from the map.
- Set conversions and extraction: `as_set`, `extract_set`, `set_list`, `space`, `params`.
- Traversal and predicates: `every_set`, `foreach_point`, `foreach_set`.
- Simplification: `coalesce`, `detect_equalities`, `drop_unused_params`, `gist`, `gist_params`, `project_out_all_params`.
- Set algebra: `intersect`, `intersect_params`, `subtract`, `unite`, `universe`, `lexmin`, `lexmax`.
- Shape transforms: `identity`, `preimage`, and for pair domains `unwrap` returning `union_map<Domain, Range>`.

The untyped `union_set<>` intentionally deletes many operations that require domain typing, such as `apply`, `as_set`, `identity`, `lexmin`, `lexmax`, `params`, and typed `preimage`.

### `typed::union_set_list`

The chunk declares:

- `union_set_list<>` at lines 14165-14251.
- `union_set_list<Domain>` at lines 14253-14344.

Both wrap `isl::union_set_list`, with constructors from context/capacity, one element, or string. They expose `add`, `drop`, `foreach`, and `foreach_scc`. The typed version also exposes `at(int)` and a suspiciously narrow `set_at(int, const typed::union_set<Anonymous>&)` signature, while `get_at` is deleted. The untyped version deletes `at`, `get_at`, and `set_at`.

### `typed::val<Anonymous>` and `typed::val_list<Anonymous>`

`val<Anonymous>` at lines 14346-14431 wraps scalar isl values and exposes arithmetic-like operations: construction from long/string, `add`, `ceil`, `floor`, `max`, `min`, `mod`, `neg`, and `sub`. Direct `get_num_si` and `get_den_si` are deleted in this typed facade.

`val_list<Anonymous>` at lines 14433-14513 wraps `isl::val_list`, with constructors, `add`, `at`, `drop`, `foreach`, `foreach_scc`, and `set_at`. It also supports long overloads for `add` and `set_at`.

## APIs Implemented In This Chunk

### `typed::aff` Implementations

Lines 14515-16793 implement `typed::aff` methods for these variants:

- `aff<Anonymous>`.
- `aff<Domain, Anonymous>`.
- `aff<pair<Domain2, Range2>, Anonymous>`.

Each method follows a consistent pattern:

```cpp
auto res = isl::aff::<method>(...);
return typed::<ReturnType>(res);
```

The implemented API surface covers:

- Arithmetic and scalar operations: `add`, `sub`, `add_constant`, `scale`, `scale_down`, `mod`, `neg`, `ceil`, `floor`, `min`, `max`, `union_add`.
- Conversion to related wrappers: `as_aff`, `as_map`, `as_multi_aff`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_map`, `to_multi_pw_aff`, `to_multi_union_pw_aff`, `to_pw_multi_aff`, `to_union_pw_aff`, `to_union_pw_multi_aff`.
- Domain and parameter handling: `domain`, `params`, `gist`, `gist_params`, `intersect_domain`, `intersect_params`, `subtract_domain`, `insert_domain`, `unbind_params_insert_domain`, `bind`, `bind_domain`, `bind_domain_wrapped_domain`.
- Comparisons producing typed sets for domainful variants: `ge_set`, `gt_set`, `le_set`, `lt_set`.
- Composition and shape operations: `apply`, `pullback`, `product`, `range_product`, `set_at`, `set_range_tuple`, `identity`, `domain_reverse`, `preimage_domain_wrapped_domain`.
- List and extraction helpers: `list`, `pw_multi_aff_list`, `extract_pw_multi_aff`, `constant_val`, `constant_multi_val`.

The pair-domain variant adds operations that only make sense for wrapped domains, such as `bind_domain_wrapped_domain`, `domain_reverse`, `intersect_domain_wrapped_domain`, and `preimage_domain_wrapped_domain`.

### `typed::aff_list` Implementations

Lines 16795-16918 implement `aff_list<Anonymous>` and `aff_list<Domain, Anonymous>`. They wrap constructors, `add`, `at`, `drop`, `set_at`, and callback methods `foreach` and `foreach_scc`.

The callback methods allocate local lambdas that receive untyped `isl::aff` or `isl::aff_list` values, wrap them in typed objects, and call the supplied `std::function`. The lambdas capture by reference.

### `typed::basic_map` Implementations

Lines 16920-19447 implement direct wrappers for several `basic_map` variants:

- `basic_map<Domain, Range>` from lines 16920-17583.
- `basic_map<pair<Domain, Range>, Range2>` from lines 17585-18281.
- `basic_map<Domain, Domain>` from lines 18283-19001.
- Start of `basic_map<Domain, pair<Range, Range2>>` from lines 19003-19447.

Major method groups include:

- Composition: `apply_domain`, `apply_range`.
- Conversion: `as_map`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_pw_multi_aff`, `to_union_map`.
- Domain/range access and binding: `domain`, `range`, `bind_domain`, `bind_range`, `domain_map`, `range_map`, `domain_map_union_pw_multi_aff`, `space`, `wrap`.
- Products and tuple reshaping: `domain_product`, `range_product`, `product`, `reverse`, `domain_reverse`, `curry`, `flatten_domain`, `flatten_range`, `set_domain_tuple`, `set_range_tuple`.
- Simplification and gist: `coalesce`, `detect_equalities`, `drop_unused_params`, `gist`, `gist_domain`, `gist_params`, `project_out_all_params`, `project_out_param`.
- Intersection and subtraction: `intersect`, `intersect_domain`, `intersect_domain_wrapped_domain`, `intersect_range`, `intersect_range_wrapped_domain`, `intersect_params`, `subtract`, `subtract_domain`, `subtract_range`.
- Bounds and lexicographic extrema: `lexmax`, `lexmin`, `lexmax_pw_multi_aff`, `lexmin_pw_multi_aff`, `lower_bound`, `upper_bound`, `max_multi_pw_aff`, `min_multi_pw_aff`, plus same-domain-only `eq_at`, `lex_ge_at`, `lex_gt_at`, `lex_le_at`, and `lex_lt_at`.
- Preimages: `preimage_domain` and `preimage_range` for `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, and `union_pw_multi_aff` where declared in the surrounding class definitions.
- Iteration: `every_map`, `foreach_basic_map`, `foreach_map`, and list extraction through `map_list`.

As with `aff_list`, callback methods create lambdas that wrap base `isl` values into typed objects before invoking user callbacks.

## Control Flow

There is almost no local branching in this chunk. Control flow is either:

- Constructor delegation to the base isl wrapper.
- A single `isl::<class>::<method>` call followed by typed wrapping of `res`.
- Callback adapter flow for `foreach`, `foreach_scc`, `every_set`, `foreach_set`, `foreach_map`, and related list iteration methods.

The compile-time control flow is more important than runtime control flow. Template parameters encode domain/range relationships, while overload resolution and `= delete` decide which isl operations are legal for a typed wrapper. Specializations for pair domains and pair ranges model isl's wrapped tuple semantics at compile time.

## State And Ownership

Each typed wrapper inherits the corresponding `isl::` wrapper and stores no additional fields in this chunk. State is the underlying isl handle owned by the base C++ object. Private constructors from base `isl::...` types are used internally by friends and static `from` helpers to rewrap returned values.

The wrappers rely on isl C++ value semantics and reference-counted isl objects. Methods are `const` but return new wrapper objects, matching isl's functional style. Callback methods pass temporary typed wrappers into user `std::function` callbacks.

## Dependencies

This chunk depends on:

- Existing class declarations for `typed::aff`, `basic_map`, `union_pw_multi_aff`, `union_set`, `val`, `space`, `id`, `multi_id`, `basic_set`, `set`, `point`, `map`, `union_map`, `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, `union_pw_aff`, `multi_union_pw_aff`, `multi_val`, list wrappers, and `fixed_box`.
- Type tags `Anonymous` and `pair<...>`.
- Standard library facilities: `std::enable_if`, `std::is_base_of`, `std::is_same`, `std::function`, and `std::string`.
- The underlying isl C++ API methods named by each wrapper call, such as `isl::aff::add`, `isl::basic_map::intersect_range`, `isl::union_set::unite`, and similar.

## Risks

- This is generated, repetitive template code. A single mistyped return type can compile only for some instantiations, so errors may be discovered late when a specific overload is used.
- The chunk uses private base constructors plus broad friendship across typed wrapper templates. This is necessary for generated wrapping, but it makes encapsulation dependent on consistent generator output.
- Deleted overloads are part of the API contract. Removing or changing one can silently allow semantically invalid untyped isl operations through the typed facade.
- Pair-domain and pair-range wrappers are especially error-prone because their return types encode nested `pair<...>` transformations. Examples include wrapped-domain preimages, `domain_reverse`, `range_product`, and `wrap`.
- Callback adapters capture the user `std::function` by reference. This is safe for synchronous isl traversal, but would be unsafe if an underlying isl API ever stored callbacks beyond the call.
- Some wrapper signatures deserve cross-checking against declarations outside this chunk. In particular, `union_set_list<Domain>::set_at(int, const typed::union_set<Anonymous>&)` appears surprising for a typed list and may be generator-intentional or a mismatch.

## Unresolved Cross-Chunk References

- Lines 13089-13123 are the end of a `union_pw_multi_aff<Domain>` declaration that starts before this chunk. Its class header, constructors, and earlier methods are outside this range.
- Most declarations in lines 13125-14513 are implemented later in `typed_cpp.h`, outside this chunk. This report only observes the declarations here, except for the `aff`, `aff_list`, and `basic_map` implementations included in this range.
- `typed::aff` class declarations are before this chunk; this chunk implements many of their methods but does not show their full declared API or deleted overloads.
- `typed::basic_map` declarations are before this chunk; this chunk implements several specializations but does not show the full overload set.
- The range ends at line 19447 before the body of `basic_map<Domain, pair<Range, Range2>>::preimage_domain(const typed::pw_multi_aff<Domain2, Domain>&)` appears. The method body and remaining overloads continue in the next chunk.
- The correctness of forwarding calls depends on upstream isl wrapper semantics and generated declarations outside this chunk.


### chunk_889cd6c137f2_0005 lines 19448-26325

# Chunk Research: chunk_889cd6c137f2_0005

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`
Line range: 19448-26325

## Scope

This chunk is generated typed C++ wrapper code for isl's C++ bindings. It starts in the middle of `typed::basic_map<Domain, pair<Range, Range2>>::preimage_domain` and ends in the middle of `typed::map<pair<T1, T2>, pair<T1, T2>>::eq_at`. The visible code is almost entirely inline template method definitions that delegate to the corresponding untyped `isl::basic_map`, `isl::basic_set`, `isl::fixed_box`, `isl::id`, `isl::id_list`, and `isl::map` base-class APIs, then rewrap returned objects in `isl::typed::*` templates.

## APIs Covered

- Lines 19448-19700 finish the `typed::basic_map<Domain, pair<Range, Range2>>` specialization. Visible APIs include preimage, product, projection, range extraction/factoring, range-product/reverse, tuple renaming, space access, subtraction, union conversion, uncurry, unite, upper bound, and wrap.
- Lines 19701-20486 define `typed::basic_map<pair<T1, T2>, pair<T1, T2>>`. This self-paired map specialization exposes constructors from context/string and wrappers for apply, conversions to maps and affine forms, domain/range binding, curry/uncurry, deltas, equality detection, domain/range factorization, domain/range maps, callback iteration, gist, intersections, lexicographic extrema, preimages, products, projection, range operations, subtraction, unite, bounds, and wrapping.
- Lines 20487-21217 define `typed::basic_map<pair<T1, T2>, pair<Range, Range2>>`, a paired-domain/paired-range specialization. It mirrors the previous basic-map surface but returns mixed pair shapes such as `map<T1, pair<T2, pair<Range, Range2>>>` for `curry`, `basic_map<pair<Range, Range2>, pair<T1, T2>>` for `reverse`, and `map<pair<pair<T1, T2>, Range>, Range2>` for `uncurry`.
- Lines 21218-21460 define untyped-domain `typed::basic_set<>` methods: constructors, coalesce, equality detection, parameter dropping, callback iteration over sets/basic sets/points, gist, indicator functions, intersections, parameter affine construction, projection, affine-on-domain helpers, list/space access, subtraction, conversion to `set`/`union_set`, parameter unbinding, and unite.
- Lines 21461-21974 define `typed::basic_set<Domain>`, adding typed apply/preimage/product operations, identity and translation maps, insert-domain/unbind-param helpers, lattice/simple fixed-box hulls, lexicographic extrema, bounds, parameter handling, and typed `set_list`, `space`, `multi_val`, `multi_pw_aff`, and `pw_aff` returns.
- Lines 21975-22502 define `typed::basic_set<pair<Domain, Range>>`, the wrapped-pair set specialization. It adds pair-aware unwrap and wrapped-reverse APIs, and uses pair-shaped returns for identity, translation, product, insertion, fixed boxes, and bound helpers.
- Lines 22503-22555 define `typed::fixed_box<Domain>` and `typed::fixed_box<Domain, Range>` constructors plus `offset()`, `size()`, and `space()` wrappers.
- Lines 22556-22629 define `typed::id<Anonymous>` construction and `typed::id_list<Anonymous>` construction, mutation-like functional helpers (`add`, `drop`, `set_at`), indexing, and callback iteration including SCC traversal.
- Lines 22632-23423 define `typed::map<Domain, Range>`.
- Lines 23424-24264 define `typed::map<pair<Domain, Range>, Range2>`.
- Lines 24265-25262 define `typed::map<Domain, Domain>`.
- Lines 25263-26102 define `typed::map<Domain, pair<Range, Range2>>`.
- Lines 26103-26325 begin `typed::map<pair<T1, T2>, pair<T1, T2>>`, covering constructors through the visible `eq_at` overloads.

## Control Flow

- The dominant control flow pattern is a direct one-step delegation:
  `auto res = isl::<base>::method(args...); return typed::<wrapper>(res);`.
- Constructors delegate through initializer lists to the corresponding base wrapper (`isl::basic_map`, `isl::basic_set`, `isl::fixed_box`, `isl::id`, `isl::id_list`, or `isl::map`).
- Callback methods adapt typed callbacks to untyped isl callbacks. Examples include `every_map`, `foreach_basic_map`, `foreach_map`, `every_set`, `foreach_basic_set`, `foreach_point`, `foreach_set`, `id_list::foreach`, and `id_list::foreach_scc`. Each creates a lambda accepting raw `isl::*` values, wraps them as `typed::*`, then forwards to the caller-provided `std::function`.
- Static constructors such as `typed::map<...>::universe(space)` delegate to `isl::map::universe(space)` and rewrap the result.
- There is no local branching, looping, allocation policy, or algorithmic implementation beyond callback adapter lambdas. Semantic behavior comes from the delegated isl C++ API.

## State and Side Effects

- These wrappers hold no new data members in this chunk; state is inherited from the underlying `isl::*` C++ wrapper classes declared earlier in the file and in `isl/cpp.h`.
- The methods are functional in style from the wrapper perspective: they do not mutate local wrapper fields, but they may produce new isl objects with transformed spaces, constraints, maps, sets, IDs, or lists.
- Object lifetime, reference counting, null-state behavior, and error propagation are owned by the underlying isl C++ wrapper implementation. This chunk only changes static C++ types around returned isl objects.
- Callback adapters can execute user-provided code while isl iterates over maps, sets, points, ids, or SCC groups. Any side effects are supplied by the callback, not by this wrapper code itself.

## Dependencies

- Depends on declarations earlier in `typed_cpp.h` for typed template wrappers such as `pair`, `Anonymous`, `basic_map`, `map`, `basic_set`, `set`, `union_map`, `union_set`, `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, `union_pw_multi_aff`, `multi_union_pw_aff`, `fixed_box`, `id`, `id_list`, `space`, `point`, `val`, and `multi_val`.
- Depends on `isl/cpp.h` for the base classes and delegated operations: `isl::basic_map`, `isl::map`, `isl::basic_set`, `isl::set`, `isl::union_set`, `isl::fixed_box`, `isl::id`, `isl::id_list`, and related affine/list types.
- Depends on C++ templates and overload resolution to preserve domain/range type relationships across pair reshaping operations like `curry`, `uncurry`, `wrap`, `unwrap`, `reverse`, `domain_product`, `range_product`, and `product`.
- Depends on `std::function` for callback-taking wrappers and on the earlier includes for standard library support.

## Risks and Maintenance Notes

- The chunk is generated, highly repetitive, and type-heavy. The main correctness risk is not local logic but a wrong typed return shape or a mismatched argument type around pair transformations.
- Several methods intentionally widen return types from `basic_map`/`basic_set` to `map`, `set`, `union_map`, or `union_set` depending on isl semantics. Mechanical edits that force return types to match the receiver class would be incorrect.
- Pair operations are easy to misread. For example, `basic_map<pair<T1, T2>, pair<Range, Range2>>::curry()` returns `map<T1, pair<T2, pair<Range, Range2>>>`, while `uncurry()` returns `map<pair<pair<T1, T2>, Range>, Range2>`.
- Callback wrappers rely on temporary typed wrapper construction from raw `isl::*` callback arguments. Any change to wrapper ownership or move/copy semantics in `isl/cpp.h` could affect these adapters.
- Overload sets are dense: `apply_domain`, `apply_range`, `gist`, `intersect`, `preimage`, `product`, `range_product`, `subtract`, `unite`, `lower_bound`, and `upper_bound` commonly differ only by wrapper class or type parameter. Adding new overloads risks ambiguity.
- Because this is header-only template code, errors may appear only when specific typed combinations are instantiated by downstream Polly/isl users.

## Unresolved Cross-Chunk References

- The start of `typed::basic_map<Domain, pair<Range, Range2>>::preimage_domain` is before line 19448.
- The remainder of `typed::map<pair<T1, T2>, pair<T1, T2>>` after the visible `eq_at` overload continues after line 26325.
- Class declarations, deleted overloads, inheritance details, and private/public layout for all wrappers are earlier in `typed_cpp.h`.
- Implementations of the delegated isl operations are outside this generated header, primarily in isl's C/C++ binding implementation and the included `isl/cpp.h`.
- Any generator that produced `typed_cpp.h` is outside this chunk; changes should ideally be made in the generator rather than by hand-editing these repetitive wrapper bodies.


### chunk_072e397e5b78_0006 lines 26326-32710

# Chunk Research: chunk_072e397e5b78_0006

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`
Line range: 26326-32710

## Scope

This chunk is generated C++ template wrapper code for isl's typed C++ API. It starts at the closing brace of a `typed::map<pair<T1, T2>, pair<T1, T2>>::eq_at` overload whose signature begins in the previous chunk, then continues through map, map-list, multi-affine, multi-id, and multi-piecewise-affine wrappers. It ends mid-constructor for `typed::multi_pw_aff<pair<Domain2, Range2>, Range>`, so both boundaries are syntactically incomplete in isolation.

The visible implementations are thin forwarding methods: each typed method calls the corresponding `isl::map`, `isl::map_list`, `isl::multi_aff`, `isl::multi_id`, or `isl::multi_pw_aff` base-class method, stores it in `auto res`, and wraps the result in the appropriate `typed::...` specialization.

## APIs Covered

- `typed::map<pair<T1, T2>, pair<T1, T2>>` tail methods cover equality/lexicographic constraints, iteration callbacks, extraction/flattening, gist/intersection/subtraction/union, domain/range restriction, bounds, lexmin/lexmax, preimage, product/range-product, parameter projection, factorization, reversal, conversion to union map, currying/uncurrying, universe construction, and wrapping.
- `typed::map<pair<T1, T2>, pair<Range, Range2>>` is implemented from its constructors through the same map-family operations for a paired domain and independently paired range. It adds typed return rewrites such as `domain_factor_domain()` returning `typed::map<T1, pair<Range, Range2>>`, `range_factor_range()` returning `typed::map<pair<T1, T2>, Range2>`, `reverse()` returning `typed::map<pair<Range, Range2>, pair<T1, T2>>`, and `uncurry()` returning `typed::map<pair<pair<T1, T2>, Range>, Range2>`.
- `typed::map_list<Domain, Range>` provides list constructors, `add` overloads for `map` and `basic_map`, indexed access, `drop`, `foreach`, `foreach_scc`, and `set_at`.
- `typed::multi_aff<Domain>` and `typed::multi_aff<Domain, Range>` implement affine tuple construction, arithmetic, constant add/scale, conversion to maps or piecewise/union forms, element access and replacement, binding, domain/parameter gist and intersection, identity, insertion/unbinding, products, range products, pullbacks, list conversion, min/max, and union-add style operations.
- Pair-specialized `typed::multi_aff<pair<Domain2, Range2>, Range>`, `typed::multi_aff<Domain, pair<Range, Range2>>`, and `typed::multi_aff<pair<T1, T2>, pair<Range, Range2>>` repeat the same forwarding surface while preserving pair structure in return types for `domain_reverse`, `bind_domain_wrapped_domain`, factor extraction, products, range products, pullbacks, and domain subtraction.
- `typed::multi_id<Domain>` covers tuple-id construction from `space` plus `id_list` or parsed string, `at`, `list`, `set_at` by `id` or string, and `space`.
- `typed::multi_pw_aff<Domain>` and `typed::multi_pw_aff<Domain, Range>` are implemented up to the start of the next pair-domain specialization. They cover constructors from aff/multi-aff/pw-aff/space list/pw-multi-aff/string, arithmetic, constants, map/set conversion, access, binding, coalescing, domain/gist/intersection, identity, products, pullbacks, range products, scaling, element replacement, tuple renaming, subtraction, parameter unbinding, and union-add.

## Control Flow

There is almost no local control flow. Most methods execute a fixed two-step sequence:

1. Call the matching untyped base wrapper method, for example `isl::map::intersect_domain(set)` or `isl::multi_aff::pullback(ma2)`.
2. Construct and return the typed wrapper whose template parameters encode the expected domain/range shape.

The callback methods are the only visible functions with internal lambdas. `every_map`, `foreach_map`, `foreach_basic_map`, `map_list::foreach`, and `map_list::foreach_scc` adapt callbacks from untyped `isl::map`, `isl::basic_map`, or `isl::map_list` arguments back into typed wrappers before invoking user-provided `std::function` objects. The callback's boolean or void result is then forwarded to the underlying isl traversal.

## State And Data Effects

- The wrapper classes inherit from isl C++ value classes and rely on isl's copy-on-write/reference-counted object semantics; this chunk does not expose raw ownership management.
- Methods are mostly `const` and return new wrapper objects, so visible mutation is functional: operations produce transformed isl objects instead of changing C++ fields in this file.
- Constructors delegate directly to base constructors from contexts, strings, spaces, lists, and related typed wrappers.
- State encoded at the type level is the important local data effect. Domain/range template parameters are transformed through pair operations such as `product`, `range_product`, `curry`, `uncurry`, `reverse`, `domain_reverse`, `range_factor_domain`, and `range_factor_range`.
- Parameter-only contexts consistently use `typed::set<>`, `typed::basic_set<>`, `typed::point<>`, `typed::id<Anonymous>`, and `typed::id_list<Anonymous>`.

## Dependencies

- The chunk depends on class declarations and implicit constructors for `typed::map`, `typed::basic_map`, `typed::union_map`, `typed::set`, `typed::union_set`, `typed::basic_set`, `typed::point`, `typed::space`, `typed::aff`, `typed::pw_aff`, `typed::multi_aff`, `typed::multi_pw_aff`, `typed::multi_union_pw_aff`, `typed::pw_multi_aff`, `typed::union_pw_multi_aff`, `typed::multi_id`, `typed::id`, `typed::id_list`, list wrappers, `typed::fixed_box`, `typed::val`, and `typed::multi_val`.
- It depends on the untyped isl C++ wrapper methods with the same names and compatible overload sets: `isl::map`, `isl::map_list`, `isl::multi_aff`, `isl::multi_id`, and `isl::multi_pw_aff`.
- It uses `std::function`, `std::string`, `isl::ctx`, and template aliases/classes such as `pair` and `Anonymous` defined elsewhere in this header or included headers.
- Correctness depends on declarations outside this chunk matching these out-of-line template definitions exactly. Because this is a header-only template implementation, mismatched declarations would surface as compile-time errors only when the affected templates are instantiated.

## Risks And Invariants

- The key invariant is type-shape preservation. Every forwarding method must wrap the `isl::...` result in the typed wrapper whose domain/range template arguments match the mathematical operation. A wrong template argument would compile in some cases but silently weaken the typed API's domain/range guarantees.
- Boundary risk is present: the first visible line closes a method begun earlier, and the final line begins a constructor whose initializer/body are outside this chunk. This range cannot be parsed as a standalone C++ fragment.
- Many overload families differ only by wrapper type (`set`, `basic_set`, `point`, `union_set`, `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, `union_pw_multi_aff`). Generated signature drift can create ambiguous overloads or remove useful overload resolution paths.
- Callback adapters capture by reference and construct temporary typed wrappers from isl objects. User callbacks must not retain references to wrapper temporaries beyond the callback invocation unless the wrapper type itself safely owns/copies the underlying isl object.
- Several operations intentionally promote return types from precise objects to piecewise or union objects, such as intersections with `space`/`union_set`, `gist` with `union_set`, and `set_at` with `union_pw_aff`. These promotions are part of the API contract and should not be "simplified" during edits.
- `typed::map_list<Domain, Range>::set_at` visibly takes `typed::map<Domain, Anonymous>` rather than `typed::map<Domain, Range>`. That may be generated intentionally for anonymous range insertion, but it is a cross-check point against the declaration and neighboring chunks.
- String constructors and `set_range_tuple(const std::string &id)` rely on isl parsing/name lookup behavior; this chunk adds no validation beyond forwarding to isl.

## Unresolved Cross-Chunk References

- The `eq_at` overload whose closing brace appears at line 26326 starts before this chunk, so its full signature and preceding overload family must be checked in the previous chunk.
- Declarations for all implemented templates are outside this line range, earlier in `typed_cpp.h`; this chunk only shows definitions.
- The rest of `typed::multi_pw_aff<pair<Domain2, Range2>, Range>` begins at line 32697 and continues after line 32710, so its constructor bodies and subsequent methods are unresolved here.
- Definitions for later `multi_pw_aff` pair specializations, `pw_multi_aff`, `union_pw_multi_aff`, and other typed wrappers are outside this chunk.
- The actual semantics, error handling, allocation behavior, and ownership model live in the underlying isl C++ classes and C library, not in this forwarding layer.


### chunk_cc01434bb593_0007 lines 32711-39642

# Chunk Research: chunk_cc01434bb593_0007

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`  
Line range: 32711-39642

## Scope

This chunk is a generated C++ typed-wrapper implementation slice for isl C++ objects. It defines out-of-class template member functions in the `typed` namespace by forwarding to the corresponding untyped `isl::*` C++ wrapper methods, then wrapping the result back into the statically typed `typed::*` template expected by the signature.

The range starts inside the `typed::multi_pw_aff<pair<Domain2, Range2>, Range>` constructor block: line 32711 is in the body/initializer region for a constructor whose signature begins just before this chunk. The range ends at line 39642 with the signature of `typed::pw_multi_aff<pair<Domain2, Range2>, Range>::to_union_pw_multi_aff() const`; that method body continues after this chunk.

## APIs And Exports

The chunk contributes implementations for these typed wrappers:

- `typed::multi_pw_aff<pair<Domain2, Range2>, Range>` continuation at lines 32711-33368. Constructors and operations cover arithmetic (`add`, `sub`, `union_add`, `add_constant`, `neg`, `scale`, `scale_down`, `min`, `max`), conversions (`as_map`, `as_multi_aff`, `space`, `list`), domain/range operations (`domain`, `domain_reverse`, `bind`, `bind_domain`, `bind_domain_wrapped_domain`, `intersect_domain`, `gist`, `gist_params`, `intersect_params`), composition (`product`, `range_product`, `pullback`), and element replacement (`set_at`, `set_range_tuple`).
- `typed::multi_union_pw_aff<Domain>` at lines 33371-33639. This parameter-domain style specialization supports construction, arithmetic with `multi_union_pw_aff`, `multi_pw_aff`, and `union_pw_aff`, tuple binding, domain/gist/parameter restrictions, list access, scaling, `set_at`, range tuple retagging, and `space`.
- `typed::multi_union_pw_aff<Domain, Range>` at lines 33643-34021. This two-parameter specialization adds domain-aware `intersect_domain`, domain-preserving `gist`, pullbacks by `union_pw_multi_aff`, `multi_aff`, `pw_multi_aff`, and `union_pw_aff`, plus `range_product`.
- `typed::multi_val<Domain>` at lines 34025-34180. It wraps multi-value construction, coordinate access/list extraction, arithmetic, min/max, product, scaling, `set_at`, range tuple retagging, `space`, and `sub`.
- `typed::point<>`, `typed::point<Domain>`, and `typed::point<pair<Domain, Range>>` at lines 34186-35370. These wrappers expose point-as-set conversions, coalescing/equality detection, `foreach_*` callbacks, gist/intersection/union/subtraction, parameter projection, affine/multi-affine construction on a point domain, `lexmin`/`lexmax`, fixed-box helpers, preimage, product, bounds, `translation`, `unwrap`, and wrapped reversal.
- `typed::pw_aff<Anonymous>`, `typed::pw_aff<Domain, Anonymous>`, and `typed::pw_aff<pair<Domain2, Range2>, Anonymous>` at lines 35376-37614. These implement piecewise affine scalar wrappers for anonymous, typed-domain, and wrapped-domain forms. The API includes arithmetic against scalar/multi/union variants, conversions to maps/multi-affines/union forms, binding, rounding (`ceil`, `floor`), conditional selection, domain/parameter restriction, comparison set builders (`ge_set`, `gt_set`, `le_set`, `lt_set` where typed domains are present), extrema, modulo, products, pullbacks, range products, subtract-domain variants, and union-style addition.
- `typed::pw_aff_list<Anonymous>` and `typed::pw_aff_list<Domain, Anonymous>` at lines 37620-37752. These wrap list construction, append, indexing, dropping, iteration, strongly connected component traversal via `foreach_scc`, and `set_at`.
- `typed::pw_multi_aff<Domain>` at lines 37759-38264. This one-argument specialization wraps set-like piecewise multi-affine operations: construction, arithmetic with multi/union variants, `apply`, conversion to set or multi-union forms, parameter/domain handling, insertion of a domain, extrema, products, scaling, element replacement, unbind-params-insert-domain, and `union_add`.
- `typed::pw_multi_aff<Domain, Range>` at lines 38268-38949. This two-argument specialization adds map/union-map conversions, `bind_domain`, domain intersections/subtractions, pullbacks, `range_product`, and range-aware tuple retagging.
- `typed::pw_multi_aff<pair<Domain2, Range2>, Range>` begins at lines 38953-39642. This wrapped-domain specialization mirrors the two-argument `pw_multi_aff` API while preserving nested domain typing and adds wrapped-domain-specific operations such as `bind_domain_wrapped_domain`, `domain_reverse`, `intersect_domain_wrapped_domain`, and `preimage_domain_wrapped_domain`.

Every method body follows the same public implementation pattern:

```cpp
auto res = isl::<base_type>::<method>(...);
return typed::<typed_result>(res);
```

Constructors delegate directly to the corresponding `isl::<base_type>` constructor in the initializer list.

## Control Flow

There is no complex local algorithmic control flow in this chunk. Most functions are single straight-line forwarding bodies:

- constructors initialize the base class from another typed wrapper, `isl::ctx` plus string, `typed::space`, or an isl list wrapper;
- normal methods call exactly one `isl::*` base method;
- return values are wrapped into the statically typed result class named in the signature;
- void-style callback iterators call the base `foreach*` machinery with lambdas that rewrap callback arguments into typed objects before invoking the user-provided `std::function`.

The only visible nested control-flow pattern is callback adaptation in `point::every_set`, `point::foreach_basic_set`, `point::foreach_point`, `point::foreach_set`, and `pw_aff_list::foreach_scc`. These functions pass a lambda to the underlying isl wrapper. The lambda converts raw/less-typed callback arguments into typed wrappers such as `typed::set<Domain>`, `typed::basic_set<pair<Domain, Range>>`, or `typed::pw_aff<Domain, Anonymous>` and then calls the user callback.

Template overload resolution is the main "control" mechanism. Type parameters encode whether an operation returns a `set`, `map`, `union_set`, `union_map`, `multi_pw_aff`, `multi_union_pw_aff`, `pw_aff`, `pw_multi_aff`, `union_pw_aff`, `union_pw_multi_aff`, `multi_val`, `val`, `space`, `fixed_box`, or list wrapper.

## State Model

The typed classes in this chunk do not introduce independent storage or mutable local state. They inherit and wrap isl C++ value objects, so state is held by the underlying isl object handles managed by the base `isl::*` wrappers.

Important state dimensions encoded by the templates include:

- domain tuple type, represented by parameters such as `Domain`, `Domain2`, `Range2`, `Anonymous`, and wrapped `pair<...>` forms;
- range tuple type, represented by `Range`, `Range2`, `Arg1`, `Arg2`, or `Anonymous`;
- parameter-only spaces, represented by zero-argument forms such as `typed::set<>` and `typed::point<>`;
- element/list state for `multi_val` and `pw_aff_list`, where `at`, `set_at`, `list`, `foreach`, and `drop` expose or rebuild component sequences;
- relation/function state in affine wrappers, where operations such as `pullback`, `product`, `range_product`, `bind`, `domain`, `gist`, `intersect_domain`, and `subtract_domain` create transformed isl objects rather than mutating the current wrapper.

All methods are `const` except constructors, but isl C++ wrappers commonly use value semantics around reference-counted isl objects. The apparent immutability depends on the base wrapper contract outside this chunk.

## Dependencies

Direct dependencies visible in this chunk include:

- the generated declarations for all `typed::*` templates earlier in `typed_cpp.h`;
- base wrapper classes and methods in the `isl` namespace, including `isl::multi_pw_aff`, `isl::multi_union_pw_aff`, `isl::multi_val`, `isl::point`, `isl::pw_aff`, `isl::pw_aff_list`, and `isl::pw_multi_aff`;
- typed wrapper classes used as parameters and return values: `aff`, `basic_map`, `basic_set`, `fixed_box`, `id`, `id_list`, `map`, `multi_aff`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `point`, `pw_aff`, `pw_aff_list`, `pw_multi_aff`, `pw_multi_aff_list`, `set`, `set_list`, `space`, `union_map`, `union_pw_aff`, `union_pw_multi_aff`, `union_set`, `val`, `val_list`;
- C++ standard library types `std::function` and `std::string`;
- template aliases or type tags such as `pair` and `Anonymous`.

The correctness of each wrapper depends on matching declarations and generated return-type mapping in earlier parts of the same file. The actual affine/set semantics are delegated entirely to isl and are not implemented in this chunk.

## Risks And Fragility

- Boundary incompleteness: the chunk starts inside a constructor body for `multi_pw_aff<pair<Domain2, Range2>, Range>` and ends before the body of `pw_multi_aff<pair<Domain2, Range2>, Range>::to_union_pw_multi_aff()`.
- Generated return-type drift: each method trusts that the result of an untyped `isl::*` operation is compatible with the typed wrapper used in the return statement. A single wrong template argument can compile in some cases but expose a semantically wrong domain/range type.
- Wrapped-domain complexity: methods involving `pair<Domain2, Range2>` and nested `pair<pair<...>, ...>` products have dense template signatures. These are high-risk for generator mistakes in domain reversal, preimage, product, and pullback return types.
- Anonymous range overload ambiguity: several `pw_aff<..., Anonymous>` and single-argument `pw_multi_aff<Domain>` overloads mix scalar, multi, and union return forms. Changes to declarations could produce overload ambiguities or silently select a less specific overload.
- Callback adaptation lifetime/exception behavior is inherited from the isl wrapper and `std::function`. This chunk does not show whether callbacks may throw, whether isl propagates callback failures, or how temporary typed wrapper lifetimes interact with callback storage.
- Semantic preconditions are not enforced locally. Position indexes, tuple dimensions, compatible spaces, division by zero in `scale_down`/`mod`, and matching domain/range spaces are delegated to the underlying isl methods.
- This header-only/template implementation can produce broad compile failures from a local signature mismatch because many wrappers are instantiated only when used by downstream code.

## Unresolved Cross-Chunk References

- Previous chunk: the signature and start of the constructor whose initializer/body reaches line 32711 are outside this range.
- Previous chunk: class declarations, constructors for earlier overloads, include guards, namespace openings, type aliases such as `pair`/`Anonymous`, and base typed wrapper definitions are outside this range.
- Previous chunk: the beginning of the generated `multi_pw_aff<Domain, Range>` non-wrapped specialization precedes this chunk and is needed to compare generator symmetry.
- Next chunk: `typed::pw_multi_aff<pair<Domain2, Range2>, Range>::to_union_pw_multi_aff() const` starts at line 39642 but its body and following `union_add` overloads continue after this range.
- Next chunk: later specializations for range-wrapped `pw_multi_aff<Domain, pair<Range, Range2>>` and/or subsequent generated classes likely continue the same forwarding pattern and are needed for full file-level coverage.
- External isl context: the behavior of each forwarded operation, ownership/reference counting, error propagation, and dimensional compatibility checks are defined in isl's C/C++ implementation, not in this chunk.


### chunk_0b1f68c570ea_0008 lines 39643-46354

# Chunk Research: chunk_0b1f68c570ea_0008

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`
Line range: 39643-46354

## Scope

This chunk is a generated C++ implementation slice of ISL's typed C++ wrapper layer. It defines template method bodies for `isl::typed` wrapper classes, mostly by forwarding to an untyped `isl::*` base method and wrapping the returned object in a statically typed `typed::*` result.

The chunk starts in the tail of `typed::pw_multi_aff<pair<Domain2, Range2>, Range>` `union_add` overloads, then covers:

- `typed::pw_multi_aff<Domain, pair<Range, Range2>>` and `typed::pw_multi_aff<pair<T1, T2>, pair<Range, Range2>>`.
- `typed::pw_multi_aff_list<Domain>` and `typed::pw_multi_aff_list<Domain, Range>`.
- `typed::set<>`, `typed::set<Domain>`, and `typed::set<pair<Domain, Range>>`.
- `typed::set_list<>` and `typed::set_list<Domain>`.
- `typed::space<>`, `typed::space<Domain>`, `typed::space<Domain, Range>`, `typed::space<pair<Domain, Range>>`, `typed::space<pair<Domain, Range>, Range2>`, `typed::space<Domain, pair<Range, Range2>>`, and `typed::space<pair<T1, T2>, pair<Range, Range2>>`.
- `typed::union_map<Domain, Range>`, `typed::union_map<pair<Domain, Range>, Range2>`, `typed::union_map<Domain, Domain>`, and the first part of `typed::union_map<Domain, pair<Range, Range2>>`.

The line range ends immediately after `union_map<Domain, pair<Range, Range2>>::intersect_range(const typed::union_set<pair<Range, Range2>> &)` and before the body of the next `intersect_range_wrapped_domain` overload is complete.

## APIs Defined

The visible public API surface is a large set of inline/template wrapper methods. The method families are mechanically repeated across typed shape variants:

- `pw_multi_aff` arithmetic and conversion: `add`, `sub`, `union_add`, `add_constant`, `scale`, `scale_down`, `neg`, `max`, `min`, `product`, `range_product`, `pullback`, `apply`, `as_map`, `as_multi_aff`, `as_multi_union_pw_aff`, `as_union_map`, `to_multi_pw_aff`, and `to_union_pw_multi_aff`.
- `pw_multi_aff` domain/range manipulation: `domain`, `intersect_domain`, `subtract_domain`, `bind`, `bind_domain`, `bind_domain_wrapped_domain`, `domain_reverse`, `range_factor_domain`, `range_factor_range`, `extract_pw_multi_aff`, `gist`, `gist_params`, `intersect_params`, `space`, `list`, `pw_multi_aff_list`, and `set_at`.
- `pw_multi_aff_list` list APIs: constructors from context, element, and string; `add`, `at`, `drop`, `foreach`, `foreach_scc`, and `set_at`.
- `set` APIs: constructors from `basic_set`, `point`, and string; `apply`, `as_pw_multi_aff`, `as_set`, `bind`, `coalesce`, `detect_equalities`, `drop_unused_params`, `every_set`, `extract_set`, `foreach_basic_set`, `foreach_point`, `foreach_set`, `gist`, `gist_params`, `indicator_function`, `intersect`, `intersect_params`, `lattice_tile`, `lexmax`, `lexmin`, `lexmax_pw_multi_aff`, `lexmin_pw_multi_aff`, `lower_bound`, `upper_bound`, `max_multi_pw_aff`, `min_multi_pw_aff`, `params`, `plain_multi_val_if_fixed`, `preimage`, `product`, `project_out_*`, `pw_aff_on_domain`, `pw_multi_aff_on_domain`, `set_list`, `simple_fixed_box_hull`, `space`, `subtract`, `to_union_set`, `translation`, `unbind_params`, `unbind_params_insert_domain`, `unite`, `universe`, `unwrap`, and `wrapped_reverse`.
- `set_list` list APIs: constructors, `add`, `at`, `drop`, `foreach`, `foreach_scc`, and `set_at`.
- `space` construction and typed shape APIs: tuple creation (`add_named_tuple`, `add_unnamed_tuple`, `set_domain_tuple`, `set_range_tuple`), parameter handling (`add_param`, `drop_all_params`, `params`), domain/range projections, products, reverse/curry/uncurry/wrap/flatten transforms, universe builders, identity/zero builders, and factories for `aff`, `multi_aff`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, and `multi_val`.
- `union_map` APIs: constructors from `basic_map`, `map`, and string; `apply_domain`, `apply_range`, `as_map`, `as_multi_union_pw_aff`, `as_union_pw_multi_aff`, `bind_range`, `coalesce`, `curry`, `detect_equalities`, `domain`, `domain_factor_*`, `domain_map`, `domain_product`, `domain_reverse`, `drop_unused_params`, `empty`, `eq_at`, `every_map`, `extract_map`, `foreach_map`, `gist`, `gist_domain`, `gist_params`, `intersect`, `intersect_domain`, `intersect_domain_wrapped_domain`, `intersect_params`, `intersect_range`, `lexmax`, `lexmin`, `map_list`, `params`, `preimage_domain`, `preimage_range`, `product`, `project_out_*`, `range`, `range_map`, `range_product`, `reverse`, `space`, `subtract`, `subtract_domain`, `subtract_range`, `unite`, `universe`, and `wrap`.

Most functions have the same shape:

1. Call an untyped base wrapper, such as `isl::set::intersect(set2)` or `isl::union_map::apply_range(umap2)`.
2. Store the result in `auto res`.
3. Return a corresponding typed wrapper constructed from `res`.

Constructors are similarly thin and delegate directly to the base wrapper, for example `: isl::set(ctx, str)` or `: isl::union_map(map)`.

## Control Flow

There is almost no branch-level control flow in this chunk. The wrappers are straight-line functions whose runtime behavior is controlled by the called ISL base method.

The only chunk-local callback control flow appears in list/set/union-map traversal helpers:

- `pw_multi_aff_list::foreach` and `foreach_scc` convert raw `isl::pw_multi_aff` or `isl::pw_multi_aff_list` callback arguments into typed wrappers before invoking user-provided `std::function` callbacks.
- `set::every_set`, `foreach_basic_set`, `foreach_point`, and `foreach_set` wrap raw `isl::set`, `isl::basic_set`, or `isl::point` callback arguments.
- `set_list::foreach` and `foreach_scc` wrap list elements and strongly connected component lists.
- `union_map::every_map` and `foreach_map` wrap raw `isl::map` callback arguments.

The callbacks capture by reference (`[&]`) and immediately forward into the user callback. Any early termination or traversal ordering is delegated to ISL's underlying `every_*`, `foreach_*`, and `foreach_scc` implementations.

## State And Data Effects

The chunk does not introduce independent mutable state. It relies on the value semantics and reference-counted handle behavior of the underlying ISL C++ wrappers.

Observable state effects are inherited from ISL operations:

- Transforming affine expressions, maps, sets, spaces, and union maps returns new typed wrapper objects around underlying ISL objects.
- Methods such as `coalesce`, `detect_equalities`, `gist`, `intersect`, `subtract`, `unite`, `product`, and `project_out_*` may canonicalize or transform underlying ISL objects, but the wrapper layer itself only preserves type-level domain/range information.
- Static builders such as `set::universe`, `space::unit`, and `union_map::empty` create new wrapper objects from context or space inputs.
- Callback methods do not store callbacks; they synchronously adapt and forward them to ISL traversal methods.

The important typed-state invariant is that each return type encodes the domain/range shape implied by the operation. Examples include `space<Domain, Range>::wrap()` returning `space<pair<Domain, Range>>`, `union_map<Domain, Range>::reverse()` returning `union_map<Range, Domain>`, and `pw_multi_aff<Domain, pair<Range, Range2>>::range_factor_range()` returning `pw_multi_aff<Domain, Range2>`.

## Dependencies

This chunk depends on declarations and base wrapper definitions elsewhere in `typed_cpp.h` and the included ISL C++ headers:

- Typed wrapper classes and aliases: `typed::pw_multi_aff`, `typed::multi_pw_aff`, `typed::multi_union_pw_aff`, `typed::union_pw_multi_aff`, `typed::pw_aff`, `typed::union_pw_aff`, `typed::set`, `typed::basic_set`, `typed::point`, `typed::set_list`, `typed::space`, `typed::map`, `typed::basic_map`, `typed::union_map`, `typed::union_set`, `typed::multi_aff`, `typed::multi_id`, `typed::multi_val`, `typed::id`, `typed::id_list`, `typed::aff`, list wrappers, and `typed::fixed_box`.
- Type markers and shape combinators: `Anonymous` and `pair<...>`.
- Base C++ wrappers in namespace `isl`: `isl::pw_multi_aff`, `isl::pw_multi_aff_list`, `isl::set`, `isl::set_list`, `isl::space`, `isl::union_map`, and related object wrappers passed through callbacks.
- Standard library types: `std::string` and `std::function`.
- ISL context handling through `isl::ctx`.

Because this is a generated implementation header, declarations for these exact overloads must appear earlier in the file. The chunk only supplies definitions; it does not show class definitions, conversion constructors from raw `isl::*` handles, or ownership mechanics.

## Risks And Invariants

- Return-type correctness is the main local invariant. The bodies are simple, so most defects would be generator/type-shape defects such as returning `typed::union_map<Domain, Range>` when the operation actually produces `typed::union_map<Range, Domain>`.
- Overload families must stay aligned with ISL base API semantics. For example, `gist` against a `union_set` returns a `union_*` wrapper in some cases, while `gist` against a plain `set` returns a non-union wrapper.
- Pair reshaping is dense and easy to get wrong by hand. Methods such as `curry`, `uncurry`, `wrap`, `domain_reverse`, `range_reverse`, `domain_factor_domain`, `domain_factor_range`, `range_factor_domain`, and `range_factor_range` encode nested `pair` structure in their return types.
- Callback adapters capture by reference. They are safe for synchronous ISL traversal, but would be unsafe if an underlying API stored the lambda beyond the call. The wrapper assumes ISL calls the callback during the invoked method.
- Some `set_at` overloads intentionally accept `Anonymous`-typed elements, such as `pw_multi_aff_list<Domain>::set_at(int, const typed::pw_multi_aff<Anonymous> &)`. These are likely generated to match element-position replacement semantics, but they are worth cross-checking against declarations if type mismatches are suspected.
- Constructors from `isl::ctx` and `std::string` delegate parsing to ISL. Bad strings or incompatible spaces are not validated in this layer beyond whatever the base wrapper reports.
- The implementation is header/template heavy. Any signature mismatch with declarations in earlier chunks can surface as compile errors only at instantiation sites.

## Unresolved Cross-Chunk References

- Lines before 39643 contain the start of `typed::pw_multi_aff<pair<Domain2, Range2>, Range>` method definitions. This chunk begins after earlier `sub`, `subtract_domain`, and conversion overloads for that specialization.
- The declarations for every method defined here are outside this slice, earlier in `typed_cpp.h`.
- Raw-handle constructors used by expressions like `typed::set<Domain>(res)` and `typed::union_map<Domain, Range>(res)` are not visible in this chunk.
- The base `isl::*` wrapper implementations and underlying C API calls are outside this file slice, so operation semantics are inferred from method names and typed return shapes.
- Lines after 46354 continue `typed::union_map<Domain, pair<Range, Range2>>`, starting with `intersect_range_wrapped_domain` overloads and likely completing the rest of the same `union_map` method family.
- File-level includes, namespace openings, helper aliases, include guards, and any generated footer are outside this chunk.


### chunk_bf74e143fbc2_0009 lines 46355-52544

# Chunk Research: chunk_bf74e143fbc2_0009

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`  
Line range: 46355-52544

## Scope

This chunk is a generated inline C++ wrapper slice for isl's typed C++ API. It contains template method definitions under `isl::typed` for `union_map`, `union_pw_aff`, `union_pw_aff_list`, `union_pw_multi_aff`, `union_set`, and the beginning of `union_set_list`. The source range starts inside the `typed::union_map<Domain, pair<Range, Range2>>` specialization and ends mid-definition family for `typed::union_set_list<Domain>`.

There is no independent algorithmic implementation here. Nearly every method delegates directly to the untyped base wrapper, for example `isl::union_map::range_product(...)` or `isl::union_pw_multi_aff::pullback(...)`, stores the result in `auto res`, and returns a typed wrapper constructed from `res`. Constructors forward to the matching `isl::...` base constructors. The visible API surface is therefore a compile-time type-safety layer over existing isl C++ wrapper behavior.

## API Surface

### `typed::union_map` specializations, lines 46355-48222

The chunk begins with the tail of `typed::union_map<Domain, pair<Range, Range2>>`. Visible methods cover wrapped-range intersection, lexicographic min/max, list/parameter extraction, domain and range preimages, map products, parameter projection, range extraction/factorization, range reversal, reverse, space extraction, subtraction, domain/range subtraction, uncurry, union, universe, and wrap.

Two pair-domain/range variants are then defined:

- `typed::union_map<pair<T1, T2>, pair<T1, T2>>`, including constructors from `basic_map`, `map`, and string plus map composition, conversion to map and piecewise-affine forms, `bind_range`, `curry`, `deltas`, domain/range factorization, domain/range products, equality tests, callback iteration, gist/intersection variants, preimages, project-out helpers, subtraction, uncurry, union, universe, and wrap.
- `typed::union_map<pair<T1, T2>, pair<Range, Range2>>`, with the same generated shape but with distinct pair range types. It includes typed return rewrites such as `range_factor_domain()` to `typed::union_map<pair<T1, T2>, Range>`, `range_factor_range()` to `typed::union_map<pair<T1, T2>, Range2>`, and `reverse()` to `typed::union_map<pair<Range, Range2>, pair<T1, T2>>`.

The overloaded methods accept typed `union_map`, `basic_map`, `map`, `union_set`, `basic_set`, `set`, `point`, `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, and `union_pw_multi_aff` arguments depending on the operation. Pair-specific operations such as `intersect_domain_wrapped_domain`, `intersect_range_wrapped_domain`, `domain_factor_domain`, `domain_factor_range`, `range_factor_domain`, `range_factor_range`, `curry`, and `uncurry` are the main type-transforming APIs in this band.

### `typed::union_pw_aff`, lines 48228-49484

This band defines `typed::union_pw_aff<Anonymous>`, `typed::union_pw_aff<Domain, Anonymous>`, and `typed::union_pw_aff<pair<Domain, Domain2>, Anonymous>`.

The API includes constructors from typed `aff`, typed `pw_aff`, and string parsing with `isl::ctx`; arithmetic and union arithmetic (`add`, `sub`, `union_add`); conversion to `multi_union_pw_aff`, `pw_multi_aff`, and for non-anonymous domains `union_map`; element access and replacement (`at`, `set_at`); binding by `multi_id`, `id`, or string; domain extraction; coalescing and parameter cleanup; extraction from a typed `space`; `gist`, `gist_params`, `intersect_domain`, `intersect_domain_wrapped_domain`, and `intersect_params`; list conversion; negation; pullback/preimage helpers; range product; scaling and scale-down by `multi_val`, `val`, or `long`; range tuple renaming; space extraction; and domain subtraction.

The pair-domain specialization adds `preimage_domain_wrapped_domain`, where a map from a new `Domain3` into the first component of `pair<Domain, Domain2>` rewrites the result domain to `pair<Domain3, Domain2>`.

### `typed::union_pw_aff_list`, lines 49486-49635

The list wrappers are present for `Anonymous` and `Domain, Anonymous` element types. They provide constructors from context/size, an initial element, or string; `add` overloads for union piecewise affine, affine, and piecewise affine elements; `at`; `drop`; `set_at`; `foreach`; and `foreach_scc`.

The callback methods are one of the few non-trivial control-flow sites in the chunk. They build lambdas that accept untyped `isl::union_pw_aff` or `isl::union_pw_aff_list` callback arguments, rewrap them in the matching `typed::...` type, and then invoke the caller-provided `std::function`.

### `typed::union_pw_multi_aff`, lines 49638-51542

This is the largest visible family. It defines four specialization shapes:

- `typed::union_pw_multi_aff<Domain>`, where the domain side is anonymous and the template parameter represents the range.
- `typed::union_pw_multi_aff<Domain, Range>`.
- `typed::union_pw_multi_aff<pair<Domain, Domain2>, Range>`.
- `typed::union_pw_multi_aff<Domain, pair<Range, Range2>>` and `typed::union_pw_multi_aff<pair<T1, T2>, pair<Range, Range2>>`.

Common APIs include constructors from `multi_aff`, `pw_multi_aff`, `union_pw_aff`, and strings; arithmetic (`add`, `sub`, `union_add`) with union, multi, piecewise, and union piecewise operands; composition through `apply`; conversions to `multi_union_pw_aff`, `pw_multi_aff`, and where both domain/range are typed `union_map`; `coalesce`; domain extraction; `drop_unused_params`; static `empty`; `extract_pw_multi_aff`; `gist`; domain and parameter intersections; `pullback`; `pw_multi_aff_list`; `range_product`; `space`; and `subtract_domain`.

Pair-domain specializations add wrapped-domain APIs: `intersect_domain_wrapped_domain` and `preimage_domain_wrapped_domain`, preserving the second component while replacing/filtering the first component. Pair-range specializations add `range_factor_domain` and `range_factor_range`, splitting `pair<Range, Range2>` into separate typed range views.

### `typed::union_set`, lines 51544-52444

The chunk defines `typed::union_set<>`, `typed::union_set<Domain>`, and `typed::union_set<pair<Domain, Range>>`.

The anonymous specialization exposes constructors from `basic_set`, `point`, `set`, and strings; coalescing, equality detection, parameter cleanup, static `empty`, callback iteration (`every_set`, `foreach_point`, `foreach_set`), `extract_set`, `gist`, `intersect`, `project_out_all_params`, list/space extraction, subtraction, union, and universe.

The typed-domain variants add `apply` overloads for `union_map`, `basic_map`, and `map`, `as_set`, `gist_params`, `identity`, `intersect_params`, `lexmax`, `lexmin`, `params`, `preimage` by `multi_aff`, `pw_multi_aff`, or `union_pw_multi_aff`, and typed list extraction. The pair-domain set specialization also provides `unwrap()`, returning `typed::union_map<Domain, Range>`.

### `typed::union_set_list`, lines 52447-52544

The anonymous `union_set_list<>` wrapper is complete in this range: constructors, `add` overloads for `union_set`, `basic_set`, `point`, and `set`, `drop`, `foreach`, and `foreach_scc`. The callback wrappers mirror the `union_pw_aff_list` pattern by converting `isl::union_set` and `isl::union_set_list` callback arguments into typed wrappers.

The generic `typed::union_set_list<Domain>` specialization starts at line 52512. Constructors and `add` overloads for `union_set<Domain>`, `basic_set<Domain>`, and the signature for `point<Domain>` are visible, but the `point` body and later methods continue after the chunk boundary.

## Control Flow

The direct control flow is intentionally shallow:

- Constructor wrappers only delegate through initializer lists to `isl::union_map`, `isl::union_pw_aff`, `isl::union_pw_aff_list`, `isl::union_pw_multi_aff`, `isl::union_set`, or `isl::union_set_list`.
- Normal member functions evaluate one delegated `isl::...` call and immediately construct the typed return wrapper from the result.
- Static factories such as `empty(ctx)` call the corresponding untyped static factory and rewrap the result.
- Callback APIs (`every_map`, `foreach_map`, `every_set`, `foreach_point`, `foreach_set`, list `foreach`, and list `foreach_scc`) allocate local lambdas that translate untyped callback parameters to typed wrappers before calling the user-supplied `std::function`.

There are no loops in this chunk except those executed inside the delegated isl methods. There is no branching except whatever occurs inside user callbacks or the underlying `isl::...` implementation.

## State

The typed wrappers do not introduce new mutable state in this slice. They inherit or contain the underlying isl object state through the base C++ wrapper classes and preserve it by construction. The important state tracked by the type layer is template-level structure:

- Domain and range tags such as `Domain`, `Range`, `Range2`, `T1`, `T2`, `Domain2`, and `Arg2/Arg3`.
- Pair nesting used to model wrapped domains/ranges, products, currying, uncurrying, and tuple factorization.
- Anonymous tuple positions represented by the `Anonymous` marker.
- List element types for `union_pw_aff_list` and `union_set_list`.

Runtime ownership, reference counting, null/error state, dimensional validity, and context association remain delegated to the underlying isl C++ wrappers and C library handles. This chunk assumes those base classes validate dimensions and report errors according to isl semantics.

## Dependencies

Visible dependencies include:

- The untyped isl C++ wrapper classes: `isl::union_map`, `isl::union_pw_aff`, `isl::union_pw_aff_list`, `isl::union_pw_multi_aff`, `isl::union_set`, and `isl::union_set_list`.
- Typed wrapper classes declared earlier in `typed_cpp.h`: `typed::aff`, `typed::pw_aff`, `typed::multi_aff`, `typed::multi_pw_aff`, `typed::pw_multi_aff`, `typed::union_pw_aff`, `typed::union_pw_multi_aff`, `typed::multi_union_pw_aff`, `typed::basic_map`, `typed::map`, `typed::basic_set`, `typed::set`, `typed::point`, `typed::space`, `typed::id`, `typed::id_list`, `typed::multi_id`, `typed::val`, `typed::multi_val`, and the corresponding list types.
- Standard library types `std::string` and `std::function`.
- Template utility types or markers such as `pair<...>` and `Anonymous`, declared outside this chunk.
- The underlying isl C library behavior reached through the untyped C++ wrappers. This generated header does not implement arithmetic, set/map normalization, domain/range compatibility checks, or callback traversal itself.

## Risks And Edge Cases

- The chunk starts mid-specialization. Earlier `union_map<Domain, pair<Range, Range2>>` methods and declarations are outside this range, so a per-file report must merge the previous chunk before treating that specialization as complete.
- The chunk ends mid-method family at `typed::union_set_list<Domain>::add(const typed::point<Domain> &el) const`. The body and remaining generic list APIs are in the next chunk.
- Template return types encode semantic structure. A generated mismatch such as returning `pair<Range2, Range>` instead of `pair<Range, Range2>`, or dropping a pair component during `preimage_domain_wrapped_domain`, would compile in some contexts but corrupt the typed API contract.
- Callback wrappers capture user `std::function` objects by reference. Correctness depends on delegated isl traversal invoking callbacks synchronously during the wrapper call; storing the lambda beyond the call would be unsafe, though the normal isl C++ wrapper contract is synchronous.
- The wrappers pass typed objects to untyped base methods via implicit conversion or inheritance. Any change to base-class conversion constructors or ownership semantics could affect every method in this slice.
- Since most bodies are one-line forwarding wrappers, tests that only instantiate a small subset will miss many template errors. Broad compile coverage is needed to catch signature drift in rarely used overloads.
- String constructors delegate parsing to isl. This chunk does not constrain or validate input strings beyond the underlying parser.

## Unresolved Cross-Chunk References

- Lines before 46355 contain the beginning of the `typed::union_map<Domain, pair<Range, Range2>>` method set and the declarations that these out-of-class definitions satisfy.
- Lines after 52544 contain the body of `typed::union_set_list<Domain>::add(const typed::point<Domain> &el) const` and likely the remaining generic `union_set_list<Domain>` operations.
- Class declarations, base wrapper definitions, ownership helpers, and `pair`/`Anonymous` definitions are outside this chunk but required to compile these templates.
- Underlying isl algorithmic behavior is implemented in the untyped wrappers and C library sources outside this generated header.


### chunk_28384bdbb911_0010 lines 52545-52760

# Chunk Research: chunk_28384bdbb911_0010

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`
Line range: 52545-52760

## Scope

This chunk is the final slice of the generated-style C++ typed isl wrapper header. It starts inside the body of `typed::union_set_list<Domain>::add(const typed::point<Domain> &el) const`, then defines the remaining `typed::union_set_list<Domain>` list operations, the `typed::val<Anonymous>` scalar value operations, and the `typed::val_list<Anonymous>` list operations. The range ends by closing `namespace typed`, closing `namespace isl`, and closing the `ISL_TYPED_CPP` include guard.

All visible methods are thin inline definitions over the untyped `isl::` C++ wrapper API. They preserve the typed facade by delegating to a base-class method, storing the untyped result in `auto res`, and constructing the corresponding `typed::...` wrapper around `res`.

## APIs And Data Defined

The visible `typed::union_set_list<Domain>` APIs are:

- Completion of `add(const typed::point<Domain> &el) const`, whose signature starts before the chunk and whose body calls `isl::union_set_list::add(el)`.
- `add(const typed::set<Domain> &el) const`, returning `typed::union_set_list<Domain>`.
- `at(int index) const`, returning `typed::union_set<Domain>`.
- `drop(unsigned int first, unsigned int n) const`, returning `typed::union_set_list<Domain>`.
- `foreach(const std::function<void(typed::union_set<Domain>)> &fn) const`, adapting each `isl::union_set` callback argument into `typed::union_set<Domain>`.
- `foreach_scc(...) const`, adapting both the `follows` edge predicate and SCC callback from untyped `isl::union_set`/`isl::union_set_list` values into typed wrappers.
- `set_at(int index, const typed::union_set<Anonymous> &el) const`, returning `typed::union_set_list<Domain>`.

The visible `typed::val<Anonymous>` APIs are:

- Constructors from `isl::ctx` plus `long`, and from `isl::ctx` plus `std::string`.
- Arithmetic and numeric transforms: `add`, `sub`, `max`, `min`, and `mod`, each overloaded for either another `typed::val<Anonymous>` or a `long`.
- Unary transforms: `ceil()`, `floor()`, and `neg()`.

The visible `typed::val_list<Anonymous>` APIs are:

- Constructors from `isl::ctx` plus capacity/count `int`, from a single `typed::val<Anonymous>`, and from `isl::ctx` plus `std::string`.
- `add(const typed::val<Anonymous> &el) const` and `add(long el) const`.
- `at(int index) const`, `drop(unsigned int first, unsigned int n) const`, and two `set_at` overloads accepting either `typed::val<Anonymous>` or `long`.
- `foreach(...) const` and `foreach_scc(...) const`, which wrap untyped `isl::val` and `isl::val_list` callback arguments before invoking the typed user callbacks.

No standalone data, constants, structs, namespaces, or macros are introduced inside this range, aside from the final namespace and include-guard closures.

## Control Flow

Most methods have straight-line control flow:

1. Call the matching `isl::union_set_list`, `isl::val`, or `isl::val_list` base method.
2. Store the result in `auto res`.
3. Return a typed wrapper constructed from that result.

The only callback-driven flow appears in `foreach` and `foreach_scc`:

- `union_set_list<Domain>::foreach` builds a lambda that receives an `isl::union_set`, converts it to `typed::union_set<Domain>`, and calls the user-provided `fn`.
- `union_set_list<Domain>::foreach_scc` builds one lambda for the boolean `follows` relation and one for the SCC visitor. The underlying `isl::union_set_list::foreach_scc` controls traversal and SCC grouping.
- `val_list<Anonymous>::foreach` and `foreach_scc` repeat the same adapter pattern for `isl::val` and `isl::val_list`.

There is no explicit branching, looping, exception handling, or error recovery in this chunk. Any iteration, index validation, parsing, allocation, and isl error handling happen inside the delegated base-class methods.

## State And Data Effects

The wrapper methods are declared `const` where they operate on existing wrapper objects. The chunk itself only creates short-lived locals (`res` and adapter lambdas). It does not mutate visible fields directly.

Semantic state is owned by the underlying isl objects inherited from `isl::union_set_list`, `isl::val`, and `isl::val_list`. These methods likely follow the isl C++ wrapper model: operations allocate or reference-count isl-managed objects and return new wrapper values rather than editing this typed wrapper in place. Constructors initialize the base object directly through member initializer lists.

Callback methods pass typed wrapper temporaries to user callbacks. Because the lambdas capture by reference, callback lifetime must remain bounded by the synchronous `isl::*::foreach*` calls; this chunk assumes the underlying API does not retain those lambdas after the call returns.

## Dependencies

- Earlier declarations in the same header define `struct Anonymous`, the `typed::union_set_list<Domain>`, `typed::val<Anonymous>`, and `typed::val_list<Anonymous>` class templates/specializations, their private constructors from `isl::*` objects, and the friend relationships that make these wrapper constructions legal.
- The implementations depend directly on `isl::union_set_list`, `isl::union_set`, `isl::val`, `isl::val_list`, and `isl::ctx` from the external isl C++ API.
- Typed element dependencies include `typed::union_set<Domain>`, `typed::basic_set<Domain>`, `typed::point<Domain>`, `typed::set<Domain>`, and `typed::union_set<Anonymous>` for union-set list operations.
- Standard library dependencies visible in signatures are `std::function` and `std::string`.
- The final `#endif /* ISL_TYPED_CPP */` depends on the include guard opened near the top of this header.

## Risks And Invariants

- Type preservation is the main invariant: every base API result must be wrapped back into the same logical typed facade, for example `typed::union_set_list<Domain>` after list edits and `typed::val<Anonymous>` after scalar arithmetic.
- The chunk starts mid-method. The visible opening brace at line 52545 belongs to the `typed::union_set_list<Domain>::add(const typed::point<Domain> &el) const` signature immediately before the requested range, so local analysis must not treat it as an anonymous block.
- `union_set_list<Domain>::set_at` accepts `typed::union_set<Anonymous>` rather than `typed::union_set<Domain>`. That weakens compile-time domain coupling for replacement elements in this visible API and should be reconciled with the declaration/generator logic in earlier chunks before assuming it is intentional.
- Index and range methods (`at`, `drop`, `set_at`) perform no local validation. Out-of-range behavior and error reporting are inherited entirely from the underlying isl wrappers.
- The callback adapters copy/wrap isl values into typed temporaries. If callers rely on reference identity, mutation through aliases, or callback retention, the behavior is governed by the underlying isl wrapper semantics, not by extra logic here.
- `foreach_scc` correctness depends on the user-provided `follows` predicate being deterministic and compatible with the underlying SCC traversal expectations. This chunk does not protect against side effects or inconsistent predicates.
- As a generated-style header tail, namespace and include-guard closure placement is an invariant. Adding code after line 52760 would be outside `namespace isl::typed` and outside `ISL_TYPED_CPP`.

## Unresolved Cross-Chunk References

- Lines immediately before this range contain the template header and function signature for `union_set_list<Domain>::add(const typed::point<Domain> &el) const`; this chunk only contains its body.
- Earlier chunks contain the declarations for all methods implemented here, including deleted alternatives such as `get_at`, numeric accessors on `val<Anonymous>`, and the non-templated `union_set_list<>` specialization.
- Earlier chunks define the private `typed` constructors from raw `isl::*` wrapper objects and the friend declarations that allow the result-wrapping pattern used throughout this range.
- Earlier chunks define the broader typed wrappers that consume `typed::val<Anonymous>` and `typed::val_list<Anonymous>`, such as affine, multi-value, and space APIs.
- The implementation details of `isl::union_set_list::foreach_scc`, `isl::val::mod`, parsing constructors from `std::string`, and all allocation/error semantics are outside this typed wrapper chunk in the external isl C++ implementation.

