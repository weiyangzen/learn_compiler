# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/NVVMDialect.td

## Purpose
This TableGen file declares the NVVM dialect. It sets the dialect name, C++ namespace, dependency on the LLVM dialect, attribute verification behavior, default attribute parser/printer behavior, and dialect-level helper APIs for NVVM-specific function/global annotations.

## Important APIs/Data Structures
The central definition is `NVVM_Dialect : Dialect` with `name = "nvvm"` and `cppNamespace = "::mlir::NVVM"`. It declares `LLVM::LLVMDialect` as a dependent dialect and enables `hasOperationAttrVerify`.

The extra class declaration exposes static string accessors for attributes and metadata names: `nvvm.kernel`, `nvvm.maxntid`, `maxntidx/y/z`, `nvvm.reqntid`, `reqntidx/y/z`, `nvvm.cluster_dim`, `cluster_dim_x/y/z`, `nvvm.cluster_max_blocks`, `nvvm.minctasm`, `nvvm.maxnreg`, `nvvm.grid_constant`, `nvvm.blocksareclusters`, and `nvvm.managed`. It also declares `verifyRegionArgAttribute`.

## Control Flow
The file is declarative. TableGen generates the dialect class and connects operation attribute verification to the declared C++ hook. At runtime, the dialect-level verifier can reject invalid NVVM attributes attached to operations or region arguments. The default attribute printer/parser handles attributes owned by the dialect unless individual attributes define custom formats.

## Dependencies
The file includes `mlir/IR/DialectBase.td`. It depends on the LLVM dialect by name rather than directly including LLVM operation definitions. Generated code relies on C++ implementations for operation attribute verification and region-argument attribute verification.

## Integration Points
NVVM operation definitions and enum/attribute files include or refer to this dialect definition. Passes and translations use the static accessor names to attach or inspect kernel attributes, CTA/thread constraints, cluster annotations, register constraints, grid-constant argument attributes, managed globals, and blocks-are-clusters launch semantics. The dependent dialect declaration ensures LLVM types and operations are available when NVVM IR is loaded.

## Risks
Attribute name strings are ABI-like contracts for parser/printer behavior, passes, and LLVM/PTX translation. Renaming them or changing verifier semantics can break existing IR. `nvvm.blocksareclusters` has documented constraints requiring kernel functions plus `nvvm.reqntid` and `nvvm.cluster_dim`; failure to enforce these consistently can produce invalid PTX metadata. Region argument verification must distinguish valid NVVM argument attributes from operation or function attributes.

## Test/Build Signals
TableGen generation should verify dialect declaration syntax and generated dialect includes. Parser/printer tests should exercise NVVM attributes using the default attribute printer/parser. Verifier tests should cover valid and invalid kernel, thread/block/cluster, managed, grid-constant, and blocks-are-clusters annotations. Dialect loading tests should ensure the LLVM dialect dependency is available.
