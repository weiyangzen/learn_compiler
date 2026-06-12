# Research: sources/rust-bindgen/bindgen-tests/tests/stylo.hpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_31befe766cde_0001: lines 1-9165
- chunk_a15538a72cee_0002: lines 9166-19844
- chunk_17cb2379642c_0003: lines 19845-29775
- chunk_b43ef3f60fef_0004: lines 29776-39898
- chunk_a4535d75fdc6_0005: lines 39899-49647
- chunk_37dcc4a0c8f5_0006: lines 49648-58965
- chunk_40c0f21b12ba_0007: lines 58966-69197
- chunk_c47b3b8ffcf8_0008: lines 69198-80802
- chunk_2b60c61056e3_0009: lines 80803-91133
- chunk_6d3f8a152d13_0010: lines 91134-100889
- chunk_a3dccc32d775_0011: lines 100890-110511
- chunk_99a141ff8212_0012: lines 110512-119872
- chunk_6fc09c11d492_0013: lines 119873-129707
- chunk_0ff8bb21b227_0014: lines 129708-142412
- chunk_b9c6027b850c_0015: lines 142413-153672
- chunk_c16ac5c87ace_0016: lines 153673-164169
- chunk_2e78d1a8ec47_0017: lines 164170-173060
- chunk_19fa8cba4c03_0018: lines 173061-177914

## Synthesized Findings

### chunk_31befe766cde_0001 lines 1-9165

# Chunk Research: chunk_31befe766cde_0001

Source: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 1-9165

## Scope

This chunk is the opening segment of a very large preprocessed `stylo.cpp` translation unit used by the bindgen test suite. It is dominated by expanded compiler, libc, libstdc++, and Mozilla/Servo header material rather than handwritten application logic. The meaningful project-facing surface in this range establishes primitive typedefs, Mozilla type-trait utilities, typed-enum bit helpers, early Servo binding types, allocation policy hooks, reference-count typedefs, and the beginning of XPCOM `nsresult` constants.

## APIs and Types

- Lines 1-29 establish the preprocessed source context for `stylo.cpp`, `mozilla-config.h`, `mozilla/Char16.h`, and `mozilla/ServoBindings.h`. `char16ptr_t` is defined as `const char16_t*`, with static assertions that `char16_t` is 16-bit, unsigned, and compatible with UTF-16 literals.
- Lines 30-121 expand `stdint.h` and define fixed-width, least-width, fast-width, pointer-width, and max-width integer typedefs such as `uint8_t`, `uint32_t`, `uintptr_t`, and `uintmax_t`.
- Lines 123-1737 expand early Mozilla template support from `ServoTypes.h`, `TypedEnumBits.h`, `TypeTraits.h`, and `IntegerTypeTraits.h`.
  - `mozilla::IntegralConstant`, `TrueType`, `FalseType`, and many type-trait templates mirror a subset of standard type traits.
  - Trait APIs include `IsVoid`, `IsIntegral`, `IsFloatingPoint`, `IsArray`, `IsFunction`, `IsPointer`, `IsEnum`, `IsClass`, `IsArithmetic`, `IsScalar`, `IsPod`, `IsEmpty`, `IsSigned`, `IsUnsigned`, `IsDefaultConstructible`, `IsBaseOf`, `IsConvertible`, `RemoveConst`, `RemoveVolatile`, `RemoveCV`, `RemoveReference`, `AddPointer`, `MakeSigned`, `MakeUnsigned`, and `Decay`.
  - `IntegerTypeTraits.h` supplies helpers such as `UnsignedStdintTypeForSize`, sign-bit positioning, and `MinValue`/`MaxValue`-style integer boundaries.
  - `TypedEnumBits.h` defines `mozilla::CastableTypedEnumResult<E>` and generic typed-enum bitwise/comparison helpers.
- Lines 1744-1794 define the first Servo binding-facing types in `mozilla`:
  - Forward declaration `ServoNodeData`.
  - `ServoUnsafeCell<T>` storing raw `T value`.
  - `ServoCell<T>` wrapping `ServoUnsafeCell<T>` with `Get()` and `Set(T)` accessors.
  - `LazyComputeBehavior` with `Allow` and `Assert`.
  - `TraversalRootBehavior` with `Normal` and `UnstyledChildrenOnly`.
  - `UpdateAnimationsTasks : uint8_t` with bit flags for `CSSAnimations`, `CSSTransitions`, `EffectProperties`, and `CascadeResults`, plus inline typed-enum operators for `|`, `&`, `^`, `~`, and compound assignments.
- Lines 1795-2614 enter `ServoBindingTypes.h`, `RefPtr.h`, `AlreadyAddRefed.h`, `Assertions.h`, and `nsTraceRefcnt.h`, but much of the visible material is expanded system `stdio.h`/`libio.h` declarations and C I/O APIs.
- Lines 2614-7644 expand `nscore.h` and `mozilla/mozalloc.h`.
  - Standard C++ exception, `new`, and `type_traits` declarations are pulled in.
  - `mozilla::fallible_t` and external `mozilla::fallible` are declared.
  - `mozalloc_abort(const char*)` is declared as weak, default-visible, and noreturn.
  - C allocation hooks are declared: `moz_xmalloc`, `moz_xcalloc`, `moz_xrealloc`, `moz_xstrdup`, `moz_malloc_usable_size`, `moz_malloc_size_of`, `moz_xstrndup`, `moz_xposix_memalign`, `moz_posix_memalign`, `moz_xmemalign`, and `moz_xvalloc`.
  - Global `operator new`/`new[]` route infallible allocations through `moz_xmalloc`; nothrow and `mozilla::fallible_t` allocations route to `malloc`; delete operators route to `free`.
  - `InfallibleAllocPolicy` provides `maybe_pod_malloc`, `maybe_pod_calloc`, `maybe_pod_realloc`, `pod_malloc`, `pod_calloc`, `pod_realloc`, `free_`, `reportAllocOverflow`, and `checkSimulatedOOM`.
- Lines 7654-7658 define refcount storage types: `MozRefCountType` as `uintptr_t` and `MozExternalRefCountType` as `uint32_t`.
- Lines 7661-8589 define `enum class nsresult : uint32_t` and expand `ErrorList.h` into the enum body. This covers broad error/status families including general XPCOM errors, stream errors, graphics printer errors, event statuses, network/binding statuses, plugin statuses, table layout/parser/RDF/uconv/file/DOM/image/editor/XPC errors, and layout/style-facing statuses near the end of the enum.
- Lines 8589-9165 begin a second `ErrorList.h` expansion as `const nsresult` aliases mapping names like `NS_OK`, `NS_ERROR_FAILURE`, `NS_BINDING_ABORTED`, and many DOM/XPC constants to `nsresult::<name>`. This alias list is still open at the chunk boundary.

## Control Flow

- Most control flow in this chunk is compile-time template selection, not runtime branching.
- `ServoCell<T>::Get()` returns the stored value by value, and `Set(T)` writes directly to `value.value`. There is no synchronization or ownership management visible in this chunk.
- Typed-enum operators convert enum values to an unsigned integer type selected from enum size, perform the bitwise operation, and wrap the result in `CastableTypedEnumResult<E>` so callers can safely cast back to the enum type.
- `mozilla::tl` templates perform compile-time recursion for `Min`, `Max`, `FloorLog2`, `CeilingLog2`, `RoundUpPow2`, `NBitMask`, `MulOverflowMask`, and boolean `And`.
- `InfallibleAllocPolicy::pod_malloc` and `pod_realloc` check for multiplication overflow using `mozilla::tl::MulOverflowMask<sizeof(T)>::value`; overflow calls `reportAllocOverflow()`, which calls `mozalloc_abort("alloc overflow")`. Non-overflow allocations delegate to the `moz_x*` allocation hooks.
- Global C++ allocation overloads alter normal allocation control flow for the whole translation unit: throwing `new` uses Mozilla infallible allocation, while nothrow/fallible forms use raw `malloc`.

## State and Data

- The chunk introduces static and constexpr compile-time state through template `value` members in type traits and integer helpers.
- `ServoUnsafeCell<T>` owns one mutable `T value`; `ServoCell<T>` owns one `ServoUnsafeCell<T>`. These are value containers with no visible atomicity, borrow tracking, or Rust-style runtime checks in this C++ projection.
- `CastableTypedEnumResult<E>` stores a single `const E mValue` and provides explicit conversions, boolean negation, and interoperability with enum bit operators.
- `UpdateAnimationsTasks` represents bitmask state in a `uint8_t` enum class.
- `nsresult` stores status/error identity in 32-bit values. Many constants are encoded with a severity bit, module number, and code number using repeated `((uint32_t)(severity) << 31) | ((uint32_t)(module + 0x45) << 16) | code` expressions.
- The second `ErrorList.h` expansion creates global `const nsresult` alias constants, but the declaration is incomplete inside this chunk.

## Dependencies

- Toolchain/system dependencies visible in line markers include Clang 3.9.1 builtins, GCC 6.3.1 libstdc++ headers, glibc headers (`stdint.h`, `stddef.h`, `wchar.h`, `stdio.h`, `stdlib.h`, `string.h`, `limits.h`), and Linux limit headers.
- Mozilla dependencies visible in this chunk include `mozilla-config.h`, `mozilla/Char16.h`, `mozilla/ServoBindings.h`, `mozilla/ServoTypes.h`, `mozilla/TypedEnumBits.h`, `mozilla/Attributes.h`, `mozilla/Compiler.h`, `mozilla/IntegerTypeTraits.h`, `mozilla/TypeTraits.h`, `mozilla/ServoBindingTypes.h`, `mozilla/RefPtr.h`, `mozilla/AlreadyAddRefed.h`, `mozilla/Assertions.h`, `mozilla/Likely.h`, `mozilla/MacroArgs.h`, `mozilla/StaticAnalysisFunctions.h`, `nsTraceRefcnt.h`, `nscore.h`, `mozilla/mozalloc.h`, `mozilla/fallible.h`, `mozilla/mozalloc_abort.h`, `mozilla/TemplateLib.h`, `mozilla/RefCountType.h`, `nsError.h`, and `ErrorList.h`.
- `InfallibleAllocPolicy` depends on `mozilla::tl::MulOverflowMask`, the weak `moz_x*` allocation functions, `free`, and `mozalloc_abort`.
- The Servo-facing enum bit operations depend on `mozilla::detail::UnsignedIntegerTypeForEnum`, which depends on integer-size mapping from `IntegerTypeTraits.h`.

## Risks

- Because this is preprocessed output, line-marker context is essential. A consumer that treats it as a normal authored header may misattribute declarations to `stylo.hpp` instead of the original headers listed in `#` markers.
- The global `operator new`/`delete` overloads are high-impact ABI behavior. Any bindgen or parser misread can change how allocation APIs appear in generated bindings.
- `ServoCell<T>` and `ServoUnsafeCell<T>` expose plain value storage. Their names imply Rust interior-mutability concepts, but no thread-safety or aliasing enforcement is visible in this C++ surface.
- `UpdateAnimationsTasks` relies on generated typed-enum bit operators. Missing or incorrectly modeled `CastableTypedEnumResult` conversions could cause bindgen to lose valid flag-combination expressions.
- `InfallibleAllocPolicy::pod_malloc`/`pod_realloc` use compile-time overflow masks keyed by `sizeof(T)`. Incorrect template evaluation would affect allocation-size overflow behavior.
- The `nsresult` enum and global aliases contain hundreds of constants with repeated names and many macro-expanded numeric expressions. There is risk of duplicate-name handling, enum-class scoping confusion, or loss of alias relationships in downstream generated bindings.
- The chunk ends mid-declaration in a global `const nsresult` list. Any chunk-local parser that expects complete declarations will see an unterminated declaration at line 9165.

## Unresolved Cross-Chunk References

- The `const nsresult` alias block that begins after line 8589 continues past line 9165. The next chunk is required to determine where this declaration terminates and what additional aliases are included.
- `ServoBindingTypes.h`, `RefPtr.h`, and `AlreadyAddRefed.h` are entered but their core project-specific APIs are not yet visible here; later chunks should cover the actual reference pointer and already-addrefed semantics.
- `nsTraceRefcnt.h` is included, but only its include-chain consequences are visible in this range. Any trace/refcount APIs it contributes may appear later.
- `nsError.h` processing is not complete because the second `ErrorList.h` alias expansion is open at the boundary.
- `mozilla/ServoBindings.h` itself resumes after the included binding/type headers outside this chunk; all actual Servo binding function declarations are expected in later chunks.


### chunk_a15538a72cee_0002 lines 9166-19844

# Chunk Research: chunk_a15538a72cee_0002

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 9166-19844

## Scope

This chunk is a middle slice of the preprocessed Stylo C++ test header used by rust-bindgen. It starts inside the `nsresult` error-code alias list generated from Mozilla `ErrorList.h`, completes the visible `nsError.h` helper section, and then expands a large dependency chain from Mozilla support headers, glibc headers, pthread/signal/time declarations, and libstdc++ 6.3.1 headers.

The chunk is not a standalone translation unit. It begins after declarations opened in an earlier chunk and ends inside libstdc++ `bits/stl_function.h`, in the middle of the `std::binary_negate` class. Its purpose in the full file is to expose the C++/system type surface that bindgen must parse before later Stylo-specific declarations.

Major visible source-line regions are:

- Mozilla `ErrorList.h` and `nsError.h`: `nsresult` aliases, failure/severity/module/code helpers, and `NS_ErrorAccordingToNSPR`.
- Mozilla `nscore.h`, `nsTraceRefcnt.h`, and `mozilla/Assertions.h`: refcount typedefs, stack/statistics hooks, crash-reason state, assertion and crash reporting declarations.
- System C/POSIX headers: `stdlib.h`, `signal.h`, `siginfo.h`, `sigcontext.h`, `ucontext.h`, `sched.h`, `time.h`, and `pthread.h`.
- Mozilla ownership and utility templates: `mozilla::Move`, `mozilla::Forward`, `already_AddRefed`, `RefPtr`, `Pair`, `UniquePtr`, `MakeAndAddRef`, `MakeUnique`, `nsTArray` forward declarations, and alignment helpers.
- libstdc++ iterator/string/ios support: iterator traits and adapters, pointer traits, stream/string forward declarations, wide-character imports, position types, allocator support, ostream insertion helpers, and function-object templates.

## APIs And Data Defined

- The opening section continues the `nsresult` enumeration-style alias API, mapping names such as XPCOM, CSP, SRI, CMS, DOM, content, image, XBL, XPath, XSLT, plugin, storage, schema, editor, range, URI-loader, modules, and layout error constants to `nsresult::...` values. The enum body and earlier aliases are outside this chunk.
- `NS_FAILED_impl(nsresult)` returns the high severity bit of an `nsresult` as a `uint32_t`; `NS_ERROR_GET_CODE`, `NS_ERROR_GET_MODULE`, and `NS_ERROR_GET_SEVERITY` decode the low 16-bit code, module id, and high severity bit. Static assertions require `nsresult` to be unsigned and 32 bits.
- `NS_ErrorAccordingToNSPR()` is declared as an external function that converts the current NSPR error state into an `nsresult`; its implementation is outside this preprocessed header.
- `nsrefcnt` is typedefed from `MozRefCountType`. `nsTraceRefcnt` declares static lifecycle/diagnostic APIs: `Shutdown`, `DumpStatistics`, `ResetStatistics`, `WalkTheStack`, and `SetActivityIsLegal`.
- `NS_MeanAndStdDev` is declared as an `extern "C"` statistics helper taking sums and output pointers.
- `gMozCrashReason` is declared as a weak exported `const char*`, and `AnnotateMozCrashReason` assigns that global pointer. `MOZ_ReportAssertionFailure` and `MOZ_ReportCrash` are static cold noinline helpers that print to `stderr`, call `nsTraceRefcnt::WalkTheStack`, and flush. Weak exported noreturn declarations for `MOZ_CrashOOL` and `MOZ_CrashPrintf` are visible.
- `mozilla::detail::AssertionConditionType<T>` validates assertion operands at compile time using `RemoveReference`, `IsArray`, `IsFunction`, and `IsFloatingPoint`.
- `mozilla::Move`, `mozilla::Forward`, and `mozilla::Swap` provide Mozilla-local move/forward/swap primitives. They depend on type traits defined before this chunk.
- `already_AddRefed<T>` is a move-only transfer wrapper around a raw `T*`. Its `take()` method returns the raw pointer and nulls internal state; `downcast<U>()` transfers ownership after a `static_cast`; copy operations are deleted.
- `mozilla::RefPtrTraits<U>` expects `U` to provide `AddRef()` and `Release()`. `RefPtr<T>` is a reference-counting smart pointer with copy/move construction, assignment from raw pointers and `already_AddRefed`, `forget()`, `getter_AddRefs`, comparisons with other `RefPtr`s/raw pointers/null, dereference/member access, cycle-collection hooks, and `do_AddRef`.
- `mozilla::MakeAndAddRef<T>(Args&&...)` constructs `T`, wraps it in `RefPtr`, and returns an `already_AddRefed<T>`.
- `mozilla::Pair<A, B>` uses `detail::PairHelper` with empty-base optimization variants selected by `IsEmpty` and `IsBaseOf`; it exposes `first()`, `second()`, move/copy assignment, `swap`, and `MakePair`.
- `mozilla::UniquePtr<T, D>` and `mozilla::UniquePtr<T[], D>` implement move-only unique ownership with custom deleters, `release`, `reset`, `swap`, pointer/null comparisons, `DefaultDelete`, and `MakeUnique`. The single-object form allows convertible moves; the array form deletes unsafe pointer conversions and known-bound `MakeUnique`.
- `nsTArray`, `FallibleTArray`, `AutoTArray`, and `InfallibleTArray` are only forward-declared/aliased in this chunk.
- `mozilla::AlignmentFinder`, `AlignedElem<1|2|4|8|16>`, and `AlignedStorage2<T>` expose alignment and uninitialized-storage helpers.
- POSIX/glibc declarations include signal structures and constants, `sigaction`, `sigcontext`, `ucontext_t`, scheduler CPU-set helpers, time APIs, pthread types, mutex/rwlock/condition/spin/barrier/key APIs, and libstdc++ weak `__gthread_*` wrappers over pthread functions.
- libstdc++ declarations include iterator category tags, `std::iterator`, `iterator_traits`, `distance`, `advance`, `next`, `prev`, `reverse_iterator`, insert iterators, `__gnu_cxx::__normal_iterator`, `move_iterator`, string/stream forward declarations and typedefs, wide-character imports, `std::fpos`, allocator/new-allocator support, ostream insertion helpers, and arithmetic/comparison/logical/bitwise functors from `std::plus` through the start of `std::binary_negate`.

## Control Flow

Most of the chunk is declarations and inline/template helper bodies. Runtime control flow appears only inside small inline functions and template methods:

- `NS_FAILED_impl` and the `NS_ERROR_GET_*` helpers perform bit extraction from `nsresult`.
- Assertion and crash helpers print formatted diagnostics, ask `nsTraceRefcnt` to walk the stack, and flush `stderr`; the real crash path is deferred to weak out-of-line functions declared here.
- `RefPtr` centralizes ownership transitions in `assign_with_AddRef` and `assign_assuming_AddRef`: addref the incoming pointer when needed, swap assignment state, then release the previous pointer. Destructors release non-null pointers.
- `already_AddRefed::take`, `RefPtr::forget`, and `UniquePtr::release` are transfer points that null internal storage after exposing a raw pointer.
- `UniquePtr::reset` stores the new pointer first and then invokes the deleter on the old pointer if non-null. Destructors call `reset(nullptr)`.
- `PairHelper` variants route storage through either member fields or private base classes, but expose uniform `first`, `second`, and `swap` behavior.
- Iterator helpers dispatch by iterator category: `distance` calls a linear loop for input iterators or subtraction for random-access iterators; `advance` increments/decrements or does `+=` based on category.
- POSIX and pthread functions are declarations only, while `__gthread_*` inline wrappers call weak pthread symbols when threading is active and otherwise return default/no-op results.
- Standard functors simply forward to built-in operators such as `+`, `-`, `==`, `&&`, `|`, and `~`; transparent `void` specializations forward operands with `std::forward`.

## State And Data Effects

- The chunk introduces one visible mutable global handle, `gMozCrashReason`, through a weak external declaration. `AnnotateMozCrashReason` writes the pointer value directly.
- `RefPtr<T>` stores one raw pointer, mutates it on assignment/forget/swap, and changes referent reference counts by calling `T::AddRef()` and `T::Release()` through traits.
- `already_AddRefed<T>` stores one raw pointer and deliberately represents a transient ownership handoff; after `take()` or `downcast()` its internal pointer is null.
- `UniquePtr<T, D>` stores a pointer and deleter in a `Pair`. It owns deletion of the pointed-to object or array when reset/destructed unless ownership has been released.
- `RefPtrGetterAddRefs` exposes a mutable `T**`/`void**` view into `RefPtr` storage after clearing the old value; callers are expected to pass it to out-parameter APIs that return an already-addrefed pointer.
- `AlignedStorage2<T>` provides raw byte storage and casts to `T*`, but does not construct or destroy `T`.
- POSIX structs (`siginfo_t`, `sigaction`, `ucontext_t`, `pthread_*` types, `timespec`, `tm`, `timex`) define ABI state layouts used by external system calls; this chunk does not mutate those states itself.
- libstdc++ iterator and allocator helpers carry lightweight pointer, iterator, offset, state, or allocator objects and mutate them through normal iterator arithmetic, assignment, insertion, construction, and destruction operations.

## Dependencies

- Earlier chunks must define the start of the `nsresult` type/enum, all preceding error aliases, core integer aliases, `MozRefCountType`, `FILE`, `uint8_t`, `uint16_t`, `uint32_t`, and Mozilla type traits such as `RemoveReference`, `RemoveCV`, `RemoveExtent`, `IsArray`, `IsFunction`, `IsFloatingPoint`, `IsLvalueReference`, `IsEmpty`, `IsBaseOf`, `IsPointer`, `IsReference`, `IsConvertible`, `IsSame`, `IntegralConstant`, `Conditional`, and `EnableIf`.
- `nsTraceRefcnt` methods, `NS_ErrorAccordingToNSPR`, `NS_MeanAndStdDev`, `MOZ_CrashOOL`, and `MOZ_CrashPrintf` are only declared here; their implementations are external to this chunk.
- `RefPtr<T>` depends on referent classes exposing `AddRef()` and `Release()`, plus external `nsCOMPtr_helper`, `mozilla::OwningNonNull`, `mozilla::StaticRefPtr`, and cycle-collection APIs for some declared constructors/assignments/traversal hooks.
- System declarations depend on glibc and Linux ABI headers for types such as `__pid_t`, `__uid_t`, `__sigset_t`, `pthread_t`, `pthread_attr_t`, `clockid_t`, `timer_t`, and locale/time/scheduler structures.
- libstdc++ declarations depend on C++ standard-library machinery from earlier includes, including `std::forward`, `std::move`, `std::addressof`, `std::enable_if`, `std::conditional`, type traits, exception helpers, and stream/string forward declarations.
- The full bindgen test depends on clang/GCC preprocessor line markers and attributes such as `weak`, `visibility`, `cold`, `noreturn`, `noinline`, `format`, `nonnull`, `aligned`, and `deprecated` being parsed consistently.

## Risks And Invariants

- This chunk is generated/preprocessed C++ and should not be hand-edited casually. Small changes to declarations can affect bindgen output, even when no application code changes.
- The requested range is syntactically incomplete at both ends: it starts in an open `nsresult` alias list and ends inside `std::binary_negate`. Parsers or research merge steps must combine neighboring chunks before making whole-file conclusions.
- `nsresult` helpers assume a 32-bit unsigned representation with the high bit as severity, low 16 bits as code, and middle bits as module. Any change to `nsresult` width or signedness breaks these helpers.
- `RefPtr` correctness depends on reference-count discipline. Assigning raw pointers that are not compatible with `AddRef`/`Release`, double-taking `already_AddRefed`, or using `StartAssignment` without honoring the already-addrefed out-param convention can leak or prematurely release objects.
- `RefPtr` const handling deliberately casts away const in `ConstRemovingRefPtrTraits<const U>` so that refcount methods can be called. Bindings must preserve that API shape without assuming referent immutability.
- `UniquePtr` deleter and pointer-type selection depend on SFINAE/type-trait behavior. Misparsing deleted overloads, custom `D::pointer`, or reference deleters can produce unsound bindings.
- `Pair` uses private inheritance for empty-base optimization. Layout-sensitive consumers must account for EBO and not assume both elements are direct data members.
- POSIX/glibc structs are ABI-sensitive. Regenerating this preprocessed test on a different distro, compiler, libc, architecture, or header version can change layouts and declarations.
- Weak pthread and crash-symbol declarations may legally be null or supplied by external linkage. Static analysis should not treat them as ordinary required definitions.
- libstdc++ headers expose many implementation-reserved names (`__*`, `_M_*`, `_Tp`, `_Iterator`) that are intentionally part of the preprocessed parse surface but not stable public application APIs.

## Unresolved Cross-Chunk References

- The enum/type context for the initial `nsresult` aliases is before line 9166; the alias list itself closes near the beginning of this chunk, but the full error namespace and earlier constants are outside the range.
- The implementation and downstream uses of `NS_ErrorAccordingToNSPR`, `nsTraceRefcnt`, crash reporting, and cycle collection are outside this chunk.
- Mozilla type traits used throughout `Assertions.h`, `Move.h`, `Pair.h`, and `UniquePtr.h` are referenced but mostly defined in earlier chunks.
- The rest of `nsTArray.h` after the visible forward declarations continues beyond this range through standard library includes and later Mozilla array implementation details.
- The chunk ends before completing `std::binary_negate`, `std::not2`, the rest of `bits/stl_function.h`, and any subsequent headers pulled in by `string`, `ios`, or the original Stylo test.
- Later Stylo-specific binding declarations that consume these support types are not visible here, so this chunk alone cannot determine final bindgen expectations for style structs, Servo binding types, or generated Rust layout tests.


### chunk_17cb2379642c_0003 lines 19845-29775

# Chunk Research: chunk_17cb2379642c_0003

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 19845-29775

## Scope

This chunk is preprocessed C++ standard-library material embedded in `stylo.hpp`. It spans the tail of `bits/stl_function.h`, old binders, `initializer_list`, range access helpers, allocator traits, nearly all visible declaration and implementation material for C++11 `basic_string`, locale classes and facets, `system_error`, `ios_base`, `streambuf`, stream buffer iterators, and the beginning of numeric locale extraction implementation.

## APIs and Types

- Function adaptors in `std`: `binary_negate`, `not2`, `pointer_to_unary_function`, `pointer_to_binary_function`, `ptr_fun`, `_Identity`, `_Select1st`, `_Select2nd`, member-function adaptors `mem_fun_t`, `const_mem_fun_t`, `mem_fun_ref_t`, `const_mem_fun_ref_t`, `mem_fun1_t`, `const_mem_fun1_t`, `mem_fun1_ref_t`, `const_mem_fun1_ref_t`, and factory overloads `mem_fun`/`mem_fun_ref`.
- Deprecated `std::binder1st`, `std::binder2nd`, `bind1st`, and `bind2nd` from `backward/binders.h`.
- `std::initializer_list` plus `std::begin`/`std::end` overloads for initializer lists, containers, arrays, valarrays, and `rbegin`/`rend`/`c*`/`cr*` range helpers.
- `std::allocator_traits` and `__gnu_cxx::__alloc_traits`, including rebind support, propagation traits, `allocate`, `deallocate`, `construct`, `destroy`, `max_size`, allocator copy/move/swap helpers, and copy-insertability checks.
- `std::__cxx11::basic_string<_CharT, _Traits, _Alloc>` with typedefs, local-buffer storage, allocator hider, constructors, assignment, iterators, capacity APIs, element access, append/assign/insert/erase/replace, copy, swap, data access, search, substring, and compare APIs.
- Free `basic_string` APIs: `operator+`, relational operators, `swap`, stream insertion/extraction declarations, `getline`, `stoi`/`stol`/`stoul`/`stoll`/`stoull`, `stof`/`stod`/`stold`, `to_string`, wide-string equivalents, `hash<string>`/`hash<wstring>`/`hash<u16string>`/`hash<u32string>`, and string literal `operator""s`.
- Hashing primitives: `_Hash_bytes`, `_Fnv_hash_bytes`, `std::hash` primary/enum/pointer/scalar specializations, `_Hash_impl`, `_Fnv_hash_impl`, floating hash specializations, and `__is_fast_hash`.
- Locale infrastructure: `std::locale`, nested `facet`, `id`, and `_Impl`, `has_facet`, `use_facet`, `collate`, `collate_byname`, and locale comparison by collating `basic_string` ranges.
- Error APIs: POSIX-backed `std::errc`, standard exception classes from `stdexcept`, `error_category`, `error_code`, `error_condition`, `system_error`, `io_errc`, `iostream_category`, and `ios_base::failure`.
- I/O state APIs: `ios_base` format/open/state/seek enums, bitwise enum operators, state constants, callbacks, extensible `iword`/`pword`, locale access, width/precision/flags APIs, and manipulators such as `boolalpha`, `hex`, `fixed`, `hexfloat`, and `defaultfloat`.
- Stream buffering APIs: `basic_streambuf`, `xsgetn`, `xsputn`, `__copy_streambufs_eof`, `__copy_streambufs`, `istreambuf_iterator`, `ostreambuf_iterator`, optimized copy/move/find helpers for char stream buffer iterators.
- Locale facet APIs: C and wide-character classification imports, `ctype_base`, `__ctype_abstract_base`, generic `ctype`, specializations for `char` and `wchar_t`, `ctype_byname`, `__num_base`, `numpunct`, `numpunct_byname`, `num_get`, `num_put`, character classification wrappers using `use_facet`, `__numpunct_cache`, `__use_cache`, `__verify_grouping`, and partial numeric extraction implementations.

## Control Flow

- Function-adaptor classes store callable or member-function pointers and dispatch through `operator()`. Binder classes partially apply the first or second argument and forward to stored binary operations.
- `allocator_traits` uses SFINAE/detected-type helpers to select allocator-provided members when available and fall back to placement new, direct destructor calls, calculated `max_size`, and allocator copy selection otherwise.
- `basic_string` centers control flow on `_M_data`, `_M_length`, `_M_capacity`, `_M_set_length`, `_M_is_local`, `_M_create`, `_M_dispose`, and `_M_destroy`. Public methods perform bounds/length checks and funnel mutations into `_M_construct`, `_M_assign`, `_M_mutate`, `_M_erase`, `_M_replace_aux`, `_M_replace`, and `_M_append`.
- `basic_string` constructors initialize the local buffer first, then either copy into the small-string buffer or allocate through `_M_create`; move construction/assignment steals heap storage when allocator rules permit and otherwise copies.
- `basic_string::swap` has separate branches for local/local, local/heap, heap/local, and heap/heap storage and updates length/capacity after pointer/buffer exchange.
- String searching is implemented with direct loops over `_M_data()` and `traits_type::find`/`compare`; replacement handles self-overlap by checking `_M_disjunct` and by choosing between move/copy paths.
- Stream extraction into `basic_string` creates sentries, reads from `rdbuf()` via `sgetc`/`snextc`, appends buffered characters, and sets `eofbit`, `failbit`, or `badbit` based on EOF, no extraction, and exceptions.
- Locale objects reference shared `_Impl` instances. Facets and locale implementations are manually reference-counted with atomic add/exchange helpers. `has_facet` and `use_facet` index the locale facet table by facet id and use `dynamic_cast`.
- `collate` delegates public comparison/transform/hash to virtual `do_*` methods. The default template implementation builds temporary strings, walks null-separated segments, resizes transform buffers as needed, and hashes by rotating/accumulating characters.
- `error_code`/`error_condition` comparisons delegate category equivalence and category pointer ordering. `system_error` builds runtime-error messages from error code/category strings.
- `ios_base` stores formatting flags, stream state, callbacks, per-stream word arrays, and locale. Manipulators mutate these flags through `setf` and `unsetf`.
- `basic_streambuf` public `s*`/`pub*` methods use get/put pointer windows first and call virtual fallback hooks (`underflow`, `uflow`, `overflow`, `xsgetn`, `xsputn`, `seek*`, `sync`) when the buffer is empty/full or operation-specific behavior is needed.
- `istreambuf_iterator` lazily caches one character in `_M_c`; EOF detection can null out `_M_sbuf`. `ostreambuf_iterator` records write failure once `sputc`/`sputn` returns EOF or a short write.
- Numeric extraction uses `__numpunct_cache` and `ctype` widened atom tables. `_M_extract_float` recognizes optional sign, leading zeros, decimal points, exponents, grouping separators, and verifies grouping. `_M_extract_int` selects base from `ios_base::basefield`, handles sign and `0`/`0x` prefixes, accumulates in an unsigned type with overflow checks, verifies grouping, and updates `iostate`.
- The range ends inside `num_get::do_get(bool&)`; only the non-`boolalpha` branch and the start of the `boolalpha` setup are visible.

## State and Data

- `basic_string` state includes `_M_dataplus._M_p`, `_M_string_length`, a union of `_M_local_buf` and `_M_allocated_capacity`, and allocator state inherited by `_Alloc_hider`.
- `allocator_traits` state is purely type-level/static; allocator propagation decisions depend on allocator trait typedefs and boolean constants.
- `locale` owns `_M_impl`; `locale::_Impl` owns facet arrays, cache arrays, locale names, refcounts, and category/facet id tables. `locale::facet` owns a refcount and static C-locale state.
- `collate` stores `_M_c_locale_collate`; `ctype<char>` stores C locale, delete flag, conversion tables, classification table, and mutable narrow/widen caches; `ctype<wchar_t>` stores C locale, conversion masks, and narrow/widen caches.
- `error_code` and `error_condition` store integer values plus category pointers. `system_error` stores an `error_code` in addition to inherited message state.
- `ios_base` stores precision, width, flags, exception and streambuf states, callback list, extensible word storage, and current locale.
- `basic_streambuf` stores get-area pointers (`_M_in_beg`, `_M_in_cur`, `_M_in_end`), put-area pointers (`_M_out_beg`, `_M_out_cur`, `_M_out_end`), and buffer locale.
- `__numpunct_cache` stores grouping bytes, true/false names, decimal/thousands separators, widened atom tables for parsing/formatting, and allocation ownership flag.
- Numeric extraction local state tracks EOF, sign, found mantissa/zero/decimal/exponent, separator positions, grouping bytes, overflow/failure, selected base, and accumulated result.

## Dependencies

