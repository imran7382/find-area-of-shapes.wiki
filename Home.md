import math
class Polygon:
    def __init__(self, no_of_sides):
        self.n = no_of_sides
        self.sides = [0 for i in range(no_of_sides)]

    def inputSides(self):
        self.sides = [float(input("Enter side "+str(i+1)+" : ")) for i in range(self.n)]

    def dispSides(self):
        for i in range(self.n):
            print("Side",i+1,"is",self.sides[i])
class Triangle(Polygon):
    def __init__(self):
        print('Enter the sides of Triangle')
        Polygon.__init__(self,3)

    def findArea(self):
        a, b, c = self.sides
        # calculate the semi-perimeter
        s = (a + b + c) / 2
        area = (s*(s-a)*(s-b)*(s-c)) ** 0.5
        print('The area of the triangle is %0.2f' %area)
t = Triangle()
t.inputSides()
t.dispSides()
t.findArea()
class Square(Polygon):
    def __init__(self):
        Polygon.__init__(self,2)
        print('Enter the sides of Square')
    def findArea(self):
        a,b = self.sides
        # calculate the semi-perimeter
      
        area = (a * a)
        print('The area of the Square is %0.2f' %area)
S = Square()
S.inputSides()
S.dispSides()
S.findArea()
class Rectangle(Polygon):
    def __init__(self):
        Polygon.__init__(self,2)
        print('Enter the sides of Rectangle')

    def findArea(self):
        a, b = self.sides
        # calculate the semi-perimeter
        
        area =(a * b)
        print('The area of the Rectangle is %0.2f' %area)
R = Rectangle()
R.inputSides()
R.dispSides()
R.findArea()
class Circle(Polygon):
    def __init__(self):
        Polygon.__init__(self,2)
        print('Enter the sides of Circle')

    def findArea(self):
        a, b = self.sides
        # calculate the semi-perimeter
        b = 3.14
        area = (a ** 2) * b
        print('The area of Circle is %0.2f' %area)
A = Circle()
A.inputSides()
A.dispSides()
A.findArea()
print('Thank GOd finally programm is Run')

