# Research: sources/meson/data/test.schema.json

## Purpose
JSON Schema describing metadata files used by Meson's test cases, especially expected installed files, matrix options, and environment controls.

## Important APIs/Data Structures
Important top-level properties include `env`, `installed`, and `matrix`. `installed` entries require `file` and `type`, with enumerated artifact types such as files, executables, shared libraries, Python artifacts, import libraries, expressions, and links. Platform filters include `msvc`, `gcc`, `cygwin`, `windows`, and negated forms.

## Control Flow
A schema validator loads this file, then validates test metadata objects by rejecting additional top-level properties, checking required fields, enforcing enum values, and validating nested option matrices and skip expectations.

## Dependencies
Depends on JSON Schema tooling used by Meson's tests, and on test metadata files matching the schema's expected object shapes.

## Integration Points
Integrates with Meson's test runner validation path to catch malformed test descriptions before or during project test execution.

## Risks
Risks include schema drift from the test runner implementation, missing enum values for new artifact/platform types, and overly strict `additionalProperties: false` rejecting intentional extensions.

## Test/Build Signals
Signals are format/schema validation tests and project test runs that load metadata; failures should point to invalid keys, missing required fields, or unsupported enum values.