- This chunk depends heavily on earlier standard-library declarations in previous chunks: `unary_function`, `binary_function`, iterator categories, `reverse_iterator`, `iterator_traits`, type traits (`is_same`, `enable_if`, `is_empty`, `underlying_type`, `is_constructible`, etc.), `pointer_traits`, `allocator`, `char_traits`, `basic_istream`, `basic_ostream`, `basic_ios`, stream typedefs, exception base classes, and C locale typedefs.
- It imports or exposes C/POSIX APIs and constants from `stdio.h`, `errno.h`, `wchar.h`, `wctype.h`, and platform errno values.
- Memory and exception behavior relies on `std::forward`, `std::move`, placement new, `__throw_*` helpers, `__cxxabiv1::__forced_unwind`, `__builtin_*` intrinsics, and libstdc++ atomic helpers in `__gnu_cxx`.
- Locale and numeric parsing depend on `numpunct`, `ctype`, `use_facet`, `__verify_grouping`, `__numeric_traits`, and stream flags from `ios_base`.
- Later chunks are needed for the remainder of `locale_facets.tcc`, complete `num_get`/`num_put` behavior, `basic_ios`, and any Mozilla/Stylo-specific declarations after the included standard headers.

## Risks and Bindgen Relevance

- The chunk contains extensive templates, partial specializations, inline namespaces, ABI tags, visibility attributes, deleted functions, defaulted functions, deprecated attributes, constexpr/noexcept, and GCC builtins. These are common stressors for C++ parsing and bindgen filtering.
- `basic_string`, locale facets, and stream classes expose many private/protected fields and virtual methods; layout-sensitive binding generation must account for unions, inherited allocator state, reference-counted internals, and platform-specific typedef sizes.
- Many APIs are declarations or templates that are not intended to be bound directly for FFI. Emitting bindings for libstdc++ internals can cause large, unstable, implementation-specific output.
- Several functions manipulate raw pointers and allocate manually; exception paths clean up state explicitly. Any generated representation that treats these as plain PODs would be unsafe.
- Platform-specific errno values, ctype masks, locale internals, and libstdc++ ABI tags make this chunk non-portable across standard-library versions and targets.
- The source is preprocessed, so line markers point to libstdc++ and system headers rather than original project-authored declarations. Research consumers should distinguish these standard-library artifacts from actual `stylo.hpp` domain APIs.

## Unresolved Cross-Chunk References

- The chunk begins mid-definition after a previous chunk's `binary_negate` context; earlier declarations for `unary_function`, `binary_function`, predicate adaptors, iterator primitives, stream forward declarations, and many type traits are outside this range.
- `basic_string` declarations begin here but depend on constructors, helpers, traits, stream types, and exception utilities declared earlier. Some free function declarations are visible before their `.tcc` definitions, while other overloads/specializations are only declared here and defined elsewhere.
- `locale_facets.h` declarations for `numpunct` and `num_get` are partially truncated in the viewed output but occur within this chunk; their surrounding definitions may continue beyond the summarized visible segments and should be reconciled in adjacent chunk reports.
- The final visible code stops inside `num_get::do_get(bool&)` after initializing `boolalpha` parsing state (`__testf`, `__testt`, `__donef`, `__donet`). The loop comparing input to localized true/false names, final state updates, and subsequent numeric extraction overloads continue in the next chunk.
- Later `basic_ios` and iostream class definitions are included after this point; this chunk only reaches `basic_ios.h` indirectly before expanding locale facets.


### chunk_b43ef3f60fef_0004 lines 29776-39898

# Chunk Research: chunk_b43ef3f60fef_0004

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 29776-39898

## Scope

This chunk is a middle slice of the preprocessed Stylo C++ test header used by rust-bindgen. It starts inside libstdc++ `num_get<_CharT, _InIter>::do_get(..., bool&)` boolalpha parsing, continues through numeric extraction/formatting helpers, `basic_ios`, `basic_ostream`, `basic_istream`, stream iterators, Mozilla utility headers pulled in by `nsTArray.h`, libm/cmath declarations and overloads, STL utility/algorithm helper declarations and heap/temp-buffer internals, and then most of libstdc++ `numeric_limits`. It ends inside `std::__detail::_Power_of_2` from `bits/uniform_int_dist.h`.

Most content is preprocessed system/library code rather than Stylo-specific declarations, but it becomes part of the bindgen parse surface because `stylo.hpp` includes Mozilla array/span/math infrastructure and the C++ standard library.

## APIs And Data Defined

- Libstdc++ locale and numeric I/O templates are visible at the start: `num_get::do_get` overloads for `float`, `double`, `long double`, and `void*&`; `num_put` helpers `_M_pad`, `_M_group_int`, `_M_insert_int`, `_M_group_float`, `_M_insert_float`; `num_put::do_put` overloads for `bool`, floating values, and `const void*`; `__pad::_S_pad`; and `std::__add_grouping`.
- `basic_ios<_CharT, _Traits>` is declared and partly defined, including state queries and mutators (`rdstate`, `clear`, `setstate`, `exceptions`, `good`, `eof`, `fail`, `bad`), stream association (`tie`, `rdbuf`), formatting (`copyfmt`, `fill`, `imbue`, `narrow`, `widen`), move/swap helpers, and locale facet caching.
- `basic_ostream<_CharT, _Traits>` is declared and implemented with formatted `operator<<` overloads, unformatted output (`put`, `write`, `flush`, `tellp`, `seekp`), sentry logic, character/string insertion helpers, and explicit instantiation declarations for `ostream`/`wostream`.
- `basic_istream<_CharT, _Traits>` and `basic_iostream<_CharT, _Traits>` are declared and implemented with formatted extraction, unformatted input (`get`, `getline`, `ignore`, `peek`, `read`, `readsome`, `putback`, `unget`, `sync`, `tellg`, `seekg`), sentry logic, `ws`, character/string extraction helpers, `_M_gcount`, and explicit instantiation declarations for `istream`/`wistream`.
- `std::istream_iterator` and `std::ostream_iterator` expose stream-backed input/output iterator adapters.
- Mozilla APIs introduced by `nsTArray.h` dependencies include `mozilla::ArrayIterator<Element, ArrayType>`, `BinarySearchIf`, `BinarySearch`, `detail::BinarySearchDefaultComparator`, `MallocSizeOf`, `MozMallocSizeOf`, `ReverseIterator`, `detail::IteratorRange`, `Reversed`, `Array<T, Length>` including the zero-length specialization, `BitwiseCast`, bounds-checking machinery, `AssertedCast`, and `ReleaseAssertedCast`.
- Mozilla math helpers include `EuclidGCD`, `EuclidLCM`, `DeprecatedAbs`, `Abs`, count-leading/trailing-zero and population-count wrappers, `CeilingLog2`, `FloorLog2`, `RoundUpPow2`, `RotateLeft`, `RotateRight`, `IsPowerOfTwo`, and integral `Clamp`.
- C/libstdc++ math APIs are declared or wrapped: C `math.h` declarations for double/float/long double variants, plus `std::` overloads and templates for common functions such as `abs`, `acos`, `asin`, `atan`, `cos`, `sin`, `tan`, `exp`, `log`, `pow`, `sqrt`, `fabs`, classification helpers, rounding functions, `fma`, `nextafter`, `remainder`, and related integer-promotion templates.
- Standard utility/algorithm surface includes `std::rel_ops`, tuple/pair support (`tuple_size`, `tuple_element`, `get`, `integer_sequence`, `index_sequence`), `exchange`, many algorithm forward declarations, heap algorithms (`push_heap`, `pop_heap`, `make_heap`, `sort_heap`, `is_heap`, `is_heap_until`), object construction/destruction helpers, temporary-buffer allocation helpers, and `_Temporary_buffer`.
- `std::numeric_limits` is defined for the primary template, cv-qualified forwarding forms, and specializations visible in this chunk: `bool`, character types, signed/unsigned integer types through `long long`, and floating types `float`, `double`, `long double`. The chunk also defines `float_round_style`, `float_denorm_style`, and `__numeric_limits_base`.

## Control Flow

- The opening boolalpha parser compares input characters against locale-specific true/false names, advances until one candidate fails or completes, then writes `__v` and `__err` according to match, ambiguity, and EOF state.
- Numeric extraction for floating types delegates token collection to `_M_extract_float`, conversion to `std::__convert_to_v`, and adds `eofbit` if the iterator reaches the end. Pointer extraction temporarily forces hexadecimal basefield, calls `_M_extract_int`, restores flags, and casts the integer to `void*`.
- Numeric insertion flows through `_M_insert_int` or `_M_insert_float`: gather locale punctuation facets, format into stack buffers via `__int_to_char` or `std::__convert_from_v`, optionally add grouping, signs, base prefixes, decimal-point widening, padding, clear width, and write via `std::__write`.
- Stream sentries mediate formatted/unformatted I/O. Output sentry flushes a tied stream and checks state before operations; input sentry flushes ties and optionally skips whitespace. Most stream operations catch exceptions, translate failures to `badbit`/`failbit`/`eofbit`, preserve forced unwinding, and then call `setstate`.
- `basic_istream` unformatted operations use streambuf primitives (`sgetc`, `snextc`, `sbumpc`, `sgetn`, `sputbackc`, `sungetc`, `pubseekoff`, `pubseekpos`) and maintain `_M_gcount`. `ignore` has special handling for `streamsize` max to avoid count overflow.
- Mozilla `BinarySearchIf` runs an iterative binary search over `[aBegin, aEnd)`, calling a comparator that returns negative/zero/positive and reporting either the match index or insertion point.
- Mozilla iterator adapters are thin index/current-pointer state machines. `ArrayIterator` dereferences via `ArrayType::ElementAt`; `ReverseIterator` dereferences the preceding iterator and reverses comparison/increment direction.
- Mozilla math helpers are mostly straight-line wrappers, but `EuclidGCD` loops by repeated subtraction, `Clamp` branches against min/max, log helpers dispatch by `sizeof(T)`, and rotate helpers combine shifts under unsigned-type assertions.
- STL heap routines implement the usual sift-up/sift-down control flow over random-access iterators, moving values through holes and comparing via libstdc++ iterator comparator adapters. Temporary-buffer helpers repeatedly halve allocation size on failure and use cleanup paths on construction exceptions.
- The range ends after `_Power_of_2` computes `((x - 1) & x) == 0`; the enclosing random distribution API that uses it is outside this chunk.

## State And Data Effects

- Stream state is the dominant mutable state: `ios_base::_M_streambuf_state`, `_M_exception`, width/precision/flags, locale caches (`_M_ctype`, `_M_num_put`, `_M_num_get`), tied streams, fill character cache, streambuf pointers, and input `_M_gcount`.
- Locale-dependent caches and facets influence parsing/formatting without being owned by this chunk. Numeric code reads `numpunct` atoms, decimal points, thousands separators, grouping rules, bool names, and `ctype` widen/narrow/space classification.
- Streambuf-backed operations read from or write to external buffers through virtual streambuf APIs and can indirectly flush tied streams or sync buffers.
- Mozilla container/iterator helpers store only lightweight pointer/index/current-iterator state, but depend on the lifetime and bounds of the underlying arrays/ranges.
- `Array<T, Length>` owns fixed inline storage. Its zero-length specialization deliberately crashes on indexing through preprocessed `MOZ_CRASH`/abort code.
- Cast helpers do not mutate external state unless a release assertion fails, in which case they annotate a crash reason and abort.
- Math and `numeric_limits` content is mostly compile-time constants, inline wrappers, or external function declarations; runtime side effects are limited to libm calls and floating-point environment behavior outside this header's control.
- Temporary-buffer helpers allocate and deallocate raw memory with `::operator new(..., std::nothrow)` and `::operator delete(..., std::nothrow)`, construct objects with placement new, and destroy them on cleanup.

## Dependencies

- This chunk depends heavily on libstdc++ 6.3.1 headers: `bits/locale_facets.tcc`, `bits/basic_ios.h`, `bits/basic_ios.tcc`, `ostream`, `bits/ostream.tcc`, `istream`, `bits/istream.tcc`, `bits/stream_iterator.h`, `cmath`, `utility`, `bits/stl_relops.h`, `bits/algorithmfwd.h`, `bits/stl_heap.h`, `bits/stl_construct.h`, `bits/stl_tempbuf.h`, `limits`, and the start of `bits/uniform_int_dist.h`.
- It also depends on glibc/clang system headers: `math.h`, `bits/mathcalls.h`, `bits/mathdef.h`, `stddef.h`, and GCC/Clang builtins such as `__builtin_clz`, `__builtin_ctz`, `__builtin_popcount`, `__builtin_huge_val*`, `__builtin_nan*`, and libstdc++ internal traits/promoters.
- Mozilla dependencies include type-trait and assertion machinery visible from earlier chunks: `RemoveReference`, `DeclVal`, `Forward`, `EnableIf`, `FalseType`, `TrueType`, `IsUnsigned`, `IsSigned`, `IsIntegral`, `AnnotateMozCrashReason`, and assertion-condition helpers.
- `ArrayIterator` requires `ArrayType` to provide `index_type` and `ElementAt`. `BinarySearch` requires random-access `operator[]` and a monotonic comparator contract. `Reversed` requires `rbegin`/`rend` on the input range.
- Stream code relies on declarations and definitions from earlier chunks for `ios_base`, `locale`, `ctype`, `num_get`, `num_put`, streambuf types, iterator tags, character traits, exception helpers, and allocator/iterator traits.

## Risks And Invariants

- The chunk is not a standalone translation unit. It starts inside `num_get::do_get(bool&)` and ends inside `std::__detail`, so syntax and semantic interpretation require adjacent chunks.
- Many preprocessed `do { } while (0);` statements are erased assertion macros. They hide original source assertions, so risk assessment must infer intended preconditions from surrounding code rather than from readable macro names.
- `__builtin_clz`/`ctz` wrappers are undefined for zero; the public Mozilla wrappers show empty preprocessed assertions before calling them. Callers must preserve the nonzero invariant even though the assertion text is lost here.
- `EuclidGCD` uses repeated subtraction and assumes positive, nonzero inputs. Zero or very large skewed values can hang or perform poorly; the original assertions are erased in this preprocessed view.
- `RotateLeft` and `RotateRight` assume unsigned values and a valid nonzero shift strictly smaller than the bit width. The erased assertions are important because shifting by the width is undefined.
- `Abs` for signed integer minimum values relies on unsigned two's-complement-style conversion to avoid signed overflow; consumers must expect unsigned return types for integral inputs.
- Stream methods have strong exception-state invariants: forced unwinding must be rethrown, ordinary exceptions generally set `badbit`/`failbit`, and `exceptions()` can cause `setstate`/`clear` to throw. Bindgen may see these as large template surfaces even if tests only care about downstream Mozilla types.
- `ArrayIterator::operator==` compares only indexes, not array identity. That is intentional for matching begin/end from the same array, but comparing iterators from different arrays can give misleading equality.
- `Array<T, 0>::operator[]` aborts and does not return despite having a reference return type. Bindgen or static analysis should not treat it as a normal accessor.
- `BitwiseCast` uses a union-based type pun in this old Mozilla snapshot; modern strict-aliasing expectations may differ, but this preprocessed test fixture preserves the historical implementation.
- `ReleaseAssertedCast` depends on `detail::IsInBounds<From, To>`; non-integral conversions are not visibly handled by the `BoundsChecker` specialization in this chunk.
- `numeric_limits` constants are platform/compiler-specific. The visible values encode x86_64/GCC/libstdc++ assumptions such as 64-bit `long`, 64-bit `long double` precision with x87-style exponent range, signedness of `char`/`wchar_t`, and IEC559 floating support.

## Unresolved Cross-Chunk References

- Lines before 29776 contain the beginning of `num_get::do_get(bool&)`, prior numeric extraction helpers, the definitions of `num_get`, `num_put`, `__numpunct_cache`, locale types, stream iterator types, and many libstdc++ internals used here.
- Lines after 39898 contain the remainder of `_Power_of_2`, the full `uniform_int_distribution` declaration/implementation, and any later `nsTArray`/Stylo-relevant declarations.
- Mozilla trait/assertion primitives such as `RemoveReference`, `EnableIf`, `IsUnsigned`, `IsIntegral`, `DeclVal`, `AnnotateMozCrashReason`, and assertion macros are referenced but defined in other chunks.
- `nsTArray.h` itself is only partially visible through its included dependencies in this chunk. The main `nsTArray` class, its storage header, allocator policies, `ElementAt`, and memory reporting methods are outside this range.
- The original, unpreprocessed Mozilla headers would be needed to recover assertion messages and macro names that appear here only as empty loops or expanded crash/abort expressions.
- Bindgen behavior for these declarations depends on command-line allowlists/blocklists and C++ parsing configuration outside this chunk; this report only covers the source surface visible in the requested line range.


### chunk_a4535d75fdc6_0005 lines 39899-49647

# Chunk Research: chunk_a4535d75fdc6_0005

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 39899-49647

## Scope

This chunk is a preprocessed header slice. It starts mid-include with the end of the prior chunk's namespace/template context, then covers large portions of GCC 6.3.1 standard-library headers and Mozilla/SpiderMonkey support headers pulled into `stylo.hpp`. It ends mid-`<atomic>` at the declaration of `std::atomic_flag_test_and_set`.

Major source regions visible in this chunk:

- GCC `<random>` internals: `std::uniform_int_distribution`.
- GCC `<algorithm>` internals and public algorithm templates.
- GCC `<array>`: `std::array`, tuple integration, and `get`.
- Mozilla `Span.h`: `mozilla::Span`, iterators, byte views, and `MakeSpan` helpers.
- Mozilla `EnumeratedArray.h`, `LinkedList.h`, `ArrayUtils.h`, `PodOperations.h`, `DebugOnly.h`, `EndianUtils.h`, `OperatorNewExtensions.h`, `Variant.h`, and `Result.h`.
- SpiderMonkey public type declarations from `js/Result.h`, `js/TypeDecls.h`, `js/TraceKind.h`, and `jspubtd.h`.
- Start of GCC `<atomic>` and `bits/atomic_base.h`.

## APIs and Types

### Standard-library APIs

- `std::uniform_int_distribution<_IntType>` with nested `param_type`, `result_type`, constructors, `reset`, `a`, `b`, `param`, `min`, `max`, `operator()`, `__generate`, equality, and a private `_M_param`.
- `<algorithm>` helper and public templates, including search/find helpers, partitioning, remove/copy/unique/reverse/rotate/random-shuffle/shuffle/sort/stable-sort/partial-sort/nth-element/binary-search/merge/set-operation/heap/min-max/permutation/is-permutation algorithms. Many functions are preprocessed libstdc++ internals prefixed with `__`.
- `std::array<_Tp, _Nm>` and `std::__array_traits`, with fixed-size storage, element access, iterators, `fill`, `swap`, relational operators, `get`, and tuple protocol specializations (`tuple_size`, `tuple_element`, tuple-like marker).
- `<atomic>` base APIs: `std::memory_order`, `std::atomic_flag`, `std::__atomic_base<_ITp>`, `std::__atomic_base<_PTp*>`, `std::atomic<bool>`, generic `std::atomic<_Tp>`, pointer specialization `std::atomic<_Tp*>`, integral specializations, fixed-width typedefs, and the first atomic flag free functions.

### Mozilla utility APIs

- `mozilla::narrow_cast<T>(U&&)` performs a forwarding `static_cast`.
- `mozilla::dynamic_extent` is `MaxValue<size_t>::value`, used by `Span`.
- `mozilla::Span<ElementType, Extent>` models a non-owning contiguous view with:
  - Type aliases for element, pointer, reference, iterator, const iterator, reverse iterator, and extent.
  - Constructors from null, pointer/length, pointer pair, C arrays, `std::array`, `mozilla::Array`, `mozilla::UniquePtr`, generic containers with `data()`/`size()`, and compatible `Span`s.
  - Slicing APIs: compile-time and runtime `First`, `Last`, `Subspan`, plus `From`, `To`, and `FromTo`.
  - Size/data APIs: `Length`, `size`, `LengthBytes`, `size_bytes`, `IsEmpty`, `empty`, `Elements`, `data`.
  - Bounds-checked indexing via release assertions in `operator[]`, `at`, and `operator()`.
  - Iterator creation through `begin/end/cbegin/cend/rbegin/rend`.
- `mozilla::span_details::span_iterator` is a random-access iterator that stores a `Span*` plus index and asserts bounds and same-span ordering/difference operations.
- `mozilla::AsBytes` and `mozilla::AsWritableBytes` reinterpret a `Span<T>` as byte spans with compile-time byte extents when possible.
- `mozilla::MakeSpan` overloads build spans from pointer/length, pointer pair, C arrays, `mozilla::Array`, generic containers, smart-pointer-like objects, and zero-terminated char/char16 strings.
- `mozilla::EnumeratedArray<IndexType, SizeAsEnumValue, ValueType>` wraps `mozilla::Array<ValueType, kSize>` and indexes by enum-like values.
- `mozilla::LinkedListElement<T>`, `mozilla::LinkedList<T>`, and `mozilla::AutoCleanLinkedList<T>` provide intrusive circular doubly linked list storage with a sentinel node. `RefPtr<T>` elements get AddRef/Release hooks through `LinkedListElementTraits`.
- `mozilla::PointerRangeSize`, `ArrayLength`, `ArrayEnd`, and `IsInRange` provide array and pointer-range helpers.
- POD helpers include `PodZero`, `PodArrayZero`, `PodAssign`, `PodCopy`, `PodMove`, `PodEqual`, and array overloads.
- `mozilla::DebugOnly<T>` compiles to no-op storage/operations in this preprocessed configuration.
- Endian helpers define `detail::Swapper`, `detail::EndianUtils`, `detail::Endian`, `detail::EndianReadWrite`, and public `LittleEndian`, `BigEndian`, `NetworkEndian`, and `NativeEndian`.
- `mozilla::NotNullTag` and placement `operator new(size_t, mozilla::NotNullTag, void*)` support non-null placement construction.
- `mozilla::Variant<Ts...>` stores one of several distinct types in aligned raw storage with a generated tag type. It exposes construction, copy/move, assignment, destruction, `is<T>`, equality, `as<T>`, `extract<T>`, `match`, and `AsVariant`.
- `mozilla::Result<V, E>` and `mozilla::GenericErrorResult<E>` provide an ok/error result abstraction with storage selected by `SelectResultImpl`: variant storage, null-is-ok reference storage, low-bit pointer tagging, or packed variant.

### SpiderMonkey APIs

- JS forward declarations: `JSContext`, `JSFunction`, `JSObject`, `JSScript`, `JSString`, `JSAddonId`, `jsid`, `JS::Value`, handle/root templates, and many public structs/classes from `jspubtd.h`.
- Handle/root aliases: `HandleFunction`, `HandleId`, `HandleObject`, `HandleScript`, `HandleString`, `HandleSymbol`, `HandleValue`, corresponding `MutableHandle`, `Rooted`, and `PersistentRooted` aliases.
- `JS::Result<V = Ok, E = Error&>` aliases `mozilla::Result`, with `JS::Error` and `JS::OOM`.
- `JS::TraceKind`, `JS::RootKind`, mapping templates (`MapTypeToTraceKind`, `MapTraceKindToRootKind`, `MapTypeToRootKind`), and two `DispatchTraceKindTyped` overloads.
- Public enums and callbacks: `JSVersion`, `JSType`, `JSProtoKey`, `JSInitCallback`, `JSTraceDataOp`, `OffThreadCompileCallback`, `HeapState`, `StackKind`.
- Heap state helpers: `CurrentThreadHeapState` declaration and inline predicates for busy/tracing/collecting states.
- Rooting structures: `JS::AutoGCRooter`, `JS::RootingContext`, `RootedListHeads`, and stack-limit/root-list state.

## Control Flow

- `uniform_int_distribution::operator()` chooses among three paths based on the random generator range relative to requested range:
  - Generator range larger than target: rejection sampling with a scaling factor.
  - Generator range smaller than target: recursive composition of multiple generator draws.
  - Equal ranges: direct subtraction of generator minimum.
- Algorithm templates dispatch on iterator category and comparator/predicate wrappers. Notable patterns include:
  - Linear search for input iterators and unrolled search for random-access iterators.
  - Binary partition point using `distance`, halving, and `advance`.
  - Sort paths built from introsort, insertion sort, heap selection, merge buffers, and stable merge logic.
  - Public algorithms generally validate concepts in erased assertion placeholders, then forward to internal `std::__...` implementations.
- `Span` construction funnels into `storage_type`, which stores a pointer plus an extent object. Runtime slicing validates boundaries with release assertions, then returns new spans pointing into the original storage.
- `span_iterator` operations validate non-null span, in-range index transitions, and same-span comparisons. Increment/decrement/arithmetic mutate the stored index.
- `LinkedListElement` insert/remove manipulates neighboring `mNext`/`mPrev` pointers and invokes `Traits::enterList/exitList`. Moving a list element rewires the neighboring nodes to point at the new object and resets the moved-from element to a self-loop.
- `LinkedList` operations delegate to the sentinel's unsafe insertion helpers. `popFirst`/`popLast` detach the element if present; `clear` repeatedly pops until empty.
- POD operations are mostly direct `memset`, `memcpy`, `memmove`, or loops. `PodCopy` uses per-element assignment below 128 elements and `memcpy` otherwise; volatile copy always loops.
- Endian operations use compile-time source/destination endian template parameters. Matching endian paths return or copy unchanged; mismatching paths use `Swapper<T>::swap` or per-element byte-copy unions.
- `VariantImplementation` recursively dispatches by active tag/type for construction, destruction, equality, and matcher invocation. `Variant` assignment destroys the current value and placement-news a replacement object.
- `Result` delegates storage and unwrap operations to the selected implementation. `map` and `andThen` branch on `isOk()`, forwarding ok values to callbacks and error values through result construction.
- `DispatchTraceKindTyped` uses `switch (traceKind)` to invoke either a templated functor call by static type or a functor call with a typed pointer. Invalid trace kinds crash through the preprocessed `MOZ_CRASH` path.
- Atomic operations directly wrap GCC `__atomic_*` builtins with default `memory_order_seq_cst`, including arithmetic, bitwise fetch operations, compare-exchange, flag test/set, and clear.

## State and Invariants

- `uniform_int_distribution` stores only `_M_param`, whose `param_type` owns `_M_a` and `_M_b`.
- `std::array` owns an inline aggregate array through `__array_traits`.
- `Span` owns no elements. It stores only `data_` and an extent. Its invariants require null only with zero length, non-null for nonzero length, and fixed extents to match runtime lengths.
- `span_iterator` state is `(span_, index_)`; arithmetic and ordering are valid only inside the same span.
- `EnumeratedArray` owns `mArray`; enum values are cast to `size_t` without runtime bounds checks.
- `LinkedListElement` state is `(mNext, mPrev, mIsSentinel)`. A self-loop means "not in list" for non-sentinel elements and "empty list" for sentinel. The destructor removes non-sentinel elements still linked.
- `LinkedList` owns one sentinel element. `AutoCleanLinkedList` owns deletion responsibility for popped elements during destruction.
- `Variant` stores `rawData` plus a tag; only the active type's lifetime is valid.
- `Result` storage depends on template traits; pointer/reference specializations may use null or low-bit tagging instead of a full `Variant`.
- `RootingContext` includes per-root-kind root list heads, an auto-rooter stack, compartment/zone pointers, and native stack limits.
- `std::__atomic_base` owns an aligned scalar or pointer field and has deleted copy/assignment. The generic `std::atomic<_Tp>` requires trivially copyable, nonzero-sized `_Tp`.

## Dependencies

- The standard library portions depend on libstdc++ internals: iterator traits/categories, type traits, numeric limits, `std::common_type`, `std::make_unsigned`, comparator/predicate wrappers in `__gnu_cxx::__ops`, heap/sort internals, `std::reverse_iterator`, and GCC `__atomic_*` builtins.
- Mozilla templates depend heavily on prior chunks for `mozilla::Forward`, `Move`, `Array`, `UniquePtr`, `RefPtr`, `EnableIf`, `Conditional`, `RemoveCV`, `RemoveConst`, `RemoveReference`, `AddPointer`, `IsConvertible`, `IsConst`, `IsSame`, `IsBaseOf`, `IsVoid`, `IsEmpty`, `IsDefaultConstructible`, `AlignmentFinder`, `tl::Max`, `ReleaseAssertedCast`, `MallocSizeOf`, and assertion/crash helpers such as `AnnotateMozCrashReason`.
- C library dependencies include `memset`, `memcpy`, `memmove`, `memcmp`, `strlen`, integer typedefs, `uintptr_t`, `ptrdiff_t`, and `size_t`.
- SpiderMonkey declarations depend on root/handle template definitions outside this chunk for actual behavior. Many classes are forward declarations only.
- Atomics depend on GCC/libstdc++ memory-order definitions and compiler builtins; this chunk begins inside `mozilla/Atomics.h` includes but does not yet show Mozilla's atomic wrapper definitions.

## Risks and Bindgen-Relevant Notes

- This chunk is dominated by template-heavy standard-library code. Bindgen tests may need to ignore or normalize many libstdc++ implementation details that are environment-specific to GCC 6.3.1 paths and preprocessor output.
- Numerous `do { } while (0);` placeholders are stripped assertions/debug checks from the preprocessed source. They signal original validation points but do not expose useful C ABI behavior.
- `Span`, `Variant`, `Result`, and standard algorithms are mostly C++ templates. Their declarations may affect name lookup and type layout when instantiated, but most are not directly bindgen-friendly as FFI APIs.
- `Span` exposes raw pointer and size layout indirectly through private `storage_type`; exact layout can vary by fixed versus dynamic extent because `storage_type` inherits from `extent_type<Extent>`.
- `LinkedListElement` performs intrusive pointer rewiring and has destructor side effects. Moving linked elements changes neighboring nodes and can alter reference counts for `RefPtr<T>` specializations.
- `Variant` and `Result` use placement new, manual destruction, aligned raw storage, and possible pointer tagging. These are high-risk for automatic layout assumptions unless instantiated types and selected packing strategy are known.
- Endian utilities rely on type sizes of exactly 2, 4, or 8 for `Swapper<T>` specializations. Other sizes have only a forward declaration in this chunk.
- `DispatchTraceKindTyped` has hard crash behavior for invalid enum values; enum value stability matters for callers dispatching on GC trace kinds.
- Atomic code includes volatile and non-volatile overloads, deleted copy operations, strict memory-order expectations, and compiler builtins. The chunk ends before the free-function atomic API set is complete.

## Unresolved Cross-Chunk References

- The first lines close prior template/namespace context before entering `uniform_int_distribution`; the owning include/state from the previous chunk is not visible here.
- Several Mozilla foundational templates and macros used by `Span`, `Variant`, `Result`, and linked lists are defined earlier: type traits, move/forward helpers, assertion/crash machinery, `Array`, smart pointers, and `MallocSizeOf`.
- `nsTArray.h`, `nsCycleCollectionNoteChild.h`, and `nsCycleCollectionTraversalCallback.h` are only entered by line markers here; their substantive declarations likely continue outside this chunk.
- `JS::Handle`, `MutableHandle`, `Rooted`, and `PersistentRooted` are forward-declared or aliased, but their definitions are not in this chunk.
- `JS::AutoGCRooter` constructors, `trace`, `traceAll`, `traceAllWrappers`, `RootingContext` constructor, `traceStackRoots`, and `checkNoGCRooters` are declared but not defined here.
- `JS::CurrentThreadHeapState`, `js::CurrentThreadCanAccessRuntime`, `GetContextCompartment`, and `GetContextZone` are declarations only.
- `mozilla/Atomics.h` has line markers before the libstdc++ `<atomic>` include, but Mozilla-specific atomic wrapper types are not visible before this chunk ends.
- The chunk ends in the middle of the `<atomic>` free-function declarations at `std::atomic_flag_test_and_set`; the remainder of `<atomic>` continues in the next chunk.


### chunk_37dcc4a0c8f5_0006 lines 49648-58965

