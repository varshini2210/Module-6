# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
```python
class Rectangle:

    """Rectangle class demonstrating encapsulation with private attributes."""

    def __init__(self, length: float, breadth: float):
    
        self.__length = length
        
        self.__breadth = breadth
        
        self.display_dimensions()

    def display_dimensions(self) -> None:
    
        """Access and print private attributes from inside the class."""
        
        print(f"Length: {self.__length}")
        
        print(f"Breadth: {self.__breadth}")

    def area(self) -> float:
    
        return self.__length * self.__breadth


if __name__ == "__main__":

    rect = Rectangle(10, 5)
    
    print(f"Area: {rect.area()}")

    # Direct access fails with AttributeError
    
    try:
        print(rect.__length)
        
    except AttributeError as e:
    
        print(f"Direct access error: {e}")

    # Python name mangling (for inspection/debugging only; avoid in normal code)
    
    print(f"Mangled access: {rect._Rectangle__length}")
```
## Output
```
Area: 50
```

## Result
Successfully wrote a Python program o implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.


