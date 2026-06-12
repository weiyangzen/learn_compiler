# Research: sources/pkgconf/cli/core.h

## Purpose
`cli/core.h` declares the shared CLI state and output/request flag bits used by `cli/main.c` and `cli/core.c`. It is the contract between option parsing and the core resolver/renderer.

## Important APIs and Data Structures
The file defines a `uint64_t` bit namespace for requested CLI operations and modifiers, including cflag/lib selectors, metadata selectors, graph modes, error handling, static/shared graph behavior, relocation, MSVC rendering, license/source output, environment output, and fragment tree output.

`pkgconf_cli_state_t` embeds a `pkgconf_client_t` and stores `want_render_ops`, `want_flags`, verbosity, traversal and package count limits, requested variable/filter/environment strings, version constraints, and output file handles. Public functions are `path_list_to_buffer()`, `pkgconf_cli_run()`, and `pkgconf_cli_state_reset()`.

## Control Flow
The header itself has no runtime flow, but it controls downstream flow by grouping mutually related request flags. `cli/main.c` sets fields and flag bits while parsing options, then calls `pkgconf_cli_run()`. `pkgconf_cli_run()` reads the same fields to configure libpkgconf and select output actions, and `pkgconf_cli_state_reset()` releases resources owned through the embedded client and file handles.

## Dependencies
This header assumes `pkgconf_client_t`, `pkgconf_fragment_render_ops_t`, `pkgconf_list_t`, and `pkgconf_buffer_t` are available from libpkgconf headers included by consumers. It also requires standard integer and file types to be available through the including compilation unit.

## Integration Points
The embedded `pkgconf_client_t` lets option parsing define global variables before full client initialization, and it lets core execution carry client data back into callbacks through `client->client_data`. The flag definitions must stay synchronized with the option table in `cli/main.c` and the dispatch checks in `cli/core.c`.

## Risks
The flag space is manually assigned bit positions; collisions would cause unrelated options to trigger each other. Because the state embeds the client, callers must follow the expected init/run/reset lifecycle and avoid double deinitialization. Adding flags past bit 63 would overflow the `uint64_t` model.

## Test and Build Signals
Compile failures in CLI files are the primary signal for struct or prototype drift. Behavioral tests should exercise every option bit added to this header, especially composite masks like `PKG_CFLAGS` and `PKG_LIBS`, because option parsing and dispatch both depend on those combinations.