# Chunk Research: chunk_37dcc4a0c8f5_0006

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`  
Line range: 49648-58965

## Scope

This chunk is a preprocessed header slice. It starts in the tail of libstdc++ atomic free-function wrappers, then includes substantial Mozilla/SpiderMonkey utility headers and libstdc++ `tuple`/`functional` internals, and ends at the first line marker for `mozilla/ServoArcTypeList.h`. The main user-visible APIs in this range are Mozilla atomics, JS allocation and GC helper types, XPCOM reference-counting/cycle-collection helpers, character/string traits, `std::tuple`, `std::bind`/`std::function`, `nsTArray`, and `nsStyleAutoArray`.

## APIs And Types

- Lines 49648-49980 continue standard atomic helper APIs for `atomic_flag`, `atomic<T>`, `__atomic_base<T>`, and `atomic<T*>`: lock-free checks, initialization, load/store/exchange, weak/strong compare-exchange, fetch add/sub/and/or/xor, and pointer arithmetic overloads. These are forwarding wrappers over member functions using either explicit `memory_order` arguments or default `memory_order_seq_cst`.
- Lines 49982-50347 define Mozilla `Atomic` support. `mozilla::detail::AtomicOrderConstraints` maps `Relaxed`, `ReleaseAcquire`, and `SequentiallyConsistent` to concrete `std::memory_order` constants. `IntrinsicMemoryOps`, `IntrinsicAddSub`, `IntrinsicIncDec`, and `AtomicIntrinsics` wrap `std::atomic<T>` operations. `AtomicBase`, `AtomicBaseIncDec`, and `Atomic` specializations expose assignment, conversion, increment/decrement, arithmetic, bitwise, pointer, enum, and bool atomic APIs.
- Lines 50354-50462 define `mozilla::Scoped<Traits>`, a move-only RAII holder with `get`, `rwget`, `forget`, `dispose`, `reset`, equality, and move assignment. `TypeSpecificScopedPointerTraits` and `TypeSpecificScopedPointer` build type-specific scoped pointer release through `TypeSpecificDelete`.
- Lines 50470-50754 define JS utility APIs: `JS_Assert`, `js::oom::ThreadType`, mostly no-op OOM/thread helpers in this build, `js_malloc`, `js_calloc`, `js_realloc`, `js_free`, `js_strdup`, `js_new`, allocation-size overflow helpers, `js_delete`, POD allocation helpers, scoped JS free/delete/release pointer aliases, `JS::DeletePolicy`, `JS::FreePolicy`, `UniqueChars`, `UniqueTwoByteChars`, and `js::detail::ScrambleHashCode`.
- Lines 50756-51126 define SpiderMonkey heap/GC helpers. This includes arena/chunk/cell constants, mark colors, `ChunkLocation`, `JS::shadow::Zone`, `JS::GCCellPtr`, typed dispatch via `DispatchTyped`, mark bitmap/zone address helpers, nursery detection, gray-mark checks, tenured zone lookup, trace-kind declaration, incremental barrier predicate, and `NewMemoryInfoObject`.
- Lines 51130-51999 define XPCOM support and cycle-collection traversal helpers: `nsID`, `nsCID`, `nsIID`, `nsISupports`, XPCOM lifecycle/debug/logging externs, NSPR thread/time typedefs and thread APIs, `nsCycleCollectingAutoRefCnt`, `nsAutoRefCnt`, `mozilla::ThreadSafeAutoRefCnt`, `QITableEntry`, `NS_TableDrivenQI`, `ns_if_addref`, `CallQueryInterface`, `nsCycleCollectionTraversalCallback`, edge naming, and typed child-note dispatch.
- Lines 52003-52570 define `nsCharTraits` for `char16_t` and `char`, `nsCharSourceTraits`, `nsCharSinkTraits`, `NS_ROUNDUP`, `XPCOM_MIN`, `XPCOM_MAX`, `mozilla::clamped`, `NS_COUNT`, and `copy_string`.
- Lines 52574-52602 add `NS_QuickSort` and region forward declarations.
- Lines 52604-56319 pull in libstdc++ `typeinfo`, `tuple`, and `functional`. Visible APIs include `std::type_info`, `bad_cast`, `bad_typeid`, allocator-aware tuple implementation, `std::tuple`, `tuple_element`, `tuple_size`, `std::get`, `std::reference_wrapper`, `std::mem_fn`, placeholders, `std::bind`, `std::__bind_simple`, `std::bad_function_call`, and `std::function`.
- Lines 56323-58888 define most of Mozilla `nsTArray` and inline implementation. Key APIs include allocator result wrappers, fallible/infallible allocators, `nsTArrayHeader`, safe element helpers for raw pointers, smart pointers, and `OwningNonNull`, `nsTArray_base`, element traits, comparators, copy/move strategies, `nsTArray_Impl`, `nsTArray`, `FallibleTArray`, `AutoTArray`, span conversion helpers, and inline capacity/growth/swap/auto-buffer logic.
- Lines 58890-58956 define `nsStyleAutoArray<T>`, a compact array wrapper that stores one mandatory first element plus an `nsTArray<T>` for remaining elements.
- Lines 58958-58965 transition into Servo binding declarations with `RawServoStyleSet` and the opening line marker for `mozilla/ServoArcTypeList.h`.

## Control Flow

- Atomic functions are shallow forwarding layers. Explicit APIs pass the provided memory order into `std::atomic`; non-explicit overloads hard-code sequential consistency. Mozilla `Atomic` methods delegate through `Intrinsic*` classes, which centralize ordering selection by `MemoryOrdering`.
- `Scoped<Traits>` control flow is RAII-based: constructors initialize `mValue`, move construction steals and empties the source, destruction calls `Traits::release`, `forget` transfers ownership without release, and `reset` releases the previous value before storing a new one.
- JS allocation helpers mostly wrap C allocation functions, with overflow checks in `CalculateAllocSize` and `CalculateAllocSizeWithExtra`. Constructors through `js_new` allocate raw memory and placement-new the object only on successful allocation.
- GC helpers use address arithmetic rather than object calls. Mark bitmap and zone functions mask cell/chunk/arena addresses, compute offsets, and reinterpret memory. `DispatchTyped` switches on `JS::TraceKind` and invokes a caller-provided functor with the concrete GC thing type.
- XPCOM reference-count helpers mutate integer counters and flags. `nsCycleCollectingAutoRefCnt::incr/decr` updates count bits and purple-buffer flags, then may call `NS_CycleCollectorSuspect3`. `ThreadSafeAutoRefCnt` uses relaxed increment, release decrement, and acquire load on zero.
- Character trait routines use loops for UTF-16/ASCII conversion and comparison, while the `char` specialization delegates many operations to `memmove`, `memcpy`, `memset`, `memcmp`, `strlen`, and `memchr`.
- `std::tuple` control flow is recursive template inheritance over `_Tuple_impl` and `_Head_base`; construction/assignment/swap recurse through head and tail. `std::bind` stores a functor plus bound tuple and resolves bound values through `_Mu` at invocation. `std::function` uses type-erased manager and invoker function pointers, with local storage for small location-invariant functors and heap storage otherwise.
- `nsTArray` control flow centers on `nsTArray_base::EnsureCapacity`, `ShiftData`, `InsertSlotsAt`, and `SwapArrayElements`. Growth either allocates from empty, rounds up small buffers to a power of two, or grows large buffers by roughly 12.5% rounded to MiB. Reallocation is avoided for auto arrays and non-memmove-safe element types. Element insertion/removal destructs old elements, shifts backing storage, and constructs replacements through `nsTArrayElementTraits`.
- `nsTArray_Impl` search operations are linear (`IndexOf`, `LastIndexOf`) or binary through `mozilla::BinarySearchIf`. Sort delegates to `NS_QuickSort`; reverse swaps elements pairwise. Fallible overloads return `bool`/pointer failure signals; infallible allocation paths crash through allocator failure hooks.
- `nsStyleAutoArray` always reports at least one element. Index 0 maps to `mFirstElement`; higher indices map into `mOtherElements` at `aIndex - 1`.

## State And Data Layout

- Atomic state is stored in `std::atomic<T>` members (`AtomicBase::mValue`) or in standard atomic objects passed to free functions. `Atomic<bool>` stores through `AtomicBase<uint32_t, Order>`, so bool state uses a 32-bit atomic storage representation.
- `Scoped<Traits>` stores one `Resource mValue`; ownership state is represented by whether `mValue` equals `Traits::empty()`.
- `JS::GCCellPtr` stores one tagged `uintptr_t ptr` with low bits encoding trace kind unless the kind is out-of-line. GC helpers assume fixed chunk, arena, and bitmap offsets.
- `nsCycleCollectingAutoRefCnt` packs reference count and flags into `uintptr_t mRefCntAndFlags`; low bits indicate purple-buffer state and the count is shifted by two. `nsAutoRefCnt` stores a raw `nsrefcnt`, while `ThreadSafeAutoRefCnt` stores `std::atomic<nsrefcnt>`.
- `nsTArrayHeader` stores `mLength`, a 31-bit `mCapacity`, and a 1-bit `mIsAutoArray`. `nsTArray_base` stores a single header pointer `mHdr`, using `nsTArrayHeader::sEmptyHdr` for the empty singleton. Elements are contiguous immediately after the header.
- `AutoTArray<E, N>` embeds inline storage as a union of raw bytes and an alignment sentinel. Its `Init` points the inherited header at this inline buffer and marks `mIsAutoArray`.
- `nsStyleAutoArray<T>` stores `T mFirstElement` plus `nsTArray<T> mOtherElements`; it cannot represent length zero.

## Dependencies

- Atomic code depends on prior definitions of `MemoryOrdering`, `Relaxed`, `ReleaseAcquire`, `SequentiallyConsistent`, `EnableIf`, `IsIntegral`, `IsEnum`, `IsSame`, `std::atomic`, `std::memory_order`, and `ptrdiff_t`.
- JS utilities depend on Mozilla move/forward/type-trait helpers, `mozilla::UniquePtr`, C allocation/string APIs, `JSRuntime`, `JSContext`, `JSObject`, trace kinds, and crash/assertion macros.
- GC helpers depend on exact SpiderMonkey GC memory layout constants and external implementations of `AssertGCThingHasType`, `CellIsMarkedGrayIfKnown`, `GCCellPtr::outOfLineKind`, `GCCellPtr::mayBeOwnedByOtherRuntime`, `GetObjectZone`, and `GCThingTraceKind`.
- XPCOM support depends on `nsresult`, `nsrefcnt`, `MozExternalRefCountType`, NSPR types/functions, `RefPtr`, `nsCOMPtr`, cycle-collection participant types, and external XPCOM lifecycle/debug/logging functions.
- `nsTArray` depends heavily on Mozilla templates and utilities not defined in full here: `ArrayIterator`, `ReverseIterator`, `Span`, `Array`, `AlignmentFinder`, `AlignedElem`, `RoundUpPow2`, `BinarySearchIf`, `Move`, `Forward`, `Swap`, `MallocSizeOf`, `fallible_t`, `IsPod`, `RemoveCV`, `IsSame`, and allocation/crash functions such as `moz_xmalloc`, `moz_xrealloc`, `NS_ABORT_OOM`, and `InvalidArrayIndex_CRASH`.
- `std::tuple`/`std::function` internals depend on earlier libstdc++ type traits, exception, utility, pair, index tuple, allocator, and RTTI machinery that is mostly outside this chunk.

## Risks

- This chunk begins and ends mid-preprocessed include graph. Bindgen or analysis tooling that treats it as standalone source will miss required prior definitions and following declarations.
- GC helpers perform raw pointer masking and reinterpret casts based on hard-coded layout constants. Incorrect target architecture assumptions or stale offsets can cause unsound bindings or invalid memory access.
- `nsTArray` has many crash-on-invalid-index and crash-on-infallible-OOM paths. Binding consumers should not treat all allocation APIs as recoverable; only fallible overloads expose failure.
- `nsTArray_CopyChooser` defaults to memutils for most element types. Types requiring constructors/destructors need explicit specializations; missing a specialization can cause bitwise moves of non-trivial objects.
- `nsTArray_Impl::ReplaceElementsAt` destructs the replacement range before shifting and assignment. Aliasing `aArray` with the same array storage could be hazardous unless higher-level callers avoid it.
- `AutoTArray` inline buffer layout depends on alignment assumptions and pointer size. The code has static assertions, but generated bindings may still need care around layout/ABI representation.
- `std::function` and `std::bind` internals are implementation-specific libstdc++ 6.3.1 details. Bindings should avoid depending on these private names as stable APIs.
- `nsStyleAutoArray` assumes non-zero length; callers that map generic array concepts onto it must not request or set length zero.

## Unresolved Cross-Chunk References

- Lines 49648-49980 are the continuation of standard atomic definitions started before this chunk, including `atomic`, `atomic_flag`, `__atomic_base`, and `memory_order`.
- `MemoryOrdering` and Mozilla type-trait infrastructure used by `mozilla::Atomic` are declared before this chunk.
- Many crash/assert macros appear as preprocessed `AnnotateMozCrashReason`/null-store/`abort` blocks; original macro definitions are outside this chunk.
- `nsTArray_Impl` derives from forward-declared `nsTArray<E>`/`FallibleTArray<E>` types before their concrete definitions later in the same chunk; related declarations from adjacent chunks may complete additional overload sets.
- The chunk ends immediately after entering `mozilla/ServoArcTypeList.h`, so Servo arc type declarations and any consumers of `RawServoStyleSet` are in a following chunk.


### chunk_40c0f21b12ba_0007 lines 58966-69197

# Chunk Research: chunk_40c0f21b12ba_0007

Source: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`  
Line range: 58966-69197

## Scope

This chunk is a preprocessed header section dominated by Mozilla/Servo and SpiderMonkey support declarations pulled into `stylo.hpp`. It begins inside the Servo binding include area, passes through Mozilla utility and container templates, SpiderMonkey GC/hash/rooting APIs, XPCOM cycle-collection interfaces, and ends while defining string classes and readable string utility APIs.

The visible code is almost entirely declarations and inline template/helper implementations. Most nontrivial behavior depends on out-of-line functions declared here but implemented elsewhere.

## APIs and Types

- Servo binding raw/borrowed/strong types:
  - Forward declarations for `ServoCssRules`, `RawServoStyleSheet`, `ServoComputedValues`, `RawServoDeclarationBlock`, `RawServoStyleRule`, `RawServoImportRule`, `RawServoAnimationValue`, `RawServoAnimationValueMap`, `RawServoMediaList`, `RawServoMediaRule`, and `RawServoNamespaceRule`.
  - Gecko aliases such as `RawGeckoNode`, `RawGeckoElement`, `RawGeckoDocument`, `RawGeckoPresContext`, `RawGeckoURLExtraData`, `RawGeckoKeyframeList`, `RawGeckoComputedKeyframeValuesList`, `RawGeckoAnimationValueList`, `RawGeckoStyleAnimationList`, and `RawGeckoFontFaceRuleList`.
  - Borrowed/borrowed-mut/borrowed-or-null pointer aliases and strong wrapper structs with `mPtr` and `Consume()` returning `already_AddRefed`.
  - `mozilla::RefPtrTraits` specializations delegate Servo ARC lifetime management to extern C `Servo_*_AddRef` and `Servo_*_Release` symbols.
  - `DefaultDelete<RawServoStyleSet>` delegates destruction to extern C `Servo_StyleSet_Drop`.

- Event/state and attribute snapshot support:
  - `mozilla::EventStates` wraps a `uint64_t` bitmask with bitwise, comparison, query, and Servo conversion helpers.
  - `mozilla::dom::BorrowedAttrInfo` stores borrowed `nsAttrName` and `nsAttrValue` pointers and supports boolean validity checks.

- Floating point and time primitives:
  - `mozilla::FloatingPoint<T>` traits define bit layout for `float` and `double`.
  - Inline utilities test and construct NaN, infinity, finite values, negative zero, exponent parts, exact int32 conversion, and fuzzy comparisons.
  - `BaseTimeDuration<ValueCalculator>` stores an `int64_t mValue`, converts between ticks and seconds/milliseconds/microseconds, supports arithmetic, comparisons, saturation-ish infinity sentinels, and deleted double operators in favor of named `MultDouble`.
  - `TimeDurationValueCalculator` supplies add/subtract/multiply/divide/modulo operations; `TimeDuration` is the concrete typedef.
  - `TimeStamp` stores `TimeStampValue mValue`, exposes `Now`, `NowLoRes`, process lifecycle hooks, timestamp/duration arithmetic, comparisons, and private weak platform hooks.

- Allocation and vector APIs:
  - `mozilla::MallocAllocPolicy` provides POD allocation wrappers over `malloc`, `calloc`, `realloc`, and `free`.
  - `mozilla::Vector<T, MinInlineCapacity, AllocPolicy>` is an inline-capacity vector with POD and non-POD specializations in `detail::VectorImpl`.
  - Public vector APIs include `initCapacity`, `reserve`, `growBy`, `resize`, `append`, `emplaceBack`, `appendAll`, `appendN`, `insert`, `erase`, `popBack`, raw-buffer extraction/replacement, size accounting, and `swap`.

- SpiderMonkey GC and unique pointer support:
  - `js::UniquePtr` aliases `mozilla::UniquePtr`; `js::MakeUnique` constructs single objects only.
  - GC enums and callbacks include `JSGCMode`, `JSGCInvocationKind`, `JS::gcreason::Reason`, `GCProgress`, `GCDescription`, slice/nursery/cycle-collection callbacks, and incremental/generational GC controls.
  - GC barrier utilities expose objects/scripts/strings to active JS, perform incremental read barriers, and unmark gray cells.
  - RAII classes include `AutoDisableGenerationalGC`, `AutoRequireNoGC`, `AutoAssertNoGC`, `AutoAssertNoAlloc`, `AutoAssertOnBarrier`, `AutoSuppressGCAnalysis`, `AutoAssertGCCallback`, and `AutoCheckCannotGC`.

- Hashing and hash table APIs:
  - `mozilla::HashFunctions` exposes `AddToHash`, `HashGeneric`, `HashString`, `HashBytes`, and `HashCodeScrambler`.
  - `js::HashMap` and `js::HashSet` wrap `detail::HashTable`.
  - Hash policies include `PointerHasher`, generic `DefaultHasher`, pointer specialization, `UniquePtr` specialization, `double`/`float` bitwise hashers, and `CStringHasher`.
  - `HashMapEntry` stores key/value and supports move-only semantics.
  - `detail::HashTableEntry` stores an encoded `keyHash` plus aligned storage and distinguishes free, removed, live, and collision-marked entries.
  - `detail::HashTable` provides open-addressed double hashing with `Ptr`, `AddPtr`, `Range`, and `Enum` cursor types, generation and mutation tracking, rehash/grow/shrink/compact operations, and public lookup/add/remove/rekey APIs.

- Tracing, GC policy, and rooting APIs:
  - `JSTracer` records runtime, weak-map action, tracer kind, and weak-edge behavior.
  - `JS::CallbackTracer` dispatches typed GC edges to virtual handlers and tracks edge naming/index/detail context.
  - Auto context helpers `AutoTracingName`, `AutoTracingIndex`, and `AutoTracingDetails` temporarily mutate callback tracer context.
  - `TraceEdge`, `UnsafeTraceRoot`, `TraceChildren`, `TraceIncomingCCWs`, `JS_GetTraceThingInfo`, and sweep helpers are declared.
  - `JS::GCPolicy` defaults to struct trace/sweep behavior, ignores primitive integer types, handles GC pointers, `JS::Heap<T>`, and `mozilla::UniquePtr<T,D>`.
  - `JS::Heap<T>` wraps GC pointer storage with post barriers and expose-on-read behavior.
  - `JS::TenuredHeap<T>` stores a pointer plus low-bit flags, requiring tenured GC things.
  - `JS::Handle<T>`, `JS::MutableHandle<T>`, `JS::Rooted<T>`, `JS::PersistentRooted<T>`, `js::FakeRooted<T>`, and `js::FakeMutableHandle<T>` provide rooting and handle abstractions.
  - `js::MaybeRooted<T, CanGC/NoGC>` selects real handles/roots or fake non-GC wrappers.
  - `JS::ObjectPtr` wraps `Heap<JSObject*>` with pre-barrier assignment, finalization, weak-pointer update, and tracing hooks.
  - Comparison operator templates make heap/rooted/handle wrappers comparable to each other, raw element types, pointer base types, and `nullptr`.

- XPCOM cycle collection:
  - `TraceCallbacks` declares overloads for tracing common JS heap pointer wrappers and raw `JSObject**`.
  - `TraceCallbackFunc` adapts a function pointer callback into the `TraceCallbacks` interface.
  - `nsCycleCollectionParticipant` defines `TraverseNative`, `TraverseNativeAndJS`, `Root`, `Unlink`, `Unroot`, `ClassName`, `Trace`, skip checks, and `DeleteCycleCollectable`.
  - `nsScriptObjectTracer` requires JS tracing; `nsXPCOMCycleCollectionParticipant` adds XPCOM root/unroot/trace behavior and COM type info.
  - `DowncastCCParticipant` dispatches XPCOM vs non-XPCOM downcasts.

- String APIs:
  - Forward declarations and typedefs establish `nsAString`, `nsACString`, `nsString`, `nsCString`, dependent strings, substring tuple types, flat string aliases, and iterator types.
  - `nsReadingIterator<CharT>` and `nsWritingIterator<CharT>` hold start/end/current pointers and support pointer-like iteration and bounded `advance`.
  - `mozilla::detail::nsStringRepr` and `nsCStringRepr` hold `mData`, `mLength`, and `mFlags`, with flags for terminated, voided, shared, owned, fixed, literal, and class-fixed storage.
  - `nsAString` and `nsACString` expose read/write access, assignment, adoption, replacement, append, insert, cut, split, capacity/length management, span conversion, mutability preparation, memory sizing, void-state handling, strip helpers, and comparison operators.
  - `nsACString` additionally exposes byte-span conversions for `Span<uint8_t>` and `Span<const uint8_t>`.
  - `nsSubstringSplitter` and `nsCSubstringSplitter` expose iterable split views backed by arrays of dependent substrings.
  - `nsSubstringTuple` and `nsCSubstringTuple` represent lazy concatenation fragments and define `operator+`.
  - `nsDependentSubstring` and `nsDependentCSubstring` provide non-owning substring rebinding and helpers `Substring`, `StringHead`, and `StringTail`.
  - `nsReadableUtils` declares string conversion, append, search, case conversion, ASCII/UTF-8 checks, allocation helpers, and comparison helpers.
  - The chunk ends while declaring `nsString`, including constructors, assignment, `get`, indexed character access, `Find`, `RFind`, character-set searches, and `EqualsIgnoreCase`.

## Control Flow

- Servo lifetime management is indirect: C++ `RefPtrTraits` call extern C Servo retain/release hooks; actual reference count behavior is external.
- `EventStates` control flow is simple bitmask composition and testing.
- `BaseTimeDuration` control flow handles special tick sentinels before calling platform conversion hooks; arithmetic is delegated to `ValueCalculator`. `TimeStamp` arithmetic detects unsigned wraparound and clamps to null for certain underflow/overflow cases.
- `Vector` growth chooses between inline storage conversion, heap growth, and POD `realloc` paths:
  - Single-element growth doubles capacity, with overflow checks and occasional extra capacity if power-of-two rounding leaves room.
  - Multi-element growth computes a minimum capacity then rounds size up to a power of two.
  - POD elements use assignment/realloc and skip destruction; non-POD elements use placement new, move construction, and destructor calls.
- GC barrier helpers early-return for nursery objects and cross-runtime ownership, then conditionally perform incremental barriers or gray unmarking.
- `HashTable` lookup uses:
  - `prepareHash` to scramble and reserve free/removed/collision hash values.
  - primary index `hash1`, then double hashing via `hash2` and `applyDoubleHash`.
  - removed-entry tracking during add lookup so insertion can reuse tombstones.
  - collision-bit marking on probed entries.
- `HashTable` mutation flow:
  - `init` computes a power-of-two capacity from requested length and load factor.
  - `add` checks stale/invalid `AddPtr`, optionally reuses removed entries, checks overload, rehashes if needed, then constructs in-place.
  - `remove` either tombstones or clears entries depending on collision state, decrements live count, and may shrink.
  - `rekeyWithoutRehash` moves an entry out, mutates its key, removes the old slot, and reinserts using the new lookup.
  - `Enum` defers compaction/checks until destruction after removals or rekeys.
- Rooting control flow registers stack roots on construction and unlinks them in destructors. Persistent roots register into root lists and can be reset/removed later.
- `nsCycleCollectionParticipant::TraverseNativeAndJS` first calls native traversal and, when configured, invokes JS tracing through `TraceCallbackFunc`.
- String mutating APIs funnel high-level operations through `Replace`, `ReplaceASCII`, `ReplaceLiteral`, `SetLength`, `EnsureMutable`, `MutatePrep`, and `ReplacePrep` declarations. The inline control flow mostly computes positions/lengths and delegates.

## State and Invariants

- Servo strong wrappers own raw Servo pointers until `Consume()` transfers into `already_AddRefed`; borrowed aliases do not encode lifetime beyond pointer type.
- `EventStates::mStates` is the sole event-state bitmask and is exposed as both internal and Servo values.
- Time duration values reserve `INT64_MAX` and `INT64_MIN` as positive/negative infinity sentinels. `TimeStamp` nullness is `mValue == 0`.
- `Vector` core state is `mBegin`, `mLength`, and `mTail.mCapacity`; inline storage is active when `mBegin == inlineStorage()`.
- `HashTableEntry::keyHash` uses `0` for free, `1` for removed, and bit `1` as a collision marker, so live key hashes must be greater than `1` and have collision bit masked as needed.
- `HashTable` tracks `gen`, `mutationCount`, `entryCount`, `removedCount`, `hashShift`, and table pointer. Cursor classes cache generation/mutation data to detect stale pointers/ranges in debug/assert builds.
- `JS::Heap<T>` must remain binary-compatible with `T`; reads expose to active JS and writes call post barriers.
- `TenuredHeap<T>` stores pointer bits plus three flag bits, so pointer alignment and tenuring are required.
- Rooted and persistent rooted classes rely on external `RootingContext` root lists and `MapTypeToRootKind<T>`.
- String representations are fixed to exactly data pointer, length, and flags; `static_assert` rejects added fields in `nsAString` and `nsACString`.
- String flags determine ownership, sharing, mutability, void state, literal storage, and termination. `ForgetSharedBuffer` resets shared strings to the static empty buffer.

## Dependencies

- Mozilla base templates and utilities: `RefPtrTraits`, `already_AddRefed`, `DefaultDelete`, `UniquePtr`, `LinkedListElement`, `Span`, `MakeSpan`, `MallocSizeOf`, `fallible_t`, `AlignedStorage2`, type traits, `Forward`, `Move`, `Swap`, `PodAssign`, `BitwiseCast`, `RoundUpPow2`, `RotateLeft`, `MaxValue`, `AssertedCast`, and `NS_ABORT_OOM`.
- Platform/runtime hooks: `malloc`, `calloc`, `realloc`, `free`, `memset`, `strlen`, `strcmp`, stream insertion, `std::max`, `std::min`, variadic formatting, and C integer conversion declarations.
- Servo extern C hooks: `Servo_*_AddRef`, `Servo_*_Release`, and `Servo_StyleSet_Drop`.
- Time platform hooks: `BaseTimeDurationPlatformUtils::*`, `TimeStamp::Now`, `Startup`, `Shutdown`, `ProcessCreation`, `RecordProcessRestart`, and `ComputeProcessUptime`.
- SpiderMonkey GC/runtime types and hooks: `JSContext`, `JSRuntime`, `JSObject`, `JSString`, `JSScript`, `Zone`, `JSCompartment`, `GCCellPtr`, `TraceKind`, `RootingContext`, `RootedListHeads`, `MapTypeToRootKind`, nursery checks, gray marking checks, incremental barrier checks, tracing functions, and OOM helpers.
- XPCOM/cycle collection types: `nsISupports`, `nsIID`, `nsresult`, `nsCycleCollectionTraversalCallback`, `nsTArray`, and JS tracing callback infrastructure.
- String implementation dependencies not defined in this chunk: `nsCharTraits`, `nsStringBuffer`/shared-buffer machinery implied by flags, comparator implementations, substring/dependent string method definitions, and conversion/search utility implementations.

## Risks and Edge Cases

- This is preprocessed source; many `do { } while (0)` blocks represent stripped assertions/macros. Generated bindgen tests may see unusual inline bodies and macro-expanded crash paths rather than original source intent.
- Servo borrowed pointer aliases are raw pointers; type names encode borrowing but C++ cannot enforce lifetime, mutability, or nullability.
- `RefPtrTraits` and `DefaultDelete` depend on matching extern C symbols. Missing or mismatched Servo symbols would break linking or lifetime behavior.
- `TimeDurationValueCalculator` arithmetic uses plain integer operations for most paths; overflow behavior is not generally saturated except for selected timestamp/double conversion cases.
- `Vector` inline-to-heap transition and raw-buffer extraction/replacement are sensitive to POD classification, object move/destruction semantics, and allocation failures.
- `Vector::swap` contains a `static_assert(N == 0)`, so inline-storage vectors cannot use that swap implementation.
- `HashTable` depends on power-of-two capacities, reserved hash values, correct collision-bit propagation, and stable hash policies. Any stale `Ptr`/`AddPtr` use after mutation is risky despite debug generation checks.
- `HashTable::Ptr::isValid()` returns true when `entry_` is null, so the naming is counterintuitive: callers use it to detect an invalid/default pointer.
- `HashTable` uses bitfields for `gen` and `hashShift`; generation can wrap in principle, and hash sizing assumes `HashNumber` bit width.
- GC barrier wrappers rely on correct `BarrierMethods` specialization. Incorrect pointer type classification can skip required object post barriers or assert that object subclasses are not passed as generic pointers.
- `TenuredHeap` assumes low pointer bits are available for flags and asserts tenuring on non-null pointers.
- `MaybeRooted<T, NoGC>` conversion to real handles intentionally crashes; callers must not use handle conversion in no-GC paths.
- String methods expose both infallible and fallible variants. Infallible mutation paths call `AllocFailed`/`NS_ABORT_OOM` on allocation failure.
- `nsAString` and `nsACString` have many overloads accepting sentinel length `size_type(-1)`; out-of-line implementations must handle null termination and capacity checks consistently.
- `Span<uint8_t>` conversions on `nsACString` reinterpret the same byte buffer. This is convenient but depends on char storage being byte-addressable and mutable when writing.
- Dependent substring classes are non-owning; returned `Substring`, `StringHead`, and `StringTail` views can dangle if the source string/storage lifetime ends or mutates.

## Unresolved Cross-Chunk References

- Actual definitions for Servo ARC functions and `Consume()` methods are outside this chunk.
- `ServoElementSnapshot`, `NodeInfo`, `nsAttrName`, and `nsAttrValue` are only partially visible or continue in other chunks.
- `mozilla::Vector` relies on helper templates and macros defined before this range, including type traits, allocation overflow masks, placement-new tags, and pointer range helpers.
- `HashTable` references `ScrambleHashCode`, `HashNumber`, OOM policy internals, and several debug/assert mechanisms that are defined outside this chunk.
- SpiderMonkey GC functions, object model types, `RootingContext`, root-kind mapping, barrier internals, and tracing/sweeping implementations are external.
- `JS::Heap<T>` references `unsafeSet` in the `MovableCellHasher<JS::Heap<T>>` specialization, but no `unsafeSet` member is visible in the shown `Heap<T>` definition; this may be supplied elsewhere by preprocessing differences, a later declaration, or an API mismatch relevant to bindgen exposure.
- `TraceCallbacks` virtual overload implementations and `TraceCallbackFunc` method bodies are declared but not defined here.
- XPCOM cycle collection participant implementations, `NoteJSChild`, and skip/delete behavior are outside this chunk.
- String storage, mutation, comparator, tuple, dependent substring, and readable utility implementations are declared but mostly out-of-line.
- The chunk ends mid-`nsString` declaration, so the rest of `nsString`, `nsCString`, concrete string classes, and related helpers must be covered by following chunks.


### chunk_c47b3b8ffcf8_0008 lines 69198-80802

# Chunk Research: chunk_c47b3b8ffcf8_0008

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 69198-80802

## Scope

This chunk is a preprocessed slice of Mozilla Stylo-related headers, beginning inside the generated `nsTString.h` expansion for UTF-16 string declarations and ending inside the `nsRestyleHint` bit-operator helpers from `nsChangeHint.h`. It is not a standalone translation unit or a complete logical header; it is a contiguous source range crossing many included headers through `#line` directives.

Major visible source fragments include:

- `nsTString.h`, `nsString.h`, `nsDependentString.h`, `nsLiteralString.h`, and `nsPromiseFlatString.h` string wrapper classes.
- `nsMemory.h`, NSPR `plhash.h`, `nsCOMPtr.h`, `nsAutoPtr.h`, `OwningNonNull.h`, and JS rooting policy adapters.
- `nsStringBuffer.h`, `nsIAtom.h`, `NodeInfo.h`, and `nsAttrName.h` DOM/name/atom support.
- `nsColor.h`, `nsCoord.h`, `mozilla/gfx` geometry and graphics type headers, `CheckedInt.h`, `Maybe.h`, and helper tools.
- `js/Value.h` value tagging and JS GC integration helpers.
- `mozilla/dom/BindingDeclarations.h`, `DOMString.h`, `EnumTypeTraits.h`, `nsAttrValue.h`, and the start of `nsChangeHint.h`.

## APIs And Types Defined

String APIs dominate the opening section. The chunk completes parts of `nsString` and defines or specializes `nsFixedString`, `nsAutoString`, `nsXPIDLString`, `nsGetterCopies`, `nsAdoptingString`, then repeats the same template-expanded pattern for byte strings via `nsCString`, `nsFixedCString`, `nsAutoCString`, `nsXPIDLCString`, `nsCGetterCopies`, and `nsAdoptingCString`. These classes expose constructors, assignment operators, conversion helpers, `get()`, character access, search/compare declarations, numeric conversion declarations, substring helpers, replacement and trimming APIs, and dependent/literal/promise-flat wrappers. `nsTArrayElementTraits` specializations intentionally make `nsTArray<nsAutoString>` and `nsTArray<nsAutoCString>` invalid in favor of heap-backed string types.

Conversion wrappers include `NS_LossyConvertUTF16toASCII`, `NS_ConvertASCIItoUTF16`, `NS_ConvertUTF16toUTF8`, and `NS_ConvertUTF8toUTF16`; each appends converted input into an auto string and deletes the opposite single-character constructor to avoid accidental misuse. `nsDependentString` and `nsDependentCString` create non-owning string views. `nsLiteralString` and `nsLiteralCString` masquerade as `nsString`/`nsCString` layout-compatible views over static buffers and assert layout compatibility. `nsPromiseFlatString` and `nsPromiseFlatCString` provide temporary flat strings from substrings or tuple expressions.

Memory, hash, and smart pointer APIs include `nsMemory` static methods, NSPR `PLHashTable`/`PLHashEntry` structures and C-linkage hash functions, `nsCOMPtr_helper`, query-interface and service getter helper classes, `nsCOMPtr_base`, templated `nsCOMPtr<T>`, the `nsCOMPtr<nsISupports>` specialization, `nsGetterAddRefs`, equality operators, `SameCOMIdentity`, and `CallQueryInterface` overloads. Later, `nsAutoPtr<T>` provides legacy transfer-on-copy ownership, `getter_Transfers`, raw pointer comparisons, and `OwningNonNull<T>` wraps a `RefPtr<T>` while disallowing null assignment and boolean testing.

Atom and DOM-name APIs include `nsStringBuffer`, `nsIAtom`, atomization functions such as `NS_Atomize`, atom-backed string helpers, `mozilla::dom::NodeInfo`, and `nsAttrName`. `NodeInfo` exposes atom/prefix/namespace/node-type accessors and cycle-collection integration. `nsAttrName` stores either an atom pointer or a `NodeInfo*` with the low bit as a tag and manages AddRef/Release according to that tag.

Graphics and geometry APIs define scalar and layout helpers: `nscoord`, coordinate rounding and saturating math, `nscolor`, color parsing declarations, `nsHexColorType`, `nsCaseTreatment`, `mozilla::gfx` enums for formats/backends/composition/filtering, `Color`, `GradientStop`, `BaseSize`, `BasePoint`, typed coordinates, typed points/sizes, `BaseMargin`, `BaseRect`, typed `Rect`/`Margin` aliases, `nsSize`, `nsPoint`, `nsMargin`, and `nsIntMargin`. Utility APIs include `CheckedInt<T>`, `Maybe<T>`, stride/alignment helpers, and fuzzy numeric helpers.

JS and binding APIs include packed `JSValueType`, `JSValueTag`, `JSValueShiftedTag`, `JSWhyMagic`, the 8-byte `JS::Value` class, value constructors such as `NullValue`, `UndefinedValue`, `Int32Value`, `DoubleValue`, `StringValue`, `ObjectValue`, `MagicValue`, `NumberValue`, and `PrivateGCThingValue`, plus GC policy/barrier methods and wrapper operation templates. DOM binding declarations define `DOMString`, `DictionaryBase`, `GlobalObject`, `Optional` specializations, `NonNull`, `Sequence`, wrapper-cache discovery, `ParentObject`, `AutoSequence`, and `CallerType`.

The closing section defines `mozilla::EnumTypeFitsWithin`, `nsCheapString`, most of `nsAttrValue`, and the beginning of `nsChangeHint`/`nsRestyleHint`. `nsAttrValue` exposes a tagged `uintptr_t mBits` representation for strings, atoms, integers, CSS declarations, URLs/images, SVG values, atom arrays, doubles, colors, margins, enum tables, parsers, serializers, hash/equality helpers, and memory sizing. `nsChangeHint` defines frame/style invalidation bit flags, bitwise operators, subset checks, descendant-handling helpers, and `NS_RemoveSubsumedHints`.

## Control Flow

