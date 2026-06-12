# Research: sources/llvm-project/polly/test/lit.cfg

## Purpose
This lit configuration file defines how the Polly test subtree `sources/llvm-project/polly/test` is discovered and executed. It wires local substitutions, feature gates, test suffixes, and environment settings so the listed tests can run under LLVM lit.

## Important APIs/Data Structures
Important Python/lit API surfaces include imports `os`, `platform`, `re`, `subprocess`, `shlex`, `lit.formats`, `lit.util`, `lit.llvm`, `lit.llvm.subst`, config attributes `name`, `test_format`, `suffixes`, `test_source_root`, `test_exec_root`, `polly_obj_root`, `llvm_tools_dir`, `environment`, `extra_paths`, `llvm_libs_dir`, `polly_test_c_compiler`, `llvm_polly_link_into_tools`, `polly_lib_dir`, `llvm_shlibext`, plus 1 more, lit helpers `formats`, `util`, `llvm`, `llvm.subst`, `util.pythonize_bool`, `formats.ShTest`, and tool helpers `ToolSubst`, `ShTest`, `execute_external`. Substitution setup appears in 0 append call(s).

## Control Flow
Configuration code runs at lit startup, mutating the shared `config` object before any individual `.ll`, shell, or unit test is scheduled. It establishes names, suffixes, exclusions, source/build roots, tool substitutions, and available features that downstream tests consume in their RUN lines.

## Dependencies
The file depends on lit, LLVM lit helpers, Polly build configuration values, and tool paths made available by the surrounding CMake/lit integration. It prepares the test harness rather than defining optimizer behavior.

## Integration Points
Integration point is the lit test runner: parent or child `lit.cfg` files import this configuration context and rely on the same substitution vocabulary such as `%loadNPMPolly`, `%PATH%`, `%t`, and target-specific feature flags.

## Risks
Incorrect path setup or stale feature detection can silently skip tests, run them with the wrong tools, or make FileCheck substitutions differ between build directories. Configuration edits have broad blast radius because every test below the directory inherits the settings.

## Test/Build Signals
Validation signal is `llvm-lit` successfully discovering the suite, reporting expected features, and executing tests with the configured substitutions. Failures usually appear as unresolved substitutions, missing tools, skipped tests, or command-line mismatches.
