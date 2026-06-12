# Research: sources/newlib-cygwin/etc/update-copyright.py

## Purpose
This Python script scans selected source trees and canonicalizes copyright notices to the package's accepted Free Software Foundation form. It can optionally extend ranges to the current year and can run `quilt add` before modifying files.

## Important APIs/Data Structures
Core classes are `Errors`, `GenericFilter`, `Copyright`, `CmdLine`, and binutils-specific subclasses. `GenericFilter` owns skip lists for files, directories, extensions, fossilized files, and package-owned exceptions. `Copyright` owns regular expressions for years, continuation lines, primary notices, and suspicious unmatched copyright text. `BinutilsCopyright` registers canonical FSF holder spellings and external holders that should not be edited. `BinutilsCmdLine` registers supported directories and default directories.

## Control Flow
`BinutilsCmdLine().main()` parses options and directory arguments. For each selected directory, `Copyright.process_tree` walks files except skipped directories and files. `process_file` reads line by line, applies line filters, searches for copyright notices, and delegates matching notices to `update_copyright`. That method may merge continuation lines, validate the holder, canonicalize years, normalize the `(C)` spelling, and return replacement text. If any file changed and no errors were reported, the script writes a temporary file, optionally calls `quilt add`, and renames it into place.

## Dependencies
The script uses Python standard modules `os`, `re`, `sys`, `time`, and `subprocess`. The code uses Python 2-era constructs such as `xrange` and `file.next()`, so its direct runtime expectation is Python 2 despite the generic `#!/usr/bin/python` shebang.

## Integration Points
The default directory list covers binutils-style trees such as `bfd`, `binutils`, `etc`, `gas`, `gdb`, `include`, `ld`, `libiberty`, and `opcodes`. The filters intentionally skip generated files such as Autoconf `configure`, Automake outputs, gettext `.m4`, translations, license texts, and older ChangeLogs.

## Risks
Running under Python 3 will fail without compatibility changes. Regex-based notice detection can miss unusual formatting or report false positives for generated text. The script mutates files in place after a full-tree scan, so a run with overly broad directory arguments can create large mechanical diffs. External copyright holders are intentionally recognized but not rewritten.

## Test/Build Signals
Run `--help` to confirm option parsing, then test on a small copied directory or intentionally controlled fixture. Expected positive signals are deterministic rewritten year ranges and canonical FSF holder text. Expected failure signals are nonzero exit status with `unrecognised copyright holder`, `missing copyright holder`, `unrecognised year`, or `unrecognised directory`.
