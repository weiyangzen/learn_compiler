# Research: sources/ninja/tests/builddir_target/test_builddir_target.py

## Purpose
This Python integration test validates Ninja target lookup when `builddir` is set. It ensures a requested target can fall back to `$builddir/<target>` only when no literal target exists.

## Important APIs/data structures
The test class is `BuilddirTargetTest`. It uses `NINJA_PATH = os.path.abspath("./ninja")`, temporary directories from `tempfile.mkdtemp`, and `subprocess.run` in `_run_ninja`.

## Control flow
Each test creates a temporary working directory, writes a minimal `build.ninja`, invokes `./ninja` with target arguments, then checks return codes and filesystem results. Cases cover fallback success, exact-match priority, no-builddir failure, fallback for subdirectories, and fallback miss behavior.

## Dependencies
The test depends on Python standard modules `os`, `shutil`, `subprocess`, `tempfile`, and `unittest`, plus a built Ninja executable at repository-root `./ninja`. Build commands use shell utilities such as `touch`, `cp`, `mkdir`, and `dirname`.

## Integration points
This validates CLI target resolution logic and `builddir` handling in the manifest/build graph. It is an end-to-end test rather than a unit test, so it exercises parser, target lookup, command execution, and output creation.

## Risks
The test assumes POSIX shell commands, so it is likely Unix-oriented. It relies on `./ninja` existing relative to the original invocation directory before `setUp` changes into a temp directory. Exact-match priority is inferred from absence of `out/foo`, which depends on no side effects from the literal target.

## Test/build signals
Passing this file signals correct `builddir` fallback behavior for simple and nested targets, and correct error reporting for unknown targets.
