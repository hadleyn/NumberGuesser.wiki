```python```
print ("Adventure Game!")

direction = input("Welcome to the adventure game. Which way would you like to go? ")

if direction == "forward":
  print("Cool. You walk forward and see a rock")
  action = input("Should you pick up the rock?")
  if action == "yes":
    print ("The rock has a message written on the bottom.")
    
if direction == "left":
  print ("Oh no! You fell off a cliff!")
```