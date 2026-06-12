# Research: sources/ninja/misc/manifest_fuzzer.cc

## Purpose

`manifest_fuzzer.cc` is the libFuzzer entry point for fuzzing Ninja manifest parsing. It writes arbitrary fuzzer input to a temporary `build.ninja`, invokes `ManifestParser::Load`, and discards parser errors.

## Important APIs/Data Structures

- `LLVMFuzzerTestOneInput(const uint8_t* data, size_t size)` is the fuzzing ABI entry point.
- `RealDiskInterface`, `State`, and `ManifestParser` are the core Ninja objects under test.
- The temporary path is hard-coded as `/tmp/build.ninja`.

## Control Flow

For every fuzz input, the function opens `/tmp/build.ninja` in binary write mode, writes the input bytes, closes the file, constructs a fresh parser state, and calls `parser.Load()` on the temporary file. It then removes the file and returns zero regardless of parse success.

## Dependencies

The fuzzer includes `disk_interface.h`, `state.h`, and `manifest_parser.h`, plus C/C++ standard headers. The oss-fuzz build script compiles this file and links it with object files from the Ninja build and `$LIB_FUZZING_ENGINE`.

## Integration Points

This file integrates with OSS-Fuzz through `misc/oss-fuzz/build.sh`. It targets the same manifest loading path used by the `ninja` executable, so crashes, assertion failures, and sanitizer findings in parser code are surfaced through fuzzing.

## Risks

The fixed `/tmp/build.ninja` path is simple but can collide if multiple fuzzing processes share the same filesystem namespace. The write call does not verify a full write. The cleanup uses `std::__fs::filesystem::remove_all`, which is implementation-specific and may be less portable than `std::filesystem`. Because parser errors are ignored, only memory safety and crash behavior are observed.

## Test/Build Signals

Build through `sources/ninja/misc/oss-fuzz/build.sh` in an OSS-Fuzz-compatible environment. Useful signals are successful fuzzer binary creation, sanitizer-clean runs on seed inputs, and crash reproducer inputs that minimize to parser defects rather than harness file I/O issues.
