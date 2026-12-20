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
class Beans:

  def type(self):
    print("Vegetable")

  def color(self):
    print("Green")


class Mango:

  def type(self):
    print("Fruit")

  def color(self):
    print("Yellow")


def func(obj):
  obj.type()
  obj.color()


bean = Beans()
mango = Mango()

func(bean)
func(mango)
## Output

<img width="111" height="135" alt="image" src="https://github.com/user-attachments/assets/d7b53ecd-277c-4737-880b-e3735fe18b72" />

## Result
A Python program demonstrating polymorphism with classes was written by defining Beans (type() printing "Vegetable" and color() printing "Green") and Mango (type() printing "Fruit" and color() printing "Yellow"), creating a generic function func(obj) that invokes obj.type() and obj.color(), and passing instances of both classes into func().
