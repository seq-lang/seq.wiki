(work in progress)

# Basics

There are several base classes that make up most of the code generation:

  - `seq::types::Type`: Type base class, from which all other types (e.g. int, string, array) are derived. Operations on objects in a program are codegen'd via these types objects (e.g. code generation for `3 + 5` is done by an `IntType` instance). Some type classes have other `Type`s as fields (e.g. an array has an internal `Type` indicating the base type of the array).
  - `seq::Expr`: Expression base class, from which all expressions (e.g. binary operator expressions, array lookups, function calls, method lookups) are derived. This is basically an AST with expressions as nodes.
  - `seq::Var`: Variable objects. Variables have a type, and can optionally be global. Variable stores and lookups are done through the corresponding `Stmt`/`Expr` classes.
  - `seq::Stmt`: Statement base class, from which all statements (e.g. `if`, `for`, `while`, `match`) are derived. Statement objects often contain `Expr` objects internally (e.g. a `while` statement would contain an `Expr` representing its condition). Moreover, statement objects often contain either one or multiple `Block` objects (explained below) for storing lists of statements (e.g. a `while` would contain a single `Block` representing its body; a `if` might contain several `Block`s for its `elif` clauses.
  - `seq::Block`: Just a list of `Stmt` objects. A new statement can be added to the block via `block.add(stmt)`.
  - `seq::BaseFunc`: Function base class, with several important subclasses:
    - `seq::SeqModule`: The top-level function, containing all the code at the top level of the program. Contains a `Block` of statements (exposed via `getBlock()`) and a `Var` of its arguments (string array; exposed via `getArgVar()`).
    - `seq::Func`: Represents a function defined in a program. Explained in greater detail below.

From this point onward, `using namespace seq` is assumed.

# `Type`

Type objects are essentially independent of anything else in the codebase, and can generally be created very easily.

### `IntType`:

Create with `types::IntType::get