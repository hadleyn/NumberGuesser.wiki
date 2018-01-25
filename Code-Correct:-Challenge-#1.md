This code snippet is a dice roller. It should ask for how many dice you want to roll and then roll that number of dice and print them out on the screen. The snippet has errors. Fix the errors so it works correctly!

```python
import random

def one():
  print("")
  print ("       ")
  print ("   #   ")
  print ("       ")
  print("")

def two():
  print("")
  print ("#      ")
  print ("       ")
  print ("      #")
  print("")

def three():
  print("")
  print ("#      ")
  print ("   #   ")
  print ("      #")
  print("")

def four():
  print("")
  print ("#     #")
  print ("       ")
  print ("#     #")
  print("")

def five():
  print("")
  print ("#     #")
  print ("   #   ")
  print ("#     #")
  print("")

def six():
  print("")
  print ("#     #")
  print ("#     #")
  print ("#     #")
  print("")

print ("Dice Roller")

dice = How Many Dice?

for i in range(int(dice)):
  number = random.randint(1,6)
  if number = 1:
    one()
  elif number == two:
    two()
  elif number == 3:
    three()
  elif number == 4:
    four()
  elif number == 5:
    five()
  elif number == 6:
    six()
```