Most visible behavior is inline constructor/operator/control-flow logic rather than full algorithm bodies.

- String constructors initialize inherited storage, then call `Assign`, `Adopt`, `Rebind`, or conversion append helpers. `Left()` and `Right()` delegate to `Mid()`, with `Right()` clamping by `mLength`.
- Getter-copy helpers defer ownership transfer until destruction: `nsGetterCopies` and `nsCGetterCopies` expose a `char_type**`, then adopt the returned buffer into the target string in the destructor.
- `nsCOMPtr` constructors and assignment operators choose among raw pointer AddRef, already-addrefed transfer, QueryInterface, service lookup, helper assignment, or `OwningNonNull` conversion. Destruction releases `mRawPtr`; `forget()` swaps out the raw pointer into `already_AddRefed`.
- `nsAutoPtr` is transfer-owning: copy/move constructors and assignments call `forget()` on the source. `assign()` deletes the previous object and crashes if asked to assign the same non-null pointer.
- `NodeInfo` and `nsAttrName` route equality/name/namespace methods through either atoms or node-info objects. `nsAttrName` branches on its low-bit tag before AddRef/Release or namespace/name access.
- Geometry helpers are mostly pure computations: containment/intersection/union, coordinate conversion, saturation/clamping, edge and corner selection, scaling, rounding, and integer-aligned stride calculation.
- `CheckedInt<T>` stores a value plus validity bit. Operators call validity predicates before computing a new `CheckedInt`, propagating invalid state rather than overflowing silently.
- `Maybe<T>` conditionally constructs/destructs storage in-place and branches on `mIsSome` for copy, move, value access, reset, and default-value helpers.
- `JS::Value` methods write or inspect tagged 64-bit payloads. `setNumber` branches between int32 and double representation; `traceKind`, `toString`, `toObjectOrNull`, and similar accessors assert expected tags before extracting payload bits.
- `DOMString::ToString` chooses among null, string-buffer, and materialized `nsAutoString` paths. It can avoid copying when a string buffer is null-terminated, otherwise it assigns from the buffer data.
- `nsAttrValue::ToString(DOMString&)` has a fast path for stored string buffers and atoms, falling back to `ToString(nsAString&)` for all other value types.
- `NS_HintsNotHandledForDescendantsIn` starts from a fixed mask of never-handled-for-descendant hints, conditionally re-adds reflow and ancestor-intrinsic hints, and `NS_RemoveSubsumedHints` adds required reflow/dirty-reflow dependencies after subtracting descendant-handled hints.

The chunk ends while defining `operator&(nsRestyleHint, nsRestyleHint)`, so the full restyle bit-operator set is completed outside this range.

## State And Data Effects

The chunk defines many local state layouts that downstream bindgen tests must preserve.

- String classes store or inherit `mData`, `mLength`, `mFlags`, fixed buffers, and fixed capacities. Auto strings use inline `mStorage[64]`; fixed strings point at caller-provided storage.
- `nsStringBuffer` owns atomic refcount and storage size state for shared string backing buffers. `nsIAtom` stores length, static-atom flag, hash, and UTF-16 buffer pointer.
- `PLHashTable` holds mutable buckets, entry count, hash/comparison callbacks, allocator ops, and allocator-private state.
- `nsCOMPtr_base`, `nsCOMPtr`, `RefPtr` integration, `OwningNonNull`, and `nsAutoPtr` mutate ownership through AddRef/Release, raw pointer swaps, transfer, deletion, and out-parameter assignment helpers.
- `nsAttrName` and `nsAttrValue` use pointer tagging in `uintptr_t` fields. For `nsAttrName`, bit 0 discriminates atom versus `NodeInfo`. For `nsAttrValue`, low bits encode a base type and upper bits may contain a pointer or compact integer-like data.
- Geometry structs expose public coordinate fields (`x`, `y`, `width`, `height`, `top/right/bottom/left`, typed `value`) and mutating methods that alter dimensions in place.
- `CheckedInt` carries validity state beside the numeric value; invalid results can still contain a placeholder value.
- `Maybe` manually manages object lifetime in aligned byte storage.
- `JS::Value` stores all state in an 8-byte union with NaN-boxed/tagged payload representations; GC barrier policy hooks depend on recognizing GC thing payloads.
- `DOMString` can hold either a `Maybe<nsAutoString>` or a borrowed/owned `nsStringBuffer*`, plus null and ownership flags.
- `nsChangeHint` and `nsRestyleHint` are bitmask enums; helper functions compute and return new bitsets without owning mutable global state.

## Dependencies

The chunk depends on many declarations from earlier or later source ranges:

- String internals depend on `nsAString`, `nsACString`, char traits, `substring_type`, `substring_tuple_type`, string flag constants such as `F_TERMINATED`, `F_FIXED`, `F_VOIDED`, `F_LITERAL`, allocation/adoption APIs, and conversion helpers.
- Pointer wrappers depend on `nsISupports`, `AddRef`/`Release`, `already_AddRefed`, `RefPtr`, `nsIID`, `nsCID`, `CallQueryInterface`, service manager helpers, `mozilla::Move`, `mozilla::Forward`, and cycle collection APIs.
- Hash declarations depend on NSPR integer and boolean typedefs (`PRUint32`, `PRIntn`, `PRBool`, `PRSize`, `PRUintn`) and `FILE`.
- DOM/name APIs depend on namespace constants such as `kNameSpaceID_None`, `nsNodeInfoManager`, `nsIDocument`, cycle-collection participants, atom tables, and DOM string helpers.
- Geometry and graphics code depends on standard math functions, `std::min`/`std::max`, `std::ostream`, numeric limits, Mozilla type traits, unit tags, and crash/assert macros.
- `CheckedInt` depends on Mozilla integer traits such as `IsSigned`, `MakeUnsigned`, `MinValue`, `MaxValue`, `PositionOfSignBit`, and `StdintTypeForSizeAndSignedness`.
- JS value code depends on SpiderMonkey object/string/symbol/cell types, `JS::TraceKind`, `GCCellPtr`, nursery checks, tracer functions, rooted/handle types, and NaN helpers from Mozilla floating-point utilities.
- Binding declarations depend on `JSContext`, `JSObject`, `JS::Rooted`, `JS::Handle`, `FallibleTArray`, `AutoTArray`, `nsWrapperCache`, and DOM support classes.
- `nsAttrValue` depends on CSS declarations, URL/image value classes, many SVG value/list classes, atom arrays, enum tables, string buffers, color parsing, style parsing, image loading, and document/styled-element APIs.

## Risks And Invariants

- The range begins inside an existing `nsString` class and ends inside a `nsRestyleHint` operator body. Any chunk-local parser must tolerate incomplete leading and trailing declarations.
- Pointer tagging assumes alignment leaves low bits free. `nsAttrName::mBits` and `nsAttrValue::mBits` are especially sensitive to changes in pointer alignment, enum tag values, and masking constants.
- Reference counting correctness is central. `nsCOMPtr`, `OwningNonNull`, `nsIAtom`, `NodeInfo`, string buffers, and attribute names all make AddRef/Release decisions inline; missed or duplicated ownership operations would cause leaks or use-after-free.
- `nsAutoPtr` has legacy transfer-on-copy semantics that differ from modern unique ownership. Treating its copy constructor as a normal copy would be a behavioral bug.
- `nsGetterCopies`, `nsCGetterCopies`, `getter_AddRefs`, and `getter_Transfers` expose writable out-parameter slots that reset or adopt storage. These helpers rely on scoped temporaries and destructor timing.
- `nsLiteralString`/`nsLiteralCString` rely on exact layout equivalence with `nsString`/`nsCString`; bindgen layout changes or missed static assertions would be high risk.
- `JS::Value` depends on exact 64-bit size, tag constants, payload masks, NaN-boxing assumptions, pointer width/layout, and GC barrier hooks. Misbinding any field or method can corrupt JS values or skip barriers.
- Geometry code has deliberate rounding, clamping, and saturating arithmetic behavior. Small changes to floor/ceil or overflow handling can affect layout and rendering.
- `CheckedInt` is designed to prevent undefined overflow. Replacing it with raw arithmetic or dropping validity propagation changes security-relevant overflow behavior.
- `DOMString` has a split representation between materialized string and borrowed/owned buffer. `HasStringBuffer()` intentionally means `!mString`, so ownership flags must be interpreted with that invariant.
- `nsChangeHint` uses bitset algebra and a static assertion to ensure every hint belongs to exactly one descendant-handling category. Adding or renumbering hint bits requires updating those masks together.
- The preprocessed source contains many `do { } while (0)` placeholders from assertion/crash macros; these may look empty but mark invariants in the original code.

## Unresolved Cross-Chunk References

- The opening `nsString` class and several supporting string typedefs/flags are defined before line 69198.
- Implementations for many declared methods are outside this chunk, including string search/parse/mutate methods, `nsMemory`, PLHash functions, COM/service helpers, atomization, node info methods, color parsing, attribute parsing, image loading, and style parsing.
- The line range ends before completing `nsRestyleHint` bitwise operators and any later `nsChangeHint.h` declarations.
- Definitions for `MiscContainer`, `mozilla::DeclarationBlock`, `mozilla::css::URLValue`, `mozilla::css::ImageValue`, SVG value/list types, and `nsCSSSelector` are only forward-declared or external here.
- JS rooting, tracing, nursery, and handle types are referenced but not fully defined in this slice.
- Bindgen-relevant macro origins are obscured by preprocessing. The original macro definitions for assertions, crash behavior, cycle collection declarations, refcount boilerplate, and string template instantiation are outside this chunk.


### chunk_2b60c61056e3_0009 lines 80803-91133

# Chunk Research: chunk_2b60c61056e3_0009

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 80803-91133

## Scope

This chunk is a large preprocessed slice of Gecko/Stylo-facing C++ headers inside `stylo.hpp`. It starts in the tail of `nsRestyleHint` bitwise operators, then covers Servo element snapshots, sheet parsing mode, DOM node/content/event infrastructure, observer arrays, error propagation, wrapper caches, mutation observers, node utilities, COM arrays, and HTML collections. It ends immediately after the `nsIHashable` interface from `nsIHashable.h`; the following `nsHashKeys.h`, `PLDHashTable.h`, and hashtable templates are outside this range.

The chunk is mostly declarations plus inline helpers. There are no complete out-of-line implementations, but many inline methods define observable contracts for attribute lookup, node traversal, wrapper preservation, event listener forwarding, error-result cleanup, collection mutation, and state-flag manipulation.

## APIs And Types Defined

- Restyle support:
  - Completes `nsRestyleHint` compound/bitwise helpers for `|=`, `&=`, `~`, `^`, and `^=`.
  - Defines `mozilla::RestyleHintData` with `nsTArray<nsCSSSelector*> mSelectorsForDescendants`.
- Servo snapshot support:
  - `mozilla::ServoAttrSnapshot` stores an `nsAttrName` and `nsAttrValue`.
  - `ServoElementSnapshotFlags` is a bitflag enum with `State`, `Attributes`, and `All`.
  - `ServoElementSnapshot` stores captured flags, attribute snapshots, Servo state, and document/html/chrome booleans. Inline APIs include `HasAttrs`, `HasState`, `AddState`, `GetAttrInfoAt`, `GetParsedAttr`, `IsInChromeDocument`, and `HasAny`.
- CSS parsing:
  - `mozilla::css::SheetParsingMode` defines author/user/agent sheet modes.
- Attribute/child storage:
  - `nsAttrAndChildArray` exposes child insertion/removal/access, attribute lookup, mapped attribute handling, mapped Servo style clearing, compacting, memory measurement, and slot-count packing helpers.
  - Its internal state is an `Impl*` containing attr/child counts, buffer size, mapped attributes, and a raw pointer buffer. The low 10 bits of `mAttrAndChildCount` store attr slot count; upper bits store child count.
- Atom registry:
  - `nsGkAtoms` declares a very large static atom set for DOM tags/attributes, events, CSS/SVG/MathML names, frame type names, accessibility/ARIA names, language names, platform media-feature atoms, and namespace URI atoms.
- DOM/XPCOM interfaces:
  - `nsIDOMNode` declares classic DOM node getters, sibling/child access, clone/remove operations, namespace access, text content access, and node/document-position constants.
  - `nsIDataType`, `nsIVariant`, and `nsIWritableVariant` expose typed variant read/write operations.
  - `nsIDOMEventTarget` exposes event listener registration/removal, dispatch, event-chain hooks, and context lookup.
  - `nsIDOMHTMLCollection`, `nsIHTMLCollection`, `nsIWeakReference`, `nsISupportsWeakReference`, and `nsIHashable` define collection, weak-reference, and hashable COM-style interfaces.
- Node metadata and property storage:
  - `nsNodeInfoManager` owns node-info interning/caching, document/principal references, binding manager reference, and cycle collection hooks.
  - `nsPropertyTable` maps `nsPropertyOwner` plus atom property names to void-pointer property values with optional destructors, transfer, enumeration, delete, unset, and memory measurement operations.
- Observer and COM arrays:
  - `nsAutoTObserverArray<T,N>` and `nsTObserverArray<T>` wrap `AutoTArray` with iterator tracking. Insert/remove/clear operations adjust active iterators.
  - `nsCOMArray_base` and `nsCOMArray<T>` manage refcounted `nsISupports*` arrays with insertion, replacement, append, remove, sorting, adopting, forgetting, traversal, and typed wrappers.
- Error handling:
  - `mozilla::dom::ErrNum` enumerates binding error-message IDs.
  - `dom::StringArrayAppender` appends formatted error arguments and release-asserts if too few string arguments are supplied.
  - `mozilla::binding_danger::TErrorResult<CleanupPolicy>` stores `nsresult` plus union data for message, JS exception, or DOMException state; it supports throwing typed/range/JS/DOM exceptions, suppressing, stealing `nsresult`, setting pending JS exceptions, IPC serialization, and cleanup assertions.
  - `ErrorResult`, `IgnoredErrorResult`, `FastErrorResult`, `OOMReporter`, and `OOMReporterInstantiator` specialize cleanup policy and OOM reporting behavior.
- Event and keyboard forwarding:
  - Defines `nsEventStatus`, `mozilla::EventMessage`, `EventClassID`, `KeyNameIndex`, `CodeNameIndex`, and editor `Command` enums from generated lists.
  - Declares widget event classes, text-range structures, shortcut arrays, and conversion helpers such as `ToChar`/`ToString`.
- JS ID and wrapper cache:
  - `jsid` is represented by tagged `size_t asBits`; inline helpers classify/convert string, int, symbol, void, empty, and GC thing IDs.
  - `nsWrapperCache` stores `JSObject* mWrapper` and flag bits, exposes wrapper get/set/clear/update, preservation/release, tracing, DOM-binding flagging, and custom object flags.
- DOM event target and node/content base classes:
  - `mozilla::dom::EventTarget` inherits `nsIDOMEventTarget` and `nsWrapperCache`, adding WebIDL-style listener APIs, handler getter/setter, owner-global lookup, listener manager access, async-event notification, and APZ awareness.
  - `nsMutationGuard` tracks a static mutation generation counter.
  - `nsINode` is the central node base class. It stores `NodeInfo`, parent/sibling/first-child links, bool flags, subtree root or primary frame, and optional `nsSlots`. It exposes tree traversal, property table access, event target overrides, selector APIs, mutation observer storage, editable/anonymous/shadow/Servo/restyle flags, DOM mutation helpers, WebIDL node operations, event handler accessors, cycle-collection hooks, and many inline namespace/type predicates.
  - `nsIContent` extends `nsINode` for bindable content, attributes, text, focus/accesskey/IME behavior, XBL/shadow insertion points, link/base URI handling, style-rule walking, primary frame access, language lookup, generated-content checks, and anonymous content checks.
- Mutation and node utilities:
  - `CharacterDataChangeInfo` describes text mutation ranges and merge/split detail.
  - `nsIMutationObserver` declares callbacks for character data, attributes, native anonymous child list changes, content insert/remove/append, node destruction, and parent-chain changes.
  - `nsNodeUtils` exposes static notification helpers, animation mutation helpers, clone/adopt operations, user-data traversal/unlinking, template helpers, and `CloneAndAdopt`.

## Control Flow

- `ServoElementSnapshot::AddState` only captures state once: if the snapshot does not already contain `Flags::State`, it writes `mState = aState.ServoValue()` and ORs `Flags::State` into `mContains`.
- `ServoElementSnapshot::GetAttrInfoAt` bounds-checks against `mAttrs.Length()` and returns null `BorrowedAttrInfo` when out of range. `GetParsedAttr` loops over captured attributes, using a faster no-namespace `Equals(localName)` path for `kNameSpaceID_None` and namespace-aware matching otherwise.
- `nsAttrAndChildArray` inline helpers derive child and attribute counts by bit-packing. Child access computes `mBuffer[AttrSlotsSize() + aPos]`; attr-slot helpers multiply the slot index by `sizeof(InternalAttr) / sizeof(void*)`.
- `nsPropertyTable` public `GetProperty`, `SetProperty`, and `UnsetProperty` are thin wrappers over internal methods that distinguish lookup from removal and carry destructor/transfer metadata.
- `nsAutoTObserverArray` mutating methods call `AdjustIterators` or `ClearIterators` so active forward/backward/end-limited iterators continue consistently while observers are added or removed during notification.
- `TErrorResult` centralizes error state transitions. Throwing assigns an error code, error-with-message clears union data then builds message arguments, `MaybeSetPendingException` reports to a JS context only on failure, and `StealNSResult` suppresses stored exception state before returning a public `nsresult`.
- `Nullable<T>` controls flow through `Maybe<T>`: `SetValue` resets and emplaces, default `SetValue()` emplaces if null, and cycle collection traverses/unlinks only when non-null.
- `nsIDOMEventTarget` overloads calculate the `_argc` value for legacy optional `wantsUntrusted` handling and forward to pure virtual 5-argument event listener methods.
- `nsWrapperCache::PreserveWrapper` is a guarded flow: if already preserving it returns; otherwise it obtains cycle-collection support/tracer data, holds JS objects, and sets the preserved wrapper flag.
- `js::DispatchTyped` dispatches based on tagged `jsid` type: string, symbol, or a default path for non-GC/int/void/empty IDs.
- `nsINode` tree traversal helpers are inline depth-first walkers. `GetNextNodeImpl` descends to first child unless told to skip, then scans next siblings while climbing parents until the optional root boundary. `GetPreviousContent` walks previous siblings to their deepest last child, otherwise returns the parent.
- `nsINode::Slots()` lazily creates node slots on first use; mutation observer add/remove methods depend on this slot state.
- `nsIContent::GetLang` walks ancestor content nodes, first checking XML `lang`, then HTML/SVG/XUL unnamespaced `lang`, and returns the first match.
- `nsNodeUtils::ParentChainChanged` checks existing slots and iterates mutation observers with `nsTObserverArray::ForwardIterator` before invoking observer callbacks.
- `nsNodeUtils::Adopt` delegates to `CloneAndAdopt`, then calls `nsMutationGuard::DidMutate()` after a successful clone/adopt flow attempt.

## State And Data Effects

- The chunk declares multiple layers of node state:
  - JS wrapper state in `nsWrapperCache::mWrapper` plus wrapper/reserved flag bits.
  - Node identity and tree state in `nsINode::mNodeInfo`, `mParent`, `mNextSibling`, `mPreviousSibling`, `mFirstChild`, and `mSubtreeRoot`/`mPrimaryFrame`.
  - Node booleans in `nsINode::mBoolFlags`, including document membership, element/content type, selection state, cycle-collection state, directionality, pointer lock, APZ awareness, parser state, hover/style-scope state, and DOM mutation observer possibility.
  - Node wrapper flags beyond `WRAPPER_CACHE_FLAGS_BITS_USED`, including listener manager, properties, anonymous/native anonymous, shadow tree, selector flags, frame needs, chrome-only access, and Servo dirty descendant bits.
  - Optional node slots with mutation observers, child-node list, weak reference, and editable descendant count.
  - Content-specific state flows through virtual implementations for attributes, text, binding/shadow insertion, primary frames, and style rules.
- `nsAttrAndChildArray` stores attributes and children in a compact raw buffer whose layout depends on slot counts; incorrect count updates corrupt both attribute and child indexing.
- `nsNodeInfoManager` caches canonical `NodeInfo` objects and owns document/principal/binding-manager references; its cycle-collection participant controls lifetime.
- `nsPropertyTable` owns arbitrary property payloads through void pointers and destructor callbacks; `UnsetProperty` transfers ownership back to the caller while `DeleteProperty` destroys.
- `nsAutoTObserverArray` and `nsCOMArray` mutate refcounted or observer collections and can trigger AddRef/Release side effects through replacement, append, removal, clear, adopt, or forget paths.
- `TErrorResult` owns a discriminated union not represented by an explicit enum in this slice; the active member is inferred from `mResult`. Correct clearing/suppressing is required before overwriting error state.
- `nsMutationGuard::sGeneration` is global mutation state. `DidMutate` increments it; `Mutated(ignoreCount)` compares against the starting generation.
- `nsGkAtoms` static members are shared global atom pointers; this chunk declares them but does not initialize them.

## Dependencies

- The chunk is a preprocessed composition of many Gecko headers included through `mozilla/ServoBindings.h`, especially `ServoElementSnapshot.h`, `SheetParsingMode.h`, `EffectCompositor.h`, `PseudoElementHashEntry.h`, `dom/Element.h`, `dom/FragmentOrElement.h`, `nsIContent.h`, and `nsINode.h`.
- Core Mozilla infrastructure dependencies include `nsTArray`, `AutoTArray`, `Maybe`, `RefPtr`, `nsCOMPtr`, `already_AddRefed`, `nsISupports`, cycle collection participants, `nsresult`, `nsID`, `nsIID`, atoms, string types, JSAPI types, IPC messages, and malloc-size callbacks.
- DOM/style dependencies include `dom::NodeInfo`, `dom::Element`, `BorrowedAttrInfo`, `EventStates`, `nsAttrName`, `nsAttrValue`, `nsMappedAttributes`, `nsHTMLStyleSheet`, `nsRuleWalker`, `nsBindingManager`, `nsIDocument`, `nsIPrincipal`, `nsIFrame`, `nsIEditor`, `nsIPresShell`, `ShadowRoot`, `Animation`, and selector parsing types.
- Event dependencies include generated event, key, physical-key, command, and event-name lists; listener manager classes; widget event classes; event-chain visitors; and WebIDL listener/option types.
- JS wrapper dependencies include `JSObject`, `JSContext`, `JS::Value`, `JS::Handle`, `JS::MutableHandle`, `JSTracer`, `JSString`, `JS::Symbol`, `JS::GCCellPtr`, GC policies, and manual barrier tracing helpers.
- Mutation and cloning dependencies include `nsIMutationObserver`, `nsNodeUtils`, `nsDOMMutationObserver`, `nsCOMArray`, and user-data/property tables.

## Risks And Invariants

- This is not a standalone C++ unit. It starts after the beginning of `nsRestyleHint` helpers and ends inside an include chain before hashtable infrastructure. Syntax and semantic completeness rely on prior and later chunks.
- Bitflag helpers must preserve exact underlying enum conversions. Changing return types or casts can break typed-enum bitwise behavior expected by bindgen.
- `ServoElementSnapshot` has snapshot semantics: state is captured once, attributes are captured by `AddAttrs`, and callers must consult `mContains` before assuming `mState` or `mAttrs` are meaningful.
- `nsAttrAndChildArray` packing is fragile. `mAttrAndChildCount` must keep the low 10 attr-slot bits and high child-count bits consistent with buffer layout.
- `nsWrapperCache` flag allocation depends on `WRAPPER_CACHE_FLAGS_BITS_USED == 2`; `nsINode` has a static assertion that its node flags fit after those two bits.
- `TErrorResult` depends on the invariant that `mResult` identifies which union member is active. Failing to clear union data or suppress/report an error before destruction can trip cleanup assertions or leak JS/DOM exception state.
- `nsAutoTObserverArray` iterator safety depends on every mutating method adjusting active iterators. Bypassing the wrapper and mutating `mArray` directly would invalidate notification traversal.
- `nsCOMArray` owns refcounted `nsISupports*` entries. Replacement/removal/adoption/forget operations must maintain AddRef/Release ownership expectations.
- `nsINode` parent/sibling/child methods assume tree invariants are maintained by virtual insertion/removal implementations. Inline traversal can dereference parent links while walking upward; malformed parent chains would loop or crash.
- `nsINode::RemoveFromParent` assumes `GetParentNode()` is non-null before calling `parent->RemoveChild`; callers must not use it on detached nodes without checking.
- Many methods are virtual interface contracts with implementations outside this chunk. Bindgen sees signatures and inline bodies, but runtime behavior depends on subclass implementations in later Gecko code.
- The huge `nsGkAtoms` declaration block is order- and name-sensitive because many consumers refer to static atom symbols directly.

## Unresolved Cross-Chunk References

- The left side of the `nsRestyleHint` operator sequence, including the enum definition and earlier operators, is before line 80803.
- `ServoElementSnapshot` constructor, destructor, `AddAttrs`, and the semantics of `mIsHTMLElementInHTMLDocument` are declared here but implemented outside this chunk.
- `nsAttrAndChildArray` out-of-line operations such as insertion/removal, mapped attribute uniqueness, mapped Servo style clearing, and compaction are outside this range.
- `nsGkAtoms::AddRefAtoms` and all atom definitions/initializers are external.
- Most DOM, event, wrapper, node, content, mutation, collection, and error methods are declarations only here; implementation details are in corresponding Gecko source files or other preprocessed chunks.
- The event handler accessor list is generated from `EventNameList.h`; this chunk contains the declarations but not the mapping table or handler storage implementation.
- The chunk ends at `nsIHashable`. The subsequent `nsHashKeys.h`, `nsDataHashtable.h`, `PLDHashTable.h`, and hashtable template definitions begin after line 91133 and must be covered by the next chunk.


### chunk_6d3f8a152d13_0010 lines 91134-100889

# Chunk Research: chunk_6d3f8a152d13_0010

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 91134-100889

## Scope

This chunk is a preprocessed header slice that begins in Mozilla hash-table support and then moves through DOM attribute/node declarations, presentation/style-shell dependencies, and a large part of SpiderMonkey's public `jsapi.h` surface. It contains mostly type declarations, inline wrappers, template containers, callback typedefs, and exported function prototypes. Implementation-heavy behavior is visible only where templates and small RAII helpers are expanded inline.

## APIs and Types

### PLDHash and Gecko hash wrappers

- Defines `PLDHashNumber`, `PLDHashEntryHdr`, `PLDHashTable`, `PLDHashTableOps`, and `PLDHashEntryStub`.
- `PLDHashTable` exposes construction, move assignment, destruction, table metadata (`Capacity`, `EntrySize`, `EntryCount`, `Generation`), lookup/mutation (`Search`, `Add`, `Remove`, `RemoveEntry`, `RawRemove`, `Clear`, `ClearAndPrepareForLength`), sizing hooks, and iterator support.
- `PLDHashTable::Iterator` exposes `Done`, `Get`, `Next`, and `Remove` over live entries. It stores table pointer, start/limit/current entry-store pointers, traversal counters, and removal state.
- Internal hash-table helpers visible in this chunk include free/removed/live entry markers, double-hash helpers, `SearchTable`, `FindFreeEntry`, resizing/shrinking, and copy deletion prevention.
- Defines operation callback typedefs: `PLDHashHashKey`, `PLDHashMatchEntry`, `PLDHashMoveEntry`, `PLDHashClearEntry`, and `PLDHashInitEntry`.

### String, pointer, numeric, and generic hash keys

- Pulls in CRT/string utilities: UTF-16/string duplication and comparison helpers, ASCII case helpers, random string generation, and Unicode case conversion/comparison helpers.
- Declares hash key classes based on `PLDHashEntryHdr`: `nsPtrHashKey`, `nsVoidPtrHashKey`, `nsStringHashKey`, `nsStringCaseInsensitiveHashKey`, `nsCStringHashKey`, `nsUint32HashKey`, `nsUint64HashKey`, `nsFloatHashKey`, `nsISupportsHashKey`, `nsRefPtrHashKey`, `nsClearingPtrHashKey`, `nsFuncPtrHashKey`, `nsIDHashKey`, `nsDepCharHashKey`, `nsCharPtrHashKey`, `nsUnicharPtrHashKey`, `nsHashableHashKey`, and `nsGenericHashKey`.
- Most hash keys define the standard hashtable contract: `KeyType`, `KeyTypePointer`, constructor from key pointer, `GetKey`, `KeyEquals`, `KeyToPointer`, `HashKey`, and `ALLOW_MEMMOVE`.
- Ownership varies by key:
  - pointer hash keys store raw pointer identity;
  - `nsISupportsHashKey` and `nsHashableHashKey` hold `nsCOMPtr`;
  - `nsRefPtrHashKey` holds `RefPtr`;
  - string hash keys copy `nsString`/`nsCString`;
  - `nsCharPtrHashKey` and `nsUnicharPtrHashKey` duplicate C strings and free them in destructors;
  - `nsDepCharHashKey` borrows a `const char*`.

### Hashtable templates

- Defines `nsTHashtable<EntryType>` as a typed wrapper around `PLDHashTable`.
- Public API covers entry lookup, containment, infallible and fallible insertion, removal by key or entry, raw removal, iteration, clearing, shallow/deep size accounting, and element swapping.
- Static operation adapters bridge `PLDHashTableOps` to `EntryType` static methods: `s_HashKey`, `s_MatchEntry`, `s_CopyEntry`, `s_ClearEntry`, `s_InitEntry`.
- Specializes `nsTHashtable<nsPtrHashKey<T>>` via a `detail::VoidPtrHashKey` base to avoid generating one PLD hash operation table per pointer type. It uses reinterpret casts and asserts equal layout.
- Defines `nsBaseHashtableET<KeyClass, DataType>` and `nsBaseHashtable<KeyClass, DataType, UserDataType>`, adding stored value `mData`, `Get`, `GetOrInsert`, `Put`, `Remove`, iteration with `Key`, `UserData`, and `Data`, clearing, sizing, and swapping.
- Defines `nsDataHashtable<KeyClass, DataType>` with `GetAndRemove`, returning `mozilla::Maybe<DataType>`.
- Defines `nsRefPtrHashtable<KeyClass, PtrType>` with refcounted pointer storage and APIs for `Get`, weak get, put from `already_AddRefed`, and remove with ownership transfer.

### DOM nodes, attributes, and attribute maps

- Declares `nsNodeWeakReference` and `nsNodeSupportsWeakRefTearoff`, including XPCOM refcounting and cycle collection metadata.
- Declares `mozilla::dom::FragmentOrElement`, a concrete `nsIContent` base with many virtual DOM/content APIs: child access/mutation, text content, binding/shadow-root relationships, link detection, content destruction, style rule walking, children collection, style-scope flag propagation, cycle collection hooks, and ownership/purple-buffer helpers.
- `FragmentOrElement::nsDOMSlots` stores optional DOM-side state: style declarations, dataset, SMIL override style data, attribute map, binding parent/controllers union, children/class lists, shadow roots, destination insertion points, XBL binding/insertion parent, custom element data, and registered `DOMIntersectionObserver` table.
- Declares directionality support (`Directionality`, recomputation, propagation, text-node direction-change hooks, `dir=auto` reset/set helpers).
- Declares DOM/XPCOM interfaces: `nsIDOMElement`, `nsILinkHandler`, `nsIDOMNodeList`, `nsINodeList`, `nsIAttribute`, `nsIDOMAttr`, `nsIDOMCharacterData`, `nsIDOMText`, and `nsIDOMMozNamedAttrMap`.
- Declares `mozilla::dom::Attr`, a final attribute node implementing `nsIAttribute` and `nsIDOMAttr`, with DOM node forwarding, text/value access, owner element lookup, clone/base URI behavior, JS wrapping, initialization/shutdown, and cycle collection.
- Defines `nsAttrKey` and `nsAttrHashKey` for attribute cache lookup by namespace ID and local atom pointer.
- Declares `nsDOMAttributeMap`, with XPCOM/cycle collection support, named item APIs, namespace-aware item APIs, indexed access, supported-name enumeration, owner document updates, attribute cache management, subtree teardown, JS wrapping, and memory sizing.

### Presentation/style support and weak/static pointers

- Declares `mozilla::RefCounted` and `mozilla::external::AtomicRefCounted` templates, plus `mozilla::WeakPtr`, `SupportsWeakPtr`, and internal `WeakReference`.
- Declares `nsQueryFrame`, `do_QueryFrame`, frame ID enum entries, `mozilla::ArenaObjectID`, and style/pres arena object IDs.
- Defines `StaticAutoPtr` and `StaticRefPtr` with assignment, accessors, forget support for `StaticRefPtr`, and pointer comparison operators.
- Defines style-related enums: `SheetType`, `StyleBackendType`, `FlushType`, and `ChangesToFlush`.
- Declares CSS style sheet binding helpers under `mozilla::dom::CSSStyleSheetBinding`.
- Declares request/content policy interfaces: `nsIRequest`, `nsIContentPolicyBase`, and `nsIContentPolicy`.

### SpiderMonkey range, class, structured clone, principals, and JSAPI

- Defines `mozilla::RangedPtr<T>` and `mozilla::Range<T>`, including range-checked pointer operations, arithmetic, indexing, iteration, conversion to `Span`, and `MakeSpan`.
- Defines `JS::CallArgs` infrastructure (`JSNative`, `CallArgsBase`, `CallArgsFromVp`, `CallArgsFromSp`, `JS_THIS`) for native-call argument access and return-value handling.
- Defines JS character range wrappers: `Latin1Chars`, `Latin1CharsZ`, `UTF8Chars`, `UTF8CharsZ`, `ConstUTF8CharsZ`, `TwoByteChars`, `TwoByteCharsZ`, `ConstCharPtr`, `ConstTwoByteChars`, encoding conversion functions, and `SmallestEncoding`.
- Defines JS class/property operation types and structs: `ObjectOpResult`, `PropertyResult`, many getter/setter/resolve/finalize/trace callback typedefs, `js::ElementAdder`, `ClassOps`, `ClassSpec`, `ClassExtension`, `ObjectOps`, public `JSClassOps`/`JSClass`, internal `js::Class`, conversion helpers, and `ESClass`.
- Defines `JS::GCVector` and rooted vector/hash wrappers (`AutoValueArray`, `AutoVectorRooterBase`, `AutoValueVector`, `AutoIdVector`, `AutoObjectVector`, `AutoHashMapRooter`, `AutoHashSetRooter`, `CustomAutoRooter`, `HandleValueArray`).
- Defines `mozilla::ScopeExit` and `mozilla::BufferList<AllocPolicy>`, including segmented ownership, iterators, write/read, borrowing, moving, and extraction.
- Defines structured-clone public API: clone scopes, transferable ownership/policy, callbacks, `JSStructuredCloneData`, `JSAutoStructuredCloneBuffer`, read/write helpers, and typed-array/string/object structured-clone operations.
- Defines `JSPrincipals`, security callback types, principal hold/drop APIs, trusted principal and serialization callback setup.
- Declares realm prototype accessors, JS-specific refcounted templates, context/runtime lifecycle APIs, request RAII (`JSAutoRequest`), version APIs, `JS::ContextOptions`, compartment callbacks/wrapping, compartment RAII, standard class/prototype lookup, global and lexical environment access, CTypes callbacks, JS allocation APIs, GC callbacks/parameters, external string APIs, stack quota and ID conversion APIs.
- Defines JS property/function specification structs and property descriptor wrappers, then declares object prototype/extensibility/property descriptor/define/has/get/set/delete/enumerate/call/construct APIs through the end of the chunk.

