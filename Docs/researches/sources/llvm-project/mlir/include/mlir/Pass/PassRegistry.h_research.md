# Research: sources/llvm-project/mlir/include/mlir/Pass/PassRegistry.h

## Purpose
This header declares registration and parsing utilities for MLIR passes and pass pipelines. It maps command-line arguments and textual pipeline names to builders that populate `OpPassManager` instances.

## Important APIs/Data Structures
- `PassRegistryFunction` adds passes to an `OpPassManager` from an opaque option string.
- `PassAllocatorFunction` constructs a concrete `Pass`.
- `PassRegistryEntry` stores the command argument, description, builder, and option handler for help output.
- `PassPipelineInfo` and `PassInfo` specialize registry entries for pipelines and individual passes.
- `PassRegistration` and `PassPipelineRegistration` provide static-initializer registration templates.
- `PassPipelineCLParser`, `PassNameCLParser`, and `PassReproducerOptions` support command-line parsing and reproducers.

## Control Flow
Registration inserts pass or pipeline builders into global registry state. Textual pipeline parsing looks up registry entries and calls `addToPipeline` with parsed option strings and an error handler. Command-line parser objects collect requested passes or a full `pass-pipeline` option, then add the selected entries to a pass manager.

## Dependencies
The header depends on `PassOptions.h`, `TypeID`, standard functions, optional values, and pass/parser forward declarations. It integrates with LLVM command-line parsing through parser wrapper classes.

## Integration Points
Dialect and transform libraries register passes using `PassRegistration` or generated registration functions. Tools call `parsePassPipeline`, `printRegisteredPasses`, and CLI parser classes to expose passes to users. `PassReproducerOptions` applies serialized reproducer configuration back onto a `PassManager`.

## Risks
Static registration order and duplicate arguments must be managed by registry implementation code. Pipeline builders must parse options and report failures accurately. The empty-options specialization rejects any non-empty option string, so accidentally passing options to no-option pipelines fails. Command-line individual pass options are mutually exclusive with explicit `pass-pipeline`.

## Test/Build Signals
Tests should cover pass lookup, pipeline lookup, option parsing failures, help printing, textual pipeline parsing, command-line parser exclusivity, pass-name parser behavior, and reproducer option application. Build signals include registered pass libraries and generated pass registration code.
