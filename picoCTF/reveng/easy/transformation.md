## Challenge file
We have this python snippet:

```python
enc = ''.join([chr((ord(flag[i]) << 8) + ord(flag[i + 1])) for i in range(0, len(flag), 2)])
```

---

# Analysis

This code loops through the flag 2 characters at a time:

```python
for i in range(0, len(flag), 2)
```

Then it converts the characters to unicode using `ord()` function.

The first char is shifted by 8 bits:

```python
ord(flag[i]) << 8
```

Then the ASCII value of the second char is added to it:

```python
ord(flag[i + 1]))
```

After its all done it converts the result into a string usint `chr()`.

# Solve

Take each char from `enc` and convert it into unicode.

Then we shift the value by 8 bits to the right to get the first char, take last 8 bits to get the second char and use chr() to convert that back to characters. We do this for all characters inside `enc`. Finally we can print the full thing.

```python
with open('enc', 'rb') as file:
    content = file.read().decode('utf-8')
    
decoded = ""

for c in content:
    value = ord(c)
    first = value >> 8
    second = value & 0xFF
    decoded += chr(first)
    decoded += chr(second)
    
print(decoded)
```
