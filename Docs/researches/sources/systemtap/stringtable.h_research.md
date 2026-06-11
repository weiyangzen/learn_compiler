# Research: sources/systemtap/stringtable.h

Source group: `group-007666-d3813a0641ab`
Grouped report: `Docs/researches/groups/group-007666-d3813a0641ab_research.md`

## `sources/systemtap/stringtable.h`
- Purpose: declares `interned_string`, with two modes: a disabled Boost `string_ref` interning design and the active fallback that simply subclasses `std::string`.
- Important symbols/config:
  - Top-level guard `#if 0 && defined(HAVE_BOOST_UTILITY_STRING_REF_HPP)` disables the true interning implementation.
  - Active fallback `struct interned_string : public std::string` adds convenience methods: `to_string()`, `remove_prefix()`, `substr()`, `starts_with()`.
  - Private `c_str()` declaration in fallback intentionally prevents accidental use through this type, mirroring Boost `string_ref` limitations.
  - `std::hash<interned_string>` specialization hashes either the string view (disabled mode) or underlying `std::string` (active mode).
- Dependencies:
  - Standard `<string>`, `<functional>`, `<cstring>`.
  - Optional Boost support is present but compiled out.
- Integration role:
  - Provides a uniform type used widely across tapset builders and probe-point parsing code, regardless of whether true interning is enabled.
  - Keeps call sites stable while permitting an eventual move to `std::string_view`.
- Risks:
  - The active fallback is not actually interned; code that assumes pointer/lifetime sharing only gets value semantics.
  - Subclassing `std::string` is pragmatic but can be surprising, especially with hidden `c_str()`.
- Study notes:
  - For this repository snapshot, reason about `interned_string` as a string wrapper, not a deduplicated storage class.
  - The large disabled branch is useful for intended semantics, but not current runtime behavior.