## Control Flow

- `PLDHashTable` control flow is table-state driven: public search/add/remove calls dispatch through the installed `PLDHashTableOps`, use hash-state sentinels (`free`, `removed`, `live`), probe via hash helpers, and may resize/shrink through private helpers.
- `PLDHashTable::Iterator` and the `nsTHashtable` iterator wrappers advance over PLD entries while preserving removal behavior through the base iterator.
- Hashtable insertion flows from high-level `Put`/`PutEntry` to `PLDHashTable::Add`; fallible forms return `nullptr`/`false`, while infallible wrappers abort on OOM.
- `nsTHashtable` move/copy logic uses placement new and destructor calls for non-memmove entries; entries advertising `ALLOW_MEMMOVE` use PLD's move stub.
- `nsBaseHashtable::GetOrInsert` first searches, then creates a default `mData` entry when absent.
- `nsRefPtrHashtable::Remove` forgets the stored `RefPtr` into the caller's output pointer before removing the entry.
- DOM declarations expose virtual override control flow but not implementations. Visible inline methods mostly forward to lower-level `nsINode`, child collections, refcount state, or stored slot fields.
- `WeakPtr` assignment from an object obtains the object's self-referencing weak pointer; destruction of `SupportsWeakPtr` detaches that weak reference.
- `StaticAutoPtr` assignment deletes the previous pointer after replacing it; `StaticRefPtr` addrefs new pointers and releases old pointers.
- `RangedPtr` and `Range` methods enforce range identity and bounds through assertions before pointer arithmetic, dereference, and comparisons.
- `CallArgs` reads arguments from a stack layout where `argv_[-2]` is callee/rval and `argv_[-1]` is `this`/constructing marker.
- `GCVector::trace` iterates elements through `GCPolicy<T>::trace`; `sweep` compacts elements whose policy does not need sweeping.
- `BufferList` write/read/extract control flow is segment-oriented. It fills existing segment capacity, allocates more segments as needed, advances iterators across segments, and uses `ScopeExit` in extraction to restore failure state.
- JSAPI functions are mostly declarations; control flow is external to this chunk. Inline wrappers such as `JS_NumberValue` choose integer vs double representation, and `JS::Call` wrappers delegate to `JS_CallFunction*`.

## State and Ownership

- `PLDHashTable` owns `EntryStore::mEntryStore`, frees it in `EntryStore` destructor, and increments a generation counter on set/destruction. Table state includes operation table, hash shift, entry size/count, removed count, and entry storage.
- Hash entry liveness is encoded in `PLDHashEntryHdr::mKeyHash`: `0` free, `1` removed, `>=2` live.
- Hash key classes have mixed ownership. This is important for bindgen layout and destructor modeling: some entries are trivially pointer-like, some own refcounted pointers, and `nsCharPtrHashKey`/`nsUnicharPtrHashKey` own duplicated heap strings.
- `nsTHashtable` owns a `PLDHashTable`; `nsBaseHashtableET` embeds key state via inheritance and stores `mData` inline.
- `FragmentOrElement` owns `mAttrsAndChildren`; optional DOM state is in slots allocated by `CreateSlots`.
- `nsDOMAttributeMap` holds `nsCOMPtr<Element> mContent` and `AttrCache mAttributeCache`.
- Weak pointer state is refcounted through `RefPtr<WeakReference>` and detaches on owner destruction.
- `StaticAutoPtr` and `StaticRefPtr` are static-storage-oriented raw/refcounted pointer holders, but their internal pointer state is uninitialized by default in this preprocessed slice unless zero-initialized by storage duration.
- JS rooter classes tie local containers/values to `AutoGCRooter` state and must be stack-scoped relative to the owning `JSContext`.
- `JSStructuredCloneData` inherits segment storage from `BufferList` and adds optional callbacks, closure, and transferable ownership policy.
- `JSAutoStructuredCloneBuffer` owns clone data plus version/scope and clears in its destructor.
- `JSPrincipals` contains an atomic refcount and debug token; ownership is externally controlled through hold/drop callbacks.
- `JS::ContextOptions`, `CompartmentCreationOptions`, `CompartmentBehaviors`, and `CompartmentOptions` are configuration state carriers with bitfields/flags and zone/compartment pointers.

## Dependencies

- Core Mozilla dependencies: `mozilla::Move`, `Swap`, `Maybe`, `fallible_t`, `MallocSizeOf`, `HashString`, `HashBytes`, `HashGeneric`, `RefPtr`, `already_AddRefed`, `Span`, `Vector`, `Atomic`, `PodArrayZero`, `OOMReporter`, `ErrorResult`, `KnownNotNull`, and many assertion macros expanded to empty or aborting blocks.
- XPCOM/cycle collection dependencies: `nsISupports`, `nsIWeakReference`, `nsISupportsWeakReference`, `nsCOMPtr`, `nsAutoRefCnt`, `nsCycleCollectingAutoRefCnt`, `nsXPCOMCycleCollectionParticipant`, `nsCycleCollectionTraversalCallback`, `CycleCollectionNoteChild`, `ns_if_addref`, and `NS_ABORT_OOM`.
- DOM dependencies: `nsINode`, `nsIContent`, `nsIDocument`, `nsIURI`, `nsIAtom`, `nsAttrValue`, `NodeInfo`, `ShadowRoot`, `nsXBLBinding`, `nsIHTMLCollection`, `nsTArray`, `nsString`/`nsCString`/`nsAString`/`nsACString`.
- SpiderMonkey dependencies: `JSContext`, `JSRuntime`, `JSObject`, `JSString`, `JSScript`, `JSFunction`, `JSCompartment`, `JS::Value`, handles/rooted/mutable handles, `JSTracer`, `JS::Zone`, `JSProtoKey`, `JSVersion`, `JSType`, `jsid`, `GCPolicy`, `AutoGCRooter`, allocation helpers (`js_free`, `js_delete`), and `js::SystemAllocPolicy`.
- C/C++ library dependencies: `free`, `strdup`, `strcmp`, `memcpy`, `memset`, `std::min`, fixed-width integer types, and pointer/integer casts.

## Risks and Bindgen-Relevant Notes

- This chunk is preprocessed C++ with macros expanded into unusual one-line declarations and empty `do { } while (0)` assertion blocks. Bindgen consumers may need to tolerate macro-expanded noise and synthetic line markers.
- Many classes use private destructors, deleted copy operations, move-only semantics, placement new, and inheritance-based entry layouts. Automatic binding generation may expose unusable constructors/destructors unless filtered.
- `PLDHashEntryHdr::mKeyHash` is private with `PLDHashTable` as friend. Layout is important, but direct field access is intentionally restricted.
- `nsTHashtable<nsPtrHashKey<T>>` relies on identical layout between `nsPtrHashKey<T>` and `detail::VoidPtrHashKey` plus reinterpret casts. This is a deliberate ABI/layout optimization and a potential source of unsafe generated bindings.
- `ALLOW_MEMMOVE` controls whether entry relocation is raw memmove-like or move-construction/destruction. Incorrect modeling can break owned entries.
- `nsFloatHashKey::HashKey` reinterprets a float pointer as `uint32_t*`, relying on bitwise hashing of float representation.
- Pointer hash keys truncate pointer identity to `uint32_t` and shift by two; this is legacy PLD hash behavior and not a stable cross-process hash.
- Several APIs use raw ownership transfer (`already_AddRefed`, `forget`, `take`, `JSStructuredCloneData` move/steal/adopt, `SourceBufferHolder::take`). Bindings must preserve transfer semantics to avoid leaks or double frees.
- JS classes and operation tables contain function pointers with strict layout assertions between public `JSClassOps`/`JSClass` and internal `js::ClassOps`/`js::Class`. Any generated ABI representation must preserve field order and size.
- GC rooter classes rely on stack lifetime and active `JSContext`. Exposing them outside C++ RAII would be unsafe.
- `BufferList::Borrow` returns non-owning segment references while normal `BufferList` owns and frees segments. Ownership flag `mOwning` changes destructor behavior.
- Many JSAPI functions require realm/compartment/request/GC invariants not expressible in signatures.

## Unresolved Cross-Chunk References

- `PLDHashTable` method implementations for construction, assignment, destruction, search/add/remove, resizing, hash computation, and iterator advancement are declared here but defined elsewhere.
- Hash and string helpers such as `mozilla::HashString`, `HashBytes`, `HashGeneric`, `NS_strdup`, `NS_strcmp`, `ToLowerCase`, and case-insensitive comparators are referenced but not implemented in this chunk.
- Core templates and smart pointers (`RefPtr`, `already_AddRefed`, `nsCOMPtr`, `mozilla::Vector`, `Span`, `GCPolicy`, `Rooted`, handles) are assumed from earlier chunks.
- DOM base classes and most virtual implementations (`nsINode`, `nsIContent`, `FragmentOrElement`, `Attr`, `nsDOMAttributeMap`) are outside this slice.
- Cycle collection and XPCOM macros produce declarations here, but actual `QueryInterface`, `AddRef`, `Release`, traversal, unlink, trace, skip, and delete behavior is elsewhere.
- Presentation shell/style declarations continue beyond this chunk through later `nsIPresShell`, `StyleSetHandle`, and related headers.
- Most SpiderMonkey public APIs are only prototypes here. Runtime behavior for context creation, GC, wrapping, compartments, property operations, calls, constructors, structured clone, principals, and standard class initialization is outside the chunk.
- The chunk ends mid-`jsapi.h` after `JS_DefineConstDoubles`; subsequent JSAPI declarations and any closing dependencies are in later chunks.


### chunk_a3dccc32d775_0011 lines 100890-110511

# Chunk Research: chunk_a3dccc32d775_0011

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 100890-110511

## Overview

This chunk is a preprocessed span of Mozilla/SpiderMonkey C++ headers embedded in `stylo.hpp`. It begins inside `jsapi.h`, moves through principal/security and origin-attribute interfaces, then into style-system, graphics-matrix, layout, selection, arena-allocation, image-loading, frame-state, unit-scale, and pixman declarations. Most content is public API surface and inline helper logic rather than standalone implementations.

## APIs and Types

### SpiderMonkey JS API

- Object/property/array APIs: `JS_DefineConstIntegers`, `JS_DefineProperties`, `JS_AlreadyHasOwnProperty*`, `JS_NewArrayObject`, `JS_IsArrayObject`, `JS_GetArrayLength`, `JS_SetArrayLength`, plus `JS::IsMapObject` and `JS::IsSetObject`.
- ArrayBuffer APIs: creation with owned, external, or mapped contents; stealing/externalizing contents; mapped buffer creation and release.
- Slot/function APIs: `JS_GetReservedSlot`, `JS_SetReservedSlot`, `JS_NewFunction`, `JS::GetSelfHostedFunction`, `JS::NewFunctionFromSpec`, function metadata accessors, function definition helpers, bound-function queries, and `JS::CloneFunctionObject`.
- Script compilation/execution APIs: legacy `JS_Compile*`, `JS::Compile*`, non-syntactic-scope compilation, off-thread compile/decode/finish/cancel, function compilation, `JS_ExecuteScript`, `JS::Evaluate`, module compilation/instantiation/evaluation, module host-defined fields, and module resolve hook setters.
- Compile option classes: `JS::TransitiveCompileOptions`, `JS::ReadOnlyCompileOptions`, `JS::OwningCompileOptions`, and `JS::CompileOptions`.
- Interrupt/promise/async APIs: interrupt callbacks, incumbent-global callback, promise job/rejection callbacks, promise creation/state/result/site inspection, promise resolve/reject/then/reaction helpers, `JS::AsyncTask`, async task callbacks, and `AutoSetAsyncStackForNewCalls`.
- String/symbol/JSON/locale/error APIs: JS string allocation, atomization, flattening, encoding/decoding, `JSAutoByteString`, addon IDs, symbols and well-known symbols, JSON parse/stringify, locale callbacks, error/warning reporting, `JSErrorBase`, `JSErrorNotes`, and `JSErrorReport`.
- Collection/date/regexp/exception APIs: weak map, map, set, date, regexp, pending exception helpers, `JS::AutoSaveExceptionState`, exception stack access, stop-iteration helpers, wrong-thread abort, GC/JIT option APIs, identifier conversion, script caller hiding, transcoding, asm.js cache hooks, wasm module serialization/deserialization, `JS::ForOfIterator`, OOM callbacks, stack capture/saved-frame access, and performance monitoring callbacks.

### XPCOM, Principals, Origin Attributes, and Security

- `nsISerializable`, `nsIPrincipal`, `nsIExpandedPrincipal`, and `nsJSPrincipals` define serializable security principal interfaces, JS principal bridge helpers, refcounting, structured-clone hooks, and script-location APIs.
- WebIDL-style dictionary structs appear for `CompileScriptOptionsDictionary`, `OriginAttributesDictionary`, `OriginAttributesPatternDictionary`, `Base64URLDecodeOptions`, `Base64URLEncodeOptions`, and `HeapSnapshotBoundaries`, with `Init`, JSON/object conversion, tracing, assignment, and atom-cache initialization declarations.
- `ThreadSafeChromeUtils` and `ChromeUtils` expose heap snapshot, weak map/set key inspection, base64url encode/decode, origin-attribute suffix/pattern/equality helpers, origin parsing, and script compilation.
- `nsIScriptSecurityManager` declares wrapper/service/instance checks, URI load checks, principal creation, channel principal derivation, same-origin checks, domain policy activation, and policy script checks.
- `mozilla::OriginAttributes` and `OriginAttributesPattern` extend the generated dictionaries with suffix/origin parsing, first-party-domain stripping, private browsing synchronization, equality, match, and overlap logic.
- `mozilla::BasePrincipal` implements the common principal base class, with final XPCOM principal methods, CSP storage, origin atom storage, origin attributes, principal kind, document-domain state, and inline fast equality/subsumption helpers.
- Network/load interfaces include `nsILoadInfo`, `nsIChannel`, `nsIHttpChannel`, and `mozilla::net::ReferrerPolicy`, covering security flags, principals, sandboxing, tainting, CORS/preflight state, redirects, channel metadata, HTTP headers, response metadata, referrer policies, and string-to-policy parsers.

### Style, CSS, Graphics, Layout, and Presentation

- `mozilla::StyleSheet` is the common Gecko/Servo stylesheet base, implementing DOM CSS stylesheet and CSS loader observer interfaces, ownership/document association, media/title/URI/principal state, rule access/mutation, dirtying hooks, cycle collection, child sheet management, and Gecko/Servo downcast helpers.
- CSS pseudo-element APIs define `CSSPseudoElementType`, pseudo-element atom statics, pseudo-element flags, enabled-state tests, and lookup helpers.
- `mozilla::StyleSetHandle` is a tagged pointer wrapper over `nsStyleSet*` and `ServoStyleSet*`, with many inline forwarding declarations for style resolution, stylesheet mutation, root context notification, and font-face collection.
- Graphics math types include `TriangleTyped`, `TexturedTriangleTyped`, `Quaternion`, `Matrix`, `Matrix4x4Typed`, and `Matrix5x4`, with inline transform, projection, clipping, inversion, determinant, equality, skew, rotate, perspective, quaternion rotation, and typed unit conversion helpers.
- `gfxPoint` and `gfxSize` wrap generic gfx point/size bases and provide matrix transformation and point/size arithmetic.
- Presentation/layout interfaces and helpers include `nsISelectionDisplay`, `nsISelectionController`, selection type conversions, `nsFrameManagerBase`, `nsRect` coordinate/union/pixel-conversion helpers, `nsSupportsWeakReference`, `nsClassHashtable`, `mozilla::ArenaAllocator`, `mozilla::ArenaRefPtr`, `nsPresArena`, `imgINotificationObserver`, `nsIImageLoadingContent`, `Visibility`, `OnNonvisible`, `nsFrameState` bit constants/operators, `ScaleFactor`, `ScaleFactors2D`, `ArrayView`, and the beginning of pixman transform declarations.

## Control Flow

- The JS compile-option classes use constructor defaulting plus fluent setter methods. `OwningCompileOptions::setIntroductionInfo` has one visible failure path: it calls `setIntroducerFilename`, returns `false` on failure, then records introduction metadata and returns `true`.
- `CompileOptions` copy constructors copy POD options, borrow filename/source map pointers, and root element/attribute/script handles. Its setters mutate fields and return `*this`.
- RAII helpers encode entry/exit behavior: `JSAutoByteString` frees/clears encoded buffers; `AutoSaveExceptionState` can drop or restore exception state; `AutoSetAsyncStackForNewCalls`, `AutoHideScriptedCaller`, `FirstSubsumedFrame`, and weak-reference helpers manage state in constructors/destructors.
- Principal helpers use branch-heavy fast paths. `BasePrincipal::FastEquals` first compares principal kind, handles null/system by pointer identity, codebase by origin atoms, and expanded principals by origin. Fast subsumption falls back to virtual `Subsumes`/`SubsumesInternal` when equality or document-domain shortcuts are insufficient.
- Referrer policy parsers normalize input to lowercase and map recognized literals to enum values, with different defaults for metadata content (`empty` becomes no-referrer) and attribute content (`empty` becomes unset).
- Style and style-set APIs are mostly declarations, but `StyleSetHandle::Ptr` decodes a tagged pointer: low bit set means Servo, clear means Gecko. Callers then dispatch through inline methods defined elsewhere.
- Matrix code contains the densest inline control flow. It handles determinant/inversion failure, perspective projection, homogeneous-coordinate division, 4-plane clipping with bounded vertex output, fuzzy equality, singular checks, identity/translation tests, and rotation/skew mutation.
- Allocation helpers use fast/slow paths. `ArenaAllocator::Allocate` aligns nonzero sizes, tries the current arena chunk, allocates a new chunk if needed, and aborts on infallible OOM. `Clear` walks chunk links and frees each. `ArenaRefPtr::assignFrom` deregisters and registers with `nsPresArena` when moving across arenas.
- `nsRect` conversion helpers choose rounding direction based on whether the target is outside, inside, or nearest pixels; saturated union clamps dimensions to the coordinate limit.
- `nsFrameState` is an enum-backed bitfield with overloaded bitwise operators; many constants intentionally reuse bit positions for frame-class-specific state.

## State and Data Ownership

- JS handles and roots appear throughout: `RootedObject`, `RootedString`, `RootedScript`, `PersistentRooted*`, `MutableHandle*`, and `Handle*` tie API use to SpiderMonkey GC rooting rules.
- Compile options store a mix of borrowed pointers (`filename_`, `introducerFilename_`, `sourceMapURL_`) and rooted JS object/script/string references. `OwningCompileOptions` owns copied strings through methods defined outside this chunk.
- `JSAutoByteString` owns `mBytes` when initialized or encoded, frees it with `JS_free` in the destructor, and can clear via `js_free`.
- Error types track ownership flags: `JSErrorBase::ownsMessage_` controls message freeing, and `JSErrorReport::ownsLinebuf_` controls line buffer freeing.
- `PerformanceGroup` stores recent cycle/tick/CPOW counters, current iteration, active/use flags, owner stopwatch pointer, and manual `refCount_`.
- Principal and security objects carry refcounted XPCOM ownership through `nsCOMPtr`, `RefPtr`, and `already_AddRefed`; `BasePrincipal` stores CSP/preload CSP refs, origin atoms, origin attributes, kind, and initialization/domain flags.
- `StyleSheet` stores parent/next pointers, document and owning-node raw pointers, media as `RefPtr`, title string, parsing mode, backend type, disabled/document-association flags, and an inner `StyleSheetInfo*`.
- Graphics matrix structs expose raw component arrays via unions, so bindings must preserve layout and aliasing expectations.
- Arena state is centralized in linked arena chunks, free-list hashtables, and `mArenaRefPtrs` tracking object IDs for arena-held ref pointers.

## Dependencies

- SpiderMonkey dependencies include `JSContext`, `JSObject`, `JSFunction`, `JSScript`, `JSString`, `JS::Value`, `jsid`, `SourceBufferHolder`, `AutoObjectVector`, `OffThreadCompileCallback`, `JSErrorCallback`, `JSPrincipals`, `JSStructuredCloneReader/Writer`, and many handle/rooting templates defined earlier or outside this chunk.
- Mozilla core dependencies include `nsISupports`, `nsresult`, `nsIID`, `nsCID`, `nsAString`, `nsACString`, `nsString`, `nsCString`, `nsTArray`, `nsCOMPtr`, `RefPtr`, `already_AddRefed`, `ErrorResult`, `GlobalObject`, `Promise`, `Optional`, `Sequence`, `DictionaryBase`, and cycle collection support.
- Security/origin code depends on `nsIURI`, `nsIChannel`, `nsILoadContext`, `nsIDocShell`, `nsIDOMDocument`, `nsIContentSecurityPolicy`, `JS::MutableHandleValue`, and first-party-isolation prefs.
- Style and layout code depends on `StyleBackendType`, `css::SheetParsingMode`, `SheetType`, `LazyComputeBehavior`, `TreeMatchContext`, `EventStates`, `nsStyleContext`, `nsStyleSet`, `ServoStyleSet`, `nsPresContext`, `nsIDocument`, `nsINode`, `css::Rule`, `css::GroupRule`, `css::ImportRule`, `dom::MediaList`, `dom::CSSRuleList`, and `dom::SRIMetadata`.
- Graphics/math code depends on `Float`, typed point/rect/size classes, `UnknownUnits`, `Maybe`, `Some`, `Nothing`, `FuzzyEqualsMultiplicative`, `UnspecifiedNaN`, trigonometric C library calls, and numeric limits.
- Tail pixman declarations depend on external C ABI types and functions from pixman/cairo-renamed headers.

## Risks and Binding Concerns

- This chunk mixes declarations with inline implementation and generated/preprocessed line directives. Bindgen consumers need stable handling of namespaces, overloaded functions, default arguments, templates, deleted assignment operators, and final/override annotations.
- Many APIs expose raw pointer ownership conventions that are not visible in signatures. ArrayBuffer contents, encoded strings, error line buffers, XPCOM out parameters, arena allocations, and `already_AddRefed` returns require external ownership rules.
- Tagged pointer use in `StyleSetHandle::Ptr` assumes pointer alignment and low-bit availability. Misrepresenting `uintptr_t mValue` or downcast methods would break Gecko/Servo dispatch.
- `nsFrameState` reuses bit positions for type-specific states. Treating all enum constants as globally independent flags can produce misleading analyses.
- Matrix and rectangle helpers perform divisions by determinant, homogeneous `w`, depth, or scale factors after limited checks. Callers must respect singular and zero-depth constraints.
- Arena allocation is not thread-safe in this visible code and uses raw `malloc/free`, placement new, and manual registration of arena ref pointers.
- Security-sensitive principal methods depend on virtual implementations and origin-attribute equality rules outside this chunk; inline fast paths alone are not sufficient to understand full access-control behavior.

## Unresolved Cross-Chunk References

- Definitions of most `extern` SpiderMonkey APIs, compile-option copy helpers, `OwningCompileOptions` constructors/destructor/string-copying methods, `JSErrorBase::freeMessage`, `JSErrorReport::freeLinebuf`, `ForOfIterator` internals, async stack helpers, performance monitoring internals, and wasm/asm.js cache implementation are outside this range.
- Core type definitions for JS handles/roots, XPCOM base classes, strings, arrays, WebIDL dictionary machinery, cycle collection, DOM binding helpers, and refcounting macros are earlier chunks.
- `BasePrincipal` virtual implementations, `OriginAttributes` suffix/origin parsing bodies, first-party-isolation static storage, and principal serialization/destruction logic are outside this chunk.
- `StyleSheet` method bodies, Gecko/Servo stylesheet implementations, `StyleSetHandle::Ptr` forwarding method definitions, pseudo-element flag data, and style-rule mutation checks continue outside this chunk.
- Matrix helper bodies such as `Matrix::TransformBounds`, `Matrix::Rotation`, `NudgeToIntegers`, `SafeTangent`, and `FlushToZero` are declared or used here but implemented elsewhere.
- `nsIPresShell.h` continues after the chunk. The final visible section enters `pixman.h` and ends mid declaration at `_moz_pixman_f_transform_point_3d`, so the pixman API list is incomplete in this chunk.


### chunk_99a141ff8212_0012 lines 110512-119872

# Chunk Research: chunk_99a141ff8212_0012

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 110512-119872

## Scope

This chunk is a preprocessed slice of Mozilla/Stylo C++ headers embedded in the bindgen test fixture. It starts mid-`pixman.h`, moves through `nsRegion.h`, `Units.h`, most of `nsIPresShell.h`, font and timer/string helper declarations, `FramePropertyTable.h`, thread utility templates, style coordinate primitives, and ends inside `jsfriendapi.h` while expanding `js.msg`.

## APIs And Types

The opening section exposes Pixman drawing and geometry APIs under Mozilla-prefixed symbols:

- floating transform operations such as `_moz_pixman_f_transform_multiply`, scale/rotate/translate initialization and application, bounds checks, and identity initialization;
- repeat/filter/operator enums: `pixman_repeat_t`, `pixman_filter_t`, `pixman_op_t`;
- 16-bit and 32-bit region structs and operations, including init/fini, copy, intersect, union, subtract, inverse, containment, rectangle iteration, extents, reset, clear, and self-check;
- image creation/configuration APIs for solid fills, gradients, bit images, transforms, repeat/filter settings, alpha maps, component alpha, accessors, indexed images, raw data, format inspection, compositing, fill rectangles/boxes, glyph cache operations, and trapezoid/triangle rasterization.

`nsRegion` wraps `pixman_region32_t` in an RAII C++ class. Constructors initialize or copy a Pixman region, move operations transfer the raw `pixman_region32_t`, and the destructor calls `_moz_pixman_region32_fini`. Public operations include boolean region algebra (`And`, `Or`, `Xor`, `Sub`), containment/intersection queries, translation, inflation/scaling/transform declarations, simplification declarations, string conversion, edge visitation, bounds and area, and rectangle iteration. `RectIterator` stores the Pixman rectangle array returned by `_moz_pixman_region32_rectangles` and filters the special single empty rectangle case.

`mozilla::gfx::BaseIntRegion` and `IntRegionTyped<units>` provide typed wrappers around `nsRegion`. They convert typed integer rectangles/points/margins to untyped `nsRect`/`nsPoint`/`nsMargin`, forward all region algebra and query operations to `mImpl`, and enforce pixel unit tags through `static_assert(IsPixel<units>::value)`. `Units.h` then defines pixel unit tags and many coordinate, point, size, rect, margin, region, scale factor, and matrix typedefs for CSS, layout device, layer, render target, screen, parent layer, and desktop coordinate spaces.

`nsIPresShell` dominates the middle of the chunk. It is an abstract interface/state holder for presentation shell lifecycle, frame allocation, document/style/frame manager access, reflow, flushing, scrolling, selection, event dispatch, painting, rendering, pointer capture, resolution handling, refresh observers, visibility tracking, style sheet notifications, and memory accounting. Inline helpers manage frame arena allocation/freeing, flush predicates, refresh observer routing, canvas background color, painting flags, and many boolean state flags. The class also declares static capture/pointer APIs and stores core state such as `mDocument`, `mPresContext`, `mStyleSet`, `mFrameConstructor`, `mViewManager`, `mFrameArena`, `mSelection`, `mFrameManager`, `mReflowContinueTimer`, weak frame lists, `mResolution`, flush flags, font-size-inflation settings, and static `gCaptureInfo`.

Font-related APIs include `FontFamilyName`, `FontFamilyList`, OpenType feature constants, `gfxFontFeature`, `gfxAlternateValue`, reference-counted `gfxFontFeatureValueSet`, `gfxFontVariation`, and `nsFont`. The code covers generic family classification, family-list stringification and case-insensitive containment, font feature/alternate hash storage, and the large value object for font style, variant, weight, stretch, size, feature settings, variation settings, and language override.

Timer, observer, string, widget, and frame-property APIs appear as supporting declarations. `nsIObserver`, `nsITimerCallback`, and `nsITimer` are XPCOM-style abstract interfaces with generated `COMTypeInfo` IID declarations. `nsCRT` wraps NSPR string functions (`PL_strcmp`, `PL_strncmp`, `PL_strcasecmp`, etc.) and ASCII classification helpers. `nsIWidgetListener` declares window, paint, composite, resize, activation, and event callbacks. `mozilla::FramePropertyTable` defines typed frame property descriptors, value storage, destructor callbacks, has/get/set/remove/delete operations, cache fields for the last frame/entry, and `FrameProperties`/`ConstFrameProperties` facade classes.

`nsThreadUtils.h` contributes thread and runnable utilities:

- XPCOM interfaces for cancelable, idle, incremental, named, runnable, event target, thread manager, and thread objects;
- `mozilla::IndexSequence` and `mozilla::Tuple` templates used to unpack stored method arguments;
- thread creation and dispatch functions (`NS_NewThread`, `NS_NewNamedThread`, `NS_DispatchToMainThread`, `NS_ProcessNextEvent`, etc.);
- refcounted base classes `IdlePeriod`, `Runnable`, `CancelableRunnable`, and `IncrementalRunnable`;
- `NS_NewRunnableFunction` and a family of `NewRunnableMethod` templates, including owning/non-owning and cancelable/non-cancelable variants;
- parameter-storage adapter templates that decide whether runnable arguments are copied, referenced, moved, stored as `RefPtr`, or passed as raw pointers;
- `nsRevocableEventPtr`, `nsThreadPoolNaming`, `nsAutoLowPriorityIO`, and `NS_SetMainThread`.

The tail begins style constants and value containers. `nsStyleConsts.h` supplies strongly typed CSS/layout enums such as basic shape, box alignment/orientation/packing/sizing, clear/float, geometry box, fill rule, hyphenation, display type, and grid track breadth. `nsStyleCoord` defines `nsStyleUnit`, `nsStyleUnion`, a refcounted `Calc` value, and APIs for scalar CSS values. Inline methods manage units, conversion predicates, getters, reference-counted calc ownership, copy/reset semantics, and side/corner arrays via `nsStyleSides` and `nsStyleCorners`.

The final part enters SpiderMonkey friend APIs. It declares JS engine internals and helper functions for object/prototype operations, telemetry callbacks, gray GC tracing, dump/debug utilities, source hooks, weak map tracing, shadow object/string layout access, reserved slot accessors, string flattening/copying helpers, recursion-limit checks, code coverage/profiling APIs, DOM callbacks, cross-compartment wrapper nuking filters, DOM proxy expando metadata, and date helpers. It ends while expanding the `JSErrNum` enum from `js.msg`.

## Control Flow

Most code in this chunk is declarations or inline forwarding logic rather than standalone algorithms. Important visible control-flow patterns are:

- `nsRegion` region algebra dispatches directly to Pixman C functions; `Xor` is implemented as `(A - B) union (B - A)` through two temporary `nsRegion` objects.
- `nsRegion::Copy(nsRect)` clears the Pixman region for empty rectangles and otherwise resets from a converted `pixman_box32_t`.
- `BaseIntRegion` mirrors `nsRegion` control flow but converts typed geometry before forwarding and converts results back to typed rectangles or regions.
- `nsIPresShell::FlushPendingNotifications` first calls `NeedFlush`; only if needed does it call the virtual `DoFlushPendingNotifications`. `NeedFlush` combines explicit style/layout flags, display-level flush requests, throttled animation flushes, and `mInFlush`.
- `nsIPresShell` allocation helpers always record allocation/free events and skip arena freeing while `mIsDestroying` is true.
- `FontFamilyName::AppendToString` switches on family type; `Convert` maps known generic names to enum values and otherwise returns an unquoted named family.
- `FontFamilyList` scans arrays for first/default generics, may move the first non-cursive/fantasy generic to the front, serializes comma-separated family lists, and performs case-insensitive named-family containment checks.
- `FramePropertyTable` public templates reinterpret typed property values to and from `void*`, then call internal untyped methods. `PropertyValue::DestroyValueFor` chooses either a value-only destructor or a frame-aware destructor.
- Runnable method templates store receiver, member function pointer, and typed argument storage; `Run` checks that the receiver still exists before applying stored arguments through tuple index expansion. `Cancel`/`Revoke` null the receiver.
- `nsStyleCoord::Reset` releases `Calc` pointers only for `eStyleUnit_Calc`; `InitWithValue` increments calc references when copying calc values.
- JS friend inline helpers often reinterpret public opaque JS pointers into `js::shadow` structs to read fields or slots directly; setters use barriers when existing or new slot values are GC things.

## State And Ownership

State ownership is concentrated in wrapper and interface objects:

- Pixman regions are manually initialized/finalized; `nsRegion` owns `pixman_region32_t mImpl` and must maintain Pixman lifetime discipline across copy, move, assignment, and destruction.
- `nsRegion::Impl() const` returns a non-const pointer through `const_cast`, so logically const methods may call Pixman APIs requiring mutable pointers.
- `BaseIntRegion` owns an `nsRegion mImpl`, while `IntRegionTyped` adds only type tagging and conversion helpers.
- `nsIPresShell` owns or references many long-lived layout objects through `nsCOMPtr`, `RefPtr`, raw pointers, weak pointers, static capture records, bitfields, and timer/frame lists. The chunk shows interface state but not constructor/destructor implementations.
- `gfxFontFeatureValueSet`, `nsStyleCoord::Calc`, and runnable base classes use Mozilla reference-counting macros expanded into visible `AddRef`/`Release` methods.
- `FramePropertyTable` stores arbitrary per-frame values in `void*` slots, sometimes embedding small values by `memcpy` into pointer-sized storage. `PropertyValue` can also encode an array through a special `!mProperty && mValue` representation.
- Runnable method helpers distinguish owning receivers (`RefPtr<ClassType>`) from non-owning receivers (`ClassType*`), with revocation clearing the stored receiver.
- `nsStyleCoord` owns calc values through refcounted pointers in `mValue.mPointer`; scalar units store integers or floats in the union.
- JS friend APIs expose shadow-layout reads that depend on SpiderMonkey object/string memory layout remaining compatible with the declared `shadow` structs.

## Dependencies

This chunk depends heavily on prior declarations from earlier chunks:

