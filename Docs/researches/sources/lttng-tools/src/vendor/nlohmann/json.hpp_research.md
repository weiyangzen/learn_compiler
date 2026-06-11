# Research: sources/lttng-tools/src/vendor/nlohmann/json.hpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-tools/src/vendor/nlohmann/json.hpp`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-tools/src/vendor/nlohmann/json.hpp/chunk-07cd33c3ca14-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/lttng-tools/src/vendor/nlohmann/json.hpp/chunk-07cd33c3ca14-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/lttng-tools/src/vendor/nlohmann/json.hpp/chunk-07cd33c3ca14-00003-of-00004_research.md` |
| 4 | 786432-804124 | `Docs/researches/chunks/sources/lttng-tools/src/vendor/nlohmann/json.hpp/chunk-07cd33c3ca14-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-07cd33c3ca14-00001-of-00004`

## `sources/lttng-tools/src/vendor/nlohmann/json.hpp`

This chunk is the opening portion of vendored **JSON for Modern C++ / nlohmann::json 3.10.5**, a large single-header C++ JSON library. It provides JSON value typing, compiler-portability macros, type traits, conversion machinery, exception types, input adapters, SAX interfaces, and the beginning of lexical analysis.

Purpose and integration role:
- Acts as a vendored, header-only JSON dependency under `sources/lttng-tools/src/vendor`.
- Exposes `nlohmann::json`, `nlohmann::ordered_json`, `basic_json`, `json_pointer`, and `adl_serializer` forward declarations.
- Supplies internal infrastructure used by later parts of the same header: parsing, serialization, binary formats, type conversion, iteration helpers, diagnostics, and compiler feature handling.
- Because this is a single-header amalgamation, many `#include <nlohmann/...>` comments mark sections originally split across upstream files.

Important symbols and configuration:
- Version macros: `NLOHMANN_JSON_VERSION_MAJOR 3`, `MINOR 10`, `PATCH 5`.
- Core type enum: `nlohmann::detail::value_t` with JSON states `null`, `object`, `array`, `string`, `boolean`, integer/unsigned/float numbers, `binary`, and `discarded`.
- `operator<(value_t, value_t)` defines a Python-like ordering for JSON type comparisons.
- Large `JSON_HEDLEY_*` macro block normalizes compiler/version detection, attributes, diagnostics, visibility, `constexpr`, branch prediction, casts, `nodiscard`, `noreturn`, inline controls, and feature checks.
- C++ standard detection macros: `JSON_HAS_CPP_11`, `JSON_HAS_CPP_14`, `JSON_HAS_CPP_17`, `JSON_HAS_CPP_20`.
- Filesystem detection: `JSON_HAS_FILESYSTEM`, `JSON_HAS_EXPERIMENTAL_FILESYSTEM`, with compiler/platform exclusions.
- Exception controls: `JSON_THROW`, `JSON_TRY`, `JSON_CATCH`, `JSON_INTERNAL_CATCH`; if exceptions are disabled or `JSON_NOEXCEPTION` is set, throws become `std::abort()`.
- Optional behavior macros visible here include `JSON_NO_IO`, `JSON_SKIP_UNSUPPORTED_COMPILER_CHECK`, `JSON_ASSERT`, `JSON_TESTS_PRIVATE`, `JSON_USE_IMPLICIT_CONVERSIONS`, and `JSON_DIAGNOSTICS`.
- Serialization helper macros include `NLOHMANN_JSON_SERIALIZE_ENUM`, `NLOHMANN_DEFINE_TYPE_INTRUSIVE`, and `NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE`.

