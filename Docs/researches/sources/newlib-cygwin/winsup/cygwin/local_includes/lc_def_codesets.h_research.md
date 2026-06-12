# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/lc_def_codesets.h

## Purpose

`lc_def_codesets.h` supplies a generated table mapping locale names to their default character encodings. The opening comment says it was generated from a Linux system using `glibc-2.36-9.fc37.x86_64` on 2023-02-26.

This table lets Cygwin infer a locale's codeset when a locale name does not explicitly carry an encoding suffix.

## Important APIs/Data Structures

The file defines:

```c++
struct default_codeset_t
{
  const char *locale;
  const char *codeset;
} default_codeset[] = { ... };
```

Each row maps a locale key such as `en_US`, `ja_JP`, or `zh_TW` to a codeset string such as `ISO-8859-1`, `UTF-8`, `EUC-JP`, `BIG5`, `CP1251`, or `GB2312`.

The array is a definition, not just a declaration. It is also not marked `static`, so it should be included in only one owning translation unit or otherwise guarded by the build structure.

## Control Flow

The header has no functions. The expected runtime flow belongs to the caller:

1. Parse or canonicalize a requested locale name.
2. Search `default_codeset[]` for an exact locale match.
3. Use the mapped codeset as the implicit encoding for locale setup.
4. Fall back to a caller-defined default if no table entry matches.

Rows include locale modifiers, so exact-match lookup is important.

## Dependencies

The file only requires C/C++ string literal support. Semantically, it depends on GLibc locale metadata and on Cygwin supporting or aliasing the listed codeset names.

There is no include guard. Like the other generated locale-data headers, this is best treated as implementation data included from one source file.

## Integration Points

The table integrates with Cygwin locale parsing and codeset selection. It is a bridge between GLibc's locale catalog and Cygwin's runtime locale behavior.

It also interacts with character conversion code. The codeset strings selected here must be understood by whatever conversion layer consumes them, otherwise a valid locale match can still fail during converter initialization.

## Risks

Default codesets are observable behavior. Changing a mapping can affect file names, console conversion, multibyte functions, and compatibility with scripts that rely on historical non-UTF-8 defaults.

The table is generated from a particular GLibc/Fedora snapshot, so updating it can introduce broad locale behavior changes unrelated to Cygwin-specific code.

There is no explicit sentinel, size constant, or compile-time assertion in this header. Consumers must know how to determine the array length, typically with `sizeof` in the same translation unit.

Duplicate locale rows or unsupported codeset names would not be caught by this header alone.

## Test/Build Signals

The build should compile one owner of `default_codeset[]` without duplicate-definition link errors.

Tests should cover representative defaults: UTF-8 locales, legacy Latin locales such as `en_US` or `fr_FR`, CJK legacy encodings such as `ja_JP` and `zh_TW`, Cyrillic mappings such as `be_BY` or `bg_BG`, and modifier locales such as `ca_ES@valencia` or `uz_UZ@cyrillic`.

Locale creation tests should verify both exact table hits and the caller's behavior for locales absent from the table.
