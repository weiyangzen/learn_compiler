# Research: sources/pkgconf/fuzzer/parser-fuzzer.c

## Purpose
`parser-fuzzer.c` is a libFuzzer harness for pkgconf's `.pc` parser. It writes arbitrary fuzzer input to a temporary `.pc` file and asks libpkgconf to parse it as a package file.

## Important APIs and Data Structures
The entry point is `LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`. Helpers include `write_all()` for robust file writes and `environ_lookup_handler()` that disables environment lookups by always returning NULL. The harness creates a `pkgconf_cross_personality_t`, a `pkgconf_client_t`, a temporary file path, and a parsed `pkgconf_pkg_t *`.

## Control Flow
Empty inputs return immediately. For non-empty inputs, the harness creates a default personality and client, creates `/tmp/pkgconf-fuzz-XXXXXX.pc` using `mkstemps()`, writes the input fully, closes the file, parses it with `pkgconf_pkg_new_from_path()`, frees any resulting package, unlinks the file, frees the client, deinitializes the personality, and returns zero.

## Dependencies
It depends on libpkgconf client/personality/package parsing APIs and POSIX file functions exposed through project standard includes. It is built by the fuzzer Meson target with libFuzzer sanitizer flags.

## Integration Points
The harness directly fuzzes the path-based package parser while using real client initialization and default personality state. It intentionally avoids environment influence to improve reproducibility.

## Risks
Temporary files are created in `/tmp`, which can be problematic for sandboxed or non-POSIX environments. If `write_all()` fails after file creation, cleanup unlinks and frees client but does not deinitialize the personality in that branch. The harness fuzzes file parsing but not search-path resolution or dependency solving.

## Test and Build Signals
Build with the Meson fuzzer target and run the executable on seed `.pc` files. Sanitizer crashes, leaks, or timeouts indicate parser issues. A smoke test should include empty input, random bytes, and valid `.pc` fixtures.
