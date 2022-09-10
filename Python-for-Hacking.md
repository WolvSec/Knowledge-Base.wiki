Turning a number into a hexadecimal string with [`hex`](https://docs.python.org/3/library/functions.html#hex):

```python
>>> hex(11)
'0xb'
```

Turning a character into its numeric representation with [`ord`](https://docs.python.org/3/library/functions.html#ord)

```python
>>> ord('A')
65
```

Turning a number into its character representation with [`chr`](https://docs.python.org/3/library/functions.html#chr)

```python
>>> chr(66)
'B'
```

This should be for quick operations. Any actual work should be done with [pwntools](pwntools) or a similar library