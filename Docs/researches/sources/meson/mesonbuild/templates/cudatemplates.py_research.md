# Research: sources/meson/mesonbuild/templates/cudatemplates.py

## Purpose
Defines CUDA sample templates for Meson's initializer, including `.cu` executable and shared-library examples with headers and tests.

## Important APIs/Data Structures
Template strings include `hello_cuda_template`, `hello_cuda_meson_template`, `lib_h_template`, `lib_cuda_template`, `lib_cuda_test_template`, and `lib_cuda_meson_template`. `CudaProject(FileHeaderImpl)` binds `source_ext='cu'`, `header_ext='h'`, and Meson version `1.3.0`.

## Control Flow
The module is declarative. File generation is performed by inherited `FileHeaderImpl` methods when selected by the sample factory.

## Dependencies
Imports `FileHeaderImpl`. Generated Meson snippets use the `cuda` language and otherwise mirror C++-style library, header, test, dependency, and pkg-config patterns.

## Integration Points
Selected by `samplefactory._IMPL['cuda']` for `meson init --language cuda`.

## Risks
CUDA availability and host compiler compatibility are external to these templates. The template must remain compatible with Meson's CUDA language support and generated export macro conventions.

## Test/Build Signals
Generated CUDA samples should configure with a CUDA compiler, compile `.cu` sources, run the basic test where supported, and install headers/pkg-config metadata.