- Mozilla foundational types: `nscoord`, `nsresult`, `nsRect`, `nsPoint`, `nsSize`, `nsMargin`, `nsCString`, `nsString`, `nsAString`, `nsACString`, `nsTArray`, `AutoTArray`, `RefPtr`, `nsCOMPtr`, `already_AddRefed`, `Maybe`, `WeakPtr`, `Atomic`, `MallocSizeOf`, `TimeStamp`, `FalseType`, `TrueType`, `EnableIf`, `Conditional`, `Forward`, `Move`, type traits, and assertion/crash macros.
- Pixman scalar and geometry types defined before the chunk: `pixman_bool_t`, `pixman_fixed_t`, `pixman_color_t`, `pixman_point_fixed_t`, `pixman_line_fixed_t`, `pixman_transform_t`, and opaque `pixman_image_t`.
- Layout/frame/event/style classes forward declared or defined elsewhere: `nsIFrame`, `nsIDocument`, `nsIContent`, `nsPresContext`, `nsViewManager`, `nsView`, `nsFrameManager`, `nsFrameSelection`, `nsCSSFrameConstructor`, `nsIScrollableFrame`, `nsDisplayList`, `nsDisplayListBuilder`, `WidgetEvent`, `WidgetGUIEvent`, `WidgetPointerEvent`, `EventStates`, `StyleSheet`, and related DOM/layers/gfx types.
- NSPR and XPCOM support: `PRUint32`, `PRIntn`, `PRThread`, `PRIntervalTime`, `PL_str*` functions, `nsIID`, generated `COMTypeInfo`, and `nsISupports`.
- SpiderMonkey public and private types: `JSContext`, `JSObject`, `JSString`, `JSAtom`, `JSLinearString`, `JSFlatString`, `JSScript`, `JSCompartment`, `JSPrincipals`, `JS::Value`, `JS::Handle*`, `JS::MutableHandle*`, `JS::Zone`, `JS::AutoCheckCannotGC`, `JS::AutoIdVector`, `JS::RootingContext`, `JSNative`, `js::Class`, `js::ClassOps`, `FreeOp`, and GC tracing types.

## Risks And Bindgen-Relevant Notes

- This is a preprocessed fixture with many `#line` transitions and macro expansions. Bindgen consumers must preserve source location mapping while ignoring preprocessor-only artifacts such as empty `do { } while (0)` assertion remnants.
- `nsRegion` exposes a non-trivial C++ RAII wrapper around a C struct; copy/move constructors and destructor are visible, but many member implementations are only declared. Bindgen may need to decide whether to generate opaque bindings rather than attempting safe value semantics.
- Pixman region/image/glyph APIs use raw pointers, manual lifetime, and mutable out-parameters. Incorrect nullability or ownership assumptions would be risky.
- `FramePropertyTable::ReinterpretHelper` stores small values in `void*` using `memcpy` and asserts only on size. This is intentionally low-level and not type-safe at the ABI boundary.
- Runnable method templates are complex variadic C++11 code with SFINAE, member-function traits, smart-pointer detection, and tuple/index-sequence expansion. These templates are difficult for binding generators and are not direct C ABI surfaces.
- `nsStyleCoord` uses a tagged union plus refcounted pointer ownership. Copy/reset ordering matters: resetting a calc unit releases the pointer, and initializing/copying a calc unit adds a reference.
- JS friend APIs intentionally pierce opaque JS engine abstractions with `reinterpret_cast` into `shadow` structs. These are layout-sensitive, version-coupled declarations and high risk for external consumers.
- Many abstract XPCOM interfaces expose pure virtual methods and generated IID constants. Bindgen output must handle virtual classes, inheritance, and hidden visibility attributes conservatively.
- The chunk ends mid-enum expansion of `JSErrNum`, so any report or parser treating this chunk alone as syntactically complete would be wrong.

## Unresolved Cross-Chunk References

- The chunk starts after earlier Pixman transform/vector/type declarations; complete Pixman struct definitions and fixed-point helpers must be resolved from previous chunks.
- Several `nsRegion` methods are declared but not defined here: pixel conversion, inflation, area, scaling, transforms, simplification, edge visitation, string conversion, containment for another region, and rectangle intersection.
- `nsIPresShell` constructor, most virtual implementations, static storage definitions, and helper implementations such as `SetNeedStyleFlush`, refresh observer internals, font-size inflation recomputation, pointer capture maps, and mouse capture state are outside this chunk.
- `FramePropertyTable` internal methods (`SetInternal`, `GetInternal`, `RemoveInternal`, `DeleteInternal`, `DeleteAllForEntry`, `DeleteAllFor`, `DeleteAll`) are declared but not implemented in the visible range.
- Thread utility base methods (`Runnable::Run`, `Cancel`, `SetDeadline`, `GetName`, dispatch functions, thread creation functions) are declarations only.
- `nsStyleCoord`, `nsStyleSides`, and `nsStyleCorners` have many non-inline constructors/operators/getters/setters declared here but implemented elsewhere.
- The SpiderMonkey friend API declarations depend on prior JS public headers and continue past the chunk; the `JSErrNum` enum is incomplete at line 119872.


### chunk_6fc09c11d492_0013 lines 119873-129707

