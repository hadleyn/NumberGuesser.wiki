# Welcome to the NumberGuesser wiki!

This wiki will provide all of the pieces necessary to build the number guessing game.

These blocks are required because we're using pieces from the system and math libraries
```python
import sys
import math
```

Our program/game has certain parameters or limits that need to be declared before we begin.
You can change these values to change how the game ultimately works.
```python
upperLimit = 100
lowerLimit = 1
guess = int(math.floor((upperLimit + lowerLimit) / 2))
```

This is a calculation of how many tries it will take the guesser
`magicGuesses = int(math.ceil(math.log((upperLimit - lowerLimit), 2)))`
