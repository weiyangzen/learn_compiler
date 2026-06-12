# Research: sources/llvm-project/polly/cmake/polly_macros.cmake

## Purpose
Defines Polly-specific CMake macros for adding libraries, loadable modules, and IDE source groups.

## Important APIs/data structures
Provides `add_polly_library`, `add_polly_loadable_module`, `setup_polly_source_groups_helper`, and `setup_polly_source_groups`. Consumes variables such as `MODULE`, `SHARED_LIBRARY`, `LLVM_COMMON_DEPENDS`, `LLVM_USED_LIBS`, `POLLY_LINK_LIBS`, `LLVM_LINK_COMPONENTS`, `LLVM_POLLY_LINK_INTO_TOOLS`, and `LLVM_INSTALL_TOOLCHAIN_ONLY`.

## Control flow
`add_polly_library` gathers sources, optionally includes headers for IDEs, selects library kind, creates the target, links LLVM/Polly dependencies, configures LLVM components, installs the target, and exports it when linking into tools. `add_polly_loadable_module` temporarily forces module mode and applies Apple module link flags. Source-group helpers recursively group source/header files.

## Dependencies
Depends on LLVM CMake functions such as `llvm_config` and `add_llvm_install_targets`, and on standard CMake target/link/install commands.

## Integration points
Used by Polly subdirectories to create consistent library/module targets with install/export behavior matching LLVM build modes.

## Risks
Global variable flags like `MODULE` are stateful and can leak if not restored carefully. Install/export behavior differs when Polly is linked into tools.

## Test/build signals
Validated by successful target creation, linking, installation targets, and IDE source grouping in generated projects.
