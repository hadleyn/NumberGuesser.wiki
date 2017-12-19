# Number Guesser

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
totalGuesses = 1
```

This is a calculation of how many tries it will take the guesser
```python
magicGuesses = int(math.ceil(math.log((upperLimit - lowerLimit), 2)))
```

Print out information about the game
```python
print ("Magic Number Guesser!")
print ("I will always guess your number in " + str(magicGuesses) + " or fewer tries!\n\n")
print ("Think of a number between " + str(lowerLimit) + " and " + str(upperLimit))
```

Ask for input from the user about their number
```python
response = input("Is your number greater than (1), less than (-1) or equal to (0) " + str(guess) + "?\n")
```

While the response isn't 0, meaning the computer guessed correctly, keep guessing
```python
while response != 0:
    print ("Ok, let me try again!")
```

How to make a new guess?
```python
    print ("Ok, let me try again!")
    if response == 1:
        lowerLimit = guess
        guess = int(math.floor((upperLimit + guess) / 2))
        totalGuesses = totalGuesses + 1
    elif response == -1:
        upperLimit = guess
        guess = int(math.floor((lowerLimit + guess) / 2))
        totalGuesses = totalGuesses + 1
```

Get a new response from the user
```python
    response = input("Is your number greater than (1), less than (-1) or equal to (0) " + str(guess) + "?\n")
```

Print out the result of the game. How many guesses the computer took and what your number was
```python
print ("Hurrah! Your number was " + str(guess))
print ("It took me " + str(totalGuesses) + " tries")
```