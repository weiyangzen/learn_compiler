# Research: sources/pkgconf/txt2rtf.py

## Purpose
Converts a plain UTF-8 text file into a minimal RTF document, used by Windows packaging to turn `COPYING` into `License.rtf` for the MSI UI.

## Important APIs/Data Structures
The public function is `text_to_rtf(input_file, output_file)`. The command-line interface expects exactly two arguments: input path and output path.

## Control Flow
The script reads text as UTF-8, escapes backslashes and braces for RTF, maps newlines to `\par`, wraps the text in a fixed RTF header/body/footer, writes UTF-8 output, and prints a completion message. Incorrect arity prints usage and exits with status 1.

## Dependencies
Uses only Python's standard `sys` module and file I/O. It is invoked by `meson.build` through a `custom_target` on Windows.

## Integration Points
Feeds the WiX MSI configuration by producing the `LICENSE_RTF` artifact from `COPYING`.

## Risks
The RTF header advertises ANSI codepage 1252 while reading/writing UTF-8, so non-ASCII license text could render unexpectedly. The converter performs minimal escaping and no rich formatting; it assumes trusted local input and output paths.

## Test/Build Signals
The Windows Meson packaging target validates this path. Direct signal is `python3 txt2rtf.py COPYING License.rtf` producing an RTF file and a completion message.
