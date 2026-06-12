# Research: sources/llvm-project/polly/include/polly/Support/ISLOStream.h

## Purpose

`Support/ISLOStream.h` declares stream helpers that route ISL printing through LLVM raw streams. It provides a lightweight bridge for readable ISL output in Polly diagnostics and debug code.

## Important APIs and Data Structures

- `ADD_OSTREAM_PRINTER(name)` is a macro that generates an inline `llvm::raw_ostream &operator<<(llvm::raw_ostream &OS, const name &Obj)` overload.
- The macro is instantiated for many ISL C++ wrapper types, including `isl::aff`, `isl::ast_expr`, `isl::ast_node`, `isl::basic_map`, `isl::basic_set`, `isl::map`, `isl::set`, `isl::id`, `isl::multi_aff`, `isl::multi_pw_aff`, `isl::multi_union_pw_aff`, `isl::point`, `isl::pw_aff`, `isl::pw_multi_aff`, `isl::schedule`, `isl::schedule_node`, `isl::space`, `isl::union_access_info`, `isl::union_flow`, `isl::union_set`, `isl::union_map`, `isl::union_pw_aff`, and `isl::union_pw_multi_aff`.
- Each overload calls `stringFromIslObj(Obj)`, which comes from `GICHelper.h`.

## Control Flow

Consumers include the header when they need to emit ISL C++ wrapper objects to `llvm::raw_ostream`. Overload resolution selects the generated printer, which delegates formatting to `stringFromIslObj` and returns the stream for chaining.

## Dependencies

Direct dependencies are `polly/Support/GICHelper.h`, `llvm/Support/raw_ostream.h`, and `isl/isl-noexceptions.h`. This keeps the helper independent of Polly's SCoP model while reusing the common ISL stringification layer.

## Integration Points

It complements `GICHelper.h`, which provides broader ISL stringification and raw pointer stream overloads. Code that prints schedules, domains, or access relations can use these stream helpers.

## Risks

Output helpers must handle null or invalid ISL objects safely depending on the exact overload. Formatting changes can break tests that match printed ISL strings. Because this is a support header, include-order conflicts with other ISL stream overloads are possible.

## Test and Build Signals

Tests should check representative ISL object output through LLVM raw streams. Build signals include changes to ISL C++ wrapper types or LLVM `raw_ostream` APIs.
