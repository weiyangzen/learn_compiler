# Research: sources/pkgconf/libpkgconf/output.c

## Purpose
`output.c` implements a small output abstraction so libpkgconf can write formatted buffers to default stdio or caller-provided output backends.

## Important APIs/data structures
Exports include `pkgconf_output_putbuf`, `pkgconf_output_puts`, `pkgconf_output_fmt`, `pkgconf_output_vfmt`, `pkgconf_output_default`, `pkgconf_output_file_vfmt`, and `pkgconf_output_file_fmt`. `pkgconf_output_t` contains private data and a `write` callback taking a stream enum and buffer.

## Control flow
High-level put/fmt helpers build a temporary `pkgconf_buffer_t`, optionally add a newline, then call `output->write`. The default output object routes `PKGCONF_OUTPUT_STDOUT` and `PKGCONF_OUTPUT_STDERR` to `stdout` or `stderr`, writes the buffer with `fwrite`, and flushes. File format wrappers call `vfprintf`/`fprintf` and return booleans.

## Dependencies
The module depends on buffer formatting helpers and standard I/O. It is configured into clients by `pkgconf_client_init`.

## Integration points
Clients can replace `client->output` through `pkgconf_client_set_output`. Personality parsing uses `pkgconf_output_file_vfmt` for warnings, and command/front-end layers can use the abstraction for output capture.

## Risks
The write callback pointer is not null-checked. `pkgconf_output_file_vfmt` treats a zero-character successful write as false because it returns `ret > 0`, which may matter for empty format strings. `pkgconf_output_puts` always appends a newline.

## Test/build signals
Tests should exercise custom output callbacks, stdout/stderr selection, formatted output with varargs, empty buffers, newline toggling, failed `fwrite`/`vfprintf` behavior, and default object reuse across clients.