Important implementation areas:
- Metaprogramming utilities implement detection idioms: `void_t`, `detector`, `is_detected`, `detected_t`, `priority_tag`, `identity_tag`, `static_const`, and C++11 fallbacks for `index_sequence`.
- Type traits decide whether user/container types are JSON-compatible: `is_basic_json`, `has_from_json`, `has_to_json`, `is_range`, `is_compatible_object_type`, `is_constructible_array_type`, `is_compatible_integer_type`, etc.
- Exception hierarchy includes `detail::exception`, `parse_error`, `invalid_iterator`, `type_error`, `out_of_range`, and `other_error`; error messages can include JSON Pointer-like diagnostics when `JSON_DIAGNOSTICS` is enabled.
- Conversion functions implement `from_json` and `to_json` for null, booleans, strings, numbers, enums, arrays, objects, tuples/pairs, `std::forward_list`, `std::valarray`, C arrays, maps with non-string keys, binary values, and optionally filesystem paths.
- `byte_container_with_subtype` wraps binary containers and tracks an optional CBOR/BSON-like subtype.
- `detail::hash` recursively hashes JSON values while mixing in the JSON type to distinguish values like `0`, `0U`, `false`, and `null`.
- Input adapters support `FILE*`, `std::istream`, iterator ranges, containers, pointer/length spans, null-terminated byte strings, and wide-character input converted to UTF-8.
- SAX layer defines `json_sax<BasicJsonType>` plus DOM-building implementations: `json_sax_dom_parser`, `json_sax_dom_callback_parser`, and `json_sax_acceptor`.
- Lexer section begins with `lexer_base::token_type`, naming JSON token categories such as literals, strings, numbers, brackets, separators, parse errors, and end-of-input.

Dependencies visible in this chunk:
- Heavy use of the C++ standard library: `<algorithm>`, `<array>`, `<cassert>`, `<clocale>`, `<cmath>`, `<cstddef>`, `<cstdint>`, `<cstdio>`, `<cstdlib>`, `<cstring>`, `<exception>`, `<forward_list>`, `<functional>`, `<initializer_list>`, `<iosfwd>`, `<istream>`, `<iterator>`, `<limits>`, `<map>`, `<memory>`, `<numeric>`, `<stdexcept>`, `<string>`, `<tuple>`, `<type_traits>`, `<unordered_map>`, `<utility>`, `<valarray>`, `<vector>`.
- Optional I/O dependency is controlled by `JSON_NO_IO`.
- Optional filesystem support uses either `<filesystem>` or `<experimental/filesystem>` depending on detection.

Risks and caveats:
- This is vendored third-party code; local edits risk diverging from upstream and complicating security or compatibility updates.
- `JSON_THROW` aborts when exceptions are disabled, so callers must understand build flags around exception support.
- `JSON_DIAGNOSTICS` changes stored parent-pointer behavior and error messages, which can affect memory overhead and possibly ABI/layout.
- Many overloads depend on SFINAE and ADL; user-defined `to_json`/`from_json` functions can change behavior globally for matching types.
- Numeric conversions use `static_cast` in several paths; visible code does not enforce overflow checks for all integer conversions.
- Wide string conversion handles UTF-16/UTF-32 paths manually; malformed surrogate or out-of-range handling appears permissive in this chunk.
- Compiler-support checks reject older Clang/GCC unless `JSON_SKIP_UNSUPPORTED_COMPILER_CHECK` is defined.
- The header specializes `std::tuple_size` and `std::tuple_element` for `iteration_proxy_value`, which is intentional for structured bindings but important for ABI/tooling scans.

Study notes:
- Treat this file as infrastructure, not LTTng-specific logic.
- Start with `value_t`, exception classes, `from_json`/`to_json`, input adapters, and SAX parser classes to understand the library’s control flow.
- Pay attention to macros before reading later chunks; many later functions depend on `JSON_THROW`, `JSON_ASSERT`, `JSON_HEDLEY_*`, and feature-detection macros.
- The chunk ends inside the `lexer` class declaration, so tokenization behavior is only partially visible here.

### Chunk 2: `chunk-07cd33c3ca14-00002-of-00004`

## `sources/lttng-tools/src/vendor/nlohmann/json.hpp`

This chunk is a partial view of the vendored single-header nlohmann JSON implementation. It covers core parsing and serialization internals: the text JSON lexer/parser, SAX interface detection, binary format readers for BSON/CBOR/MessagePack/UBJSON, iterator machinery, JSON Pointer, lightweight JSON references, output adapters, and the start of binary writers.

