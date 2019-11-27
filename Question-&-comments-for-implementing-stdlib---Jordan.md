# str.seq

- **find(), rfind(), index(), rindex()**: How to deal with "None" as start or end parameter

    eg: `'rrarrrrrrrra'.find('a', 4, None)`

- **startswith(), endswith()**: This only deals with strings for now, not tuples like python

- **dict[K, V]()**: `None` is not supported in the dictionary table giving an error: "inconsistent dict value types 'str' and 'None'"
    
    eg: `str.translate({'w': 'g', 'y': 'f', 'u': None})` 

    I have left `None` out for now, but will need to be fixed in the future.

    As well,  when using bytes objects in the dictionary the error: ```cannot find method '__contains__' for type 'dict[int,int]' with specified argument types (byte)``` is given even when the dictionary was not explicitly declared because it was being passed as an argument.

    eg: `def translate(self: str, table) -> str:` in one file

    `print 'I yor ge'.translate({'ord(g)': 'ord(w)', 'ord(y)': 'ord(f)'}) == 'I for we'` in another file gives the error described above


- **List()**: Am unable to create a string using `li = list(str)` instead `li = list(iter(str))` is used

- **array\[\]()**: Unable to iterate through a for loop like:
    ```
    for x in arr:
        <<do something>>
    ```
    Although I can do:
    ```
    for x in range(len(arr)):
        j = arr[x]
        <<do something>>
    ```

- **slicing**
    ```
    indices[b:] = [indices[b] + 1] * (r - b)

    error: slice is currently only valid within an index expression
    ```

- **unpacking iterables**
    
    in itertools.seq `product(*iterables, repeat=1)` `chain(*iterables)` and `starmap(function, iterable)` involves unpacking iterables which is not supported in seq. 
    
    For example in python itertools.chain():
    ```
    def chain(*iterables):
    # chain('ABC', 'DEF') --> A B C D E F
    for it in iterables:
        for element in it:
            yield element
    ```

- **readability for large numbers**

    Have underscores act as thousand separators, which for longer numbers can make them easier to read.
    example: 1_000_000
    
