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

class Student:
    def __init__(self):
        self.a = input("Enter the student's name: ")

    def show(self):
        print("This is non-parameterized constructor")
        print("Welcome", self.a)


student = Student()
student.show()

## Output
<img width="488" height="233" alt="image" src="https://github.com/user-attachments/assets/6af97c90-ea41-4ba1-a1ac-1a92d752b0ae" />

## Result
The program uses a default constructor to store the student’s name and display a welcome message.
