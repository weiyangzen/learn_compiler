# Research: sources/llvm-project/offload/liboffload/API/Device.td

## Purpose
This TableGen file defines liboffload device-related API types and functions for device discovery and property queries.

## Important APIs and Data Structures
It defines `ol_device_type_t`, typed enum `ol_device_info_t`, floating-point capability flag enums/typedefs, callback typedef `ol_device_iterate_cb_t`, and functions `olIterateDevices`, `olGetDeviceInfo`, and `olGetDeviceInfoSize`.

## Control Flow
`olIterateDevices` calls a user callback for each available device until the callback returns false. Info query functions use a two-step size/query model: callers can ask for required size, then provide a sufficiently large buffer tagged by `PropName`.

## Dependencies
It depends on `APIDefs.td` and common types such as `ol_device_handle_t`, `ol_platform_handle_t`, and `ol_dimensions_t`.

## Integration Points
Device handles returned or iterated here are used by memory, queue, program, kernel, and event APIs. Typed property metadata allows generators to document and validate query output types.

## Risks
The enumerator `Host` uses mixed case unlike the uppercase style around it, which may affect generated naming conventions. Device info values must remain stable as new properties are appended.

## Test and Build Signals
Device iteration tests, property size/query tests, unsupported property tests, and invalid-device handle tests validate this API.
