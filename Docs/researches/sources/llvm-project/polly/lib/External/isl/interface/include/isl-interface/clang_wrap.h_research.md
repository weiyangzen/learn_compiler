# Research: sources/llvm-project/polly/lib/External/isl/interface/include/isl-interface/clang_wrap.h

## Purpose

`clang_wrap.h` provides a compatibility wrapper around Clang frontend setup for the isl interface extractor. It hides Clang/LLVM API version differences while constructing a compiler instance, target, diagnostics, preprocessor, AST context, and parse action for a single input file.

## Important APIs and Data Structures

- Compatibility helpers include `construct_driver`, `ClangAPI::command`, `create_from_args`, `set_sysroot`, `construct_invocation`, `create_target_info`, `create_diagnostics`, `create_preprocessor`, `create_main_file_id`, `set_lang_defaults`, and file-error handling utilities.
- `ResourceDir` points to the configured Clang resource directory, defaulting under `ISL_CLANG_PREFIX`.
- The central abstraction is `isl::clang::Wrap`, whose virtual hooks let subclasses suppress diagnostics, add include paths, add macros, handle errors, and process a prepared `CompilerInstance`.
- The wrapper includes conditional code controlled by configure-detected macros for changing Clang APIs.

## Control Flow

A caller derives from `Wrap` and invokes its run path with a filename. The wrapper creates diagnostics and target info, builds an invocation through Clang's driver to discover include arguments, configures language defaults, resource paths, caller include paths and macros, sets the main file, creates preprocessing/AST infrastructure, parses the translation unit, and delegates handling or error reporting to virtual hooks.

## Dependencies

The header depends on generated `isl-interface/config.h`, LLVM support/driver APIs, Clang AST/basic/driver/frontend/lex headers, C++ memory/string/vector utilities, and optionally `set_lang_defaults_arg4.h`. It uses many compatibility macros emitted by configure checks.

## Integration Points

`extract_interface.cc` derives `Extractor` from `isl::clang::Wrap` to run the annotation collector. The wrapper is the portability layer that lets the extractor support multiple Clang versions and platform-specific include/sysroot behavior.

## Risks

Clang frontend APIs are unstable, making this file sensitive to LLVM upgrades. Incorrect resource directory, target triple, sysroot, or include path setup can make the extractor parse different headers than the build uses. Suppressing or creating diagnostics differently across Clang versions can mask failures. Since this is header-implemented, changes can affect all extractor builds immediately.

## Test and Build Signals

Signals include successful configuration against the active LLVM/Clang, extractor compilation, parsing a representative isl header without system include failures, correct behavior across Clang versions covered by compatibility macros, and clear failure paths when the input file cannot be opened or parsed.
