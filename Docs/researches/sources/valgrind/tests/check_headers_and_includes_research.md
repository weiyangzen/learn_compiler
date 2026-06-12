# Research: sources/valgrind/tests/check_headers_and_includes

## Purpose
This Perl policy checker scans Valgrind source trees for forbidden include relationships and assertion/panic APIs across core, tool, and exported header boundaries.

## Important APIs/Data Structures
Key data structures are `%coregrind_dirs`, `%tool_dirs`, `%dirs_to_ignore`, and `%tool_export_header`. Important subroutines include `main`, `process_dir`, `process_file`, `get_included_files`, `check_coregrind_export_header`, `check_coregrind_file`, `check_tool_file`, `check_assembler_file`, and `error`.

## Control Flow
It parses optional `--debug`, recursively enters supplied directories, classifies top-level directories, scans `.c`, `.S`, and `.h` files, extracts include directives with regular expressions, checks boundary rules, verifies assembler files instantiate `MARK_STACK_NO_EXEC` unconditionally, counts errors, and exits nonzero if any were found.

## Dependencies
Depends on Perl core modules `File::Basename` and `Getopt::Long`, shell `grep`, and the expected Valgrind directory layout. It does not parse C fully; it uses regexes and current working directory changes.

## Integration Points
Invoked by `post_regtest_checks` after regression testing. It enforces architecture boundaries between `include`, `coregrind`, and tool directories, including `shared` as a tool-like directory.

## Risks
Regex scanning can produce false positives or miss macro-generated includes. Unknown new top-level source directories cause a hard failure until the script is updated. Recursive `chdir` means error paths and symlink behavior must be treated carefully.

## Test/Build Signals
The main signal is exit status: 0 when no policy errors are found, 1 when errors are reported, and die messages for unknown directories or unreadable files.
