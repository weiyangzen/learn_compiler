# Research: sources/ninja/misc/oss-fuzz/build.sh

## Purpose

`oss-fuzz/build.sh` builds Ninja's manifest parser fuzzer in the environment expected by OSS-Fuzz. It compiles Ninja, compiles `manifest_fuzzer.cc`, archives Ninja object files into a fuzzing library, links the fuzzer, and packages seed corpus data.

## Important APIs/Data Structures

- Environment variables such as `$SRC`, `$OUT`, `$CXX`, `$CXXFLAGS`, and `$LIB_FUZZING_ENGINE` are supplied by OSS-Fuzz.
- `cmake -Bbuild-cmake -H.` and `cmake --build build-cmake` build the project.
- `fuzz_lib.a` aggregates object files found under the Ninja tree.
- `$OUT/fuzzer` is the final executable artifact.

## Control Flow

The script enables `bash -eu`, configures and builds Ninja with CMake from the repository root, changes to `$SRC/ninja/misc`, compiles `manifest_fuzzer.cc` with include path `/src/ninja/src`, archives all discovered object files from the parent tree into `fuzz_lib.a`, links the fuzzer with the libFuzzer engine, and zips a sample seed corpus.

## Dependencies

It depends on Bash, CMake, a C++ compiler, `ar`, `find`, `zip`, and OSS-Fuzz-provided environment variables. It also depends on `manifest_fuzzer.cc` and the sample corpus file referenced by `$SRC/sample_ninja_build`.

## Integration Points

The script is the build contract between Ninja and OSS-Fuzz. It links the fuzz entry point against compiled Ninja parser code, giving continuous fuzz coverage of manifest loading.

## Risks

The `find .. -name "*.o"` archive step may include more object files than strictly necessary, which can create duplicate symbol or platform-specific link issues if the build layout changes. The seed corpus path appears to use `$SRC/sample_ninja_build` while the repository also contains `misc/oss-fuzz/sample_ninja_build`, so packaging depends on OSS-Fuzz checkout layout. `bash -eu` will stop on unset variables or failed commands, which is good for CI but unforgiving locally.

## Test/Build Signals

In OSS-Fuzz or a compatible container, success is creation of `$OUT/fuzzer` and `$OUT/fuzzer_seed_corpus.zip`. Follow-up signals are sanitizer-clean execution on the seed corpus and useful crash reports against manifest parsing code.
