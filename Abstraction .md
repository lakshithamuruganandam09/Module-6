# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
from abc import ABC, abstractmethod
import math


class Shape(ABC):

  @abstractmethod
  def calculate_area(self):
    pass


class Rectangle(Shape):

  def __init__(self, length=4, breadth=6):
    self.length = length
    self.breadth = breadth

  def calculate_area(self):
    return self.length * self.breadth


class Circle(Shape):

  def __init__(self, radius=5):
    self.radius = radius

  def calculate_area(self):
    return math.pi * (self.radius**2)


rect = Rectangle()
circ = Circle()

print(f"Rectangle Area: {rect.calculate_area()}")
print(f"Circle Area: {circ.calculate_area():.2f}")

## Output
Rectangle Area: 24
Circle Area: 78.54
## Result
A Python program demonstrating abstraction was written using the abc module (ABC and @abstractmethod) with an abstract base class Shape defining calculate_area(), implemented with default dimensions in subclasses Rectangle (24) and Circle (78.54 rounded to two decimal places) and invoked through their instantiated objects.
