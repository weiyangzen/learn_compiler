# Research: sources/meson/mesonbuild/compilers/detect.py

## Purpose

This file is Meson's compiler and static-linker discovery hub. It defines default executable names per language and platform, maps a requested language to a detector, probes candidate binaries, classifies them from version/help output, constructs concrete compiler objects, attaches appropriate linker objects, runs sanity checks through `detect_compiler_for()`, and records detected compilers in `env.coredata.compilers`.

## Important APIs/Data Structures

Key public entry points are `compiler_from_language()`, `detect_compiler_for()`, `detect_static_linker()`, and the `detect_*_compiler()` functions for C, C++, CUDA, Fortran, Objective-C, Java, C#, Cython, Vala, Rust, D, Swift, NASM, MASM, and TI linear assembly. `defaults` maps logical tool names to preferred executable names. `_get_compilers()` resolves cross/native binary entries and compiler cache executables. `_handle_exceptions()` centralizes failure reporting. `_get_gnu_compiler_defines()`, `_get_clang_compiler_defines()`, `_get_gnu_version_from_defines()`, and `_get_lcc_version_from_defines()` provide define-based version detection.

## Control Flow

Language detection starts in `compiler_from_language()` and delegates to the corresponding detector. Most detectors call `_get_compilers()`, iterate candidate executable lists, run a version/help command via `Popen_safe_logged()` or `Popen_safe()`, parse output with `search_version()` and compiler-specific string checks, then instantiate the matching compiler class. C/C++ and Fortran detection contain the largest decision trees and choose linkers through `guess_win_linker()`, `guess_nix_linker()`, or direct linker class construction. Static linker detection similarly probes `ar`-like tools and dispatches by output signatures.

## Dependencies

The file depends on Meson environment/coredata APIs, `BinaryTable`, `ExternalProgram`, machine data, `mesonlib` process/version helpers, logging via `mlog`, and linker guessing/classes from `mesonbuild.linkers`. It lazily imports concrete compiler modules inside detector functions to avoid broad import cycles.

## Integration Points

Detected compiler objects feed `env.coredata.process_compiler_options()`, `env.add_lang_args()`, `env.update_build_machine()`, sanity checks, and linker selection. Cross files integrate through `env.lookup_binary_entry()`, including language-specific `_ld` entries. Rust and assembly detection depend on a detected C compiler to infer linker/machine behavior. CUDA requires an existing C++ compiler for the same machine.

## Risks

The main risk is signature drift in compiler output: many branches key off substrings such as `Microsoft`, `flang-new`, `NVIDIA Compilers and Tools`, or vendor-specific banner text. Some paths require temporary source files or linker probes and can fail if tools create object files in unexpected locations. Cross builds are strict when binaries are missing unless a detector explicitly allows build-machine fallback. Several embedded/vendor toolchains need explicit cross-file linker entries.

## Test/Build Signals

Useful signals include successful version/help probes, successful preprocessor define extraction for GNU/Clang-like tools, successful linker guessing, `env.add_lang_args()` registration, and `comp.sanity_check()` completion. Failure messages from `_handle_exceptions()` preserve per-candidate OSError or output-based rejection details.