Important symbols include `detail::lexer`, `detail::binary_reader`, `detail::parser`, `detail::iter_impl`, `json_reverse_iterator`, `json_pointer`, `detail::json_ref`, `detail::output_adapter_protocol`, and `detail::binary_writer`. The lexer scans strings, comments, literals, and RFC 8259 numbers, preserving diagnostics through `position`, `token_string`, and `error_message`. String scanning validates UTF-8 byte sequences and `\uXXXX` surrogate pairs. Number scanning uses a goto-based deterministic state machine, stores token bytes, and converts through `strtoull`, `strtoll`, or locale-aware floating parsing.

The binary reader integrates with SAX callbacks rather than directly constructing values. `sax_parse()` dispatches by `input_format_t` to BSON, CBOR, MessagePack, or UBJSON readers, then optionally enforces strict end-of-input. It handles byte order through `little_endianness()` and `get_number()`, with BSON marked little-endian and other formats read as network order. CBOR support includes unsigned/negative integers, binary/string lengths including indefinite lengths, arrays/maps, tags via `cbor_tag_handler_t`, booleans/null, and half/single/double floats. MessagePack support includes fixint/fixmap/fixarray/fixstr, bin/ext/fixext, numeric widths, arrays, maps, and booleans/null. UBJSON support includes optimized typed/count containers, no-op `N` skipping, high precision numbers re-parsed through the text lexer, strings, objects, arrays, chars, and numeric prefixes.

The recursive-descent `parser` wraps the lexer and emits SAX events into DOM parsers, callback parsers, or acceptors. It tracks nested array/object state with `std::vector<bool>` and enforces expected separators, keys, closing delimiters, and strict trailing EOF. Float parsing rejects non-finite text JSON values via `std::isfinite`.

Iterator code defines primitive pseudo-iteration for scalar JSON values, stores object/array/primitive iterator state in `internal_iterator`, and implements bidirectional `iter_impl` plus reverse iterator helpers. It throws `invalid_iterator` for operations that do not apply to object, array, null, or primitive contexts.

`json_pointer` implements RFC 6901-style pointer tokenization, escaping/unescaping, array-index validation, checked/unchecked lookup, creation during unflattening, containment checks, flatten, and unflatten. Notable validation includes leading-zero array index rejection, `~0`/`~1` escape enforcement, `"-"` handling for append-like unchecked array access, and range checks against `size_type`.

`json_ref` is a small move-only wrapper that either owns a temporary JSON value or references an existing one, used to support initializer-list construction without unnecessary copies.

The output adapter layer abstracts writes to vectors, strings, and streams when `JSON_NO_IO` is not defined. `binary_writer` serializes JSON values to BSON, CBOR, MessagePack, and UBJSON. Visible CBOR/MessagePack/UBJSON writer paths choose compact integer/string/container encodings, preserve binary subtypes where supported, write floats compactly or special NaN/infinity encodings for CBOR, and reject BSON top-level values unless they are objects.

Dependencies visible here are standard C/C++ headers such as `<cstdint>`, `<cstring>`, `<cmath>`, `<limits>`, `<iterator>`, `<functional>`, `<string>`, `<vector>`, `<memory>`, `<ostream>`, and locale/stdlib functions referenced earlier in the lexer. Internal dependencies are other nlohmann detail facilities already present elsewhere in the single header: `BasicJsonType`, `value_t`, exceptions, SAX DOM parsers, input adapters, meta detection traits, binary containers, and output helpers/macros like `JSON_THROW`, `JSON_ASSERT`, and `JSON_HEDLEY_*`.

Risks and study points: this is vendored third-party code, so local edits are high-risk unless synchronized with upstream. Parser behavior is security-relevant because malformed UTF-8, overlong encodings, surrogate misuse, EOF conditions, integer overflow fallback, huge declared lengths, and binary endianness all affect correctness. Some binary paths read declared lengths into containers without reserving, intentionally relying on EOF detection before memory exhaustion, but very large valid inputs can still drive large allocations. BSON support is visibly partial, with unsupported element types producing parse errors. Iterator correctness depends on initialized iterators and same-container comparisons; many invalid states are guarded by assertions or exceptions.

### Chunk 3: `chunk-07cd33c3ca14-00003-of-00004`

## `sources/lttng-tools/src/vendor/nlohmann/json.hpp`

This chunk is a partial view of the vendored single-header `nlohmann::json` implementation. It covers binary serialization helpers, floating-point-to-string conversion, JSON text serialization, ordered object storage, and a large part of `basic_json` construction, access, mutation, comparison, and binary format APIs.

