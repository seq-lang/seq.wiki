The purpose of this page is to document ongoing concerns, comments, ideas and quick'n'dirty benchmarks.

# Annoyances

- Needs better error message 

  Current: `cannot find method '__add__' for type 'int' with specified argument types (T)`

  ```
  def foo[T]():
    return 1 + T
  foo[int]()
  ```

- ~~Getter/setter field access (e.g. `x.foo` vs `x.get_foo`)~~

  ~~Implement `@property`?~~ **(DONE)**

# Future directions

- Merge `seqparser.o` into `libseq.so`

  *Why:* Smaller host executables (`seq`, `seqtest`). Allows Jupyter/language server/API integration via library  calls.

- `seqfmt` implementation

  *Needs:* somebody to win formatting standard war


# Concerns

- **Seq should not become a skin for C**

- That darn GC...  

# Benchmarks

## Current (chaining) dict vs khash

The current dictionary implementation is a simple chaining implementation that stores keys and values in linked list nodes. This is a benchmark of that implementation against khash, as implemented [here](https://github.com/attractivechaos/klib/blob/master/khash.h).

Code:

```python
from sys import argv

type K = Kmer[4]      # <- vary length
type D = dict[K,int]  # <- change to kdict

def update(k: K, d: D):
    d[k] = d.get(k, 0) + 1

def avgval(d: D):
    total = 0
    for v in d.values():
        total += v
    return total / len(d)

d = D()
argv[1] |> seqs |> kmers[K](K.len()) |> update(d)
print avgval(d)
```

Input: ~1.5GB of length-100 sequences

Results:

| k  | dict time (s) | dict mem (MB) | kdict time (s) | dict mem (MB) |
|----|---------------|---------------|----------------|---------------|
| 4  | 9.9           | 54.8          | 11.3           | 55.2          |
| 8  | 14.1          | 65.2          | 10.3           | 57.3          |
| 16 | 45.7          | 2994.1        | 33.3           | 960.8         |
| 32 | 25.3          | 1292.9        | 19.4           | 674.6         |

