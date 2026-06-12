# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/lc_collelem.h

## Purpose

`lc_collelem.h` provides a generated lookup table of locale-specific collating elements for Cygwin locale handling. The opening comment says the table was generated from GLibc 2.18.90 locale data on 2023-02-19.

The file is data-only. It records multi-codepoint collation elements, such as digraphs, combining-mark sequences, and language-specific letter combinations, together with the locale where each element is valid.

## Important APIs/Data Structures

The file defines:

```c++
struct collating_element_t
{
  const char32_t *element;
  const char *locale;
};

collating_element_t collating_element[] = { ... };
```

`element` is a UTF-32 string literal written with `U"..."`, so each entry can represent one or more Unicode scalar values without depending on the process multibyte locale. `locale` is a narrow string such as `hu_HU`, `yo_NG`, or `nan_TW@latin`.

The array is not declared `static` or `constexpr`, so normal C++ linkage rules apply. Consumers need to include it in a way that avoids duplicate definitions across translation units.

## Control Flow

There is no runtime control flow in this header. Its operational model is table scanning or table indexing performed by including code:

1. Locale construction code selects a locale name.
2. It compares that name with `collating_element[].locale`.
3. Matching UTF-32 `element` values are added to or checked against the locale collation rules.

The ordering in the file appears to be sorted by element value and locale, which can matter if a consumer assumes deterministic traversal while generating locale artifacts.

## Dependencies

The table depends on `char32_t`, UTF-32 string literal support, and a C++ compiler mode that accepts `U"..."` literals. It also depends semantically on the GLibc locale source data used to generate it.

No include guard is present. This is typical for generated data headers intended to be included by one implementation file rather than as a public reusable declaration.

## Integration Points

The integration point is Cygwin's locale and collation setup path. The table supplies the locale-specific collating elements that cannot be inferred from single Unicode codepoints alone.

The table complements other locale data headers in the same directory. It is likely consumed by code that builds `LC_COLLATE` data, validates locale definitions, or translates external locale source semantics into Cygwin's internal locale representation.

## Risks

Because this is generated data, manual edits are high risk. A one-line change can silently alter collation behavior for a locale, and review by eyeballing the Unicode escape sequences is difficult.

The lack of an include guard and the non-static array definition mean accidental inclusion from multiple translation units would produce duplicate symbol definitions.

Unicode normalization is a compatibility risk. Some entries use explicit combining sequences, so consumers must preserve exact codepoint order and must not normalize or transcode the strings unexpectedly.

Locale names include modifiers such as `@latin`; lookup code must compare the full locale key and not only language or territory prefixes.

## Test/Build Signals

The primary build signal is successful compilation in a C++ mode with `char32_t` and UTF-32 string literal support.

Functional tests should exercise locale collation for languages represented by multi-character elements, including Hungarian digraphs and trigraphs, Yoruba combining-mark forms, and Khmer combining sequences. Regeneration tests should compare the table against the pinned GLibc-source snapshot or a deliberately updated source snapshot so locale drift is explicit.
