# Research: sources/newlib-cygwin/symlink-tree

## Purpose
This shell script creates a recursive symlink tree from a source directory into the current working directory. It is a build-support utility for out-of-tree or linked-source layouts.

## Important APIs/Data Structures
The script consumes `srcdir` and an optional whitespace-separated `ignore` list. It derives `prog`, `ignore_additional=". .. CVS"`, and `newsrcdir` for recursive calls. It uses `ls -a`, `test`, `mkdir`, `rm -f`, and `ln -s`.

## Control Flow
After validating at least one argument, the script normalizes relative paths so recursive invocations can find both itself and the source subtree. It iterates over every entry in `srcdir`: directories not in the ignore lists are created locally and processed recursively; non-directories are removed locally and replaced with symlinks to the source entry.

## Dependencies
The script depends on `/bin/sh` and POSIX-style filesystem commands. It assumes symlink support and source paths that do not break the unquoted `ls`/for-loop parsing model.

## Integration Points
Build systems can run this script from a destination directory to mirror a source tree while excluding selected directories. The recursive invocation passes the same ignore list to subdirectories.

## Risks
The script is not safe for filenames containing whitespace, shell glob characters, or newlines because it loops over command-substitution output and uses many unquoted variables. It also removes any existing non-directory destination file before linking.

## Test/Build Signals
Successful execution prints `..working in` for traversed directories and `..linked` for linked files, then exits zero. Usage errors exit 1.
