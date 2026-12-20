<img width="1048" height="680" alt="{642C99BD-963E-4DEC-B945-5ED883C59503}" src="https://github.com/user-attachments/assets/37e177e0-8e4c-49ce-b643-f60a09d4a0a1" /># Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
~~~
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        return self.name

    def getAge(self):
        return self.age


class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        print("\n--- Employee Details ---")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print("\n--- Patient Details ---")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


print("Enter Employee Details")
name = input("Enter name: ")
age = input("Enter age: ")
employee_id = input("Enter employee ID: ")
department = input("Enter department: ")

e = Employee(name, age, employee_id, department)

print("\nEnter Patient Details")
name = input("Enter name: ")
age = input("Enter age: ")
patient_id = input("Enter patient ID: ")
disease = input("Enter disease: ")

p = Patient(name, age, patient_id, disease)

e.getEmployeeDetails()
p.getPatientDetails()
~~~
## Sample Output
<img width="1048" height="680" alt="{642C99BD-963E-4DEC-B945-5ED883C59503}" src="https://github.com/user-attachments/assets/49745065-a1e5-4817-90f3-eb7d2bfaedba" />
## Result
The program was executed successfully by using class
