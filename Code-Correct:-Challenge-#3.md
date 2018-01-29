This code demonstrates functions. Functions are like little sub programs that do very specific things. In this case, there are two functions. One adds two numbers together and the other subtracts two numbers from each other. The subtraction function is not filled out. Fill it out so that it subtracts the two numbers. You can use the adding function as an example.

```python
def addingFunction(parameter1, parameter2):
  result = parameter1 + parameter2
  return result
  
def subtractingFunction():
  result = 
  
  
print ("Function Tester")
firstNumber = float(input("Enter the first number: "))
secondNumber = float(input("Enter the second number: "))

addingResult = addingFunction(firstNumber, secondNumber)
print ("Adding Result: " + str(addingResult))

subtractingResult = subtractingFunction(firstNumber, secondNumber)
print ("Subtracting Result: " + str(subtractingResult))
```

Example Runs
```
Function Tester
Enter the first number:  5
Enter the second number:  6
Adding Result: 11.0
Subtracting Result: -1.0
```
```
Function Tester
Enter the first number:  7
Enter the second number:  4
Adding Result: 11.0
Subtracting Result: 3.0
```