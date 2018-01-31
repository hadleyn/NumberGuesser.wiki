This program asks for a number and then counts up to that number printing out each number during the count. The first time it counts it counts one at a time. The next time it counts, it should count two at a time.

For example, counting to 5 would look like 1,2,3,4,5 and then counting to 5 two at a time would look like 1,3,5
```python
number = input ("Count to what number? ")
number = int(number)

counter = 1
while counter <= number:
  print(str(counter))
  counter = counter + 1

print ("*********************")
counter = 1
while counter <= number:
  print(str(counter))
  counter = 
```

Example Runs
```
Count to what number?  8
1
2
3
4
5
6
7
8
*********************
1
3
5
7
```
```
Count to what number?  3
1
2
3
*********************
1
3
```