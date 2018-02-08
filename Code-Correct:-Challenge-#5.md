This program demonstrates classes. Classes are representations of objects in the world. In this case, we have classes for the objects Ball and Cube. Balls and cubes have things they can do, including doing an action and showing their size. Fill in the things a cube can do.
```python
class Ball:
  
  radius = 20
  
  def doAction(self):
    print ("The ball bounces")
    
  def showSize(self):
    print ("Size is " + str(self.radius))

class Cube:
  
  

b = Ball()
b.doAction()
b.showSize()

c = Cube()
c.doAction()
c.showSize()
```

Example Run
```
The ball bounces
Size is 20
The cube slides
Size is 40
```