**Purpose:** provide the core JSON value type and serializers used by dependent code without requiring an external nlohmann/json install. The visible code supports JSON text output plus BSON, CBOR, MessagePack, and UBJSON conversion paths.

**Important symbols and configuration:**

- `detail::binary_writer<BasicJsonType, CharType>` writes BSON/CBOR/MsgPack/UBJSON encodings.
  - BSON helpers include `calc_bson_*_size()`, `write_bson_integer()`, `write_bson_unsigned()`, `write_bson_array()`, `write_bson_binary()`, `write_bson_object()`, and `write_bson_element()`.
  - UBJSON helpers choose compact numeric prefixes via `write_number_with_ubjson_prefix()` and `ubjson_prefix()`.
  - `write_number<NumberType, OutputIsLittleEndian>()` handles endian conversion before writing binary numbers.
- `detail::dtoa_impl` implements Grisu2 floating-point formatting.
  - Key types/functions: `diyfp`, `boundaries`, `compute_boundaries()`, `cached_power`, `get_cached_power_for_binary_exponent()`, `grisu2_digit_gen()`, `grisu2()`, `append_exponent()`, `format_buffer()`, and `detail::to_chars()`.
- `detail::serializer<BasicJsonType>` emits JSON text.
  - `dump()` recursively serializes objects, arrays, strings, binary values, booleans, integers, floats, null, and discarded values.
  - `dump_escaped()` validates/escapes UTF-8 and supports `error_handler_t::{strict, replace, ignore}`.
  - `dump_integer()` uses a precomputed `digits_to_99` table.
  - `dump_float()` writes non-finite values as `null`; IEEE single/double use Grisu2, otherwise `snprintf`.
- `nlohmann::ordered_map` is a vector-backed map-like container preserving insertion order.
- `nlohmann::basic_json` stores JSON values and exposes constructors, type inspection, accessors, iterators, modifiers, comparisons, text serialization, parsing entry points, binary format APIs, JSON pointer access, flatten/unflatten, and the start of JSON Patch support.
- Compile/config macros visible here include `JSON_HAS_CPP_17`, `JSON_HAS_CPP_14`, `JSON_DIAGNOSTICS`, `JSON_NO_IO`, `JSON_HEDLEY_*`, `JSON_THROW`, `JSON_ASSERT`, and version macros used by `basic_json::meta()`.

**Dependencies:** this chunk uses standard C++ headers and facilities including containers, iterators, allocators, type traits, locale, streams, `snprintf`, `memcpy`, `memmove`, numeric limits, and math predicates. It depends heavily on other nlohmann internals defined elsewhere in the same header, such as `value_t`, `parser`, `binary_reader`, `json_pointer`, `json_sax`, `input_adapter`, `output_adapter`, exception classes, SAX DOM parser, and template meta helpers.

**Integration role:** this file is a vendored third-party header providing JSON infrastructure to the repository. The visible APIs are public-facing enough that local code may call `json::parse()`, `dump()`, `to_cbor()`, `from_bson()`, `operator[]`, `at()`, `get<T>()`, `contains()`, `update()`, and related functions directly. Binary writer/reader paths are relevant for ABI/binary-tooling study because they define byte order, integer width selection, binary subtype representation, and format-specific numeric encodings.

**Risks and edge cases:**

- BSON size calculations cast document sizes to `std::int32_t`; very large objects/arrays/binaries may overflow before or during serialization.
- BSON unsigned integers above `int64_t::max()` throw `out_of_range`.
- `write_number()` uses host-endianness detection and byte reversal; binary compatibility depends on correct `little_endianness()` behavior from earlier code.
- `dump_escaped()` is security-sensitive: strict mode throws on invalid or incomplete UTF-8, while replace/ignore can alter data.
- `ordered_map` is linear for lookup/insert/erase and uses placement-new tricks because keys are `const`; iterator invalidation and exception behavior deserve care.
- `basic_json::json_value` manually owns heap allocations for objects, arrays, strings, and binary values. The destructor flattens nested arrays/objects to avoid recursive destruction, which is important for deeply nested inputs.
- Numeric comparisons between signed and unsigned values use casts that can be surprising for out-of-range values.
- Non-finite floating-point JSON serialization emits `null`, not a string or nonstandard token.
- Public stream operators are conditionally compiled behind `JSON_NO_IO`.

