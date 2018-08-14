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

# Types

Type objects are essentially independent of anything else in the codebase, and can generally be created very easily.

#### `VoidType`

Create with `types::VoidType::get()`. This type is really only useful as a function return type.

#### `IntType`

Create with `types::IntType::get()`.

#### `FloatType`

Create with `types::FloatType::get()`.

#### `BoolType`

Create with `types::BoolType::get()`.

#### `StrType`

Create with `types::StrType::get()`.

#### `SeqType`

Create with `types::SeqType::get()`.

#### `ArrayType`

Create with `types::ArrayType::get(baseType)`, where `baseType` is the base type of the array.

#### `RecordType`

Create with `types::RecordType::get(typesVec, namesVec)`, where `typesVec` a vector of types representing the internal types of the record, and `namesVec` is a vector of field names (optional) used in member lookups.

Example (pseudocode):

    T = RecordType({Int, Float}, {"a", "b"})
    v = T(42, 3.14)
    print v.a  # 42

#### `FuncType`

Create with `types::FuncType::get(inTypes, outType)`, where `inTypes` is a vector of argument types and `outType` is the function output type.

#### `RefType`

Create with `types::RefType::get(name)`, where `name` (string) is the name of the corresponding class. Set fields with `setContents(recType)`, where `recType` is a `RecordType` instance containing the fields of the class. Methods can be added with `addMethod(name, baseFunc)`, where `name` (string) is the method name and `baseFunc` is a `BaseFunc` instance representing the method. Methods should take `this`/`self` as a first argument.

#### `OptionalType`

Create with `types::OptionalType::get(optType)`, where `optType` is the type of the underlying optional value.

#### `GenericType`

Create with `types::GenericType::get()`; realize with `realize(type)`.

# Expressions

Unary and binary expressions take a `Op` parameter, indicating the operation (e.g. `+`, `-`, `*`, etc.). This can be obtained with the `uop(name)` and `bop(name)` functions. For example, `uop("-")` returns the unary `-` operator, and `bop("+")` returns the binary `+` operator.

#### `UOpExpr` (`*a`)

Create with `new UOpExpr(op, lhs)`, where `op` is the operation and `lhs` is the left hand side `Expr`.

#### `BOpExpr` (`a * b`)

Create with `new UOpExpr(op, lhs, rhs)`, where `op` is the operation and `lhs`/`rhs` are the left/right hand side `Expr`s.

#### `CondExpr` (`a if c else b`)

Create with `new CondExpr(cond, ifTrue, ifFalse)`, where all arguments are `Expr`s.

#### `MatchExpr` (`match v: case 1: "one", case 2: "two", case _: "other"`)

Create with `new MatchExpr()`. Set matched value with `setValue(expr)` and add cases with `addCase(pattern, expr)`.

#### `ConstructExpr` (`MyClass(x, y, z)`)

Create with `new ConstructExpr(type, argsVec)`, where `type` is the type to be constructed and `argsVec` is a vector of argument expressions.

#### `OptExpr` (`Some(x)`)

Create with `new OptExpr(expr)` where `expr` is the value to be put in the optional.

#### `DefaultExpr`

Create with `new DefaultExpr(type)`, where `type` is the type whose default value will be created.

#### `ArrayExpr` (`Int[10]`)

Create with `new ArrayExpr(type, count)` where `type` is the array base type, and `count` is an expression indicating the number of array elements.

#### `CallExpr` (`f(x,y,z)`)

Create with `new CallExpr(func, argsVec)`, where `func` is an expression representing the function to be called, and `argsVec` is a vector of argument expressions.

#### `GetElemExpr` (`t.foo`, `t.1`)

Create with `new GetElemExpr(expr, name)`, where `expr` is the value whose member were extracting and `name` is the name of the member (`name` can also be a 1-based integer indicating the position of the field).

#### `GetStaticElemExpr` (`MyClass.bar`)

Create with `new GetStaticElemExpr(type, name)`, where `type` is the type whose static member were extracting and `name` is the name of the member.