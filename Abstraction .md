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
```python
from abc import ABC, abstractmethod

import math


class Shape(ABC):

    """Abstract base class representing a geometric shape."""

    @abstractmethod
    
    def calculate_area(self) -> float:
    
        """Compute and return the area of the shape."""
        
        pass


class Rectangle(Shape):

    """Subclass of Shape representing a rectangle."""

    def __init__(self, length: float = 1.0, breadth: float = 1.0):
    
        self.length = length
        
        self.breadth = breadth

    def calculate_area(self) -> float:
    
        return self.length * self.breadth


class Circle(Shape):

    """Subclass of Shape representing a circle."""

    def __init__(self, radius: float = 1.0):
    
        self.radius = radius

    def calculate_area(self) -> float:
    
        return math.pi * (self.radius ** 2)


if __name__ == "__main__":

    rect = Rectangle(5, 4)
    
    circle = Circle(3)

    print(f"Rectangle area: {rect.calculate_area():.2f}")
    
    print(f"Circle area: {circle.calculate_area():.2f}")

    # Default values example
    
    default_rect = Rectangle()
    
    default_circle = Circle()
    
    print(f"Default rectangle area: {default_rect.calculate_area():.2f}")
    
    print(f"Default circle area: {default_circle.calculate_area():.2f}")
```
## Output
```text
Rectangle area: 20.00

Circle area: 28.27

Default rectangle area: 1.00

Default circle area: 3.14
```
## Result
Successfully wrote a Python program to create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

