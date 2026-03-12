## Challenge file
We have this python code:

```java
import re
import time

# Read in flag from file
flag = open('flag.txt', 'r').read()
secret_intro = \
'''Pico warriors rising, puzzles laid bare,
Solving each challenge with precision and flair.
With unity and skill, flags we deliver,
The ether’s ours to conquer, '''\
+ flag + '\n'

song_flag_hunters = secret_intro +\
'''
lyrics here
'''

MAX_LINES = 100

def reader(song, startLabel):
  lip = 0
  start = 0
  refrain = 0
  refrain_return = 0
  finished = False
  # Get list of lyric lines
  song_lines = song.splitlines()
  
  # Find startLabel, refrain and refrain return
  for i in range(0, len(song_lines)):
    if song_lines[i] == startLabel:
      start = i + 1
    elif song_lines[i] == '[REFRAIN]':
      refrain = i + 1
    elif song_lines[i] == 'RETURN':
      refrain_return = i
      
  # Print lyrics
  line_count = 0
  lip = start
  
  while not finished and line_count < MAX_LINES:
    line_count += 1
    for line in song_lines[lip].split(';'):
      if line == '' and song_lines[lip] != '':
        continue
      if line == 'REFRAIN':
        song_lines[refrain_return] = 'RETURN ' + str(lip + 1)
        lip = refrain
      elif re.match(r"CROWD.*", line):
        crowd = input('Crowd: ')
        song_lines[lip] = 'Crowd: ' + crowd
        lip += 1
      elif re.match(r"RETURN [0-9]+", line):
        lip = int(line.split()[1])
      elif line == 'END':
        finished = True
      else:
        print(line, flush=True)
        time.sleep(0.5)
        lip += 1
        
reader(song_flag_hunters, '[VERSE1]')
```

---

# Analysis

The script reads flag.txt and puts it in `secret_intro`:

```python
flag = open('flag.txt', 'r').read()
secret_intro = \
'''Pico warriors rising, puzzles laid bare,
Solving each challenge with precision and flair.
With unity and skill, flags we deliver,
The ether’s ours to conquer, '''\
+ flag + '\n'
```

Later we see that the program starts from `VERSE1` and does not output `secret_intro`:

```python
reader(song_flag_hunters, '[VERSE1]')
```

After a bit of digging i saw that the script processes lines with commands like `RETURN n`, `REFRAIN`, `CROWD`, `END`.

What's interesting is the `RETURN n` command which jumps to line n. Now we just have to figure out a way to jump to line `0` so it starts from the beginning and not from `VERSE1`.

Important piece of code:

```python
elif re.match(r"CROWD.*", line):
        crowd = input('Crowd: ')
        song_lines[lip] = 'Crowd: ' + crowd
        lip += 1
```

This code asks for user input and writes it directly into `song_lines`. 

Now here we see that each line is split by using `;` :

```python
for line in song_lines[lip].split(';'):
```

By connecting each important piece we can figure out that by injecting `;RETURN 0` into `crowd` the script writes that command directly in the lyrics.

Then, when it tries to process that saved value from the lyrics it thinks its a command and jumps to line `0` which plays the `secret_intro` and we get the flag.
