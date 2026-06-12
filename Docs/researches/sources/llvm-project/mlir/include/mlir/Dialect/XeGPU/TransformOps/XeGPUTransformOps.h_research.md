# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/TransformOps/XeGPUTransformOps.h

## Purpose

`XeGPUTransformOps.h` exposes the generated C++ declarations for XeGPU-specific transform dialect operations and declares the extension registration hook.

## Important APIs and Data Structures

The header includes Transform dialect, transform type/interface, and static value utility headers. It defines `GET_OP_CLASSES` before including `XeGPUTransformOps.h.inc`, which materializes generated op classes. It declares `mlir::xegpu::registerTransformDialectExtension(DialectRegistry &registry)`.

## Control Flow

Consumers include this header to get generated op class declarations. At initialization time, clients call the registration hook to add XeGPU transform operations to a `DialectRegistry`.

## Dependencies

It depends on generated TableGen output from `XeGPUTransformOps.td`, MLIR Transform dialect headers, transform interfaces, and `DialectRegistry`.

## Integration Points

This header bridges TableGen-defined transform ops into C++ tools, pass pipelines, and transform dialect scripts. It is typically paired with a `.cpp` implementation that defines custom `apply` behavior and registers the extension.

## Risks

The generated include path must match CMake output. A missing registration call means transform scripts may parse but fail to resolve XeGPU transform ops. Version skew between the `.td` file and generated includes causes build failures.

## Test/Build Signals

Build signals include successful generation and inclusion of `XeGPUTransformOps.h.inc`. Test signals include transform dialect parsing for `transform.xegpu.*` ops and registry tests that prove the extension is available when requested.
