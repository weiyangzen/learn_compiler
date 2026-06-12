# Research: sources/rust/library/std/src/path.rs

## Purpose

`path.rs` implements cross-platform path manipulation for `std`. It provides borrowed and owned path types, component parsing and iteration, path comparison and hashing normalization, file-name and extension utilities, path construction and conversion traits, filesystem convenience methods, and syntactic absolute/lexical normalization helpers.

## Important APIs/Data Structures

- `PathBuf` owns path storage as an `OsString`; `Path` is the borrowed `OsStr` wrapper.
- Windows prefix types are represented by `Prefix<'a>` and `PrefixComponent<'a>`.
- `Component<'a>` models parsed pieces: `Prefix`, `RootDir`, `CurDir`, `ParentDir`, and `Normal`.
- `Components<'a>` is a double-ended parser over encoded path bytes using `State::{Prefix, StartDir, Body, Done}`; `Iter<'a>` maps components to `OsStr` slices.
- `Ancestors<'a>` repeatedly applies `Path::parent`.
- `StripPrefixError` and `NormalizeError` report prefix and lexical-normalization failures.
- Public constructors and conversions include `Path::new`, `PathBuf::new`, `with_capacity`, `to_path_buf`, `into_os_string`, `into_boxed_path`, `into_path_buf`, `Rc<Path>`, `Arc<Path>`, `Box<Path>`, `Cow<Path>`, `From`, `AsRef`, `Borrow`, and iterator collection/extension impls.
- Manipulation APIs include `push`, `pop`, `set_file_name`, `set_extension`, `add_extension`, `join`, `with_file_name`, `with_extension`, `with_added_extension`, and trailing-separator APIs.

## Control Flow

Parsing starts in `Path::components`, which calls the platform `parse_prefix`, records physical-root state, and initializes a front/back state machine. `Components::next` emits prefix, root/current-dir, and body components from the left, trimming repeated separators and normalizing most `.` components away. `next_back` mirrors this from the right. Verbatim Windows prefixes switch separator handling and suppress some normalization.

`PathBuf::push` decides whether to clear, truncate to a prefix, append a separator, or normalize verbatim paths before appending. Absolute paths usually replace the buffer; Windows rooted-without-prefix paths preserve an existing prefix; verbatim paths remove `.` and normal `..` components while joining. `pop` truncates to `parent`, and extension setters calculate encoded-byte offsets from `file_stem` or `file_name`, then mutate the underlying `OsString`.

Inspection methods mostly compose the component iterator. `parent`, `file_name`, `file_stem`, `file_prefix`, `extension`, `starts_with`, `ends_with`, and `strip_prefix` consume normalized components rather than raw strings. Comparisons and hashing also use component normalization, with fast paths for exact byte matches or common prefixes.

Filesystem methods are aliases over `fs` operations. `absolute` rejects empty paths and delegates platform-specific syntactic absolutization to `sys::path::absolute`; `normalize_lexically` builds a new `PathBuf`, folding `.` and `..` without touching the filesystem and returning `NormalizeError` if `..` would escape the root.

## Dependencies

The module depends on `OsStr` and `OsString` encoded-byte APIs, platform path helpers from `crate::sys::path`, `fs` and `io` for filesystem-facing methods, allocation and ownership types (`Box`, `Rc`, `Arc`, `Cow`), iterator traits, hashing/comparison traits, `TryReserveError`, `Error`, and unsafe conversion guarantees between `Path` and `OsStr`.

## Integration Points

`Path` and `PathBuf` are the common path currency for `std::fs`, `std::env`, platform path modules, and downstream APIs accepting `AsRef<Path>`. The parser integrates with OS-specific prefix rules through `sys::path`. Formatting integrates with `Display` and `Debug`, while conversion impls integrate paths with strings, OS strings, boxed slices, ref-counted pointers, collections, and iterator-based construction.

## Risks

The implementation relies on encoded-byte slicing of `OsStr`; every unsafe conversion must preserve OS string boundary validity. Windows prefix, root, verbatim, and drive-relative rules are complex and easy to regress. Component normalization intentionally ignores repeated separators and most `.` components but does not resolve symlinks, so lexical operations can change filesystem meaning. `exists`, `is_file`, and `is_dir` coerce errors to `false` and carry TOCTOU risks. Extension mutation panics on separators and has nuanced behavior for hidden files, empty extensions, and names with multiple dots.

## Test/Build Signals

Useful signals include platform-specific path tests for Unix, Windows, Cygwin, verbatim paths, UNC paths, drive-relative paths, and root-only paths; iterator forward/backward equivalence and fused behavior; equality, ordering, and hashing normalization tests; `push`, `pop`, extension, and trailing-separator mutation tests; conversion and ownership round-trip tests for `PathBuf`, `Box<Path>`, `Rc<Path>`, and `Arc<Path>`; filesystem alias tests; and `absolute`/`normalize_lexically` tests covering empty input, `..` escape errors, and symlink-sensitive caveats.
