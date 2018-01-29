This code snippet is a dice roller. It should ask for how many dice you want to roll and then roll that number of dice and print them out on the screen. The snippet has errors. Fix the errors so it works correctly!

```python
import random

def one():
  print("One")
  print ("       ")
  print ("   #   ")
  print ("       ")
  print("")

def two():
  print("Three")
  print ("#      ")
  print ("       ")
  print ("      #")
  print("")

def three():
  print("Three")
  print ("#      ")
  print ("   #   ")
  print ("      #")
  print("")

def four():
  print("Four")
  print ("#     #")
  print ("       ")
  print ("#     #")
  print("")

def five():
  print("Five")
  print ("#     #")
  print ("   #   ")
  print ("#     #")
  print("")

def six():
  print("Six")
  print ("#     #")
  print ("#     #")
  print ("#     #")
  print("")

print Dice Roller

dice = How Many Dice?

for i in range(int(dice)):
  number = random.randint(1,6)
if number = 1:
  one()
elif number == 2:
  two()
elif number == 3:
  three()
elif number == 4:
  four()
elif number == 5:
  5()
elif number == 6:
  six()
```

Example Runs
```
Dice Roller
How Many Dice? 3
Six
#     #
#     #
#     #

Three
#      
       
      #

Four
#     #
       
#     #
```
```
Dice Roller
How Many Dice? 2
Four
#     #
       
#     #

Five
#     #
   #   
#     #
```