# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/lc_msg.h

## Purpose

`lc_msg.h` supplies generated `LC_MESSAGES` data for locale-specific yes/no parsing and display strings. The comment says the table was generated from a Linux system using `glibc-2.33-20.fc34.x86_64` on 2021-10-29.

It gives Cygwin locale code the regular expressions and text strings needed by interfaces such as `nl_langinfo(YESEXPR)`, `nl_langinfo(NOEXPR)`, `YESSTR`, and `NOSTR`.

## Important APIs/Data Structures

The file defines:

```c++
struct lc_msg_t
{
  const char    *locale;
  const wchar_t *yesexpr;
  const wchar_t *noexpr;
  const wchar_t *yesstr;
  const wchar_t *nostr;
};

static struct lc_msg_t lc_msg[] = { ... };
```

`yesexpr` and `noexpr` are wide regular-expression strings, usually anchored with `^` and containing locale-specific letters or words. `yesstr` and `nostr` are localized display strings, sometimes empty when GLibc data does not provide the deprecated fields.

The array is `static`, so each including translation unit receives an internal copy.

## Control Flow

The header has no executable code. A typical caller flow is:

1. Match the active locale name against `lc_msg[].locale`.
2. Install the row's yes/no expressions into the locale message data.
3. Return or expose the yes/no strings through locale query APIs.
4. Use caller-defined defaults if no row matches or if optional strings are empty.

The expressions are intended to be interpreted by the runtime's wide-character regex or equivalent matching path.

## Dependencies

The header depends on `wchar_t` and wide string literal support. It also depends semantically on GLibc's `LC_MESSAGES` data and on regex handling compatible with the generated expression strings.

The escaped Unicode values must be preserved exactly. The file does not include headers and does not define a size constant or sentinel.

## Integration Points

The table integrates with Cygwin locale initialization for message categories. It feeds locale-sensitive yes/no matching for tools or library calls that ask users a question and then classify a localized response.

It also integrates with the broader locale catalog through matching locale names. The same locale key may appear in default-codeset, era, and collation tables, so locale canonicalization must be consistent across these data sources.

## Risks

Regex compatibility is the main behavioral risk. If the consumer's regex engine interprets ranges, escapes, anchors, or wide characters differently from the generator's assumptions, yes/no recognition can be wrong.

Some rows intentionally have empty `yesstr` or `nostr`, so callers must not assume non-empty strings after a successful locale match.

Generated locale data can drift. Updating from a newer GLibc snapshot may change user-visible accepted answers for many locales.

Because this is a static data header without an include guard, repeated inclusion can duplicate data and increase binary size.

## Test/Build Signals

Build validation should compile code that includes the header with wide-character support enabled.

Runtime tests should query common and non-Latin locales for `YESEXPR` and `NOEXPR`, then verify matching against localized yes/no inputs. Useful coverage includes `en_US`, `de_DE`, `ja_JP`, `ar_*`, `zh_*`, and locales with empty `yesstr` or `nostr` fields to confirm fallback behavior.
