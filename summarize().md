# `summarize()`
is a function that sums contents of iterables. Any iterable type is supported.

Unlike `sum()`, it skips unsupported types instead of throwing an error and can even use strings of text as a thing to add to the sum. Other iterables inside your iterable, such as a nested list, will be skipped - no recursion support.

## First argument: `iterable`
The first argument of it is `iterable`. Set it to any iterable you want - list, range of integers, string, set, whatever!

Its default value is `[1, 2, 3]`.

```python
iterable1 = [1, 2, 3, 4.1]
print(summarize(iterable1))
# Out: 10.1
# Just adds the integers and floats. The parrots and the bats, or whatever. That one Minecraft advancement.

iterable2 = ["1", "2", "3", "4"]
print(summarize(iterable2))
# Out: 0
# For now, returns 0 - there's nothing to sum up, yet.
```

## Second argument: `skip_strings`
The second argument of it is `skip_strings`. If set to `True`, the function will skip strings - otherwise, they will contribute their lengths to the sum.

Its default value is `True`.

```python
iterable1 = [1, 2, "hello"]
print(summarize(iterable1))
# Out: 3
# We didn't set skip_strings to False yet.

print(summarize(iterable1, False))
# Out: 8
# That's more like it! Now, "hello" contributed its length - also known as 5.

# Now, let's try just a normal string...
print(summarize("Hello, World!", False))
# Out: 13
# It just counts the characters! Pretty convenient      ...i guess?
```

## Third argument: `convert_numerals`
The third argument of it is `convert_numerals`. It only makes a difference if you have `skip_strings` set to `False`.

When `True`, `convert_numerals` makes it so that strings such as `"15"` or `"1.5"` add the amounts inside them instead of their length.

Its default value is `False`.

```python
iterable1 = [1, 2, "3"]
print(summarize(iterable1, False, True))
# Out: 6
# Did you see that!? It took the "3" string and added the 3 inside it to the sum!

iterable2 = [1, 2, "3.1"]
print(summarize(iterable2, False, True))
# Out: 6.1
# And even a floating-point number!?

iterable3 = [1, 2, "3.1.1"]
print(summarize(iterable3, False, True))
# Out: 8
# Well, that decimal is weird, isn't it. That's because it's WRONG! - Which is why that string contributed its length and not its contents.
```