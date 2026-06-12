# Research: sources/llvm-project/polly/lib/External/isl/interface/template_cpp.cc

## Purpose

`template_cpp.cc` implements the generator for ISL's typed C++ binding layer. It takes the plain C++ interface model inherited from `cpp_generator` and emits templated wrapper classes under `typed::`, where template arguments encode tuple-kind information such as domain, range, anonymous tuple, nested pair tuples, and parameter-only spaces.

The file's main job is to map plain ISL class and method metadata to a typed API surface. It does this by defining a compact kind/signature language, matching method signatures against class specializations, adding extra specializations when discovered, and printing forwarding declarations and definitions that call the corresponding plain C++ methods.

## Important APIs/Data Structures

- `TupleKind` and subclasses:
  - Base `TupleKind` represents a named tuple placeholder or fixed non-template kind.
  - `ProperTupleKind` represents a named template parameter or argument and contributes its name to template parameter lists, except for `Anonymous`.
  - `Pair` represents nested tuple kinds and prints as `pair<left, right>`.
- `TupleKindPtr` constructors:
  - `TupleKindPtr(Fixed)` creates a non-template fixed kind with an empty name.
  - `TupleKindPtr(std::string)` creates a proper tuple kind.
  - `TupleKindPtr(left, right)` creates a pair kind.
- Global tuple kind atoms:
  - Fixed/non-template: `Ctx`, `Integer`, `Str`, `Res`.
  - Special: `Anonymous`, `Leaf`.
  - Placeholders: `Domain`, `Domain2`, `Domain3`, `Range`, `Range2`, `Range3`.
- `Kind` is a vector of tuple kinds describing an object's tuple shape. It provides `is_anon`, `is_set`, `is_anon_set`, `params`, and `apply`.
- `Signature` is local to the implementation and records a return `Kind` plus argument `Kind`s. It supports parameter collection and substitution.
- `Substitution` maps tuple-kind names to tuple-kind pointers and is used for matching, specialization, renaming, and unification.
- `template_class` stores the generated class name, its plain-interface superclass name, the corresponding `isl_class`, and the mutable list of class specializations.
- `specialization` pairs a `template_class` with one concrete `Kind`.
- Printer hierarchy:
  - `specialization_printer` iterates all template classes and their specializations.
  - `template_cpp_generator::class_printer` contains shared method matching and printing logic.
  - `method_decl_printer` prints declarations and deleted methods.
  - `method_impl_printer` prints forwarding definitions.
  - `class_decl_printer` prints class definitions.
  - `class_impl_printer` prints out-of-class method definitions.
- Type printers:
  - `template_cpp_type_printer` qualifies ISL types as typed template wrappers, leaving `ctx` untemplated.
  - `template_cpp_kind_type_printer` prints a fixed kind.
  - `template_cpp_arg_type_printer` maps return/argument positions to signature kinds.
  - `template_method_type_printer` prints the current class specialization as the member class type.
  - `plain_cpp_type_printer` extracts unqualified plain type names for matching.

## Control Flow

Initialization starts in `template_cpp_generator::template_cpp_generator`. After base `cpp_generator` initialization, it iterates the inherited `classes` map, converts each class to its C++ name, looks up initial tuple specializations with `lookup_class_tuples`, and registers each eligible class with `add_template_class`.

`lookup_class_tuples` reduces a type name to a base kind using `base_type`, which strips `_list` suffixes and recognized prefixes such as `basic`, `multi`, `pw`, and `union`. It then consults `base_kinds`. Multi-expression types convert anonymous tuple kinds to named placeholders through `add_name`, so generated types can expose usable template parameters.

Generation runs through `template_cpp_generator::generate`:

1. Print typed forward declarations and `_on` aliases for anonymous function-like template classes that are not simple anonymous sets.
2. Use `class_decl_printer` to print every discovered specialization as a `struct` deriving from the plain C++ interface class.
3. Use `class_impl_printer` to print method definitions for those specializations.

Specialization iteration is deliberately dynamic. `specialization_printer::print_classes` loops over `class_tuples` by index because printing one specialization can discover another needed specialization and append it to the same vector.

Method emission flows through `class_printer::print_method`, which wraps methods in `NoCopyMethod`, then dispatches by `Method::Kind`:

- Static methods are matched through `static_methods`.
- Constructors use `special_constructors` first, then generic constructor signatures.
- Member methods handle `at` specially, then special class/name overrides, then type-named methods, then method-name variants such as name without return-type infix or callback argument suffix.

