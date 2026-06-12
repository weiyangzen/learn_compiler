# Research: sources/valgrind/coregrind/m_demangle/cp-demangle.c

## Purpose

`cp-demangle.c` implements the GNU C++ V3 / Itanium ABI demangler used by the Valgrind copy of libiberty demangling code. It parses mangled names into a tree of `struct demangle_component` nodes, then prints that tree as C++, Java-style, or callback-delivered demangled text depending on option bits. The file also exposes constructor/destructor classification helpers for GNU V3 mangled names.

The file is imported from GCC/libiberty with Valgrind-specific preprocessor edits: standard config and libc includes are disabled under `#if 0 /* in valgrind */`, `vg_libciface.h` is included, and variable-length/stack allocations for parser and printer scratch arrays are replaced with `xmalloc` plus `free` because Valgrind stack is treated as scarce.

## Important APIs And Data Structures

- `cplus_demangle_v3(const char *mangled, int options)`: public libiberty-style entry point returning a `malloc`-owned demangled string or `NULL`.
- `cplus_demangle_v3_callback(...)`: callback form that streams output segments through a `demangle_callbackref`.
- `java_demangle_v3(const char *mangled)` and `java_demangle_v3_callback(...)`: same parser with Java output options (`DMGL_JAVA | DMGL_PARAMS | DMGL_RET_POSTFIX`).
- `cplus_demangle_mangled_name(struct d_info *, int)`: shared parser entry for `_Z <encoding> [clone-suffix]*`.
- `cplus_demangle_type(struct d_info *)`: shared type parser covering builtin, vendor, pointer/reference, array, function, member-pointer, template parameter, decltype, vector, and class/enum encodings.
- `cplus_demangle_print(...)` and `cplus_demangle_print_callback(...)`: tree printers that convert a component tree into a growable string or callback stream.
- `cplus_demangle_init_info(...)`: initializes parser state, sizes component/substitution arenas from input length, and resets parser flags.
- `is_gnu_v3_mangled_ctor(...)` / `is_gnu_v3_mangled_dtor(...)`: parse enough of a mangled symbol to identify constructor/destructor component kinds.

Key internal structures include:

- `struct d_info` from `cp-demangle.h`: parser cursor, input bounds, option bits, component arena, substitution table, last-name tracking, expansion estimate, expression/conversion flags, unresolved-name mode, and recursion level.
- `struct demangle_component`: declared in `demangle.h` and allocated from `di->comps`; all parse output is expressed as these nodes.
- `struct d_print_info`: printer state, fixed 256-byte flush buffer, callback target, template/modifier context, recursion count, pack/lambda context, and saved scopes.
- `struct d_growable_string`: callback adapter target for string-producing APIs; tracks buffer, current length, allocation size, and allocation failure.
- `struct d_standard_sub_info`: table entries for standard substitutions such as `std`, `std::allocator`, `std::string`, and stream types.
- `cplus_demangle_builtin_types[D_BUILTIN_TYPE_COUNT]`: maps ABI builtin type codes to C++/Java names and literal-printing categories.
- `cplus_demangle_operators[]`: maps two-letter operator encodings to printed operator names and arity.

## Control Flow

The public string path is `cplus_demangle_v3` -> `d_demangle` -> `d_demangle_callback`. `d_demangle` creates a `struct d_growable_string`, runs the callback demangler with an adapter, and returns the grown buffer if parsing and printing succeed.

`d_demangle_callback` first classifies the input as a normal `_Z` mangled name, a `_GLOBAL_...I_` constructor wrapper, a `_GLOBAL_...D_` destructor wrapper, or a raw type if `DMGL_TYPES` permits type parsing. It initializes `struct d_info`, enforces a size guard based on `DEMANGLE_RECURSION_LIMIT` unless `DMGL_NO_RECURSE_LIMIT` is active, allocates `di.comps` and `di.subs`, parses the selected grammar path, rejects unconsumed trailing input when `DMGL_PARAMS` is set, optionally retries with the old unresolved-name grammar, and prints the tree.

Normal mangled names flow through `cplus_demangle_mangled_name`, which consumes `_Z`, delegates to `d_encoding`, and accepts clone suffixes at top level when parameter parsing is active. `d_encoding` chooses special names (`G`/`T`) or regular names, then, when needed, parses a bare function type and wraps the name and type in `DEMANGLE_COMPONENT_TYPED_NAME`. It also handles top-level `DMGL_PARAMS` behavior by stripping function qualifiers when parameters are intentionally not printed.

Name parsing is decomposed through `d_name`, `d_nested_name`, `d_prefix`, `d_unqualified_name`, `d_source_name`, `d_operator_name`, `d_special_name`, `d_local_name`, and related helpers. Template and substitution handling is interleaved: substitution candidates are added through `d_add_substitution`, retrieved with `d_substitution`, and sometimes guarded with `d_checkpoint` / `d_backtrack` when grammar alternatives overlap.

Type parsing is centered on `cplus_demangle_type`. It first groups CV/ref qualifiers so substitution rules match the ABI, then switches on the next mangling character for builtin types, vendor types, function types, arrays, pointer-to-member types, template parameters, rvalue/lvalue references, pointers, complex/imaginary types, vendor qualifiers, decltype/auto/decimal/charN/vector encodings, and class/enum fallback. Substitutable types are added to `di->subs`.

