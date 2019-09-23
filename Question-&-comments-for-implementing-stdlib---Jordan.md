# str.seq

- **find(), rfind(), index(), rindex()**: How to deal with "None" as start or end parameter

    eg: `'rrarrrrrrrra'.find('a', 4, None)`

- **startswith(), endswith()**: This only deals with strings for now, not tuples like python

- **translate()**: `None` is not supported in the dictionary table giving an error: "inconsistent dict value types 'str' and 'None'"
    
    eg: `str.translate({'w': 'g', 'y': 'f', 'u': None})` 

    I have left `None` out for now, but will need to be fixed in the future.

- **List()**: Am unable to create a string using `li = list(str)` instead `li = list(iter(str))` is used