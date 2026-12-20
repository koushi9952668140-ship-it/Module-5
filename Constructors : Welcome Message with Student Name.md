# # Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.

## 🧠 Algorithm
1. **Get user input**: Accept the student's name from the user.
2. **Define the class**: Create a class `Student` with a default constructor (`__init__`).
3. **Default Constructor**: In the constructor, assign the user input (student name) to an instance variable `self.a`.
4. **Display Message**: Define a method `show` that prints "This is non-parameterized constructor" and a welcome message with the student’s name.
5. **Execute the Program**: Instantiate the `Student` class and call the `show` method.

## 🧾 Program
~~~
a=input("Enter student name:")
class student:
    def __init__(self):
        self.a=a
    def show(self):
        print("This is non-parameterized constructor")
        print("Welcome",self.a)
s=student()
s.show()
~~~

## Output
<img width="1237" height="569" alt="Screenshot 2026-12-20 211446" src="https://github.com/user-attachments/assets/a2969970-2d63-42d1-b74d-b9864dbceeff" />

## Result
The program was executed successfully by using constructor