Actual matching happens in `print_matching_method`. It verifies tuple count, argument count including callback expansion, and `isl_ctx *` placement. It then renames shared parameters apart, checks if the current class specialization is a special case of the signature's matching kind, applies the resulting substitution, specializes anonymous arguments when the C type requires anonymity, validates the return kind, and prints the declaration or definition. If a signature is plausible but the current specialization is not specific enough, `add_specialization` attempts to unify the signature kind with the current specialization and appends the result for later printing.

Method definitions forward to the plain interface:

- Constructors delegate to the base-class constructor.
- Normal methods call `base_name::method_name(...)`, store `res`, and wrap it in the typed return type.
- Callback methods generate lambdas that receive plain ISL objects, convert callback arguments into typed wrappers, invoke the user callback, and pass those lambdas to the plain method. Only `isl_bool` and `isl_stat` callback method returns are supported.

## Dependencies

- Includes `template_cpp.h` for public declarations.
- Includes `isl_config.h`, presumably for build configuration used by the ISL interface generator environment.
- Uses standard library facilities from `<algorithm>`, `<iostream>`, `<set>`, `<sstream>`, `<string>`, `<unordered_map>`, and `<unordered_set>`.
- Depends heavily on APIs declared outside this file but visible through `template_cpp.h` and `cpp.h`: `cpp_generator`, `cpp_type_printer`, `Method`, `ConversionMethod`, `function_set`, `isl_class`, `generator::die`, `generator::extract_prototype`, `generator::prototype_n_args`, `generator::first_arg_is_isl_ctx`, `cpp_generator::is_isl_type`, `cpp_generator::type2cpp`, `is_isl_bool`, and `is_isl_stat`.
- Uses Clang AST types indirectly through method metadata, including `FunctionDecl`, `ParmVarDecl`, `QualType`, and `FunctionProtoType`.

## Integration Points

- `template_cpp_generator` extends the existing plain C++ generator pipeline and reuses extracted class/function metadata from `cpp_generator`.
- Generated typed classes inherit from the plain interface class named by `template_class::super_name`.
- `print_forward_declarations` and `print_friends` coordinate cross-specialization access, especially for private constructors from plain base objects.
- The method signature maps are the central integration contract between plain method names and typed tuple semantics:
  - `static_methods` handles static factories.
  - `member_methods` handles default member semantics.
  - `special_member_methods` overrides behavior for class-name infixes such as `aff`, `multi_union_pw_aff`, `fixed_box`, and `union`.
  - `special_constructors` overrides constructor signatures for `alloc`, `int_from_si`, and `read_from_str`.
- Plain method and constructor bodies are reused by generated typed wrappers. The typed layer mostly constrains and casts, rather than reimplementing ISL behavior.

## Risks

- Method classification is name- and infix-driven. New ISL methods can silently be omitted or incorrectly deleted if their names are not represented in the signature maps or name-normalization fallbacks.
- `larger_infix` sorts longer keys first, but tie behavior is lexical only. Ambiguous class-name infixes require careful map ordering and naming discipline.
- An empty `Substitution` is also used as failure in unification. The implementation avoids successful empty tuple unifiers by assuming non-empty kinds where needed, but zero-tuple signatures need care.
- `Leaf` and `Anonymous` have special assignment rules. Incorrect reuse of these placeholders can lead to over-permissive or impossible method specializations.
- `class_tuples` mutates while specializations are printed. This is intentional, but it makes termination depend on `equivalent` correctly detecting duplicates.
- Callback support assumes callback parameters are the only user arguments besides callback/user-pointer pairs and only supports `isl_bool` or `isl_stat` return types. Other callback shapes call `die`.
- Methods with no matching signature are explicitly deleted to block inherited plain methods. This is type-safe, but a missing signature entry becomes a user-visible API removal.
- Generated constructors from the plain base are private except for anonymous single-tuple values; mistakes in this visibility logic can either allow unsafe implicit conversions or block required typed conversions.

## Test/Build Signals

- This file is generator code, so its primary build signal is successful compilation of the interface generator and successful compilation of the generated typed C++ bindings.
- Generated code should be inspected or compiled for representative classes covering zero-tuple parameters, sets, maps, anonymous functions, multi-expressions, nested pairs, lists, callbacks, static methods, constructors, and deleted inherited methods.
- Runtime tests should exercise forwarding behavior through typed wrappers and ensure result casts preserve tuple kinds.
- Negative compile tests are important: methods intentionally printed as `= delete` should not be callable through typed wrappers.
- Callback tests should verify conversion from plain callback arguments to typed wrapper arguments and cover `foreach`, `every`, and `foreach_scc` style signatures.
- Specialization growth should be watched for nontermination or duplicate explosion when new signatures or base kinds are added.
