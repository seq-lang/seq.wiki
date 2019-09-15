The purpose of this page is to document ongoing concerns, comments, ideas and quick'n'dirty benchmarks.

# Annoyances

- Needs better error message 

  Current: `cannot find method '__add__' for type 'int' with specified argument types (T)`

  ```
  def foo[T]():
    return 1 + T
  foo[int]()
  ```

- Getter/setter field access (e.g. `x.foo` vs `x.get_foo`)

  Implement `@property`?

# Future directions

- Merge `seqparser.o` into `libseq.so`

  *Why:* Smaller host executables (`seq`, `seqtest`). Allows Jupyter/language server/API integration via library  calls.

- `seqfmt` implementation

  *Needs:* somebody to win formatting standard war


# Concerns

- **Seq should not become a skin for C**

- That darn GC...  

# Benchmarks

