# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/Transforms/Passes.td

## Purpose
Defines SPIR-V transform pass metadata for TableGen-generated constructors, registration, C API bindings, and documentation.

## Important APIs/data structures
- `SPIRVCanonicalizeGLPass` runs GL-specific canonicalizations.
- `SPIRVCompositeTypeLayoutPass` decorates composite types with Vulkan layout information.
- `SPIRVLowerABIAttributesPass` lowers interface-variable and entry-point ABI attributes into SPIR-V globals, entry points, and execution modes.
- `SPIRVRewriteInsertsPass` rewrites chains of `spirv.CompositeInsert` into `spirv.CompositeConstruct`.
- `SPIRVUnifyAliasedResourcePass` unifies aliased resource accesses and names its custom constructor.
- `SPIRVUpdateVCEPass` deduces minimal version/capability/extension requirements.
- `SPIRVWebGPUPreparePass` expands unsupported constructs for WebGPU/WGSL.
- `SPIRVReplicatedConstantCompositePass` promotes splat composite constants to replicated-composite extension ops.

## Control flow
TableGen consumes these definitions to generate pass declaration and registration code. Runtime pipelines invoke passes by textual names such as `spirv-update-vce` or `spirv-webgpu-prepare`.

## Dependencies
Depends on `mlir/Pass/PassBase.td`, generated pass infrastructure, and implementation files that define the declared passes.

## Integration points
Used by SPIR-V lowering and post-processing pipelines, ABI lowering, Vulkan layout preparation, WebGPU preparation, and VCE update workflows.

## Risks
- Several descriptions encode target-specific assumptions, especially Vulkan layout and WebGPU unsupported-op expansion.
- `SPIRVUpdateVCEPass` requires target environment information to choose among alternative enabling capabilities/extensions.
- Typographical drift in pass names is user-visible because command-line pipelines depend on them.

## Test/build signals
Pass registration tests should confirm every command-line pass name is accepted. Functional tests should cover ABI lowering, Vulkan layout decoration, VCE deduction, WebGPU expansion, insert rewriting, alias unification, and replicated-constant promotion.