# Chunk Research: chunk_6fc09c11d492_0013

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`  
Line range: 119873-129707

## Scope And Provenance

This chunk is a preprocessed slice of Mozilla/SpiderMonkey and DOM binding headers embedded in the oversized `stylo.hpp` bindgen test input. Preprocessor line markers show the chunk begins inside `jsfriendapi.h`, moves through generated DOM binding support for `ImageBitmapBinding.h`, `CallbackObject.h`, `ScriptSettings.h`, `nsJSEnvironment.h`, `xpcpublic.h`, and ends inside GCC libstdc++ deque internals pulled by `CycleCollectedJSContext.h`.

The content is mostly declarations, inline helpers, generated union wrappers, XPCOM interface declarations, and low-level layout-sensitive C++ templates. It is important for bindgen because it presents many C++ features and ABI-sensitive patterns: nested namespaces, deleted copy operations, unions with placement construction, bitfields, virtual interfaces, `static_assert` layout checks, overloaded functions, inline reinterpret casts, ref-counting macros expanded into methods, and standard-library templates.

## APIs And Types Visible In This Chunk

The chunk starts with the tail of the `JSErrNum` enumeration, covering parser, WebAssembly, proxy, structured clone, debugger, internationalization, regexp, typed object, typed array, Atomics, DOM proxy/window, module, promise, iterator, and async generator message constants. The enum closes with `JSErr_Limit`, and `js::GetErrorMessage(void*, unsigned)` is declared as the formatter lookup API.

`js::AutoStableStringChars` is an RAII-style helper for stabilizing a `JSString` as either Latin-1 or two-byte character data. It stores a rooted string, a union of raw character pointers, optional owned bytes, and a `State` enum. Public APIs initialize from a `JSString`, query encoding, expose `mozilla::Range` views, and optionally transfer ownership to the caller. Private helpers handle inline storage detection and copying/inflation.

`js::ErrorReport` wraps exception report population. It owns or references a `JSErrorReport`, stores rooted JS state (`RootedString`, `RootedObject`), stable string chars, filename/toString byte buffers, and exposes `init`, `report`, and `toStringResult`. It depends on varargs helpers and a telemetry reporting hook.

`js::Scalar::Type` enumerates typed-array and SIMD scalar kinds. Inline helpers `byteSize`, `isSignedIntType`, `isSimdType`, and `scalarByteSize` switch on the scalar type and crash on invalid cases.

Typed-array and ArrayBuffer C APIs include constructors (`JS_NewInt8Array`, `JS_NewArrayBuffer`, `JS_NewSharedArrayBuffer`, `JS_NewDataView`), conversion constructors from JS arrays or buffers, predicates (`JS_IsTypedArrayObject`, `JS_IsArrayBufferObject`, `JS_IsDetachedArrayBufferObject`, `JS_IsDataViewObject`), length/offset/byte-length accessors, raw data accessors guarded by `JS::AutoCheckCannotGC`, detach APIs, and unwrapping helpers in namespace `js`. Inline `js::Get*ArrayLengthAndData` helpers read a reserved slot and object private pointer to return length, sharedness, and native data pointer.

JIT-facing WebIDL call wrappers are declared as `JSJitGetterCallArgs`, `JSJitSetterCallArgs`, and `JSJitMethodCallArgs`, with function pointer typedefs for getter, setter, and method ops. `JSJitInfo` is a compact metadata record containing an op union, proto/inlinable metadata, depth/native op data, and packed bitfields for operation type, alias set, return type, infallibility, movability, slot caching, typed-method status, and slot index. The file asserts its size is exactly one pointer plus two `uint32_t`s. `JSTypedMethodJitInfo` extends this with argument type metadata.

Function and property-id helpers include `FunctionObjectToShadowFunction`, `FunctionObjectIsNative`, `GetFunctionObjectNative`, `FUNCTION_VALUE_TO_JITINFO`, `SET_JITINFO`, `JSID_FROM_BITS`, `NON_INTEGER_ATOM_TO_JSID`, `JSID_IS_ATOM`, `JSID_TO_ATOM`, and `js::IdToValue`. These are low-level bit/layout conversion helpers for JS engine internals.

Script and runtime integration APIs include `ScriptEnvironmentPreparer`, `PrepareScriptEnvironmentAndInvoke`, `SetScriptEnvironmentPreparer`, CTypes activity callbacks plus `AutoCTypesActivityCallback`, `AllocationMetadataBuilder`, `SetAllocationMetadataBuilder`, allocation metadata access, element-adder forwarding, global script execution, with-environment lookup, saved-frame lookup, function error reporting, argument conversion, window proxy class/setup APIs, window/window-proxy predicates and conversions, Intl constructor registration, access validation, and compartment valid-access pointers.

Profiling APIs define `NativeProfiler`, `GCHeapProfiler`, and `MemProfiler`. `MemProfiler` owns runtime/GC heap profiler pointers and static native-profiler state, exposes `start`/`stop`, and inlines sampling/removal/mark/sweep/move hooks guarded by an active-profiler atomic count.

DOM binding string and typed-array helpers include `mozilla::dom::binding_detail::FakeString`, which mimics `nsString` layout and can rebind, share, truncate, void, allocate, and expose itself as an `nsAString`; `TypedArrayObjectStorage`, `TypedArray_base`, `TypedArray`, `ArrayBufferView_base`, concrete typedefs for JS typed-array views and buffers, `TypedArrayCreator`, `TypedArrayRooter`, nullable rooter specialization, and `RootedTypedArray`.

`UnionMember<T>` provides placement-new storage for generated union alternatives. The `ImageBitmapBinding.h` region defines `ImageBitmapFormat`, `ChannelPixelLayoutDataType`, enum value tables, `ToJSValue` overloads, cycle-collection hooks for an image-source union, `ChannelPixelLayout` dictionary methods, and generated union classes for `HTMLImageElementOrHTMLVideoElementOrHTMLCanvasElementOrBlobOrImageDataOrCanvasRenderingContext2DOrImageBitmapOrArrayBufferViewOrArrayBuffer`. Both non-owning and owning variants are present, with `RawSetAs*`, `SetAs*`, `Is*`, `GetAs*`, `TrySetTo*`, `Uninit`, `Destroy*`, `ToJSVal`, and `TraceUnion` APIs.

Proxy and wrapper APIs include `js::BaseProxyHandler`, `ProxyValueArray`, `ProxyDataLayout`, proxy private/extra slot accessors, `ProxyOptions`, `NewProxyObject`, `RenewProxyObject`, `AutoEnterPolicy`, `AutoWaivePolicy`, `WrapperOptions`, `Wrapper`, `CrossCompartmentWrapper`, `OpaqueCrossCompartmentWrapper`, `SecurityWrapper`, and wrapper utility functions such as `UncheckedUnwrap`, `CheckedUnwrap`, `UnwrapOneChecked`, `ReportAccessDenied`, `NukeCrossCompartmentWrapper`, `RemapWrapper`, `RemapAllWrappersForObject`, and `RecomputeWrappers`.

Callback and script-environment support includes `HoldJSObjects`/`DropJSObjects` dispatch helpers, `TaskCategory`, `DispatcherTrait`, `nsIGlobalObject`, JS debugger builder/entry-monitor declarations, `AutoJSAPI`, `AutoEntryScript`, `AutoIncumbentScript`, `AutoNoJSAPI`, `AutoJSContext`, `AutoSafeJSContext`, `AutoSlowOperation`, `nsIScriptContext`, `nsIOffThreadScriptReceiver`, `nsIScriptGlobalObject`, NSPR time functions, XPConnect interfaces, and `nsIArray`.

Window and preferences interfaces include `nsIURI`, DOM window interface stubs, `nsPIDOMWindow<T>` with inner/outer window subclasses, inline window helpers, popup-control RAII, `nsIPrefBranch`, `nsIPrefService`, `nsIPrefBranch2`, `nsIPrefBranchInternal`, and `mozilla::Preferences`. `Preferences` exposes service lifecycle, typed getters/setters, observers/callbacks, var caches, default-pref access, serialization helpers, and static service/root branch state.

XPCOM/XPConnect public APIs include `xpc::Scriptability`, XBL/addon scope helpers, Xray/wrapper predicates, cached wrapper lookup, gray-object and cycle-collector helpers, `XPCStringConvert`, string-to-JS-value conversion overloads, compartment/global/window lookup, memory-report stats extras, script error reporting types (`ErrorBase`, `ErrorNote`, `ErrorReport`), automation detection, JS runtime hooks, `nsJSContext`, JS environment startup/shutdown, `AsyncErrorReporter`, `nsIJSArgArray`, `CallbackObject`, `CallbackObjectHolder`, `RootedCallback`, and `CallbackFunction`.

The final part enters `js/Conversions.h` and libstdc++ internals. JS conversion helpers provide fast paths for `ToBoolean`, `ToNumber`, integer-width conversions, `ToString`, `ToObject`, and double-to-integer bit conversions. The libstdc++ portion includes `std::__uninitialized_*` helpers and starts `std::_Deque_iterator` definitions.

## Control Flow

Most control flow is inline defensive branching around type checks, state checks, and RAII cleanup:

- Scalar helpers switch on `js::Scalar::Type` and either return byte/sign/SIMD metadata or crash on invalid types.
- Typed-array accessors read reserved slots and object private data directly; higher-level `TypedArray_base` lazily computes length/data/sharedness and gates `Data()`/`Length()` to return null/zero for shared-memory arrays unless `AllowShared` APIs are used.
- Generated union setters either reuse the current active arm or call `Uninit()` before placement-constructing the new arm. `Uninit()` switches over `mType` and dispatches to the matching `Destroy*` method.
- Proxy access policy construction calls handler `enter` only when a security policy is present, records enter/leave state, and may report access denial if denied without a pending exception.
- Script/API RAII classes push script-settings stack entries, initialize JS requests/compartments, expose `ReportException`, `StealException`, `PeekException`, and clear pending exceptions, then unwind in destructors.
- `MemProfiler` sample hooks return immediately when no profiler is active, then retrieve a profiler and call the relevant virtual method if present.
- `XPCStringConvert::StringBufferToJSVal` first checks a zone-local cache, then creates a maybe-external JS string, updates cache state only when the external string path succeeds, and reports ownership back via `sharedBuffer`.
- `CallbackObject` constructors optionally capture async stack state, initialize JS heap references, and hold JS objects with the cycle collector. `DropJSObjects` clears JS references before dropping hold registration. `CallbackObjectHolder` packs a WebIDL-vs-XPCOM discriminator bit into a pointer-sized field and releases the current ref in assignment/destruction.
- JS conversion helpers have fast paths for already-typed `JS::Value`s and delegate to slow conversion functions otherwise. Double-to-integer conversion uses bit-level exponent/sign handling.
- Standard-library uninitialized algorithms use try/catch cleanup around placement construction for non-trivial types and delegate to `copy`/`fill` for trivial assignable cases.

## State And Ownership

Important state visible in this chunk includes rooted JS objects/strings (`JS::Rooted*`, `JS::Heap`, `JS::TenuredHeap`, `PersistentRooted*`), raw SpiderMonkey object layout pointers, XPCOM ref-counted members (`nsCOMPtr`, `RefPtr`, `OwningNonNull`), generated union discriminants (`mType`), packed pointer flags in `CallbackObjectHolder`, and global/static service pointers in `Preferences` and `MemProfiler`.

Several structures deliberately mirror external ABI layouts:

- `FakeString` asserts offsets against `nsString` internals.
- `JSJitInfo` relies on strict packing and size assertions.
- Proxy helpers reinterpret `JSObject` memory at fixed offsets.
- Function helpers reinterpret `JSObject`/`JSFunction` as `js::shadow::Function`.
- `nsPIDOMWindow<T>` uses reinterpret casts between templated base, inner, and outer window forms.

Ownership rules are mixed and context-sensitive. Some APIs return raw pointers borrowed from JS engine objects, some transfer ownership via `already_AddRefed`, some hold cycle-collected JS references until explicitly dropped, and some require `JS::AutoCheckCannotGC` to protect raw buffer access. Generated union `RawSetAs*` methods assume the caller knows the current state is safe, whereas `SetAs*` methods destroy the previous arm first.

## Dependencies

This chunk depends on large parts of the Mozilla platform and SpiderMonkey API surface: JS engine core types (`JSContext`, `JSObject`, `JSString`, `JSScript`, `JS::Value`, `Handle`, `MutableHandle`, `Rooted`, `AutoCheckCannotGC`, `AutoIdVector`, `CompartmentOptions`, `Zone`), internal `js::shadow` and proxy classes, XPCOM base types and macros (`nsISupports`, `nsresult`, `nsIID`, `nsCOMPtr`, `RefPtr`, `already_AddRefed`, cycle-collection participants), Gecko DOM types, `mozilla::Maybe`, `Atomic`, `Range`, `UniquePtr`, `MallocSizeOf`, `ErrorResult`, and NSPR time types.

The generated binding code also depends on previous and later chunks for many definitions not visible here, including `DictionaryBase`, `EnumEntry`, `AllTypedArraysBase`, `AllOwningUnionBase`, `NonNull`, `OwningNonNull`, `DOMString`, `ErrorResult`, `nsWrapperCache`, `AutoEnterOOMUnsafeRegion`, `ElementAdder`, `Class`, `JSValueType`, `JSErrorReport`, `JSErrorNotes`, and concrete DOM classes such as `ImageBitmap`, `HTMLImageElement`, and `CanvasRenderingContext2D`.

The tail depends on libstdc++ headers and builtins (`std::iterator_traits`, allocators, `std::_Construct`, `std::_Destroy`, type traits, exception handling, and deque iterator internals), which are pulled into the preprocessed test through Mozilla headers rather than authored in `stylo.hpp`.

## Risks For Bindgen And Consumers

The biggest bindgen risk is volume and C++ feature breadth. This slice combines SpiderMonkey internals, Gecko generated WebIDL classes, XPCOM interfaces, macro-expanded ref-counting/cycle-collection code, packed bitfields, overloaded methods, templates, virtual inheritance-like interface surfaces, placement-new union storage, deleted copy operations, and libstdc++ internals. Any parser limitation around these constructs can affect generated Rust bindings even if the declarations are not directly consumed.

Several APIs expose raw memory or ABI-sensitive layout. `GetObjectPrivate`, reserved-slot reads, proxy data layout casts, shadow function casts, and `JSID_FROM_BITS` assume SpiderMonkey internal representations. Bindings that expose these naively could suggest unsafe direct use from Rust without the same engine invariants.

GC and rooting requirements are prominent. Typed-array raw data access requires no-GC scopes; callback objects must be held/dropped with cycle collection; `CallbackOrNull` exposes gray JS objects to active JS; and string conversion can transfer `nsStringBuffer` ownership to a JS external string. Missing these constraints in generated bindings could produce use-after-free, GC-moving, or ownership bugs.

Generated unions rely on precise active-arm tracking. The distinction between `RawSetAs*` and `SetAs*`, and the obligation to call the correct `Destroy*`, is visible but not enforced by C ABI bindings. Rust consumers would need a safe wrapper or should treat these as opaque.

Ref-counting and XPCOM ownership is easy to misrepresent. Many methods return `already_AddRefed`, many interfaces are pure virtual, and macro-expanded `AddRef`/`Release` implementations appear inline. Incorrect binding generation around ownership or object construction/destruction would be hazardous.

The chunk ends in the middle of standard-library deque definitions. This creates cross-chunk parsing sensitivity: template and namespace scopes continue beyond line 129707, so a chunk-local view cannot prove all standard-library declarations are complete.

## Unresolved Cross-Chunk References

- The opening `JSErrNum` enum begins before line 119873; this chunk only contains its tail and cannot identify the enum declaration start or all earlier constants.
- `jsfriendapi.h` definitions for many declared extern functions, JS engine core types, `JSErrorFormatString`, `JSString`, `JSLinearString`, `JSAutoByteString`, `JSErrorReport`, proxy/window helpers, and `MemProfiler` static members are outside this chunk.
- DOM binding classes referenced by the `ImageBitmap` union are forward-declared here but defined elsewhere.
- Generated owning union methods (`RawSetAs*`, `SetAs*`, `TrySetTo*`, `Destroy*`, `TraceUnion`) are mostly declared but not defined in this chunk.
- `BaseProxyHandler` and wrapper classes expose many virtual methods whose implementations are outside this chunk.
- `AutoJSAPI`, script settings, XPConnect, preferences, `nsJSContext`, and callback setup lifecycle implementations are declared here but resolved elsewhere.
- `BindingUtils.h`, `ToJSValue.h`, and `CycleCollectedJSContext.h` continue after the chunk; the libstdc++ deque iterator definition is incomplete at the chunk boundary.


### chunk_0ff8bb21b227_0014 lines 129708-142412

# Chunk Research: chunk_0ff8bb21b227_0014

Source: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 129708-142412

## Scope

This chunk begins mid-definition in libstdc++ deque iterator helpers, continues through large preprocessed portions of GCC 6.3.1 `<deque>`, `<vector>`, `<vector<bool>>`, and `<queue>`, then enters Mozilla headers for deferred finalization, `SegmentedVector`, `CycleCollectedJSContext`, and generated DOM prototype/constructor ID tables. It ends inside the generated `PrototypeTraits` specialization for `ScreenOrientation`, so the final trait body is incomplete in this chunk.

## APIs and Types

### `std::_Deque_iterator` helpers and `std::deque`

The first visible APIs are non-member operators and optimized algorithms for `_Deque_iterator`:

- Relational operators `<`, `>`, `<=`, `>=` compare by node pointer first, then current element pointer when both iterators are in the same node.
- Iterator difference computes a segmented distance using `_S_buffer_size()`, node distance, and per-node offsets.
- `operator+(ptrdiff_t, iterator)` delegates to iterator addition.
- Specialized `fill`, `copy`, `copy_backward`, `move`, and `move_backward` overloads operate directly over deque nodes.

`_Deque_base<_Tp, _Alloc>` owns the segmented storage map and allocator plumbing. Its visible state is `_M_impl`, a `_Deque_impl` with `_M_map`, `_M_map_size`, `_M_start`, and `_M_finish`. It allocates element nodes with `_M_allocate_node`, deallocates them with `_M_deallocate_node`, allocates the map through a rebound allocator, and exposes `_M_initialize_map`, `_M_create_nodes`, and `_M_destroy_nodes`.

`deque<_Tp, _Alloc>` exposes the standard public container API: constructors, assignment, iterators, capacity, element access, push/pop, emplace, insert, erase, resize, clear, swap, allocator access, and relational operators. Private/protected helpers include `_M_default_initialize`, `_M_fill_initialize`, `_M_range_initialize`, `_M_push_back_aux`, `_M_push_front_aux`, `_M_pop_back_aux`, `_M_pop_front_aux`, `_M_range_insert_aux`, `_M_insert_aux`, `_M_fill_insert`, `_M_default_append`, `_M_new_elements_at_front`, `_M_new_elements_at_back`, `_M_reserve_map_at_front/back`, `_M_reallocate_map`, `_M_replace_map`, and destruction helpers.

### `std::vector` and `std::vector<bool>`

`_Vector_base<_Tp, _Alloc>` manages contiguous allocation through `_Vector_impl`, whose state is `_M_start`, `_M_finish`, and `_M_end_of_storage`. It provides allocator access, `_M_allocate`, `_M_deallocate`, and `_M_create_storage`.

`vector<_Tp, _Alloc>` exposes the standard vector API: constructors, copy/move/initializer-list assignment, `assign`, iterators, size/capacity, `resize`, `reserve`, `shrink_to_fit`, indexing, `at`, `front`, `back`, `data`, `push_back`, `emplace_back`, `pop_back`, `emplace`, `insert`, `erase`, `swap`, and `clear`. Internal helpers cover dispatch between integral/count and iterator/range overloads, range initialization, fill/default initialization, range insertion, append, capacity growth via `_M_check_len`, erase-at-end, move assignment by allocator propagation/equality, and data pointer normalization.

The chunk also contains the specialized bit-vector support:

- `_Bit_reference` represents a proxy reference to one bit in an unsigned long word.
- `_Bit_iterator_base`, `_Bit_iterator`, and `_Bit_const_iterator` traverse bit positions.
- `_Bvector_base` and `vector<bool, _Alloc>` store packed bits using `_Bit_type` words and proxy references.
- `hash<std::vector<bool, _Alloc>>` is declared.

### `std::queue` and `std::priority_queue`

`queue<_Tp, _Sequence = deque<_Tp>>` is a container adaptor over protected member `c`. Public APIs include constructors, allocator-aware constructors, `empty`, `size`, `front`, `back`, `push`, `emplace`, `pop`, `swap`, relational operators, and `uses_allocator`.

`priority_queue<_Tp, _Sequence = vector<_Tp>, _Compare = less<...>>` stores protected `c` and `comp`. Constructors build heap state with `std::make_heap`; `push`/`emplace` append and `std::push_heap`; `pop` calls `std::pop_heap` then removes the last element. It exposes `empty`, `size`, `top`, `push`, `emplace`, `pop`, `swap`, and `uses_allocator`.

### Mozilla deferred finalization

`mozilla::DeferredFinalize` declares:

- `DeferredFinalizeAppendFunction`, returning an accumulated pointer list.
- `DeferredFinalizeFunction`, accepting a slice count and opaque data, returning completion status.
- `DeferredFinalize(DeferredFinalizeAppendFunction, DeferredFinalizeFunction, void*)`.
- `DeferredFinalize(nsISupports*)`.

These APIs are later used by `CycleCollectedJSContext` through similarly named member functions and a deferred-finalizer table.

### `mozilla::SegmentedVector`

`SegmentedVector<T, IdealSegmentSize, AllocPolicy>` is a linked-list-backed segmented container using `AllocPolicy`.

Visible nested types and APIs:

- `SegmentImpl<SegmentCapacity>` derives from `LinkedListElement`, stores `mLength`, and uses an aligned raw storage union for `T` elements.
- `Append` placement-news an element into a segment and increments `mLength`.
- `PopLast` destroys the last element and decrements `mLength`.
- `SegmentedVector::Append` allocates a new segment when the last segment is missing or full, inserts it into `mSegments`, and forwards construction.
- `InfallibleAppend` wraps `Append` and release-asserts success.
- `Clear` pops all segments, calls each segment destructor, and frees memory.
- `GetLast`, `PopLast`, and `PopLastN` operate on the tail segment(s).
- `IterImpl` walks segment by segment with `Done`, `Get`, and `Next`.
- `SizeOfExcludingThis` and `SizeOfIncludingThis` report allocation sizes via `MallocSizeOf`.

State is a single `mozilla::LinkedList<Segment> mSegments`; segment storage owns constructed `T` objects manually.

### Cycle collection / JS context integration

Forward declarations include `nsCycleCollectionNoteRootCallback`, `nsIException`, `nsIRunnable`, `nsThread`, `nsWrapperCache`, and `js::Class`.

`JSGCThingParticipant` and `JSZoneParticipant` derive from `nsCycleCollectionParticipant`. They override root/unlink/unroot/delete methods as no-ops in this preprocessed output, declare `TraverseNative`, and return class names.

`CycleCollectorResults` is a small stats struct with `Init()` setting GC/CC flags and counters: forced GC, merged zones, manual trigger, visited/freed refcounted and GCed counts, freed JS zones, and slice count.

`CycleCollectedJSContext` is the main API-heavy class in this chunk. It declares:

- Protected construction/destruction and `Initialize`.
- Size accounting and unmarking helpers.
- Virtual extension hooks for additional native roots, gray roots, GC callbacks, OOM callbacks, and large allocation failure callbacks.
- Promise microtask queues using `std::queue<nsCOMPtr<nsIRunnable>>`.
- GC description/traversal helpers for JS things, zones, native roots, and child references.
- Static callbacks for tracing, GC, nursery collection, OOM, context operations, incumbent globals, promise job enqueueing, and promise rejection tracking.
- Stable/metastable state processing APIs.
- `DeferredFinalizeType` and `FinalizeDeferredThings`.
- `OOMState` with `OK`, `Reporting`, `Reported`, and `Recovered`.
- JS holder registration/removal, pending exception APIs, queue accessors, GC/zone participant accessors, root traversal, gray-bit validation, forced garbage collection, nursery wrapper tracking, deferred finalization, heap dumping, and task/microtask lifecycle hooks.
- Pure virtual hooks `PrepareForForgetSkippable`, `BeginCycleCollectionCallback`, `EndCycleCollectionCallback`, and `DispatchDeferredDeletion`.
- `AutoDisableMicroTaskCheckpoint`, an RAII helper that toggles the context microtask-checkpoint-disabled flag.
- Public `mUncaughtRejections`, `mConsumedRejections`, and `mUncaughtRejectionObservers`.

Private state includes participant singletons, `JSContext*`, previous GC callbacks, a hashtable of JS holders, `DeferredFinalizerTable`, pending exception, owning thread, stable/metastable event arrays, recursion and stable-state flags, OOM states, two `SegmentedVector` nursery object collections, zones waiting for GC, and an `EnvironmentPreparer` implementing `js::ScriptEnvironmentPreparer`.

Free functions include `TraceScriptHolder`, `AddToCCKind`, and `GetBuildId`. `AddToCCKind` returns true for JS trace kinds Object, Script, Scope, and RegExpShared.

### DOM generated prototype metadata

The chunk includes generated namespace blocks for:

- `mozilla::dom::prototypes::id::ID`, an enum of prototype IDs beginning at `_ID_Start = 0` and ending with `_ID_Count`.
- `mozilla::dom::constructors::id::ID`, an enum beginning at `prototypes::id::_ID_Count`.
- `mozilla::dom::namedpropertiesobjects::id::ID`, beginning at `constructors::id::_ID_Count` and currently containing `Window`.
- `typedef id::ID ID` aliases in each namespace.
- Static assertions that prototype IDs fit into `JSJitInfo::protoID` and inheritance depth fits into `JSJitInfo::depth`.
- `template <prototypes::ID PrototypeID> struct PrototypeTraits;` plus 577 visible explicit specializations from `ANGLE_instanced_arrays` through the opening of `ScreenOrientation`.

Each visible `PrototypeTraits` specialization contains only an enum constant `Depth`, mapping a prototype ID to its inheritance-chain depth. Depths range from zero for root-like interfaces and non-inheriting objects to higher values such as SVG text-related interfaces.

## Control Flow

The STL portions use normal container control flow with allocator-aware exception handling:

- Deque initialization loops over map nodes and constructs/fills elements node-by-node. Catch blocks destroy already-constructed ranges and rethrow.
- Deque push/emplace at either end uses a fast path when the current node has capacity and an auxiliary path when a new node or map slot is required.
- Deque middle insert/erase chooses whether to shift elements toward the front or back based on the position relative to half the size.
- Deque map reallocation either re-centers existing node pointers inside the existing map or allocates a larger map, copies node pointers, frees the old map, and updates iterator node pointers.
- Vector growth and insertion paths dispatch by iterator category, allocate new storage when needed, construct/move/copy elements, and clean up on exceptions.
- `priority_queue` maintains heap invariants by routing construction through `make_heap`, insertion through `push_heap`, and removal through `pop_heap`.

Mozilla-specific control flow:

- `SegmentedVector::Append` lazily allocates and links a segment only when needed; failed allocation returns false unless wrapped by `InfallibleAppend`.
- `SegmentedVector::Clear` and `PopLastN` repeatedly unlink segments, explicitly destroy contained objects, and free segment memory.
- `CycleCollectedJSContext` is mostly declarations in this chunk, but visible APIs indicate callback-driven control flow between SpiderMonkey GC hooks, cycle collector traversal, promise/microtask queues, stable-state queues, and deferred finalization.
- DOM prototype metadata is compile-time/static data: enum sequencing and template specialization lookup, not runtime algorithmic flow.

## State and Ownership

- Deque owns a map of node pointers plus segmented element nodes. Its iterators carry node and in-node cursor pointers, so state consistency depends on `_M_start`, `_M_finish`, and map/node allocation staying synchronized.
- Vector owns one contiguous allocation represented by start/finish/end-of-storage pointers.
- `vector<bool>` owns packed bit words and exposes proxy references rather than real `bool&`.
- `queue` and `priority_queue` own their underlying protected containers by value.
- `SegmentedVector` owns linked segments allocated through `AllocPolicy`; each segment owns manually constructed `T` values in raw aligned storage.
- `CycleCollectedJSContext` owns or references a large amount of GC and event state: JS context pointer, participant objects, persistent JS roots, XPCOM strong pointers, hashtables, stable/metastable event queues, promise microtask queues, OOM states, and nursery wrapper tracking vectors.
- DOM prototype and constructor IDs are ordered enum state consumed by generated binding code and JIT metadata.

## Dependencies

This chunk depends on earlier/later declarations for many types and helpers:

- libstdc++ allocator traits, iterator traits, uninitialized algorithms, heap algorithms, `initializer_list`, `reverse_iterator`, `move`, `forward`, exception helpers, and container helper traits.
- `_Deque_iterator` internals defined before the chunk start.
- Mozilla allocation and container primitives: `MallocAllocPolicy`, `InfallibleAllocPolicy`, `LinkedList`, `LinkedListElement`, `AlignedElem`, `AlignmentFinder`, forwarding helpers, `MallocSizeOf`, `nsTArray`, `nsDataHashtable`, `nsTHashtable`, `RefPtr`, `nsCOMPtr`, `already_AddRefed`, and hash key types.
- XPCOM and cycle collector types: `nsISupports`, `nsCycleCollectionParticipant`, `nsCycleCollectionTraversalCallback`, `nsCycleCollectionNoteRootCallback`, `nsScriptObjectTracer`, `nsresult`, and `nsIException`.
- SpiderMonkey types and callbacks: `JSRuntime`, `JSContext`, `JSTracer`, `JSObject`, `JSString`, `JS::GCCellPtr`, `JS::Zone`, `JS::TraceKind`, `JS::RootingContext`, `JS::PersistentRooted`, `JS::GCVector`, `JS::BuildIdCharVector`, GC callback types, handle types, and promise rejection state.
- DOM binding metadata: `JSJitInfo`, including `protoID` and `depth` fields.

## Risks and Bindgen-Relevant Notes

- The line range starts and ends mid-construct. The first visible code assumes `_Deque_iterator` was fully defined earlier; the final `PrototypeTraits<ScreenOrientation>` specialization is incomplete and must be merged with the following chunk for an exact body.
- Much of the chunk is preprocessed standard library implementation detail. Bindgen may parse many internal templates and private implementation structures unless allowlisting or opaque handling filters them.
- `std::vector<bool>` uses proxy references, packed word storage, and bit iterators; treating it like a normal contiguous `bool` vector would be incorrect.
- `SegmentedVector` uses manual placement construction/destruction in raw aligned storage. Any generated layout assumptions must account for the storage union, alignment assertion, and linked-list base class.
- `CycleCollectedJSContext` has many raw pointers and callback entry points crossing JS engine, XPCOM, and cycle collector ownership systems. The declarations alone do not encode lifetime rules.
- `AutoDisableMicroTaskCheckpoint` assumes `CycleCollectedJSContext::Get()` returns a valid context and restores a previous boolean state at destruction.
- `DeferredFinalizeFunction` and `DeferredFinalizeAppendFunction` use `void*` data and function-pointer keys. Type safety is external to this declaration.
- Generated DOM enum ordering is semantically important because constructor IDs start at prototype `_ID_Count`, and named-property object IDs start at constructor `_ID_Count`.
- The `PrototypeTraits` depth table is generated data; missing or mismatched specializations would affect binding inheritance metadata and static assertions.

## Unresolved Cross-Chunk References

- `_Deque_iterator` definition and earlier deque helper operators are before line 129708.
- Later code after line 142412 completes `PrototypeTraits<prototypes::id::ScreenOrientation>` and continues the remaining generated trait table.
- Definitions for most `CycleCollectedJSContext` methods are not in this chunk.
- Implementations for `JSGCThingParticipant::TraverseNative`, `JSZoneParticipant::TraverseNative`, `TraceScriptHolder`, and `GetBuildId` are outside this chunk.
- Concrete definitions of Mozilla allocation policies, linked-list primitives, XPCOM smart pointers, hashtables, SpiderMonkey callback types, and `JSJitInfo` are outside this chunk.


### chunk_b9c6027b850c_0015 lines 142413-153672

# Chunk Research: chunk_b9c6027b850c_0015

Source: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 142413-153672

## Scope

This chunk is a preprocessed slice of Gecko/DOM binding headers embedded in `stylo.hpp`. It begins inside the generated `PrototypeTraits` specialization table, includes DOM binding support types from `DOMJSClass.h`, `DOMJSProxyHandler.h`, `Exceptions.h`, `RootedDictionary.h`, and then pulls in a large part of `nsIDocument.h` plus supporting XPCOM/service/expiration/profiler/JS utility headers. It ends at the close of `mozilla::dom::ProtoAndIfaceCache`.

## APIs And Types

- Generated DOM prototype metadata: many `template <> struct PrototypeTraits<prototypes::id::...>` specializations assign a `Depth` enum for interfaces from `ScriptProcessorNode` through `mozRTCSessionDescription`; `NamesOfInterfacesWithProtos(unsigned int)` is declared immediately after the table.
- DOM binding class metadata:
  - `ResolveOwnProperty`, `EnumerateOwnProperties`, `DeleteNamedProperty`, and `PropertyEnabled` callback typedefs.
  - `ConstantSpec`, `PrefableDisablers`, `Prefable<T>`, `NativePropertiesN<N>`, `NativePropertiesHolder`, and `NativePropertyHooks`.
  - `DOMObjectType`, `DOMJSClass`, and `DOMIfaceAndProtoJSClass`, including helpers `IsInstance`, `IsInterfacePrototype`, `FromJSClass`, and `ToJSClass`.
  - Global prototype/cache helpers: `DOMGlobalHasProtoAndIFaceCache`, `HasProtoAndIfaceCache`, and `GetProtoAndIfaceCache`.
- DOM proxy support:
  - `BaseDOMProxyHandler` extends `js::BaseProxyHandler` with property descriptor, key enumeration, prototype, watch/unwatch hooks, plus pure virtual `ownPropNames` and `getOwnPropDescriptor`.
  - `DOMProxyHandler` adds define/delete/preventExtensions/isExtensible/set/custom-set behavior and expando object management.
  - `ShadowingDOMProxyHandler`, `IsDOMProxy`, `GetDOMProxyHandler`, `GetArrayIndexFromId`, `IsArrayIndex`, and overloads of `FillPropertyDescriptor`.
- Exception and rooting helpers:
  - XPCOM interfaces `nsIStackFrame` and `nsIException`.
  - DOM exception functions `Throw`, `ThrowAndReport`, `ThrowExceptionObject`, `CreateException`, `GetCurrentJSStack`, and `exceptions::CreateStack`.
  - `NonRefcountedDOMObject`.
  - `RootedDictionary<T>` and `NullableRootedDictionary<T>` as `JS::CustomAutoRooter` wrappers.
- Document and parser/service dependencies:
  - `nsIDocumentObserver`, `nsILoadGroup`, `nsIRequestObserver`, `nsIStreamListener`, `nsITokenizer`, `nsIDTD`, `nsIParser`, `nsIServiceManager`, `nsIFactory`, `nsIUUIDGenerator`, `nsURIHashKey`, `UseCounter`, content-list factory functions, and `nsExpirationTracker`.
- Main document abstraction:
  - `nsIDocument : nsINode, mozilla::dom::DispatcherTrait` dominates the chunk.
  - Public APIs cover document loading, URI/base URI/referrer/CSP/HSTS state, character set and content type, shell and BFCache access, parent/subdocument links, viewport, anonymous content, selector cache, stylesheets, style backend selection, script globals, window IDs, fullscreen/pointer lock/orientation, observer/update/load notification, parser reset, XML declaration, type checks, element creation, security/channel state, property tables, lifecycle/destruction/onload, links, geometry queries, mutation dispatch bookkeeping, external resources, visibility/activity/event suppression, static clone/template/import handling, preloading, warnings/use counters, Web IDL document APIs, XPath/touch APIs, font sets, tracking scripts, intersection observers, task dispatch, and flash/third-party classification.
  - Nested/related types include `PageUnloadingEventTimeStamp`, `SelectorCacheKey`, `SelectorCache`, `ExternalResourceLoad`, `DeprecatedOperations`, `DocumentWarnings`, `DocumentTheme`, `ElementCallbackType`, `FrameRequestCallbackList`, and many internal enums/bitsets.
  - State fields include URI/referrer/base/load group pointers, HSTS table, style loaders/sheets, node info manager, image/font/animation resources, activity observers, property tables, collections, timestamps, dozens of bitfield flags, ready/style/type/visibility enums, script globals, channels, shell/cache pointers, counters, callback arrays, weak tracking nodes, use-counter bitsets, doc group, and script tracking hash.
  - Factory functions declared after the class include `NS_NewHTMLDocument`, `NS_NewXMLDocument`, `NS_NewSVGDocument`, `NS_NewImageDocument`, `NS_NewVideoDocument`, `NS_NewDOMDocument`, `NS_NewXBLDocument`, and `NS_NewPluginDocument`.
  - Inline `nsINode` owner-document helpers are defined against `nsIDocument`.
- Profiling and JS utilities:
  - Gecko profiler free functions for init/shutdown/start/stop/pause/resume, backtraces, profile export, thread register/sleep/wake, JS interrupt callback, time/logging, markers, OOP profile coordination, and buffer info.
  - `js::ProfileEntry` stores sampled stack entries with CPP/JS flags, category flags, labels, dynamic strings, stack/script pointer, line/PC data, and tracing support.
  - `mozilla::detail::ThreadLocal<T>` simplified thread-local wrapper.
  - `ProfilerMarker`, `ProfilerLinkedList<T>`, `ProfilerSignalSafeLinkedList<T>`, and `PseudoStack`, with fixed `mStack[1024]`, pending markers, sleep state, JS sampling state, and context integration.
  - Memory reporter interfaces `nsIMemoryReporterCallback`, `nsIMemoryReporter`, `nsIFinishReportingCallback`, and `nsIMemoryReporterManager`, plus distinguished amount registration functions and tab-size callbacks.
  - RAII helpers: `SamplerStackFrameRAII`, `SamplerStackFrameDynamicRAII`, `GeckoProfilerInitRAII`, `GeckoProfilerThreadSleepRAII`, `GeckoProfilerThreadWakeRAII`, `GeckoProfilerTracingRAII`, and `AutoProfilerRegister`.
  - `GeckoProfilerReporter`.
  - `nsJSUtils` static helpers and nested `ExecutionContext` for JS compile/execute/module evaluation, plus `AssignJSString`, `AssignJSFlatString`, and `nsAutoJSString`.
- XPCOM/XPConnect and binding helpers:
  - `nsIClassInfo`, `nsIXPCScriptable`, `nsXPCClassInfo`, `xpcObjectHelper`, and `qsObjectHelper`.
  - `nsWrapperCache` inline methods for wrapper exposure, live-wrapper checks, tracing decisions, and wrapper marking.
  - Binding utilities `UnwrapArg`, `ThrowInvalidThis`, `IsDOMClass`, `IsDOMIfaceAndProtoClass`, `UnwrapDOMObject`, `UnwrapPossiblyNotInitializedDOMObject`, `GetDOMClass`, `UnwrapDOMObjectToISupports`, `IsDOMObject`, `UnwrapObject`, and `IsConvertibleToDictionary`.
  - `ProtoAndIfaceCache` with `ArrayCache` and `PageTableCache`, plus public `EntrySlotIfExists`, `EntrySlotOrCreate`, `EntrySlotMustExist`, `Trace`, and `SizeOfIncludingThis`.

## Control Flow

- `PrefableDisablers::isEnabled` short-circuits on non-exposed globals, disabled flag, secure-context mismatch, and optional runtime enabled callback. `Prefable<T>::isEnabled` fast-paths when `disablers` is null.
- DOM class/prototype helpers are mostly reinterpret-cast based adapters from JS engine class pointers to DOM-specific metadata. `HasProtoAndIfaceCache` first checks the JS global class flag before reading the reserved cache slot.
- `GetArrayIndexFromId` fast-paths integer jsids, treats the interned `length` id as not an array index, rejects non-atoms and likely lowercase property names, then asks SpiderMonkey to parse an atom string as an array index.
- `FillPropertyDescriptor` overloads centralize descriptor object/value/attributes/getter/setter initialization.
- `nsExpirationTracker` maintains generational arrays. `AddObjectLocked` starts a timer on the first object in a generation, records generation/index in each object's `nsExpirationState`, and appends. `RemoveObjectLocked` swaps the last object into the removed slot. `MarkUsedLocked` moves old-generation objects to the newest generation. `AgeOneGenerationLocked` expires a generation by repeatedly calling `NotifyExpiredLocked`, compacts it, and rotates `mNewestGeneration`. Low-memory observer ages all generations.
- `nsIDocument::PageUnloadingEventTimeStamp` is RAII: it sets the unload timestamp only if currently null, and clears it on destruction only if this object set it. Many `nsIDocument` methods are inline accessors/mutators; pure virtual methods delegate behavior to concrete document subclasses.
- `SelectorCache` lazily initializes via `GetSelectorCache()` and uses an expiration tracker to drop cached selector lists.
- Fullscreen, pointer lock, orientation, load/update notification, style updates, and resource/preload methods are declared here but implemented elsewhere; control flow is visible mainly as virtual dispatch and simple state guards.
- `mozAutoSubtreeModified` calls `MutationEventDispatched` on the previous owner before replacing target/owner, then calls `WillDispatchMutationEvent` for the new owner.
- Profiler flow:
  - `profiler_call_enter` asserts global profiler state, fetches `tlsPseudoStack`, pushes a `ProfileEntry` if a stack exists, and returns the stack handle.
  - `profiler_call_exit` asserts profiler state and pops only when the handle is non-null.
  - `PseudoStack::push` handles overflow by incrementing `mStackPointer` without writing beyond the fixed array; `stackSize` clamps to array length.
  - JS sampling transitions are atomic request states consumed by `pollJSSampling`, which enables/disables SpiderMonkey profiling stack integration.
  - Sleep handling uses atomic compare/exchange to decide whether a sleeping thread's last sample can be duplicated.
- `nsAutoJSString::init` converts strings directly, object values to the literal `"[Object]"`, and other values through `JS::ToString`.
- `UnwrapObject` checks whether a JS object is a DOM class; if not, it attempts checked wrapper unwrapping, then validates the prototype chain depth against `PrototypeTraits<PrototypeID>::Depth` before extracting the native private slot.
- `ProtoAndIfaceCache` selects storage in the constructor based on `Kind`: `WindowLike` uses a dense `ArrayCache`; `NonWindowLike` uses lazily allocated fixed-size pages. Public methods dispatch to the active union arm based on `mKind`.

## State And Data Layout

- Prototype depths are compile-time constants attached to generated `prototypes::id` enum values. They are consumed later by `UnwrapObject` for native type checks.
- `NativePropertiesN<N>` stores up to seven property categories as compact bitfields plus an array of `Trio` records containing prefables, ids, and specs. Static asserts fix its ABI-size expectations.
- `DOMJSClass` embeds `js::Class` first, then interface-chain metadata, hooks, global/prototype callbacks, and cycle-collection participant. `DOMIfaceAndProtoJSClass` similarly embeds `js::Class` first and stores object type, prototype id, depth, hooks, stringifier text, and parent-prototype getter.
- DOM proxy objects reserve proxy slot 0 for expandos; the binding utilities assert that the DOM object slot matches proxy private slot 0.
- `nsIDocument` is state-heavy and mixes owning/ref-counted pointers (`RefPtr`, `nsCOMPtr`), weak pointers (`nsWeakPtr`, raw document/window pointers), hashtables, bitsets, arrays, and bitfields. Bindgen consumers should expect a very large opaque C++ class surface rather than stable POD-like layout.
- `nsExpirationState` uses 4 bits for generation and 28 bits for index; `nsExpirationTracker` requires `2 <= K <= 15`.
- `ProfileEntry` stores volatile fields because profiler sampling can inspect entries asynchronously. `PseudoStack` has a fixed 1024-entry stack and signal-safe marker list guard.
- `ProtoAndIfaceCache::PageTableCache` uses 16-entry pages and an array sized from `kProtoAndIfaceCacheCount`; missing pages mean missing cache entries.

## Dependencies

- SpiderMonkey JS engine types and APIs: `JSContext`, `JSObject`, `JSClass`, `js::Class`, `JS::Handle`, `JS::MutableHandle`, `JS::Heap`, `JS::Value`, `JSTracer`, `JSScript`, `jsbytecode`, `JS::PropertyDescriptor`, proxy handlers, compartments, wrappers, atom/string helpers, GC marking, profiling stack functions, and JS compilation/module APIs.
- Gecko DOM binding generated namespaces: `mozilla::dom::prototypes`, `constructors`, `namedpropertiesobjects`, `DocumentBinding`, `ElementCreationOptionsOrString`, `VisibilityState`, `FlashClassification`, and numerous DOM classes.
- XPCOM fundamentals: `nsISupports`, `nsresult`, `nsIID`, `nsCID`, `nsCOMPtr`, `RefPtr`, `already_AddRefed`, `nsCOMPtr_helper`, `CallQueryInterface`, `do_QueryInterface`, service/component manager helpers, memory reporters, observer service, timers, event targets, and refcount macros expanded into declarations.
- Gecko layout/content types: `nsINode`, `Element`, `nsIContent`, style sheets/loaders, pres shell/context, docshell/window types, channels/load groups, parser interfaces, principals, URI types, mutation observers, property tables, animation/image/font resources, and media/query/touch/XPath types.
- Mozilla utility types: `Array`, `ArrayLength`, `Atomic`, `TimeStamp`, `Maybe`, `UniquePtr`, `Vector`, `LinkedList`, `MallocSizeOf`, `DebugOnly`, `TaskCategory`, logging, services, and `std::bitset`.
- Standard and system dependencies appear through preprocessed includes, notably libstdc++ `bitset`, `stdlib.h`, `FILE`, `va_list`, `memset`, and `abort`.

## Risks And Bindgen Notes

- This range is preprocessed C++ with many macros expanded into `do { } while (0)` assertion shells, attributes, table-driven QI declarations, bitfield declarations, and static asserts. Rust bindgen output may be noisy and sensitive to compiler/target ABI details.
- The chunk starts in the middle of a `PrototypeTraits` specialization sequence and ends exactly at a class close; the preceding primary template, enum declarations, and following binding utility declarations are outside this chunk.
- `DOMJSClass::FromJSClass` and related helpers rely on `js::Class` being the first field and use reinterpret casts. Layout changes outside this chunk would be ABI-sensitive.
- `NativePropertiesN<N>` uses compact bitfields and reinterpret upcasts to `NativePropertiesN<7>`; this is fragile for automatic layout translation.
- `ProtoAndIfaceCache` stores a tagged union of owning raw pointers. Correctness depends on `mKind`; a binding that treats both union arms as live would be wrong.
- `PageTableCache::EntrySlotMustExist` assumes the page already exists; the assertion macro is stripped to an empty block here, so null dereference risk is only visible by control-flow inspection.
- `PseudoStack` and `ProfileEntry` are intentionally sampled asynchronously; volatile fields, atomics, and signal-safe list access are semantic requirements, not incidental qualifiers.
- Many `nsIDocument` methods are pure virtual and many fields are protected/private. Generated bindings should avoid assuming constructibility or direct field stability.
- `nsURIHashKey::HashKey` hashes URI specs and ignores errors from `GetSpec`, while equality calls `Equals`; hash/equality behavior depends on external URI implementations.
- Several helpers assume main-thread or profiler-global invariants and call crash/abort paths when violated; preprocessor expansion obscures those invariants.

## Unresolved Cross-Chunk References

- Definitions for the generated `prototypes::id`, `constructors::id`, `namedpropertiesobjects::id`, primary `PrototypeTraits` template, and earlier prototype specializations are outside this chunk.
- Implementations for most declared virtual/document APIs live in concrete document classes outside this range.
- The concrete definitions of `nsINode`, `DispatcherTrait`, `nsWrapperCache`, `nsXPCOMCycleCollectionParticipant`, `TraceCallbackFunc`, `ParentObject`, and many DOM classes are outside this chunk.
- `DocumentBinding` declarations referenced near the `nsIDocument` include boundary depend on generated binding code outside this range.
- SpiderMonkey functions used by DOM/proxy/profiler helpers are external to this file slice.
- Profiler globals `gPS` and `tlsPseudoStack` are declared here but initialized/owned elsewhere.
- `ProtoAndIfaceCache` depends on cache index continuity enforced by the static assert; the enum definitions proving that continuity are not visible here.


### chunk_c16ac5c87ace_0016 lines 153673-164169

# Chunk Research: chunk_c16ac5c87ace_0016

Source: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 153673-164169

## Scope

This chunk is a preprocessed slice crossing several Mozilla/Gecko headers embedded in `stylo.hpp`. It begins in `mozilla/dom/BindingUtils.h`, continues through generated DOM binding support (`ToJSValue.h`, `WindowBinding.h`, `ElementBinding.h`, `DOMRectBinding.h`, `IntersectionObserverBinding.h`), layout/presentation headers (`ScrollbarStyles.h`, `nsPresContext.h`, `DisplayItemClip.h`, `nsIScrollableFrame.h`), gfx logging and APZ metadata (`mozilla/gfx/Logging.h`, `FrameMetrics.h`), and ends mid-enumeration in `nsCSSKeywordList.h`.

Most code is declarations and inline/template glue used by bindgen to model WebIDL, XPCOM, JSAPI, layout, scrolling, and style types. The chunk contains important ownership, wrapper, rooting, compartment, and scroll-state invariants even where executable bodies are small.

## APIs And Types

### DOM binding cache and wrapper utilities

- `AllocateProtoAndIfaceCache`, `TraceProtoAndIfaceCache`, and `DestroyProtoAndIfaceCache` manage `ProtoAndIfaceCache` instances stored in reserved slots on DOM globals.
- `CreateInterfaceObjects`, `DefineProperties`, `DefineUnforgeableMethods`, `DefineUnforgeableAttributes`, `DefineConstants`, `Constructor`, and Xray helpers are declared as central binding setup and cross-compartment property APIs.
- Trait templates detect native capabilities:
  - `NativeHasMember<T>` detects `GetParentObject` and `WrapObject`.
  - `IsSmartPtr<T>` detects a `get()` method.
  - `IsRefcounted<T>` detects `AddRef` and `Release`, with an `nsISupports` static assertion.
- JS wrapping helpers include `MaybeWrapStringValue`, `MaybeWrapObjectValue`, `MaybeWrapObjectOrNullValue`, `MaybeWrapNonDOMObjectValue`, `MaybeWrapNonDOMObjectOrNullValue`, and `MaybeWrapValue`.
- DOM reflector creation flows through `binding_detail::DoGetOrCreateDOMReflector`, `GetOrCreateDOMReflector`, and `GetOrCreateDOMReflectorNoWrap`.
- New non-wrapper-cached objects are wrapped by overloads of `WrapNewBindingNonWrapperCachedObject` for raw/refcounted pointers, `nsAutoPtr`, smart pointers, and references.
- XPCOM fallback wrapping uses `NativeInterface2JSObjectAndThrowIfFailed`, `HandleNewBindingWrappingFailure`, `WrapObject`, `WrapNativeISupports`, `WrapNativeFallback`, `WrapNativeHelper`, and `FindAssociatedGlobal`.
- GC integration is represented by `SequenceTracer`, `SequenceRooter`, `RecordRooter`, `RootedUnion`, and `NullableRootedUnion`.
- Global construction uses `CreateGlobalOptions<T>`, a specialization for `nsGlobalWindow`, and `CreateGlobal<T, GetProto>`.
- Object lifetime helpers include `BindingJSObjectCreator`, `DeferredFinalizerImpl`, `DeferredFinalizer`, `AddForDeferredFinalization`, `PreserveWrapper`, and `GetCCParticipant`.

### Conversion and WebIDL generated glue

- `FindEnumStringIndexImpl` and `FindEnumStringIndex` convert JS strings to enum indices using `EnumEntry` tables.
- `ConvertJSValueToString`, `ConvertJSValueToUSVString`, `ConvertIdToString`, and `ConvertJSValueToByteString` provide WebIDL string conversion.
- `ToJSValue` overloads cover strings, booleans, integers, floats, doubles, callback objects, `nsWrapperCache` objects, typed arrays, `nsISupports`, smart pointers, dictionaries, rooted/heap JS values, JS objects, `nsresult`, `ErrorResult`, owning unions, raw pointers, `Promise`, C arrays, and Gecko arrays.
- `ExternalOrWindowProxy` and `OwningExternalOrWindowProxy` are generated union wrappers for `External` or `nsPIDOMWindowOuter*`/`RefPtr<nsPIDOMWindowOuter>`.
- Dictionaries in this chunk include `IdleRequestOptions`, `ScrollOptions`, `ScrollToOptions`, `ScrollIntoViewOptions`, `DOMRectInit`, `IntersectionObserverEntryInit`, and `IntersectionObserverInit`.
- Callback wrappers include `FrameRequestCallback`, `IdleRequestCallback`, and `IntersectionCallback`, plus fast binding-detail variants.
- Binding namespaces expose generated APIs for `ChromeWindowBinding`, `WindowBinding`, `ElementBinding`, `DOMRectBinding`, `DOMRectReadOnlyBinding`, `IntersectionObserverBinding`, and `IntersectionObserverEntryBinding`.

### Layout, presentation, scrolling, and geometry

- `ScrollbarStyles` stores overflow/scroll behavior and scroll snap style fields; helpers compare all fields, detect both-direction hidden scrollbars, and resolve smooth-scroll behavior.
- `nsPresContext` is declared with many presentation-state APIs: shell/document access, style managers, media feature changes, zoom, font preferences, unit conversion, viewport scrollbar state, bidi state, theme/UI changes, paint invalidation, restyle/reflow counters, interruption, root/document flags, and many protected update hooks.
- `nsRootPresContext` extends `nsPresContext` with root-only paint timers, plugin geometry update handling, will-paint observers, and DOM generation tracking.
- `DisplayItemClip` describes rectangular and rounded-rect clips and exposes clipping, intersection, region, path, movement, comparison, and serialization helpers.
- `nsIScrollbarMediator` defines scrollbar operation callbacks for page/whole/line scrolling, thumb movement, visibility, scrollbar activity, side, and repaint suppression.
- `FrameMetrics`, `ScrollSnapInfo`, `LayerClip`, `ScrollMetadata`, `ScrollableLayerGuid`, and `ZoomConstraints` model async panning/zooming metadata, scroll generation state, display ports, clipping, scroll parents, container scrolling, APZ disable flags, and zoom bounds.
- `nsIScrollableFrame` is a pure virtual scrolling interface that combines geometry queries, scroll commands, listener management, async scroll/APZ state, display-port decisions, metadata computation, snap info, drag scrolling, and root scroll-frame identification.
- `DOMRectReadOnly`, `DOMRect`, and `DOMRectList` expose DOM geometry wrappers, XPCOM interfaces, parent tracking, JS wrapping, mutable rectangle fields, and indexed list access.

### Messaging, prefs, logging, and style keyword data

- `nsIMessageListener`, `nsIMessageListenerManager`, `nsIMessageSender`, `nsIMessageBroadcaster`, `nsISyncMessageSender`, message-manager globals, frame/process script loaders, and content/process message managers are XPCOM-style abstract interfaces with COM IID metadata.
- `AutoRestore<T>` is a small RAII helper that saves a referenced value and restores it on destruction.
- NSPR environment functions `PR_GetEnv`, `PR_GetEnvSecure`, `PR_SetEnv`, and `PR_DuplicateEnvironment` are declared.
- `StaticPresData` and `LangGroupFontPrefs` provide global/static font preference and border-width storage.
- libstdc++ `basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream` internals are included because gfx logging depends on `std::stringstream`.
- `mozilla::gfx::Logging` defines log levels, `LogReason`, `BasicLogger`, `CriticalLogger`, `LogForwarder`, `NoLog`, `LogOptions`, `Hexa`, `Log<L, Logger>`, `DebugLog`, `WarningLog`, `CriticalLog`, and tree logging helpers.
- `StyleComplexColor` models CSS colors that may be numeric, currentcolor, or auto.
- The chunk ends in `nsCSSKeyword` enumeration data generated from `nsCSSKeywordList.h`; the enum is not complete in this chunk.

## Control Flow

- Proto/interface cache lifecycle is simple but stateful: allocation creates a `ProtoAndIfaceCache`, stores it into a reserved slot, tracing retrieves it only when present, and destruction deletes it only if the global advertises a cache.
- Value wrapping branches on JS value kind and compartment/zone:
  - Strings outside the context zone call `JS_WrapValue`.
  - Objects outside the context compartment call `JS_WrapValue`.
  - Same-compartment DOM objects may be outerized via `TryToOuterize`.
  - Symbols are marked cross-zone instead of wrapped.
- `DoGetOrCreateDOMReflector` first uses an existing native wrapper, otherwise requires the native to plausibly be a DOM binding and calls `value->WrapObject`. It then decides whether to outerize or wrap into the current compartment based on same-compartment status, native type, and the no-wrap/wrap policy.
- `WrapNewBindingNonWrapperCachedObject` unwraps wrapper scopes with `js::CheckedUnwrap`, enters the unwrapped compartment, wraps any supplied prototype, calls native `WrapObject`, transfers ownership for `nsAutoPtr` inputs, then returns a JS value wrapped into the caller compartment.
- Enum conversion converts the input to a JS string, inspects Latin1 vs two-byte storage under `AutoCheckCannotGC`, performs length and byte/code-unit comparison against an `EnumEntry` table, and either returns the found index or invokes the fatal/nonfatal `EnumValueNotFound` specialization.
- Sequence and record tracing recursively dispatches by element category: raw JS object/value roots, nested sequences, dictionaries, typed arrays, owning unions, nullable values, and records. Rooter classes choose the active union member by a local enum.
- `FindAssociatedGlobal` wraps or reuses a native wrapper, finds the cross-compartment global, and optionally maps into XBL scope.
- `BindingJSObjectCreator` uses destructor cleanup as a failure guard: if initialization has not succeeded, reserved/proxy private slot zero is cleared to avoid leaving a JS object pointing at an owned native.
- Deferred finalization appends native pointers into segmented vectors of the right smart-pointer flavor, then pops and releases a requested slice until the vector is empty.
- `CreateGlobal` installs a global trace hook, creates a JS global, enters its compartment, stores the native in reserved slot zero, AddRefs the native, sets the wrapper cache, allocates the proto/interface cache, optionally initializes standard classes, splices the generated prototype, and makes the prototype immutable.
- Callback `Call` helpers establish a `CallSetup`, convert `this` values with `ToJSValue` when needed, propagate conversion failure through `ErrorResult`, and delegate to private JS-call implementations.
- `nsPresContext` inline setters frequently update state and schedule follow-up work. Examples: visible-area changes set `mPendingViewportChange` and post media-feature updates; font-size and zoom setters trigger style/media recalculation; RAII `InterruptPreventer` temporarily disables interrupt state and restores it on destruction.
- `FrameMetrics` computations derive composited CSS sizes/rects from composition bounds and zoom, expand scrollable rects to at least composited size, calculate scroll range, update scroll offset/generation state, and tag scroll updates as main-thread, pending, user-action, or restore.
- `Log` lazily builds a `std::stringstream` message only if the selected logger says output is enabled; destruction flushes, optional prefixes and crash actions are added during initialization/write.

## State And Ownership

- DOM binding state is stored in JS reserved slots, wrapper caches, `JS::Heap<JSObject*>` caches, `JS::Rooted` handles, and native smart pointers.
- Ownership is type-directed:
  - Refcounted WebIDL natives use `RefPtr`.
  - XPCOM `nsISupports` uses `nsCOMPtr` or reinterpret casts in specialized paths.
  - Non-refcounted DOM objects use `nsAutoPtr` or the `OwnedNative` fallback inside `BindingJSObjectCreator`.
  - `already_AddRefed` is downcast by `StrongOrRawPtr`.
- Generated unions store an explicit `mType` plus a `UnionMember` union; `Uninit` dispatches to the matching destructor and resets the tag.
- Dictionary and callback objects expose `TraceDictionary`, `TraceUnion`, and `Trace` hooks to keep embedded JS references visible to GC.
- `nsPresContext` owns or references a large amount of presentation state: document, shell, device context, refresh driver, managers, theme, timers, color/font prefs, viewport geometry, text/full zoom, interaction timestamps, invalidation transactions, telemetry scroll metrics, and many compact bitfield flags.
- `FrameMetrics` and `ScrollMetadata` are value types with equality operators and many setters/getters. State is used across process/layer boundaries and is friend to `IPC::ParamTraits`.
- `DOMRect` stores mutable doubles for x/y/width/height; `DOMRectList` stores `RefPtr<DOMRect>` entries and a parent `nsISupports`.
- `StyleComplexColor` uses `mForegroundRatio` sentinels: `0` for numeric color and `255` for currentcolor; `mIsAuto` is orthogonal.

## Dependencies

- Heavy SpiderMonkey JSAPI dependence: `JSContext`, `JSObject`, `JS::Value`, rooted/handle/mutable handles, compartments, zones, ids, strings, wrappers, proxies, classes, native functions, global creation, tracing, standard-class initialization, and prototype operations.
- Gecko DOM/XPCOM dependence: `nsISupports`, `nsWrapperCache`, `nsIGlobalObject`, `nsGlobalWindow`, `nsPIDOMWindowInner/Outer`, `nsIVariant`, `nsIInterfaceRequestor`, `nsIJSID`, `nsIXPConnectWrappedJS`, `AutoEntryScript`, XPCOM message manager interfaces, and cycle collection participants.
- WebIDL generated infrastructure: `DictionaryBase`, `CallbackFunction`, `CallSetup`, `ErrorResult`, `IgnoredErrorResult`, `EnumEntry`, `Prefable`, `NativeProperties`, `NativePropertyHooks`, `ProtoAndIfaceCache`, `GlobalObject`, `NonNull`, `OwningNonNull`, `Nullable`, `Sequence`, `Record`, and generated binding namespaces.
- Layout/style/gfx dependencies: `nsPresContext`, `nsIPresShell`, `nsDeviceContext`, style/restyle managers, `nsStyleCoord`, `nsFont`, `nsIAtom`, `nsRect`, `nsPoint`, `nsMargin`, `nsRegion`, `gfxContext`, `DrawTarget`, `Path`, typed unit geometry, `mozilla::layers`, APZ metadata, and CSS keyword/style value declarations.
- Standard library and NSPR dependencies appear through `std::stringstream`, `std::vector`, `std::string`, `std::min/max`, and `PR_*` environment APIs.

## Risks And Bindgen-Relevant Notes

- The chunk is from a preprocessed file and contains many `#line` jumps. A consumer must not assume the physical chunk maps to a single logical header or namespace region.
- The chunk starts after earlier declarations needed for DOM binding helpers, such as `ProtoAndIfaceCache`, `GetProtoAndIfaceCache`, `DOMGlobalHasProtoAndIFaceCache`, `IsDOMObject`, `GetDOMClass`, and many JSAPI aliases. These are unresolved within this slice.
- Several classes and enums are incomplete because only declarations or partial generated bodies are present. Examples include generated `Init`, `ToObjectInternal`, `Wrap`, constructor, and callback private call implementations.
- Pointer ownership is subtle. Bindgen output must preserve distinction between raw pointers, `RefPtr`, `nsCOMPtr`, `nsAutoPtr`, `already_AddRefed`, and `OwningNonNull`; otherwise wrapper lifetime and deferred finalization semantics are easy to misrepresent.
- The DOM wrapper code relies on JS compartments, reserved slots, rooting, and cross-zone wrapping. Incorrect modeling of `JS::Handle`, `JS::Rooted`, `JS::Heap`, or private values would hide GC/lifetime constraints.
- `BindingJSObjectCreator` destructor intentionally clears private/reserved slot state on failure. Treating it as a passive holder would miss a safety-critical cleanup path.
- Generated union classes use manual tagged-union destruction. Bindgen consumers should expect many accessor methods whose correctness depends on the active `mType`.
- `nsPresContext` has many bitfields and compact state flags. Layout-sensitive consumers should preserve bitfield widths and order as emitted.
- `FrameMetrics` and `ScrollMetadata` are IPC-facing value types. Equality intentionally ignores or includes specific members; any generated bindings/tests comparing layouts should account for `IPC::ParamTraits` friendship and typed-unit fields.
- The libstdc++ `sstream` section is implementation-specific for GCC 6.3.1. It may create large, compiler-version-sensitive bindgen surface area unrelated to Gecko public APIs.
- The chunk ends in the middle of `nsCSSKeyword` enumeration. Any per-file merged report must connect this to the following chunk before treating the enum as complete.