**Study notes:**

- Treat this as vendored library code first: local modifications should be avoided unless there is a clear security, portability, or integration reason.
- For binary-format debugging, start with `basic_json::to_*()` / `from_*()` and follow into `binary_writer` / `binary_reader`.
- For text output differences, inspect `serializer::dump()`, `dump_escaped()`, and `dump_float()`.
- For memory lifetime issues, focus on `basic_json::json_value`, `create()`, copy/move constructors, assignment, and `destroy()`.
- For object ordering behavior, check whether the repository uses default `json` or `ordered_json`/`ordered_map`, since semantics differ for key iteration order.

### Chunk 4: `chunk-07cd33c3ca14-00004-of-00004`

## `sources/lttng-tools/src/vendor/nlohmann/json.hpp`

**Purpose:** This chunk is the tail of vendored `nlohmann::json`, covering JSON Patch application, JSON Patch diff generation, JSON Merge Patch, nonmember conveniences, STL integration, string literals, and macro cleanup.

**Important symbols/configuration:**
- `basic_json::diff(source, target, path)`: builds RFC 6902-style patch arrays using `add`, `remove`, and `replace`.
- JSON Patch handling supports `add`, `remove`, `replace`, `move`, `copy`, `test`, and rejects invalid operations with `parse_error`.
- `merge_patch(const basic_json& apply_patch)`: implements JSON Merge Patch semantics: object keys with `null` erase existing keys; non-object patches replace the whole value.
- `nlohmann::to_string(j)`: returns `j.dump()`.
- `std::hash<nlohmann::basic_json<...>>`: delegates to `nlohmann::detail::hash`.
- `std::less<nlohmann::detail::value_t>`: orders JSON internal type tags via `detail::operator<`.
- `operator "" _json`: parses string literal JSON into `nlohmann::json`.
- `operator "" _json_pointer`: constructs a JSON pointer from a string literal.
- Cleanup undefines many `JSON_*`, `JSON_HEDLEY_*`, and `NLOHMANN_*` macros to avoid leaking implementation macros after inclusion.

**Dependencies visible in chunk:**
- Uses `json_pointer`, `parse_error`, `other_error`, `out_of_range`, `value_t`, `object`, `difference_type`, and `detail::escape`.
- Relies on exception abstraction macros: `JSON_THROW`, `JSON_TRY`, `JSON_INTERNAL_CATCH`.
- Relies on compiler/attribute abstraction macros from Hedley until the final cleanup.
- Extends `namespace std` for permitted specializations and, for pre-C++20, `swap`.

**Integration role:** This is header-only vendor infrastructure used by code that needs JSON parsing, serialization, JSON pointer addressing, JSON patching, merge patching, hashing, and literal syntax. Because it is vendored under `src/vendor`, repository code likely consumes it as a bundled third-party dependency rather than through a system package, but this chunk alone does not show include sites.

**Risks:**
- Patch operations mutate a copied `result` and throw on malformed operations, missing mandatory members, missing paths for `replace`/`move`/`copy`, and failed `test`.
- `diff()` is recursive and may be expensive or deep-stack-sensitive for large nested JSON values.
- Array diffing is simple positional comparison; it does not compute minimal edit scripts.
- User-defined literals parse at runtime and can throw if the literal is invalid JSON or an invalid pointer.
- Since this is vendored third-party code, local modification would increase maintenance burden and complicate future upgrades.
- Macro cleanup is important; removing it could pollute downstream translation units.

**Study notes:**
- JSON Patch `move` is implemented as `at(from)` copy, then remove, then add.
- JSON Patch `copy` reads with `at(from)` and then adds the copied value.
- JSON Patch `test` catches `out_of_range` and treats it as test failure, then throws `other_error` 501.
- `diff()` emits a full `replace` when source and target types differ.
- Object key paths are escaped with `detail::escape()` before inclusion in JSON pointer paths.
- Merge Patch differs from JSON Patch: it is applied directly to `*this`, treats `null` object members as deletes, and replaces non-object targets wholesale.
