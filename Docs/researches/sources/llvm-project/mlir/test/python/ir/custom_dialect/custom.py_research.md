# Research: sources/llvm-project/mlir/test/python/ir/custom_dialect/custom.py

## Purpose
This file is a minimal custom dialect module used by Python dialect loading tests. It registers a user dialect class named `CustomDialect` with the MLIR Python extension mechanism.

## Important APIs/Data Structures
The important API is `_cext.register_dialect`. `CustomDialect` declares `DIALECT_NAMESPACE = "custom"`, which is the binding metadata used to associate the Python class with the MLIR dialect namespace.

## Control Flow
At import time, the class definition is decorated with `_cext.register_dialect`, so registration happens as a side effect of loading the module. There are no methods or runtime test bodies.

## Dependencies
It imports `_cext` from `mlir.dialects._ods_common`. The module assumes the MLIR Python extension support is available.

## Integration Points
This file is consumed by dialect discovery tests that append a prefix search path and import a Python module for an otherwise external dialect namespace.

## Risks
The file is intentionally tiny; the main risks are changing the namespace string, breaking decorator import paths, or adding side effects that interfere with dialect discovery.

## Test/Build Signals
The sibling `lit.local.cfg` excludes this helper from direct lit execution. It is validated indirectly by tests such as dialect prefix search-path loading.
