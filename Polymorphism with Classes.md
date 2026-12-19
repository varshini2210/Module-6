# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
```python
class Beans:

    """Class representing beans."""

    def type(self) -> None:
    
        print("Vegetable")

    def color(self) -> None:
    
        print("Green")


class Mango:

    """Class representing a mango."""

    def type(self) -> None:
    
        print("Fruit")

    def color(self) -> None:
    
        print("Yellow")


def func(obj) -> None:

    """Polymorphic function that calls type() and color() on any compatible object."""
    
    obj.type()
    
    obj.color()


if __name__ == "__main__":

    beans = Beans()
    
    mango = Mango()

    func(beans)
    
    print("-" * 15)
    
    func(mango)
```
## Output
```
Vegetable
Green
---------------
Fruit
Yellow
```
## Result
Successfully wrote a Python Program to create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

