# Research: sources/valgrind/coregrind/m_ume/script.c

## Purpose

`m_ume/script.c` implements hash-bang script recognition and loading. It parses the interpreter path and optional single argument from the first script line, updates `ExeInfo`, adjusts Valgrind's recorded executable name, and recursively executes the interpreter through UME.

## Important APIs and Data Structures

- `VG_(match_script)(hdr, len)` returns true when the header starts with `#!` and contains a non-empty interpreter token.
- `VG_(load_script)(fd, name, info)` parses the first 4096 bytes of the script and updates interpreter-related fields.
- `ExeInfo::interp_name`, `ExeInfo::interp_args`, and `ExeInfo::argv` are the main mutable outputs.
- `VG_(args_the_exename)` is updated to match the script path used as the user-visible executable name.

## Control Flow

The matcher verifies the first two bytes, skips spaces and tabs after `#!`, rejects empty or newline-only interpreter fields, and otherwise lets the dispatcher select the script loader.

The loader rereads the first chunk of the file, asserts hash-bang syntax, skips initial whitespace, terminates the interpreter token in-place, optionally extracts one argument up to newline, replaces `info->interp_name` and `info->interp_args`, rewrites `argv[0]` to the script name, updates `VG_(args_the_exename)`, and calls `VG_(do_exec_inner)(interp, info)` to load the interpreter as the actual executable image.

## Dependencies

The file depends on core file/syscall wrappers, libc string/character helpers, allocation helpers, client-state `VG_(args_the_exename)`, `ExeInfo` from public UME headers, and `VG_(do_exec_inner)()` from `priv_ume.h`.

## Integration Points

`m_ume/main.c` adds this matcher/loader after the native binary handler. The loader feeds interpreter metadata into later stack/argument setup and recursively re-enters native loader selection for `/bin/sh`, Python, or any other hash-bang interpreter.

## Risks

Only the first 4096 bytes are parsed. The code assumes a newline or whitespace delimiter exists within the read buffer and mutates the stack buffer in place. It supports at most one interpreter argument string, matching traditional kernel behavior but not shell tokenization. The `name` pointer can alias `VG_(args_the_exename)`, so the free/replace logic must preserve ownership carefully.

## Test and Build Signals

Runtime signals include successful execution of scripts with `#! /path`, scripts with one interpreter argument, rejection of `#!` lines without an interpreter, correct `argv[0]` script name propagation, and recursive failure diagnostics when the interpreter cannot be loaded. Build validation is tied to all UME-supported OS configurations because script handling is common.
