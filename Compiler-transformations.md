The list of current compiler transformations:

## OCaml side #hindley-milner
   
- [x] magic wrapping:
```py
cond := cond.__bool__() # Booleans
IN 
if cond 
while cond
case pattern if cond
cond or cond
cond and cond

uop a := a.__uop__() # Unary operators

a op b := a.__op__(b) OR b.__rop__(a)  # Binary operators

a op= b := a.__iop__(b) # In-place operators (fallback to __op__)

str(a) := a.__str__() # Constructor

int(a) := a.__int__() # Constructor

bool(a) := a.__bool__() # Constructor

const1 := const2
const1 := 
  a = cls(p)
const2:
  a = cls.__new__() 
  a.__init__(p)
```

**Note: `__new__` overriding is disallowed now. Only classes implicitly override `__new__`.**

- [ ] unpacking (TODO)

- [x] type sugar
```py
k'ACGT' := Kmer[length](s'ACGT')
```

- [ ] custom types and integers

- [x] `str.join` optimization
```py
j1 := str.cati_ext(gen)
j1 :=
  ''.join([gen])
  OR
  ''.join(gen)
  OR
  str.join("", [gen])
  OR
  str.join("", gen)
```


- [x] indices:
```py
a[i:j] := a.__slice__(i, j)
a[:j] := a.__slice_left__(j)
a[i:] := a.__slice_right__(j)
a[i, j] := a[tuple(i, j)]
a[expr] := a.__getitem__(expr)

tuple.__getitem__(const_i) := LLVM tuple_get(const_i) # optimize __getitem__ on tuples
# TODO: steps
```

- [x] comprehensions:
```py
[a for b ... in c] := c2
c2 :=
  _cph = list()
  for b ... in c: # this will get further transformed via for transformation
    _cph.append(a)
  _cph

{a for b ... in c} := c2
c2 :=
  _cph = set()
  for b ... in c: # this will get further transformed via for transformation
    _cph.insert(a)
  _cph

{a: v for b ... in c} := c2
c2 :=
  _cph = dict()
  for b ... in c: # this will get further transformed via for transformation
    _cph.insert(a, v)
  _cph
```

- [ ] generators
```py
(a for b ... in c) := c2 # generators
c2 :=
  def _anon():
    for b ... in c: # this will get further transformed via for transformation
      yield a
  _anon
```

- [x] assignments:
```py
a[expr] = b := a.__setitem__(expr, b)
```

- [x] deletions:
```py
del a[expr] := a.__delitem__(expr)
```
> @arshajii: Anything called on `del var`?
> **see below!**

- [x] prints
```py
print s := print s.__str__()
```

- [x] for loops:
```py
f1 := f2
f1 :=
  for i, j ... in it:
    stmts
f2 :=
  for _unroll in it.__iter__():
    i = _unroll[0]
    j = _unroll[1] ...
    stmts
```

- [x] class creation:
```py
cls1 := cls2 
cls1 := 
  class X:
    (t1: T)+
cls2 :=
  class X:
    (t1: T)+ # := PARAMS
    def __init__(self, PARAMS):
      self.param = param # ∀ param ∈ PARAMS
```

- [x] `with`
```py
w1 := w2
w1 :=
  with a = b, c:
    stmts
w2 :=
  if True:
    a = b
    a.__enter__()
    try:
      if True:
        _tmp = c
        _tmp.__enter__()
        try:
          stmts 
        finally: 
          _tmp.__exit__()
    finally: 
      a.__exit__()
```

## C++ side

- [ ] `del`

```py
s1 := s2
s1 :=
  del x
s2 :=
  x = typeof(x)()
```

- [ ] `if`

```py
s1 := s2
s1 :=
  if a:
    stmts1
  elif b:
    stmts2
s2 :=
  if a.__bool__():
    stmts1
  elif b.__bool__():
    stmts2
```

- [ ] `while`

```py
s1 := s2
s1 :=
  while b:
    stmts
s2 :=
  while b.__bool__():
    stmts
```

- [ ] `for`

```py
s1 := s2
s1 :=
  for a in v:
    stmts
s2 :=
  for a in v.__iter__():
    stmts
```

- [ ] Conditional expression

```py
s1 := s2
s1 :=
  a if b else c
s2 :=
  a if b.__bool__() else c
```

- [ ] `throw`

Can only `throw` class instances for which the first member is of type `str`.

- [ ] `@property`

If a method `foo` of some type is annotated with `@property`, accessing it via `x.foo` is an implicit call (i.e. `x.foo()` if `foo` were not annotated with `@property`).

- [ ] partial calls

If a function is called with too few arguments, the result is a partial call. For example, a function `f(x, y)` called as `f(10)` becomes a new function `g(x) == f(x, 10)`. This is used extensively in pipelines. Type parameter deduction must also work here.

- [ ] comprehensions

All comprehensions are transformed to the creation of an empty collection of the correct type followed by an insertion loop:

```py
s1 := s2
s1 :=
  x = [a for a in v]
s2 :=
  x = list[typeof(a))]()
  for a in v.__iter__():
    x.append(a)
```

For sets, it'd be `x.add(a)`. For dicts, it'd be `x[key] = value`.

**One exception:** in a single-level list comprehension where the iterator supports `__len__`, the empty list is created with this length as a constructor argument.

- [ ] `is`

Both sides of `is` must be of the same `class` type.

- [ ] `not`

```py
s1 := s2
s1 :=
  not x
s2 :=
  not x.__bool__()
```

- [ ] `and` / `or`

```py
s1 := s2
s1 :=
  a and b
  a or b
s2 :=
  a.__bool__() and b.__bool__()
  a.__bool__() or b.__bool__()
```

- [ ] pipes

There are two kinds of pipelines: those that can be used as expressions and those that cannot. If a pipeline contains a generator (i.e. a stage that emits multiple values), it cannot be used as an expression (or, equivalently, its type is void).

The transformation rule for `a |> b` is:

- If `a` is a plain function: `b(a)`
- If `a` is a generator: `for x in a: x |> b`

- [ ] prefetch

TODO: Describe