## Unresolved Cross-Chunk References

- Beginning-side references needed from earlier chunks:
  - DOM cache helpers and constants: `ProtoAndIfaceCache`, `JSProto_LIMIT`, `GetProtoAndIfaceCache`, `DOMGlobalHasProtoAndIFaceCache`.
  - Core binding traits and bases: `DictionaryBase`, `AllTypedArraysBase`, `AllOwningUnionBase`, `CallbackObject`, `CallbackFunction`, `UnionMember`, `FastDictionaryInitializer`, `FastCallbackConstructor`.
  - JS/DOM object classification: `IsDOMObject`, `IsDOMClass`, `IsDOMIfaceAndProtoClass`, `DOMJSClass`, `DOMIfaceAndProtoJSClass`, `UnwrapDOMObject`.
  - XPCOM/XPConnect helpers: `xpc_FastGetCachedWrapper`, `qsObjectHelper`, `xpcObjectHelper`, `ToSupports`, `CallQueryInterface`, `do_QueryInterface`.
  - Layout/style primitives: `nsStyleCoord`, `nscoord`, `nsFont`, `nsRect`, typed unit geometry classes, style hints, and many manager classes.
- Ending-side references expected in later chunks:
  - Completion of `nsCSSKeyword` enumeration and related keyword lookup APIs.
  - Full definitions for `DOMIntersectionObserver`, `DOMIntersectionObserverEntry`, and `nsCSSValue`.
  - Implementations for many declared `nsPresContext`, `nsRootPresContext`, `nsIScrollableFrame`, `DisplayItemClip`, and generated WebIDL functions.
  - Continuation of `Element.h` and style/CSS declarations that begin after the intersection observer and DOMRect binding section.



### chunk_2e78d1a8ec47_0017 lines 164170-173060

# Chunk Research: chunk_2e78d1a8ec47_0017

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 164170-173060

## Scope

This chunk is a preprocessed Mozilla/Stylo C++ header slice. It starts in the tail of the generated `nsCSSKeyword` enumeration, closes that enum, and then defines or declares a broad set of CSS, DOM, animation, scanner, XRE, image-loading, and counter-style APIs. The chunk ends inside `AnonymousCounterStyle`, before that class and `CounterStyleManager` are complete.

The range is mostly declarations and inline helper bodies. Several classes expose real inline control flow and state accessors, but most mutating behavior is declared for implementation elsewhere.

## APIs And Types Defined

- CSS keyword/property metadata:
  - Tail of `enum nsCSSKeyword`, followed by `nsCSSKeywords::AddRefTable`, `ReleaseTable`, `LookupKeyword`, and `GetStringValue`.
  - Large generated `enum nsCSSPropertyID`, including longhand properties, shorthand properties, alias properties, extra pseudo-properties, and DOM sentinel values.
  - `nsCSSFontDesc`, `nsCSSCounterDesc`, and `nsCSSPropertyLogicalGroup`.
  - `mozilla::Hash<nsCSSPropertyID>` specialization returning the property id as a `uint32_t` hash.
  - `nsCSSProps`, with lookup APIs, enabled-state filtering, shorthand/subproperty access, style-struct indexing, keyword-table helpers, IDL name helpers, use-counter lookup, and many public `KTableEntry` keyword tables.

- XPCOM and application startup support:
  - `nsIFile` and `nsIProperties` pure virtual interfaces plus their `COMTypeInfo` IID metadata.
  - `NS_GetSpecialDirectory`, which gets the directory service via `do_GetService` and calls `nsIProperties::Get`.
  - `mozilla::XREAppData`, nested `CharPtr`, and `StaticXREAppData`.
  - `XREChildData`, `XREShellData`, `NSLocationType`, `GeckoProcessType`, `kGeckoProcessTypeString`, and many `XRE_*` startup/process/profile/embed declarations.

- Dispatching and proxy release:
  - `mozilla::Dispatcher`, `ValidatingDispatcher`, and `SystemGroup`.
  - `detail::ProxyReleaseEvent`, `ProxyRelease`, `ProxyReleaseChooser`, `NS_ProxyRelease`, `NS_ReleaseOnMainThread`, and `NS_ReleaseOnMainThreadSystemGroup`.
  - `nsMainThreadPtrHolder<T>` and `nsMainThreadPtrHandle<T>`, plus `mozilla::PtrHolder`/`PtrHandle` aliases.

- CSS value representation:
  - `mozilla::css::URLExtraData`, `URLValueData`, `URLValue`, `ImageValue`, `GridNamedArea`, `GridTemplateAreasValue`, `FontFamilyListRefCnt`, `RGBAColorData`, `ComplexColorData`, and `ComplexColorValue`.
  - `enum nsCSSUnit`, covering null/inherit-style values, strings, arrays, URLs/images/gradients, pair/list units, atom/integer/enumerated/color units, percent/number, physical units, viewport/relative/pixel/angular/frequency/time/flex units.
  - `nsCSSValue`, including constructors, destructor/reset, copy/move operators, serialization, unit classifiers, getters, setters, list/pair/rect/triplet accessors, URL/image helpers, image-load entry points, calc and atomization helpers, memory sizing, and a tagged union payload.
  - `nsCSSValue::Array`, `nsCSSValueList`, `nsCSSValueList_heap`, `nsCSSValueSharedList`, `nsCSSRect`, `nsCSSRect_heap`, `nsCSSValuePair`, `nsCSSValuePair_heap`, `nsCSSValueTriplet`, `nsCSSValueTriplet_heap`, `nsCSSValuePairList`, `nsCSSValuePairList_heap`, `nsCSSValueGradientStop`, `nsCSSValueGradient`, `nsCSSValueTokenStream`, `nsCSSValueFloatColor`, and `nsCSSCornerSizes`.

- DOM/style/animation APIs:
  - `DOMIntersectionObserverEntry` and `DOMIntersectionObserver`, with cycle-collection declarations, WebIDL wrapping, observed-target management, queued entries, thresholds, root margin, and update/notify hooks.
  - Large portion of `mozilla::dom::Element`, including state management, style declarations, directionality, Servo data flags, custom-element data, attribute APIs, DOM attribute WebIDL helpers, pointer capture, fullscreen/pointer-lock, geometry/scroll APIs, animation APIs, inner/outer HTML, event dispatch helpers, CORS/referrer/dataset/intersection-observer registration, and private attribute/style/event helpers.
  - `RemoveFromBindingManagerRunnable`, `DestinationInsertionPointList`, `nsINode::AsElement`, and `nsINode::UnsetRestyleFlagsIfGecko`.
  - `OwningAnimationTarget`, `NonOwningAnimationTarget`, cycle-collection helpers for animation targets, and `PseudoElementHashEntry`.
  - `nsIStyleRuleProcessor` and `mozilla::EffectCompositor`, including cascade levels, restyle requests, animation-rule lookup/composition, pre-traversal, compositor animation queries, and nested `AnimationStyleRuleProcessor`.

- CSS parsing and variables:
  - `nsSMILKeySpline`.
  - `nsCSSTokenType`, `nsCSSTokenSerializationType`, `nsCSSToken`, `nsCSSScannerPosition`, `nsCSSScannerExclude`, `nsCSSScanner`, `nsCSSGridTemplateAreaToken`, and `nsCSSGridTemplateAreaScanner`.
  - `mozilla::CSSVariableValues`, with variable lookup, serialization-boundary metadata, insertion, enumeration, copying, and resolver population.

- Image loading and request proxying:
  - `imgIRequest`, `nsISecurityInfoProvider`, `nsISupportsPriority`, `nsITimedChannel`, `nsIChannelEventSink`, `nsIInterfaceRequestor`, `nsIThreadRetargetableStreamListener`, and `nsIAsyncVerifyRedirectCallback`.
  - `mozilla::OffTheBooksMutex`, `Mutex`, `BaseAutoLock`, and `BaseAutoUnlock`.
  - `mozilla::image::ImageCacheKey`.
  - `imgRequest`, including stream listener, redirect, request state, cache entry, current URI, loading principal, security info, timed channel, progress tracker, mutex, and multipart/decode/cache flags.
  - `mozilla::image::IProgressObserver`.
  - `imgRequestProxy` and `imgRequestProxyStatic`, including `imgIRequest`, priority, security, timed-channel forwarding, observer notification, load-group membership, cancellation runnable, cloning, static request generation, and ownership of `imgRequest`.

- Late chunk types:
  - `mozilla::image::Angle`, `Flip`, and `Orientation`.
  - Start of `CounterStyle` and `AnonymousCounterStyle`; `AnonymousCounterStyle` continues beyond the requested range.

## Control Flow

- Most generated CSS metadata is declaration-only. Runtime control flow is delegated to implementations of lookup tables, property initialization, parser code, image loading, DOM methods, and animation composition outside this chunk.
- Inline CSS-property flow in `nsCSSProps::IsEnabled(aProperty, aEnabled)` checks the global `gPropertyEnabled` table first, then permits disabled properties for `eIgnoreEnabledState`, UA sheets with the UA-only flag, or chrome with the chrome-only flag.
- Inline property helpers perform table indexing after assertion-like `do { } while (0)` macro remnants: `PropHasFlags`, `PropertyParseType`, `ValueRestrictions`, `ParserVariant`, `SubpropertyEntryFor`, `ShorthandsContaining`, `PropertyCountInStruct`, `PropertyIndexInStruct`, `PropertyIDLName`, `PropertyIDLNameSortPosition`, and `UseCounterFor`.
- `NS_GetSpecialDirectory` has a simple service-fetch flow: request the directory service, return the failure `nsresult` if service lookup fails, otherwise call `Get` with the `nsIFile` IID.
- Proxy-release flow chooses either direct templated release or `ProxyReleaseISupports` depending on whether `T` derives from `nsISupports`. It avoids dispatch if the target is null, the object is null, or the caller is already on the target thread and proxying is not forced.
- `NS_ReleaseOnMainThread` and `NS_ReleaseOnMainThreadSystemGroup` fetch a target only when off-main-thread or forced; if no target is available they deliberately consume the addrefed pointer to avoid leaking.
- `nsMainThreadPtrHolder::get()` enforces main-thread access when strict mode is enabled and crashes on non-main-thread access.
- `RGBAColorData::ToColor` clamps float components and packs them into `nscolor`; `ComplexColorData::operator==` treats currentcolor specially by ignoring `mColor` when the foreground ratio marks the value as currentcolor.
- `nsCSSValue` is a tagged-union object. Most getters assume `mUnit` matches the stored union arm; `Reset()` calls `DoReset()` only when the unit is non-null.
- `nsCSSValue::Array::Create` performs custom allocation for a trailing `nsCSSValue` array and constructs/destructs all entries after the first manually.
- List and pair-list accessors branch between owned heap lists (`eCSSUnit_List`, `eCSSUnit_PairList`) and dependent list forms.
- DOM element inline methods update flags and states directly, then call notification helpers when requested. Pointer capture validates pointer existence and document membership before assigning capture.
- `EffectCompositor` constructs two `AnimationStyleRuleProcessor` instances, one per cascade level, and stores restyle requests keyed by `(Element*, CSSPseudoElementType)`.
- `nsCSSScanner` exposes scanner cursor control: token iteration, URL tokenization, backup, recording, save/restore positions, implied EOF characters, and protected scan helpers. The actual scanner implementation is outside this chunk.
- `imgRequestProxy::TimedChannel()` returns null when there is no owner; all timed-channel forwarding methods in this chunk return `NS_ERROR_NULL_POINTER` in that case, otherwise delegate to the owner's `nsITimedChannel`.
- `imgRequestProxy::imgCancelRunnable::Run()` calls `DoCancel(mStatus)` on the proxy and returns `NS_OK`.

## State And Data Effects

- CSS keyword/property enums are ABI-like integer contracts for bindgen output. Their ordering and sentinel values drive lookup tables, property tables, and generated Rust bindings.
- `nsCSSProps` owns or references substantial global state: enabled-property flags, keyword tables, shorthand containment tables and pool, subproperty tables, style-struct tables, parser-variant tables, logical-group tables, IDL-name tables, and use-counter tables.
- `XREAppData::CharPtr` owns duplicated C strings through `UniquePtr<const char, NSFreePolicy>` and supports assignment from raw C strings or another `CharPtr`.
- `Dispatcher`/`SystemGroup` abstractions route `nsIRunnable` work to category-specific event targets and abstract main threads.
- Proxy-release helpers manage thread-affine object lifetime and can move releases onto the main thread or SystemGroup event target.
- CSS URL/image values hold URI, referrer, principal, original string, lazy URI-resolution state, and document-keyed image request proxies.
- `nsCSSValue` stores all CSS value payloads in one union controlled by `mUnit`; incorrect unit/payload pairing is a central invariant.
- DOM intersection observers retain owner window/document, callback, root element, root margin, thresholds, target set, queued entries, and a connection flag.
- `Element` stores event/style state in `mState`, Servo node data in `mServoData`, attribute state in inherited `mAttrsAndChildren`, and optional DOM slot state through inherited slot accessors.
- `EffectCompositor` stores a pres context, per-cascade restyle hash tables, and per-cascade style-rule processors.
- `CSSVariableValues` stores a name-to-index hashtable and ordered variable records with first/last token serialization categories.
- `imgRequest` stores network/cache/image state behind a thread-safe refcount and a mutex, including loader, request/channel objects, URIs, principals, content type, cache entry/key, validator, redirect callback/channel, progress tracker, image, and several bitfield flags.
- `imgRequestProxy` stores request ownership/proxy behavior, image URI, listener, load group, load flags, lock and animation consumer counts, cancellation/load-group/listener/decode/defer flags, and forwards many state queries to the underlying request.
- `Orientation` is a small value object with rotation and horizontal flip state.
- `CounterStyle` stores a numeric style id and exposes virtual counter text/prefix/suffix/fallback/range behavior; its concrete anonymous subclass is incomplete in this chunk.

## Dependencies

- This chunk depends heavily on Mozilla/XPCOM primitives: `nsresult`, `nsISupports`, `nsCOMPtr`, `RefPtr`, `already_AddRefed`, `do_GetService`, `getter_AddRefs`, `nsIID`, cycle collection, `nsAString`/`nsACString`, `nsString`, `nsCString`, `nsTArray`, `nsDataHashtable`, `UniquePtr`, `Maybe`, and `EnumeratedArray`.
- CSS declarations depend on generated headers named in preprocessor line markers: `nsCSSKeywords.h`, `nsCSSPropertyID.h`, `nsCSSPropList.h`, `nsCSSPropAliasList.h`, `nsCSSFontDescList.h`, `nsCSSCounterDescList.h`, `nsCSSPropLogicalGroupList.h`, `nsCSSProps.h`, `nsCSSValue.h`, `nsCSSScanner.h`, and `CSSVariableValues.h`.
- DOM APIs depend on `mozilla::dom` WebIDL binding classes such as `IntersectionObserverEntryBinding` and `IntersectionObserverBinding`, plus `DOMRect`, `Element`, `GlobalObject`, callbacks, window/document types, and `ErrorResult`.
- Animation APIs depend on `nsIStyleRuleProcessor`, `RestyleTracker`, `EffectSet`, `StyleAnimationValue`, `AnimationPerformanceWarning`, `AnimationProperty`, Servo animation value maps, frames, style contexts, and CSS pseudo-element types.
- Image APIs depend on networking and image infrastructure: `nsIRequest`, `nsIChannel`, `nsIInputStream`, `nsILoadGroup`, `nsIPrincipal`, `nsIURI`, `imgIContainer`, `imgINotificationObserver`, `imgLoader`, `imgCacheEntry`, `imgCacheValidator`, `ProgressTracker`, `ImageURL`, and `Image`.
- Threading helpers depend on `pthread_mutex_t` layout through `mozilla::detail::MutexImpl`, plus event targets, main-thread helpers, and runnable dispatch.
- Counter styles depend on `nsCSSValue::Array`, `WritingMode`, `NegativeType`, `PadType`, `nsSubstring`, and later `CounterStyleManager` declarations outside this chunk.

## Risks And Invariants

- The range is not a standalone header. It begins in an enum from a previous chunk and ends before `AnonymousCounterStyle` is complete.
- Bindgen sensitivity is high: enum ordering, sentinel values, class layout, virtual method order, refcounting macros, and typedef aliases are all observable to generated bindings.
- `nsCSSValue` union correctness is critical. Calling a getter with the wrong `mUnit` would reinterpret the union arm incorrectly; many checks are compiled from assertions/macros and may be no-ops in this preprocessed view.
- Refcounting discipline is central. Several classes have protected/private destructors and macro-generated `AddRef`/`Release`; bypassing those ownership rules can leak, double-delete, or release on the wrong thread.
- `nsMainThreadPtrHolder` has an explicit crash path for strict non-main-thread access; bindings or tests that call `get()` from another thread can terminate the process.
- `nsCSSValue::Array` uses custom trailing-object allocation and manual placement construction/destruction. Its `mCount` must match allocation size.
- `nsCSSProps` table indexes assume valid `nsCSSPropertyID` ranges. Alias, shorthand, and longhand sentinels must stay consistent with table dimensions.
- `DOMIntersectionObserver` and `Element` use cycle collection and strong references; incorrect traversal/unlink behavior in implementations can create leaks or dangling references.
- `EffectCompositor` stores raw `nsPresContext*` and raw compositor pointers inside nested rule processors; `Disconnect()` must be respected to avoid stale pres-context use.
- `imgRequest` is thread-safe-refcounted and mutex-protected in part, while `imgRequestProxy` is not thread-safe-refcounted. Cross-thread access has to follow image library ownership assumptions.
- Timed-channel forwarding in `imgRequestProxy` repeatedly calls `TimedChannel()` inline; if owner state can change between calls in implementation contexts, null handling is the only visible guard here.
- `CounterStyle` is abstract and has pure virtual methods plus manual refcounting; this chunk does not show concrete storage for `AnonymousCounterStyle`, so layout and behavior remain unresolved.

## Unresolved Cross-Chunk References

- The start of `nsCSSKeyword` is before line 164170, so earlier keyword values and the enum declaration itself are outside this chunk.
- Implementations for almost all declared methods are outside this range, including CSS lookup/property table construction, `nsCSSValue` reset/serialization, URL resolution, image initialization, DOM observer updates, `Element` mutation logic, animation composition, scanner tokenization, image request networking, and counter-style formatting.
- `AnonymousCounterStyle` continues after line 173060; its remaining methods, fields, destructor/refcount tail, and `CounterStyleManager` are not visible in this chunk.
- Absolute behavior of generated CSS property flags is unresolved without the corresponding static table definitions for `nsCSSProps`.
- Cycle-collection correctness cannot be verified from declarations alone; traversal/unlink bodies are external.
- WebIDL binding behavior for DOM wrappers is external to this preprocessed slice.
- Image cache and networking semantics require later chunks containing `imgRequestProxy`, `imgRequest`, `imgLoader`, and `ProgressTracker` implementations.
- The chunk's many preprocessor line markers identify original Mozilla headers, but the source-generation context and the bindgen test expectations are outside this range.


### chunk_19fa8cba4c03_0018 lines 173061-177914

# Chunk Research: chunk_19fa8cba4c03_0018

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`  
Line range: 173061-177914

## Scope

This chunk is a preprocessed `stylo.hpp` segment generated from Gecko/Stylo headers for bindgen testing. It starts in the tail of `mozilla::AnonymousCounterStyle`, defines `CounterStyleManager`, then enters `nsStyleStruct.h` and exposes a large set of Gecko CSS style structs, image/shape/filter helper classes, refcounted payload types, layout/value helper methods, C ABI Gecko hooks, and Servo binding declarations. It ends inside the generated Servo arc-type addref/release declarations and then closes the `extern "C"` block included from `stylo.cpp`.

The visible code is mostly declarations plus inline methods. Many constructors, destructors, `CalcDifference`, comparison operators, and mutation helpers are declared but implemented outside this chunk. The preprocessor has expanded assertion and refcount macros into inline `AddRef`/`Release` implementations and many empty `do { } while (0)` assertion placeholders.

## API Surface

Major C++ types and methods visible in this range:

- `mozilla::AnonymousCounterStyle` tail: `AsAnonymous`, `IsSingleString`, `GetSystem`, `GetSymbols`, non-thread-safe `AddRef`/`Release`, private destructor, and state fields `mSingleString`, `mSystem`, `mSymbols`.
- `mozilla::CounterStyleManager`: lifecycle and lookup API for CSS counter styles, including `InitializeBuiltinCounterStyles`, `Disconnect`, `IsInitial`, `BuildCounterStyle`, builtin style getters, `NotifyRuleChanged`, and `PresContext`. It owns an `nsPresContext*` and `nsRefPtrHashtable<nsStringHashKey, CounterStyle>`.
- `mozilla::Position`: two `nsStyleCoord::CalcValue` axes with initialization helpers, `DependsOnPositioningAreaSize`, and equality operators.
- Core style structs: `nsStyleFont`, `nsStyleColor`, `nsStyleBackground`, `nsStyleMargin`, `nsStylePadding`, `nsStyleBorder`, `nsStyleOutline`, `nsStyleList`, `nsStylePosition`, `nsStyleTextReset`, `nsStyleText`, `nsStyleVisibility`, `nsStyleDisplay`, `nsStyleTable`, `nsStyleTableBorder`, `nsStyleContent`, `nsStyleUIReset`, `nsStyleUserInterface`, `nsStyleXUL`, `nsStyleColumn`, `nsStyleSVG`, `nsStyleSVGReset`, `nsStyleVariables`, and `nsStyleEffects`.
- Image and background helpers: `nsStyleGradientStop`, refcounted `nsStyleGradient`, refcounted `nsStyleImageRequest`, `CachedBorderImageData`, `nsStyleImage`, and `nsStyleImageLayers` with nested `Size`, `Repeat`, and `Layer`.
- Border/shadow/list helpers: `nsBorderColors`, `nsCSSShadowItem`, refcounted variable-length `nsCSSShadowArray`, refcounted `nsStyleQuoteValues`, `nsStyleGridLine`, and `nsStyleGridTemplate`.
- Timing and animation helpers: `nsTimingFunction`, `mozilla::StyleTransition`, `mozilla::StyleAnimation`, and `mozilla::ComputedTimingFunction`.
- Shape/filter/SVG helpers: refcounted `mozilla::StyleBasicShape`, union-backed `mozilla::StyleShapeSource`, `BindingHolder`, `nsStyleImageOrientation`, `nsStyleSVGPaint`, `nsStyleFilter`, and `nsTArray_CopyChooser<nsStyleFilter>`.
- Layout ABI validation helpers: simple mirror structs and `static_assert`s for `nsPoint`, `nsMargin`, `nsRect`, `nsSize`, `mozilla::UniquePtr<int>`, `nsTArray` specializations, and `nsCOMArray` specializations.
- CSS pseudo-class API: `mozilla::CSSPseudoClassType` enum values, `nsCSSPseudoClasses` static query/matching helpers, enabled-state checks, and pseudo-to-string functionality.
- Gecko C ABI hooks: node/tree traversal, element matching, attribute access, stylesheet loading, animation rule/update hooks, atom management, font-family mutation, list-style/image/cursor/content mutation, style context/difference hooks, array capacity/clear helpers, image layer sizing, animation/transition array sizing, style coordinate setters, clip-path/basic-shape/filter/SVG paint helpers, CSS value getters/setters, media feature lookup, font-face rule helpers, and generated construct/copy/destroy functions for style structs.
- Servo C ABI hooks: stylesheet/rule/media/declaration block parsing and mutation, animation value extraction/interpolation/serialization/composition, computed-value resolution, subtree traversal, style getter functions for every style struct family, and addref/release functions for Servo Arc-owned types.

Most style structs provide placement `operator new` overloads for constructing in an `nsPresContext` arena through `PresShell()->AllocateByObjectID`, paired `Destroy(nsPresContext*)` methods, `FinishStyle`, and `CalcDifference`. The chunk exposes many inline state predicates such as visibility, border presence, overflow scrollability, transform/perspective presence, text wrapping behavior, SVG fill/stroke presence, filter presence, and column-rule width computation.

## Control Flow

There is limited executable control flow, mostly in inline helpers:

- Refcounted classes use increment/decrement `AddRef`/`Release`; `Release` deletes `this` when the count reaches zero. `nsStyleGradient`, `nsStyleImageRequest`, `nsCSSShadowArray`, `nsStyleQuoteValues`, and `StyleBasicShape` use thread-safe refcounts; `AnonymousCounterStyle` and `CounterStyleManager` use non-thread-safe `nsAutoRefCnt`.
- Image resolution methods guard on type and current resolution state. `nsStyleImage::ResolveImage`, `nsStyleImageLayers::Layer::ResolveImage`, `nsStyleImageLayers::ResolveImages`, `nsStyleBorder::ResolveImage`, and `nsStyleContentData::Resolve` call into `nsStyleImageRequest::Resolve` only for image-valued entries that are not resolved.
- Container-dependent sizing helpers branch on `nsStyleCoord` units or percent/calc presence. Examples include `Position::DependsOnPositioningAreaSize`, `nsStyleImageLayers::Size::ResolveLengthPercentage`, `nsStyleMargin::GetMargin`, `nsStylePadding::GetPadding`, and `nsStylePosition` width/height dependency predicates.
- Display classification methods compare `mDisplay`, `mOriginalDisplay`, `mFloat`, `mPosition`, `mContain`, `mOverflowX`, and transform-related fields to derive block/inline/table/ruby/out-of-flow/stacking-context/scrollability/transform state.
- `StyleShapeSource` is a discriminated union. Copy construction, assignment, setters, and destructor route through `SetURL`, `SetBasicShape`, `SetReferenceBox`, and `ReleaseRef` according to `mType`, manually managing references to `css::URLValue` or `StyleBasicShape`.
- `nsStyleContentData` is another discriminated union over string, image request, and counter array payloads. Setters choose the active union member and add references or duplicate strings; cleanup is deferred to its destructor/operator assignment outside this chunk.
- `nsTimingFunction` and `ComputedTimingFunction` branch on spline versus step/frame types. Copy/equality compare either cubic-bezier control points or the `mStepsOrFrames` union member depending on `HasSpline`.
- `nsStyleImageOrientation::CreateAsAngleAndFlip` normalizes an angle with `fmod`, maps it to four right-angle buckets, optionally sets the flip bit, and later maps orientation bits to `mozilla::image::Angle` or degree-valued `nsStyleCoord`.
- Pseudo-class enabling in `nsCSSPseudoClasses::IsEnabled` checks the direct enabled table, an ignore-enabled-state override, and chrome/UA-sheet flag bits.
- The C ABI functions are declarations only. Their control flow is external, but their signatures show that Servo calls into Gecko for tree traversal, rule mutation, style construction/destruction, refcounting, style resolution, and value serialization.

## State and Ownership

The chunk describes most of the Gecko style-data state consumed by Stylo:

- Style structs hold computed CSS values: font sizes and language, colors, gradients, background/mask layers, margins, padding, borders, outlines, list styles, grid placement/templates, positioning/flex/grid/alignment values, text decoration/text layout values, visibility/writing mode/image orientation, display/overflow/contain/transform/transition/animation values, content/counters, UI/XUL/column/SVG/filter/effect/variable values.
- Many objects are arena-allocated through `nsPresContext` and `PresShell` object IDs. Their `Destroy` methods call destructors and then free through the same object ID, making object ID correctness part of the ABI.
- Several small classes own heap or refcounted resources manually: `nsStyleImage` stores a union of `nsStyleImageRequest*`, `nsStyleGradient*`, or `char16_t*`; `nsStyleContentData` stores a union of string/image/counter-array payloads; `nsStyleSVGPaint` stores a color or URL paint server; `nsStyleFilter` stores a URL or drop-shadow pointer; `StyleShapeSource` stores a URL or `StyleBasicShape*`.
- Refcounting is embedded into many payload classes and exposed to C ABI wrappers such as `Gecko_AddRefCSSURLValueArbitraryThread`, `Gecko_ReleaseCSSURLValueArbitraryThread`, `Gecko_AddRefCSSShadowArrayArbitraryThread`, `Gecko_ReleaseQuoteValuesArbitraryThread`, and `Servo_*_AddRef`/`Servo_*_Release`.
- `nsStyleImageRequest` carries image-request state with `RefPtr<imgRequestProxy>`, `ImageValue`, `ImageTracker`, `DocGroup`, mode flags, and `mResolved`. Its `Mode` enum has bitwise operators generated for `Track` and `Discard`.
- `nsStyleImageLayers` maintains parallel count fields for per-layer longhands and an `nsStyleAutoArray<Layer>`. Consumers must respect counts such as `mImageCount`, `mSizeCount`, and `mCompositeCount` when reading repeated background or mask layers.
- `nsCSSShadowArray` is a variable-length object allocated with a custom `operator new(baseSize, arrayLen)` and stores `mLength` plus inline `mArray[1]`. Its destructor explicitly destroys elements after index zero.
- ABI mirror assertions require Rust/Servo bindings to treat simple geometry and container wrappers as expected single-buffer or scalar layouts. These are important for bindgen because they freeze sizes, alignments, and selected field offsets.

## Dependencies

This chunk depends on many Gecko and Mozilla platform types already declared earlier in the preprocessed file, including `nsPresContext`, `nsPresShell`, `nsFont`, `nsStyleCoord`, `nsStyleSides`, `nsStyleCorners`, `nsStyleAutoArray`, `nsTArray`, `nsCOMArray`, `RefPtr`, `nsCOMPtr`, `nsIAtom`, `nsIURI`, `imgRequestProxy`, `imgIContainer`, `nsCSSValue`, `nsCSSValueSharedList`, `nsCSSPropertyID`, `nsChangeHint`, `nsRestyleHint`, and many `mozilla::Style*` enums.

The visible code also depends on adjacent generated/preprocessed sections:

- Earlier chunks provide the starts of `AnonymousCounterStyle`, `CounterStyle`, raw Servo/Gecko borrowed pointer typedefs, style enums, `nsStyleCoord`, `nsStyleSides`, array/refcount infrastructure, and macro definitions that were expanded here.
- Later chunks are needed for the rest of `ServoBindingList.h` beyond `Servo_StyleSet_GetBaseComputedValuesForElement` and for any declarations after the `extern "C"` block.
- Out-of-line C++ implementations are required for almost every constructor/destructor, `CalcDifference`, comparison operator, and declared helper.

Runtime dependencies cross the Gecko/Servo boundary. Servo consumes the C ABI declarations to allocate, copy, mutate, resolve, and inspect Gecko style structs, while Gecko exposes element/tree, sheet/rule, animation, atom, media, URL, image, SVG, CSS value, and computed-style operations to Servo.

## Risks and Edge Cases

- The line range begins mid-class. `AnonymousCounterStyle` base class, constructor, and earlier methods are not visible, so its full invariants and ownership contract require the previous chunk.
- Many inline getters rely on precondition assertions that were preprocessed into empty `do { } while (0)` blocks. In this flattened file, misuse such as calling `GetGradientData` on a non-gradient `nsStyleImage` or `StyleShapeSource::GetURL` when not URL-typed is not guarded at runtime.
- Union-backed classes require exact type tags. `nsStyleImage`, `nsStyleContentData`, `StyleShapeSource`, `nsStyleSVGPaint`, `nsStyleFilter`, and timing-function unions can leak, double-release, or read the wrong member if setters, destructors, or copy operations are bypassed.
- Refcounted classes have private destructors and `Release` deletes `this`. Stack allocation or manual deletion is invalid for these payloads, and thread-safe versus non-thread-safe refcount traits matter for generated bindings.
- Arena allocation ties each style struct to a specific `eArenaObjectID_*`. Wrong object IDs or mismatched construct/destroy functions would corrupt the pres-shell arena even if C++ types appear compatible.
- `nsStyleImageLayers::BottomLayer` indexes `mLayers[mImageCount - 1]`; callers must ensure `mImageCount > 0`, likely guaranteed by constructors outside this range.
- Several methods return raw pointers borrowed from refcounted owners or unions, such as image requests, gradients, URL values, atoms, and style arrays. Bindings must preserve borrow/lifetime rules from the surrounding Gecko code.
- `nsCSSShadowArray::operator==` compares `ShadowAt(i) != aOther.ShadowAt(i)`, which compares pointers in this preprocessed text rather than dereferenced values. This may reflect macro/preprocessing context or an upstream bug; verification against the original source implementation is needed before treating it as intentional value comparison.
- `StyleShapeSource::SetURL` and `SetBasicShape` unconditionally call `AddRef` on the incoming pointer after only empty assertion placeholders. Null inputs would crash.
- `nsStyleImageOrientation::CreateAsAngleAndFlip` uses `fmod` but does not add `2*pi` after a negative result; negative angles less than `0.25*pi` map to `ANGLE_0`. Confirm against original semantics before relying on exact bucket behavior.
- C ABI declarations are high-risk binding surfaces: pointer ownership is encoded in naming conventions such as `Borrowed`, `Strong`, `Owned`, `already_AddRefed`, and arbitrary-thread addref/release helpers, not enforced by C.
- This is a preprocessed bindgen test fixture. Line directives point to original Gecko headers under `/home/fitzgen/stylo/...`, but edits should target the generated test input only if the intent is to change bindgen coverage, not Gecko source behavior.

## Unresolved Cross-Chunk References

- Previous chunk: full definitions for `mozilla::CounterStyle`, most of `AnonymousCounterStyle`, and the opening of the `mozilla` counter-style namespace are needed to understand counter-style construction and virtual dispatch.
- Previous chunks: raw pointer typedefs such as `RawGeckoNodeBorrowed`, `ServoComputedValuesBorrowed`, `RawServoStyleSheetBorrowed`, `RawServoDeclarationBlockStrong`, and the many `Style*` enums used by the Servo C ABI are not defined in this range.
- Previous chunks: definitions of `nsStyleCoord`, `nsStyleSides`, `nsStyleCorners`, `nsStyleAutoArray`, `nsStyleStructID_Length`, `SheetType`, and `CSSEnabledState` are required for layout and enum interpretation.
- Out-of-line Gecko implementations: constructors, destructors, `CalcDifference`, `FinishStyle`, image loading, gradient equality/hash, filter copy/release, SVG paint assignment/reset, and display/frame-aware inline helpers are only declared here.
- Next chunk: the Servo binding list continues after this range; declarations after `Servo_StyleSet_GetBaseComputedValuesForElement`, additional Servo entry points, and the remainder of the arc-type list must be checked there for a complete FFI inventory.
- Merged reports should reconcile this chunk with adjacent `stylo.hpp` chunks to avoid double-counting generated `nsStyleStruct.h`, `ServoBindings.h`, and `ServoBindingList.h` sections split by preprocessor line directives.

