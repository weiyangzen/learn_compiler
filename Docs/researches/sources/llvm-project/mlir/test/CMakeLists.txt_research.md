# Research: sources/llvm-project/mlir/test/CMakeLists.txt

Purpose
This CMake file configures MLIR regression test infrastructure, lit site files, test dependencies, and feature-dependent integration test options.

Important APIs/data structures
It uses CMake targets/lists such as `MLIR_TEST_DEPENDS`, `configure_lit_site_cfg`, `add_lit_testsuite`, `add_lit_testsuites`, and `llvm_canonicalize_cmake_booleans`. Cache variables and options control CUDA, x86, Arm SVE/SME, Python, Vulkan, SPIR-V, and examples.

Control flow
The file adds subdirectories, defines integration-test options when enabled, canonicalizes booleans for lit, configures lit site files, accumulates tool/runtime dependencies based on build flags, creates `check-mlir-build-only`, and registers `check-mlir`.

Dependencies
It includes `MLIRCheckHardwareFeatures` and relies on LLVM/MLIR CMake macros from the surrounding build.

Integration points
This is the central connection between source tests, generated lit configuration, and build targets such as `mlir-opt`, C API test executables, runners, and runtime libraries.

Risks
Feature-gated dependencies must match lit `available_features`; otherwise tests can be selected without their tools or built tools can be omitted.

Test/build signals
The strongest signal is a successful `check-mlir-build-only` and `check-mlir` target configuration with the requested optional features.