Printing starts with `cplus_demangle_print_callback`, which initializes `struct d_print_info`, allocates saved-scope/template scratch arrays, recursively visits the component tree with `d_print_comp`, flushes the buffer, checks error state, and frees scratch memory. `d_print_comp` prevents cycles and excessive recursion by checking `dc->d_printing` and `MAX_RECURSION_COUNT`, then delegates most formatting decisions to `d_print_comp_inner`, `d_print_mod`, `d_print_function_type`, `d_print_array_type`, expression printers, Java identifier conversion, and template/pack helpers.

Constructor/destructor detection calls `cplus_demangle_init_info`, parses a top-level GNU V3 name without `DMGL_PARAMS`, and walks through wrappers such as typed names, templates, qualified names, and local names until it finds a `DEMANGLE_COMPONENT_CTOR` or `DEMANGLE_COMPONENT_DTOR`.

## Dependencies

Direct includes in this Valgrind copy are `vg_libciface.h`, `demangle.h`, and `cp-demangle.h`. Disabled upstream includes show the original libiberty/GCC dependencies (`config.h`, `stdio.h`, `stdlib.h`, `string.h`, `alloca.h`, `limits.h`, `ansidecl.h`, `libiberty.h`) but those are not active in this file as configured for Valgrind.

The implementation depends on declarations from `demangle.h`: option bits such as `DMGL_PARAMS`, `DMGL_TYPES`, `DMGL_JAVA`, `DMGL_VERBOSE`, recursion limits, `enum demangle_component_type`, `struct demangle_component`, callback types, and constructor/destructor kind enums. It depends on `cp-demangle.h` for `struct d_info`, builtin/operator info records, parser cursor macros, and shared declarations used by companion demangler internals.

Runtime services come from the Valgrind/libiberty compatibility layer: `xmalloc`, `free`, `realloc`, `memcpy`, `strcpy`, `strcat`, `strlen`, `strncmp`, `sprintf`, and `abort` are used or referenced by active code paths.

## Integration Points

`cplus-dem.c` dispatches to `cplus_demangle_v3`, `java_demangle_v3`, and the Rust/Ada/D/Demangling alternatives; this file supplies the GNU V3 and Java implementations used by that dispatcher. It also shares parser/printer internals with code described in comments as `cp-demint.c`, via non-static declarations in `cp-demangle.h` when `IN_GLIBCPP_V3` is not defined.

The file supports multiple build modes. With `IN_LIBGCC2` or `IN_GLIBCPP_V3`, it exposes `__cxa_demangle` and `__gcclibcxx_demangle_callback` runtime ABI entry points instead of or in addition to the libiberty public functions. With `IN_GLIBCPP_V3`, selected symbols are renamed to static `d_*` forms. With `STANDALONE_DEMANGLER`, the tail of the file can provide a command-line main program, though that mode is not the Valgrind integration path.

The component tree is the central integration format: parser helpers create `DEMANGLE_COMPONENT_*` nodes, printer helpers consume those nodes, and external users that include `demangle.h` can build or print component trees using the public fill/print APIs.

## Risks

The parser is grammar-dense and uses many overlapping encodings. Small changes in cursor advancement, substitution insertion, or backtracking can silently alter valid C++ ABI cases. Special care is needed around conversion operators, unresolved names, templates, clone suffixes, ABI tags, lambdas, packs, constraints, and local names.

Input length directly sizes `di.num_comps = 2 * len` and `di.num_subs = len`; integer overflow or unexpectedly large inputs are partially mitigated by the recursion-limit size check, but behavior changes to `DMGL_NO_RECURSE_LIMIT` or allocation sizing would be high-risk. Valgrind's dynamic allocation changes reduce stack pressure but introduce heap allocation failure paths where upstream stack/VLA code may not have had them.

Printing is recursive and stateful. The `d_printing` cycle guard and `MAX_RECURSION_COUNT` protect against loops and deep trees; edits that bypass `d_print_comp` or mutate tree links during printing can break these protections. The printer also has contextual behavior for modifiers, templates, return-type placement, Java output, and packs, so output regressions may be subtle.

Memory ownership is split: parse arenas are freed after printing, while string-returning APIs allocate output that callers must free. Callback APIs avoid allocating the final string but still allocate parser/printer scratch arrays in Valgrind's build. Error signaling uses `NULL`, boolean status, and `palc` sentinel values, so callers depend on exact conventions.

## Test And Build Signals

Build signals include successful compilation of this file in Valgrind's environment with `vg_libciface.h` and without upstream config/libiberty includes, plus no unresolved references from the active code path. The comments explicitly mention Valgrind's avoidance of VLAs, so stack-usage-sensitive builds are an important signal.

Functional tests should exercise `cplus_demangle_v3` through the dispatcher and directly: simple `_Z` functions, nested names, functions with and without `DMGL_PARAMS`, builtin and qualified types, templates/substitutions, constructors/destructors, special names, clone suffixes, global constructors/destructors, Java output, malformed inputs, and recursion/large-input rejection. The constructor/destructor helpers need separate checks because they parse without parameters and walk the component tree manually.

Regression signals are best observed as exact demangled output comparisons and failure/null behavior for invalid symbols. Callback and string APIs should be tested for equivalent output, including multi-flush cases that exceed the fixed printer buffer.
