# Research: sources/meson/mesonbuild/scripts/tags.py

## Purpose
Generates editor/navigation tag databases using `cscope`, `ctags`, or `etags` over source files.

## Important APIs/Data Structures
`ls_as_bytestream()` returns tracked or discovered files as bytes. `cscope()`, `ctags()`, and `etags()` call the matching external tool. `run(args)` selects the tool and source directory.

## Control Flow
`run()` changes to the source directory, asserts the requested tool is supported, and dispatches through `globals()`. File listing prefers `git ls-tree -r --name-only HEAD` when `.git` exists; otherwise it recursively lists non-hidden files.

## Dependencies
Uses standard `subprocess`, `os`, and `pathlib`; external dependencies are `cscope`, `ctags`, and `etags`.

## Integration Points
Backs Meson's tag-generation targets or developer commands.

## Risks
Git mode lists HEAD-tracked files, not untracked working tree files. The fallback ignores any path part starting with dot. `globals()` dispatch is protected by an assert but still depends on Python assertions being enabled.

## Test/Build Signals
Successful runs return the external tool status and create the expected tag database files. Tests should cover git and non-git trees, hidden file filtering, and each tool command's input format.
