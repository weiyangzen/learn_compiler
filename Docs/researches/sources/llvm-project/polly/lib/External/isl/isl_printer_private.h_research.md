# Research: sources/llvm-project/polly/lib/External/isl/isl_printer_private.h

## Purpose
Defines the private `isl_printer` object shared by printer implementation files and internal helpers.

## Important APIs and Data Structures
The header exposes `struct isl_printer` fields for context, operations, file handle, string buffer, indentation/prefix/suffix state, output format, dump mode, YAML style/depth/stack, and `isl_id_to_id` notes. It declares internal `isl_printer_set_dump`.

## Control Flow
Users allocate a printer through implementation functions, then mutate these fields through public setters. YAML printing grows and shrinks `yaml_state`; note operations lazily allocate and update `notes`; file and string paths use `ops` to abstract output.

## Dependencies
Includes `isl/printer.h`, `isl_yaml.h`, and `isl/id_to_id.h`; relies on `FILE` and `isl_ctx` declarations visible through those headers. Local file signals: 53 lines; includes `isl/printer.h`, `isl_yaml.h`, `isl/id_to_id.h`; defines `ISL_PRINTER_PRIVATE_H`.

## Integration Points
This is the contract between `isl_printer.c` and internal print templates such as piecewise and schedule-constraint printers that need dump mode or private formatting behavior.

## Risks
Because the layout is private but shared internally, adding fields or changing ownership semantics requires matching constructor, copy, and free logic. Direct field access can bypass validation present in setter APIs.

## Test and Build Signals
Successful compilation of all printer users is the main build signal. Behavioral signals are stable formatting, correct YAML nesting, and no leaks in note or buffer lifecycle tests.
