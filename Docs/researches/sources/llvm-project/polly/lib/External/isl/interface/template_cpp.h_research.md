# Research: sources/llvm-project/polly/lib/External/isl/interface/template_cpp.h

## Purpose

`template_cpp.h` declares the public model and generator entry points for ISL's typed C++ binding generator. It defines the tuple-kind abstractions used to describe template arguments, the per-class specialization container, and the `template_cpp_generator` class that extends the plain C++ generator.

The header is intentionally small: it exposes the types needed by the implementation and by code that instantiates the templated generator, while keeping most signature matching and printing policy in `template_cpp.cc`.

## Important APIs/Data Structures

- `struct Fixed` is a tag type used by `TupleKindPtr` to construct tuple kinds for non-template entities such as context, integer, string, and result/status placeholders.
- `struct TupleKindPtr` derives from `std::shared_ptr<const TupleKind>` and adds domain-specific constructors:
  - Default constructor for null tuple-kind pointers.
  - `TupleKindPtr(Fixed)` for fixed non-template kinds.
  - `TupleKindPtr(Base)` for wrapping an existing shared pointer.
  - `TupleKindPtr(const std::string &name)` for named proper tuple kinds.
  - `TupleKindPtr(const TupleKindPtr &left, const TupleKindPtr &right)` for nested pair kinds.
- `using Substitution = std::unordered_map<std::string, TupleKindPtr>` maps tuple placeholder names to replacement tuple kinds.
- `struct TupleKind` is the polymorphic base for tuple-kind nodes:
  - `to_string()` returns generated-code spelling.
  - `params()` returns template parameter names referenced by the kind.
  - `apply()` substitutes named placeholders.
  - `left()` and `right()` expose pair children when applicable.
  - `name` stores the base tuple-kind name.
- `struct Kind` extends `std::vector<TupleKindPtr>` and represents the tuple shape of a generated object:
  - `is_anon()` detects final `Anonymous` tuple kinds.
  - `is_set()` detects single-tuple object kinds.
  - `is_anon_set()` detects a single anonymous tuple.
  - `params()` gathers distinct template parameters.
  - `apply()` applies a substitution to every tuple.
- `struct template_class` describes one generated typed class:
  - `class_name` is the template class name.
  - `super_name` is the fully qualified plain C++ interface superclass.
  - `clazz` references the extracted plain class metadata.
  - `class_tuples` stores known specialization kinds and can grow during generation.
  - `is_anon()`, `is_anon_set()`, and `add_specialization()` provide specialization management.
- `class template_cpp_generator` derives from `cpp_generator`:
  - Declares nested printer classes used by the implementation.
  - Provides `generate()` as the main output entry point.
  - Provides `foreach_template_class`, `print_forward_declarations`, and `print_friends`.
  - Owns `template_classes`, keyed by generated class name.

## Control Flow

Consumers construct `template_cpp_generator` with a Clang `SourceManager`, exported record declarations, exported function declarations, and the full function set. Construction delegates to `cpp_generator` and then registers typed template classes in the implementation.

After construction, `generate()` is the main public operation. It prints the complete templated interface to the output stream selected by the implementation. The declared helper methods support that generation:

1. `foreach_template_class` iterates the `template_classes` map and applies a callback.
2. `print_forward_declarations` emits template struct declarations and selected aliases.
3. `print_friends` emits friend declarations so template specializations can access controlled constructors.
4. Nested printer classes declared in the private section perform class declarations, method declarations, method definitions, and specialization traversal.

Tuple-kind control flow is polymorphic. Code can operate through `TupleKindPtr` and call `to_string`, `params`, `apply`, `left`, or `right` without knowing whether the pointed object is a simple named kind, a fixed kind, or a pair kind. `Kind` lifts those operations from one tuple to an ordered tuple sequence.

## Dependencies

- Includes standard headers for initializer lists, streams, maps, shared pointers, sets, strings, and unordered maps.
- Includes `cpp.h`, which supplies the base generator API and plain ISL binding model used by `template_cpp_generator`, including `cpp_generator`, `isl_class`, and Clang declaration types referenced in constructor signatures.
- Uses Clang types in the generator constructor signature:
  - `clang::SourceManager`
  - `clang::RecordDecl`
  - `clang::FunctionDecl`
- Depends on the implementation file for all method bodies and for concrete `TupleKind` subclasses.

## Integration Points

- This header is the typed-generator interface that other generator driver code includes when it needs to emit templated C++ bindings.
- `template_cpp_generator` integrates directly with the plain `cpp_generator` extraction results. It receives the same exported type/function sets and augments the plain classes with typed specializations.
- `template_class::clazz` keeps a direct reference to `isl_class`, allowing typed class printing to reuse the plain method and constructor metadata.
- `TupleKind`, `Kind`, and `Substitution` form the contract between high-level typed class generation and lower-level signature matching in the implementation.
- `print_forward_declarations` and `print_friends` are public because other output phases may need coordinated declarations around generated class bodies.

## Risks

- `TupleKindPtr` publicly inherits from `std::shared_ptr<const TupleKind>`. This makes pointer operations convenient but exposes shared-pointer behavior as part of the domain type's API.
- `Kind` publicly inherits from `std::vector<TupleKindPtr>`. Callers can mutate it with arbitrary vector operations, so invariants such as valid tuple counts and no duplicate parameters are enforced only by generator discipline.
- `template_class` stores `const isl_class &clazz`; the referenced class metadata must outlive every `template_class` instance.
- `class_tuples` is mutable generator state. Consumers must expect it to grow during generation rather than treating it as a fixed constructor-time list.
- The header forward-declares nested printer classes but does not expose their contracts. Changes in `cpp_generator::class_printer` can break the implementation without visible changes here.
- `Substitution` keys are plain strings, so tuple-kind names must remain unique within the intended matching context.

## Test/Build Signals

- A successful build must compile this header together with `template_cpp.cc` and the declarations from `cpp.h`.
- Constructor signature compatibility is a key compile signal because it binds this generator to Clang AST sets and the base `cpp_generator` constructor.
- Generated-code compile tests should verify that public methods declared here produce a complete typed interface through `generate()`.
- ABI/API-sensitive checks should cover the public data members of `template_class` and `template_cpp_generator::template_classes`, since external generator code may access them directly.
- Unit-style coverage, if added, should focus on `Kind` and `TupleKind` behavior through the public virtual API: parameter collection, substitution, anonymous-kind detection, and pair child access.
