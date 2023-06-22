256 Braille UTF8 Characters
0x28 XX

0x28+8 bits character
Character encoding reflects dot position not the character it represents (phew)
simple binary manipulation allows setting resetting of individual dots
this is much higher performance than can be achieved in Drawille
```
┏-┳-┓
┃1┃4┃
┣-╋-┫
┃2┃5┃
┣-╋-┫
┃3┃6┃
┣-╋-┫
┃7┃8┃
┗-┻-┛
```
Quarter block UTF8 characters
No algorithmic relationship
No blank character
0258X 4 half blocks
0259X 11 Remaining Quarterblocks
									
