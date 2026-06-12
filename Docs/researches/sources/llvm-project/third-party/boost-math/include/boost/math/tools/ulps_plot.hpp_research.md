# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/ulps_plot.hpp

## Purpose
This header builds SVG ULP-error plots comparing one or more coarse implementations against a high-accuracy implementation over a sampled interval. It also draws an optional condition-number-derived half-ULP envelope.

## Important APIs/data structures
- `ulps_plot<F, PreciseReal, CoarseReal>` stores sampled precise/coarse abscissas, high-accuracy ordinates, condition envelope values, ULP vectors, colors, and SVG style settings.
- Constructor samples `[a,b]`, optionally perturbing precise abscissas before casting to coarse values.
- Chainable setters configure clipping, width, colors, title, gridline counts, and envelope visibility.
- `add_fn(G g, color)` computes ULP errors for a candidate implementation.
- `write(filename)` writes SVG output, and `operator<<` serializes the SVG.
- Detail helper `write_gridlines` writes SVG grid labels; `ends_with` validates `.svg` filenames.

## Control flow
Construction validates precision, sample count, and interval order, samples random abscissas, sorts them, evaluates the high-accuracy function, and computes condition envelope values using `evaluation_condition_number`. `add_fn` evaluates the candidate at coarse abscissas, computes the local coarse ULP spacing with `nextafter`, and stores normalized errors. SVG serialization computes y-axis bounds from all ULP vectors, applies clipping, maps data coordinates to graph coordinates, draws axes and gridlines, plots NaN/cropped/normal points, and emits top and bottom condition-envelope paths while skipping NaN or out-of-range segments.

## Dependencies
It includes standard algorithm, streams, containers, random, limits, exceptions, Boost standalone detection, and `boost/math/tools/condition_numbers.hpp`. Non-standalone builds use `boost::random::uniform_real_distribution`; standalone builds use `std::uniform_real_distribution` and restrict precision to long double or below.

## Integration points
The class is a diagnostic/reporting utility for numerical implementation comparisons. It integrates with arbitrary callable high- and low-accuracy functions and writes a self-contained SVG file.

## Risks
The constructor accepts a `random_seed` parameter but only explicitly seeds from `random_device` when the value is `-1`; other values leave the generator at its default seed rather than using the supplied seed. Serialization throws if no functions were added or width is too small. SVG text and color values are written without escaping. The ULP spacing calculation uses `nextafter` on absolute coarse values and can behave poorly near zero, infinities, or non-finite candidate outputs. There is also duplicated local declaration text in the small-error gridline branch in this source, which would be a compile error if present exactly as parsed by the compiler.

## Test/build signals
Tests should compile the header, construct plots for simple functions, verify deterministic sampling expectations, add multiple functions, write `.svg` and reject other extensions, exercise clipping/NaN colors, and build standalone/non-standalone modes with precise types above and below long-double precision.
