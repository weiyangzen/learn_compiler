# Research: sources/rust/library/std/tests/path.rs

## Purpose
This is the broad conformance suite for `std::path`. It validates decomposition, mutation, comparison, ownership conversions, display formatting, absolute path normalization, unstable lexical normalization, extension validation, and trailing separator handling.

## Important APIs/Data Structures
The `t!` macro checks combinations of `Path::iter`, reverse iteration, `has_root`, `is_absolute`, `parent`, `file_name`, `file_stem`, `file_prefix`, and `extension`. Tests also exercise `PathBuf::push`, `pop`, `set_file_name`, `set_extension`, `add_extension`, `Path::with_extension`, `with_added_extension`, `strip_prefix`, `starts_with`, `ends_with`, `absolute`, `normalize_lexically`, `trim_trailing_sep`, `display`, `CloneToUninit`, and conversions to `Box<Path>`, `Rc<Path>`, and `Arc<Path>`.

## Control Flow
The suite is mostly table-driven through macros. Platform-specific decomposition tables cover Unix, Windows, and Cygwin path syntax, including roots, drive prefixes, UNC, verbatim paths, dot components, hidden files, and repeated separators. Mutation tests build a `PathBuf`, perform one operation, and compare the resulting string and return value. Comparison tests also verify equal paths hash equally.

## Dependencies
The file enables `clone_to_uninit`, `normalize_lexically`, and `path_trailing_sep`. It uses `std::path::*`, `OsStr`, hashing, `MaybeUninit`, raw pointers, `Rc`, and `Arc`.

## Integration Points
This is a central integration point for path parsing semantics across OS families. It also touches allocation and ownership conversions, display formatting flags, hash/ordering contracts, and path-like comparisons with strings.

## Risks
Path behavior is heavily platform-dependent. Verbatim Windows paths intentionally avoid some normalization, while normal paths collapse separators and dot components. Exact string expectations can break when path syntax rules change. Unsafe `clone_to_uninit` checks require correct unsized `Path` layout handling.

## Test/Build Signals
Passing platform-specific tests confirm syntax semantics for the active target. `#[should_panic]` extension separator tests confirm validation. Feature gates show nightly coverage for unstable APIs.
