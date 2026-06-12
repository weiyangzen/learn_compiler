# Research: sources/pkgconf/libpkgconf/version.c

## Purpose
`version.c` implements `pkgconf_compare_version`, the version ordering primitive used to satisfy dependency comparators.

## Important APIs/data structures
The exported API is `pkgconf_compare_version(const char *a, const char *b)`. Internal types include token kinds for end, tilde, numeric, alpha, and other; `pkgconf_version_token_t`; and `pkgconf_version_iter_t`.

## Control flow
The comparator first handles nulls and case-insensitive full-string equality. It then tokenizes both strings in lockstep, skipping separators other than tilde. Tilde sorts before non-tilde. End tokens sort before remaining content. Numeric tokens compare by stripping leading zeroes, then length, then lexical order. Alpha tokens compare lexically with length tiebreaking. Numeric tokens sort after non-numeric on the left-side rule, alpha tokens sort before non-alpha, and other tokens compare by kind.

## Dependencies
It depends on character classification and `strcasecmp` from platform compatibility headers. `pkg.c` wraps this function with comparator implementations for dependency validation.

## Integration points
`pkgconf_pkg_verify_dependency` uses comparator functions backed by `pkgconf_compare_version` to check requested dependency versions against loaded package versions and provider rules.

## Risks
Ordering semantics are intentionally RPM/LSB-like and may differ from semantic versioning. Null handling is asymmetric: null left is less, null right is greater. Separator skipping can make strings with different punctuation compare equal.

## Test/build signals
Tests should cover numeric length and leading zeroes, alpha ordering, mixed numeric/alpha tokens, tilde prerelease ordering, separators, case-insensitive equality, null inputs, and all dependency comparators in `pkg.c`.
