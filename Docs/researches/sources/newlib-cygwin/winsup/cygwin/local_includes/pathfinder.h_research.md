# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/pathfinder.h

Purpose: Provides a small C++ helper for searching a list of directories for the first basename that satisfies a caller-defined criterion. It is designed for efficient PATH-style searches with multiple candidate basenames.

Important APIs/data structures: `pathfinder` aliases `vstrlist` as `searchdirlist` and `basenamelist`. It owns basename buffers, the longest basename length, and search-directory buffers with extra capacity for appending any basename. `criterion_interface` tests separate directory and basename iterators. `simple_criterion_interface` builds a temporary full filename and calls `testfile`. `path_conv_criterion_interface` runs `path_conv::check`, and `exists_and_not_dir` accepts existing non-directories.

Control flow: Construction takes ownership of a basename list and computes maximum basename length. `add_searchdir`, `add_searchpath`, or `add_envsearchpath` populate directories. `find()` iterates directories outermost and basenames innermost, returning the first criterion match and optionally exposing the matching list members.

Dependencies: Includes `vstrlist.h` and depends on `path_conv`, `strlen`, `strchr`, `getenv`, `memcpy`, and `debug_printf` from the wider Cygwin environment.

Integration points: Exec/search code can use this to locate a command or DLL candidate across a search path. It complements `path.h` by allowing criteria that require a complete `path_conv`.

Risks: The basename list is emptied by ownership transfer, so callers must not reuse it. `simple_criterion_interface` mutates directory buffers temporarily; buffer sizing relies on the constructor's max-length calculation. PATH splitting is colon-based and must match Cygwin path-list conventions.

Test/build signals: Build validates iterator and allocator APIs from `vstrlist`. Behavior tests should cover empty path elements, multiple basenames, environment-derived search paths, mutable buffer reset after failed checks, and preserving found directory/basename pointers.
