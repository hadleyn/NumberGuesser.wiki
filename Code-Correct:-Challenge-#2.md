The Change Maker 9000 takes a dollar amount as input and then outputs the most efficient way to make change using half dollars, quarters, dimes, nickels and pennies.

Your challenge is to fill in the part that calculates how many half dollars are needed. Use the other calculations for quarters, dimes, nickels and pennies to give you a hint!

```python
print ("Change Maker 9000")

amount = input ("Enter a dollar amount: ")

amount = float(amount)

amount = amount * 100

halfdollars = 
print ("Half Dollars: "

amount = 

quarters = int(amount // 25)
print ("Quarters: "+str(quarters))

amount = amount % 25

dimes = int(amount // 10)
print ("Dimes: "+str(dimes))

amount = amount % 10

nickels = int(amount // 5)
print ("Nickels: "+str(nickels))

amount = amount % 5

pennies = int(amount // 1)
print ("Pennies: "+str(pennies))
```
Example Runs
```
Change Maker 9000
Enter a dollar amount:  3.67
Half Dollars: 7
Quarters: 0
Dimes: 1
Nickels: 1
Pennies: 2
```
```
Change Maker 9000
Enter a dollar amount:  .88
Half Dollars: 1
Quarters: 1
Dimes: 1
Nickels: 0
Pennies: 3
```
```
Change Maker 9000
Enter a dollar amount:  1.22
Half Dollars: 2
Quarters: 0
Dimes: 2
Nickels: 0
Pennies: 2
```