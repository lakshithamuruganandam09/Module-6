# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program

<img width="372" height="442" alt="image" src="https://github.com/user-attachments/assets/597d0950-11da-4cd9-97ed-8744941b7d88" />

## Output

<img width="247" height="82" alt="image" src="https://github.com/user-attachments/assets/4f7d4146-a795-4d80-9f8e-2f487f6fc09a" />

## Result
A Python program demonstrating operator overloading for the less-than (<) operator was written by defining class A with __init__() to store attribute a and __lt__() to compare self.a with o.a, instantiating ob1 (2) and ob2 (3), and evaluating print(ob1 < ob2) to print "ob1 is less than ob2".
