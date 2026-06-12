# Research: sources/uclibc-ng/libc/misc/wordexp/wordexp.c

## Purpose

`wordexp.c` implements POSIX shell-style word expansion for uClibc-ng. It supports tilde expansion, parameter expansion, command substitution, arithmetic expansion, field splitting, pathname globbing, and cleanup through `wordfree`.

## Important APIs and Data Structures

Important public APIs are `wordexp and wordfree; key data structures are wordexp_t`, `dynamic we_wordv vectors`, `parser buffers managed by w_addchar`, `w_addmem`, `and w_addword`, `and process argument globals __libc_argc and __libc_argv. Internal parsers include parse_backslash`, `parse_squote`, `parse_dquote`, `parse_dollars`, `parse_param`, `parse_comm`, `parse_backtick`, `parse_arith`, `and parse_glob`.

## Control Flow

`wordexp` initializes or reuses the output vector according to flags, derives IFS behavior, then walks the input string through recursive-descent parser helpers. Dollar and quote handlers may recurse into parameter, arithmetic, or command substitution. Command substitution forks a shell with stdout captured through a pipe, splits output when unquoted, trims trailing newlines, and checks shell syntax on nonzero status. Globbing uses `glob` and appends matches to the word vector. `wordfree` releases vector entries and resets the result.

## Dependencies

Dependencies include shell path constants from `<paths.h>`, `fork/vfork`, `pipe/pipe2`, `execve`, `waitpid`, `glob`, `fnmatch`, `passwd lookup for tilde expansion`, `environment access`, `and stdlib allocation. Feature behavior depends on MMU availability and __WORDEXP_FULL`.

## Integration Points

It integrates the POSIX `wordexp` API with libc process/environment facilities and with `/bin/sh`. It also depends on the password/group subsystem for `~user` expansion through `getpwnam_r` and `getpwuid_r`.

## Risks

Risks are high because this parser executes shell commands and manipulates many dynamic buffers. Edge cases include nested quotes, unterminated substitutions, arithmetic divide-by-zero, IFS semantics, `WRDE_NOCMD`, `WRDE_UNDEF`, child cleanup on allocation failure, and vfork constraints on no-MMU targets.

## Test and Build Signals

Build signals are `UCLIBC_HAS_WORDEXP builds. Test signals should include all POSIX flags`, `no-command mode`, `undefined variables`, `tilde expansion`, `parameter actions (:-`, `:=`, `:?`, `:+`, `%`, `#)`, `command substitution output splitting`, `syntax failures`, `glob matches and no matches`, `and wordfree` leak checks.
