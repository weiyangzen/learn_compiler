# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-environ.c

## Purpose

Parses Atari TOS basepage command-line and environment blocks into newlib `environ`, `_atari_argc`, and `_atari_argv` without using heap allocation during startup.

## Important APIs and Data Structures

Exports `extract_env_vars`, `extract_cmd_args`, `setup_env_and_args`, `estimate_env_and_args_memory`, `_atari_argv`, and `_atari_argc`. Uses `_BasePage`, `_atari_4be_at_prg_start`, and a default `_proc_name`.

## Control Flow

It counts and filters program/global environment strings, tracks special `ARGV=`, removes duplicates by variable name, estimates storage, tokenizes command-line text with quote/escape handling, appends extended ARGV data when the TOS command length is 127, and writes pointer arrays plus copied command text into pre-reserved memory.

## Dependencies

Depends on `atari-gem_basepage.h` structures and on `atari-crti.S` passing a memory region immediately after BSS. It deliberately avoids libc allocation and broad string helpers because stack/heap are not fully established during estimation.

## Integration Points

`atari-crti.S` calls the estimate and setup functions; `atari-crt0.S` later passes `_atari_argc/_atari_argv` to `main`; libc uses `environ`.

## Risks

Parsing must tolerate malformed AES environment strings and duplicate variables. Bugs here corrupt early heap/argument memory. It assumes 32-bit pointers when computing reserved bytes.

## Test and Build Signals

Signals include `main` receiving expected argv values, `environ` being null-terminated and duplicate-filtered, and startup working without malloc before heap setup.
