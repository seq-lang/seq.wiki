# Basics

There are several base classes that make up most of the code generation:

  - `seq::types::Type`: Type base class, from which all other types (e.g. int, string, array) are derived. Operations on objects in a program are codegen'd via these types objects (e.g. code generation for `3 + 5` is done by an `IntType` instance). Some type classes have other `Type`s as fields (e.g. an array has an internal `Type` indicating the base type of the array).
  - `seq::Expr`: Expression base class, from which all expressions (e.g. binary operator expressions, array lookups, function calls, method lookups) are derived. This is basically an AST with expressions as nodes.
  - `seq::Var`: Variable objects. Variables have a type, and can optionally be global. Variable stores and lookups are done through the corresponding `Stmt`/`Expr` classes.
  - `seq::Stmt`: Statement base class, from which all statements (e.g. `if`, `for`, `while`, `match`) are derived. Statement objects often contain `Expr` objects internally (e.g. a `while` statement would contain an `Expr` representing its condition). Moreover, statement objects often contain either one or multiple `Block` objects (explained below) for storing lists of statements (e.g. a `while` would contain a single `Block` representing its body; a `if` might contain several `Block`s for its `elif` clauses.
  - `seq::Block`: Just a list of `Stmt` objects. A new statement can be added to the block via `block.add(stmt)`.
  - `seq::BaseFunc`: Function base class, with several important subclasses:
    - `seq::SeqModule`: The top-level function, containing all the code at the top level of the program.
    - `seq::Func`: Represents a function defined in a program. Explained in greater detail below.
  - `seq::Pattern`: Represents the pattern sub-syntax for match statements and expressions.

From this point onward, `using namespace seq` is assumed.

> @inumanag: do you use new X() or just X() (e.g. should I do `return IntExpr(3)` or `return new IntExpr(3)`. How about types?

> @arshajii: Everything is a pointer, so `new`. The type `get()` methods return a pointer and do some caching, so you don’t have to explicitly construct the type objects. 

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

#### `ByteType`

Create with `types::ByteType::get()`.

#### `StrType`

Create with `types::StrType::get()`.

#### `SeqType`

Create with `types::SeqType::get()`.

#### `ArrayType`

Create with `types::ArrayType::get(baseType)`, where `baseType` is the base type of the array.

> @inumanag: so generic arrays are not supported (as of now, I have to do `[] of something` or `[1]`?)

> @arshajii: Yes that's right; not yet supported.

#### `RecordType`

Create with `types::RecordType::get(typesVec, namesVec)`, where `typesVec` a vector of types representing the internal types of the record, and `namesVec` is a vector of field names (optional) used in member lookups.

Example (pseudocode):

    T = RecordType({Int, Float}, {"a", "b"})
    v = T(42, 3.14)
    print v.a  # 42

> @inumanag: tuples are Records with empty names?

> @arshajii: Sure; I was basically using tuple and record interchangeably.

#### `FuncType`

Create with `types::FuncType::get(inTypes, outType)`, where `inTypes` is a vector of argument types and `outType` is the function output type.

#### `GenType`

Create with `types::GenType::get(inTypes, outType)`, where `inTypes` is a vector of argument types and `outType` is the generator output type.

#### `RefType`

Create with `types::RefType::get(name)`, where `name` (string) is the name of the corresponding class. Set fields with `setContents(recType)`, where `recType` is a `RecordType` instance containing the fields of the class. Methods can be added with `addMethod(name, baseFunc)`, where `name` (string) is the method name and `baseFunc` is a `BaseFunc` instance representing the method. Methods should take `this`/`self` as a first argument.

#### `OptionalType`

Create with `types::OptionalType::get(optType)`, where `optType` is the type of the underlying optional value.

#### `PtrType`

Create with `types::PtrType::get(baseType)`, where `baseType` is the type of the object being pointed to.

#### `GenericType`

Create with `types::GenericType::get()`; realize with `realize(type)`.

> @inumanag: what is `realize`?

> @arshajii: e.g. if I have `MyClass[T]`, `T` would be a `GenericType` instance. Then if I have `MyClass[Int]` I would call `T.realize(Int)`, i.e. it just sets the underlying type. We should discuss generics though since it also depends on cloning and whatnot.


***


# Expressions

Unary and binary expressions take a `Op` parameter, indicating the operation (e.g. `+`, `-`, `*`, etc.). This can be obtained with the `uop(name)` and `bop(name)` functions. For example, `uop("-")` returns the unary `-` operator, and `bop("+")` returns the binary `+` operator.

Examples of where the corresponding expression would be used are given in parenthesis after the class names below.

#### `IntExpr` (`10`)

Create with `new IntExpr(n)` where `n` is a signed 64-bit integer.

#### `FloatExpr` (`3.14`)

Create with `new FloatExpr(f)` where `f` is a double value.

#### `BoolExpr` (`true`)

Create with `new BoolExpr(b)` where `b` is a boolean value.

#### `StrExpr` (`"hello world"`)

Create with `new StrExpr(s)` where `s` is a string.

#### ~~`UOpExpr` (`-a`)~~

Create with `new UOpExpr(op, lhs)`, where `op` is the operation and `lhs` is the left hand side `Expr`.

#### `BOpExpr` (`a * b`)

Create with `new UOpExpr(op, lhs, rhs)`, where `op` is the operation and `lhs`/`rhs` are the left/right hand side `Expr`s.

> @inumanag: this includes comparison expressions (`a < 3`)?

> @arshajii: Yes, all comparison operators are included here.

> @inumanag: how are pipes handled-- is it bop?

> @arshajii: I actually got rid of pipes in the latest version. Let's think about how to implement them and what they mean semantically; they may be able to be implemented as a bop but not 100% sure yet.

#### `CondExpr` (`a if c else b`)

Create with `new CondExpr(cond, ifTrue, ifFalse)`, where all arguments are `Expr`s.

#### ~~`MatchExpr` (`match v: case 1: "one", case 2: "two", case _: "other"`)~~

Create with `new MatchExpr()`. Set matched value with `setValue(expr)` and add cases with `addCase(pattern, expr)`.

> @inumanag: `pattern` and `expr` are expressions, arrays of expressions or what?

> @arshajii: `pattern` is a `Pattern` instance (described below), and `expr` is just a single expression (e.g. `v` in the above example). You basically would call `addCase(...)` for each `case` clause in the code.

> @inumanag: wait, this is a match _expression_? Can I just skip this one as we have match statement below?

> @arshajii: Sure I’ll leave that up to you. We can always add it later if we want anyway. 

#### `ConstructExpr` (`MyClass(x, y, z)`)

Create with `new ConstructExpr(type, argsVec)`, where `type` is the type to be constructed and `argsVec` is a vector of argument expressions.

#### ~~`OptExpr` (`Some(x)`)~~

Create with `new OptExpr(expr)` where `expr` is the value to be put in the optional.

#### ~~`DefaultExpr`~~

Create with `new DefaultExpr(type)`, where `type` is the type whose default value will be created.

> @arshajii: This was mainly for testing, but basically a `DefaultExpr` is just the "default" value of whatever type you pass to it (e.g. `0` for `Int`, `""` for `Str`, etc.). You probably don't need to worry about this though.

#### `ArrayExpr` (`Int[10]`)

Create with `new ArrayExpr(type, count)` where `type` is the array base type, and `count` is an expression indicating the number of array elements.

> @inumanag: do you have array append? how to interpret `a = [1, 2, 3]`?

> @arshajii: No, not currently. I was planning to create a `List` class once we finalize the syntax, and then we can have `[1,2,3]` create an instance of this class. This class would then have all the usual list methods, like append etc. For now it's probably best to ignore list/set/dict literals, then implement them once we create the underlying classes. It would be helpful to have some syntax for stack-based arrays (which is what we are using now) since we can use them to implement all the other data types.

> @inumanag: so basically you only support empty uninitialized lists of $n$ elements and assignment of $i$-th element right now?

> @arshajii: Yes that’s pretty much right. 

#### `CallExpr` (`f(x,y,z)`)

Create with `new CallExpr(func, argsVec)`, where `func` is an expression representing the function to be called, and `argsVec` is a vector of argument expressions.

> @inumanag: named arguments do not exist, I persume?

> @arshajii: Not currently, but this should not be hard to implement.

#### `PartialCallExpr` (`f(42, _)`)

Create with `new PartialCallExpr(func, argsVec)`, where `func` is an expression representing the function to be called, and `argsVec` is a vector of argument expressions. Entries corresponding to undetermined parameters in `argsVec` should be null. For example, `f(1, 2, _)` (where `_` represents an unspecified parameter) would become `PartialCallExpr(f, {1, 2, null})`.

#### `GetElemExpr` (`t.foo`, `t.1`)

Create with `new GetElemExpr(expr, name)`, where `expr` is the value whose member were extracting and `name` is the name of the member (`name` can also be a 1-based integer indicating the position of the field).

> @inumanag: how about `f.a.b.c`? or `f[1].z`?

> @arshajii: These would be chains of `GetElemExpr`s or `ArrayLookupExpr`. In your case, `GetElemExpr(GetElemExpr(GetElemExpr(f, a), b), c)` and `GetElemExpr(ArrayLookupExpr(f, 1), z)` respectively.

#### ~~`GetStaticElemExpr` (`MyClass.bar`)~~

Create with `new GetStaticElemExpr(type, name)`, where `type` is the type whose static member were extracting and `name` is the name of the member.

#### ~~`MethodExpr` (`t.bar(42)`)~~

Create with `new MethodExpr(expr, method)`, where `expr` is an expression and `method` is a `BaseFunc` representing the method. This constructs a method object (struct of value and function). Generally, `GetElemExpr` can be used instead of `MethodExpr`; the latter us useful mostly when dealing with generic methods, where the method must be type-instantiated and hence an explicit reference to the `BaseFunc` object is needed.

#### `ArrayLookupExpr` (`arr[i]`)

Create with `new ArrayLookupExpr(arr, idx)`, where both arguments are expressions.

#### `ArraySliceExpr` (`arr[a:b]`, `arr[a:]`, `arr[:b]`)

Create with `new ArraySliceExpr(arr, from, to)`, where all arguments are expressions and either `from` or `to` (but not both, currently) can be null.

#### `RecordExpr` (`("x", 42, 3.14)`, `(name "Bob", age: 42)`)

Create with `new RecordExpr(exprVec, nameVec)`, where `exprVec` is a vector of element expressions and `nameVec` is a string vector of element names. For unnamed elements, the corresponding entry of `nameVec` should be an empty string.

> @inumanag: this is basically tuple? also you do dynamic lookup for types ala ocaml?

> @arshajii: Not sure what OCaml does, but all types are resolved at compile-time, if that's what you mean. Yes this is a tuple or named tuple.

> @inumanag: `(name: "Bob", age: 42)` -- how do I know type? I currently do sth like `type Foo(bar of int); a = Foo(4)` (bar support will be added once we have named arguments).

> @arshajii: The type would just be a str,int record. The name labels are just a convenience for accessing the fields. Is that what you meant?

#### `VarExpr` (`var a = 10 ... print a`)

Create with `new VarExpr(var)` where `var` is a `Var` instance. Variable expressions are essentially variable lookups.

> @inumanag: so `a + b - c` is basically `BinExpr(VarExpr(a), bop(+), BinExpr(VarExpr(b), bop(-), VarExpr(c))? 

> @arshajii: Yes that's right (assuming you meant `a + b - c`). 

#### `FuncExpr` (`def f(){} ... f(x)`)

Create with `new FuncExpr(func)` where `func` is a `BaseFunc` instance. Function expressions are essentially function lookups, similar to variable expressions.

> @inumanag: what is the difference between CallExpr and FuncExpr? Why is FuncExpr different that VarExpr (if func are first class objects)?

> @arshajii: CallExpr is an actual call, but FuncExpr is a function reference (e.g. `f` itself). You could implement it with VarExpr, but then you'd have to do an explicit load/store of the function pointer, which is fine but I just found separating them to be easiest. Also it's way more convenient for generics, since you can quickly check if something like `f[Int]` is valid since you know immediately if `f` refers to a function.

#### `PipeExpr` (`x |> f |> g |> h`)

Create with `new PipeExpr(exprVec)` where `exprVec` is a vector of expressions (e.g. `{x, f, g, h}` in the example above). Note that the type of the expression is void if any except the last stage returns a generator (since it is possible for those generators to yield nothing). Otherwise, the output type is just the output type of the resulting function calls (e.g. type of `h(g(f(x)))` in the example).

# Statements

#### `Print` (`print "hello world"`)

Create with `new Print(expr)` where `expr` is the expression to be printed.

#### `ExprStmt` (`2 + 2`, `f(x)`)

Create with `new ExprStmt(expr)` where `expr` is the expression to be evaluated.

#### `VarStmt` (`var a = 10`)

Create with `new VarStmt(expr)` where `expr` is the value to be assigned to the variable. The corresponding `Var` instance can be obtained with `getVar()`.

Typical use case (pseudocode):

    PARSE: var a = 10
    -----------------
    s = new VarStmt(new IntExpr(10))
    currentBlock.add(s)
    symbols.add("a", s.getVar())

#### `FuncStmt` (`def f(x): return x + 1`)

Create with `new FuncStmt(func)`, where `func` is a `Func` object. This does not do any code generation, but is needed for resolving types in the correct order. A `FuncStmt` should be created for each function that gets parsed (aside from class methods, for which it is not necessary).

#### `Assign` (`a = 10`)

Create with `new Assign(var, expr)` where `var` is the `Var` instance to be reassigned and `expr` is the value to be assigned to it.

#### `AssignIndex` (`a[i] = 10`)

Create with `new AssignIndex(arr, idx, value)` where all arguments are expressions.

> @inumanag: why this cannot be covered by `Assign` (same as below)?  How about `a[5].x[4] = 10`? also `a, b = 1, 2` is not supported (nor any kind of tuple unpacking?)

> @arshajii: Because it's fundamentally different than an assignment, since it involves doing pointer dereferences and stuff like that. `a[5].x[4] = 10` is fine; in that case you'd have `arr = a[5].x`, `idx = 4` and `value = 10`. Currently don't support any tuple unpacking, but also should not be hard to implement (aside from the weird stuff from Python 3).

#### `AssignMember` (`a.foo = 10`)

Create with `new AssignMember(expr, name, value)` where `expr` is the value whose member we're assigning, `name` is the string name of the member, and value is the expression we're assigning to it.

#### `If` (`if a {...} elif b {...} else {...}`)

Create with `new If()`. Then:
  - `addCond(expr)` adds a condition (i.e. `if cond` or `elif cond`) and returns a `Block` corresponding to that branch's scope. Inner statements can then be added to this block.
  - `addElse()` adds an `else` clause and returns a `Block` corresponding to that branch's scope. Inner statements can then be added to this block.

#### ~~`Match` (`match v: case 42 {...} case 43...100 {...} case _ {...}`)~~

Create with `new Match()`. Then:
  - `setValue(expr)` sets the value being matched.
  - `addCase(pattern)` adds a case to the match statement and returns a `Block` corresponding to that branch's scope. Inner statements can then be added to this block.

#### `While` (`while n < 10: n = n + 1`)

Create with `new While(expr)` where `expr` is the condition of the loop. The `Block` representing the statement's scope can then be obtained with `getBlock()`.

#### `For` (`for a in v: print a`)

Create with `new For(expr)` where `expr` is the generator to be iterated over. The `Block` representing the statement's scope can then be obtained with `getBlock()`, and the loop variable can be obtained with `getVar()`.

#### `Return` (`return 10`)

Create with `new Return(expr)` where `expr` is the value to be returned. `expr` can be null for functions returning void.

#### `Yield` (`yield 10`)

Create with `new Yield(expr)` where `expr` if the value to be yielded. `expr` can be null for generators yielding void.

#### `Break` (`break`)

Create with `new Break()`.

#### `Continue` (`continue`)

Create with `new Continue()`.

# Modules and Functions

#### `SeqModule`

Create with `new SeqModule()`. Contains a `Block` of statements (exposed via `getBlock()`) and a `Var` of its arguments (string array; exposed via `getArgVar()`).

> @inumanag: what are its arguments?

> @arshajii: No arguments when constructing; execute with `seqModule.execute(argsVec, debug)` where `argsVec` is a string vector of arguments and `debug` (default: `false`) is a debug flag indicating whether optimizations will be performed (and `debug=true` prints the IR).

#### `Func`

Create with `new Func()`. Then:

  - `setIns(inTypes)` sets the input types of the function, where `inTypes` is a vector of types.
  - `setOut(outType)` sets the output type of the function.
  - `setName(name)` sets the name of the function to the string `name`.
  - `setArgNames(argNames)` sets the argument names of the function, where `argNames` is a vector of strings.
  - `sawReturn(ret)` should be called each time an internal return statement is reached, where `ret` is a `Return` object.
  - `sawYield(yield)` should be called each time an internal yield statement is reached, where `yield` is a `Yield` object.

Note that a `FuncStmt` object (above) should be created after a function statement is successfully parsed.

**External functions:** If a function is external, it can be marked as such with `setExternal()`. In this case, the function's input/output types should be fully specified and it should have no body.

> @inumanag: Few questions:
>  - is Func inheriting Stmt?
>  - what are argNames?  i.e. for def f(x: int, y: str), I do setIns(TypeInt, TypeStr), but argNames are... x and y? they are stored internally later on?
>  - during the func generation (before executeModule), can I add setOut later on (on finding return statement) and setGen (on finding yield)?
>  - for generics, I guess if I have def f(x), x will have GenericType yada yada. Return might also be generic (e.g. setOut Generic later on). Few questions: 
>       - if I do y: int ... z = x + y, will getType (z) be generic (i.e. do you check types internally)?
>       - once I have generic Func *f in the table, and I call it with CallExpr (say CallExpr (Func f, Int i)), how do I cast generictype to int?

> @arshajii:
> - No it isn't -- you can think of a `Func` as analogous to a `Var`, i.e. you bind it to some symbol then use `FuncExpr` to reference it.
> - `argNames` would be `x` and `y`, yes.
> - You should be able to do that, yes.
> - Let's talk about generics -- I already implemented automatic type parameter deduction, so you may not need to do anything on your end.

Additionally:

  - `getBlock()` returns the block representing the function's scope.
  - `getArgVar(name)` returns the `Var` corresponding to the argument with string name `name`.
  - `getFuncType()` return a `FuncType` instance representing this function's type.

#### `BaseFuncLite`

This is a barebones wrapper around an LLVM function that at this point is only used internally.

# Patterns

#### `Wildcard` (`case _`, `case x`)

Create with `new Wildcard()`. `getVar()` can be used to refer to the variable that will capture what is matched by this pattern.

#### `BoundPattern` (`case a @ 1...10`)

Create with `new BoundPattern(pattern)` where `pattern` is the pattern being bound by a variable. `getVar()` can be used to refer to the variable that will capture what is matched by this pattern.

#### `StarPattern` (`case [1, ..., 42]`)

Create with `new StarPattern()`. This object is only an indicator and should only be used in array patterns.

#### `IntPattern` (`case 42`)

Create with `new IntPattern(n)` where `n` is the integer being matched against.

#### `BoolPattern` (`case false`)

Create with `new BoolPattern(b)` where `b` is the boolean being matched against.

#### `StrPattern` (`case "hello"`)

Create with `new StrPattern(s)` where `s` is the string being matched against.

#### `RecordPattern` (`case (1, "x", false)`)

Create with `new RecordPattern(patternVec)` where `patternVec` is a vector of patterns representing the record elements.

#### `ArrayPattern` (`case [1,2,3,4]`)

Create with `new ArrayPattern(patternVec)` where `patternVec` is a vector of patterns representing the array elements.

#### `SeqPattern` (`case s"A_GT...G"`)

Create with `new SeqPattern(seq)` where `seq` is a string encoding the pattern. Currently, this must be a string of `A`, `C`, `G`, `T`, `N`, `_` (wildcard base) or `...` (zero or more wildcard bases).

#### `OptPattern` (`case Some(42)`, `case None`)

Create with `new OptPattern(pattern)`, where `pattern` is the pattern to match the value stored in the optional against, or null if this is the empty-optional pattern.

#### `RangePattern` (`case 1...10`)

Create with `new RangePattern(a, b)`, where `a` and `b` are the integer endpoints of the interval.

#### `OrPattern` (`case 1 | 5 | 10`)

Create with `new OrPattern(patternVec)`, where `patternVec` is the vector of patterns to match against.

#### `GuardedPattern` (`case x if x%2 == 0`)

Create with `new GuardedPattern(pattern, expr)` where `pattern` is the pattern to match against and `expr` is the condition to check once the pattern is matched.

# Generics

Generics are implemented through the `Generic` base class, which provides an interface for creating and realizing generic objects. `Func` and `types::RefType` both inherit from `Generic`. The central components of the API are:

  - `addGenerics(count)`: Set the number of generic type parameters to the integer `count`.
  - `getGeneric(idx)`: Get the `idx`th (0-based) generic type. Note that a "generic type" (specifically, `types::GenericType`) is a subclass of `types::Type`, and just acts as a wrapper for some unknown type to be determined later. `getGeneric()` should be used to add generic types to the symbol table if they are explicitly named.
  - `numGenerics()`: Returns the number of generic type parameters as set by `addGenerics()`.

Additionally, both `Func` and `types::RefType` have a `realize(typeVec)` method (where `typeVec` is a vector of types) for type-instantiating the generic object. Note that type parameter deduction is also implemented, so in many cases no explicit types need to be specified when operating on a generic object. Lastly, `types::GenericType` has a `setName(name)` method (where `name` is a string) that is helpful for error messages.

Example:

```python
def f[T](x: T, y: T) -> T:
# f = new Func()
# f.addGenerics(1)
# f.getGeneric(0).setName("T")  --  only for helpful error messages
# symbols.add("T", f.getGeneric(0))
  return x + y

print f[Int](4, 5)        # Call(f.realize(Int), {4, 5})
print f[Float](4.5, 5.4)  # Call(f.realize(Float), {4.5, 5.4})
print f(4, 5)             # Call(f, {4, 5})  --  automatically deduce T=Int
```

# Classes

Classes are implemented via `types::RefType`. The interface is as follows (aside from the generics-related interface described above):

  - `types::RefType::get(name)`: Create a new reference type with name given by the string `name`.
  - `addMethod(name, func)`: Add the method `func` (a `BaseFunc` instance) to the reference type, with name `name` (string).
  - `setContents(recordType)`: Set the contents of the class to be those of `recordType` (a `types::RecordType` instance). This record type should contain both the member types and names (see the `types::RecordType` section above).
  - `setDone()`: This indicates that the class is done being constructed, and should always be called at the end of building a `types::RefType` instance (i.e. after `setContents()` and all `addMethods()` calls).

# Magic Methods

Several of Python's magic methods are supported for overloading operators:

### General

- `__new__()`: Allocate an object, if necessary. This is NOT overridable.
- `__init__(self, ...)`: Initialize an object.
- `__del__(self)`: Called by GC before deleting an object.
- `__print__(self)`: Print object
- `__hash__(self)`: Hash object (TODO)

### Arithmetic

- `__pos__(self)`: `+self`
- `__neg__(self)`: `-self`
- `__invert__(self)`: `~self`
- `__bool__(self)`: `bool(self)`
- `__abs__(self)`: `abs(self)` (TODO)
- `__add__(self, n)`: `self + n`
- `__sub__(self, n)`: `self - n`
- `__mul__(self, n)`: `self * n`
- `__div__(self, n)`: `self / n`
- `__mod__(self, n)`: `self % n`
- `__pow__(self, n)`: `self ** n` (TODO)
- `__lshift__(self, n)`: `self << n`
- `__rshift__(self, n)`: `self >> n`
- `__and__(self, n)`: `self & n`
- `__or__(self, n)`: `self | n`
- `__xor__(self, n)`: `self ^ n`

### Array Indexing

- `__len__(self)`: `len(self)`
- `__getitem__(self, n)`: `self[n]`
- `__setitem__(self, n, x)`: `self[n] = x`
- `__delitem__(self, n)`: `del self[n]`
- `__contains__(self, x)`: `x in self`
- `__iter__(self)`: `iter(self)`
- `__slice__(self, m, n)`: `self[m:n]`
- `__slice_left__(self, n)`: `self[:n]`
- `__slice_right__(self, n)`: `self[n:]`
- `__copy__(self)`: `self[:]`

# Important Notes

  - Notice that symbols must be completely managed by the parser. These classes return `Var` instances representing variables (e.g. from assignment, iteration variables, etc.), but the parser is responsible for maintaining a symbol table associating names to these variables, managing scopes, etc.

  - All `Stmt` objects need to have a reference to the `BaseFunc` instance to which they belong, be it a `SeqModule` or `Func`. This can be set via `setBase(baseFunc)`. It may be possible to do this automatically, but for now it has to be set manually.