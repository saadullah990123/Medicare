# 🏥 MediCareTracker — Patient Management System

A robust, object-oriented C++ application designed to handle patient admissions, billing comparison, medical record history, and emergency management. Built to demonstrate advanced Object-Oriented Programming (OOP) concepts in C++.

<div align="center">

[![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)
[![OOP](https://img.shields.io/badge/Architecture-OOP-brightgreen?style=for-the-badge)](#-oop-concepts-demonstrated)
[![License](https://img.shields.io/github/license/saadullah990123/MediCareTracker?style=flat-square&color=blue)](LICENSE)

</div>

---

## ✨ Features & Functional Highlights

* 👥 **Patient & Doctor Management:** Real-time console interface to log patient demographics, assigned doctors, and room details.
* 🩸 **Medical Record Tracking:** Encapsulates blood group data and allergy flags per patient record.
* 🚨 **Emergency Triage:** Inheritance-driven polymorphic dynamic dispatch for emergency cases with priority levels.
* 💰 **Billing Comparison & Discounts:** Overloaded `>` operator to compare patient bills alongside a friend function to apply dynamic percentage discounts.
* 🛡️ **Input Validation & Exception Handling:** Guardrails against invalid ages ($\le 0$), negative room numbers, and invalid billing inputs.

---

## 🧬 OOP Concepts Demonstrated

| Concept | Implementation in Code |
| :--- | :--- |
| **Inheritance** | `Patient` and `EmergencyPatient` derive from the base class `Person`. |
| **Polymorphism** | Runtime dynamic binding using `virtual void display()` override across derived classes. |
| **Encapsulation** | Private member variables protected by public constructors, getters, and inline setters. |
| **Composition** | `MedicalRecord` instance `r1` is tightly coupled within the `Patient` lifecycle. |
| **Aggregation** | `Doctor* d1` pointer inside `Patient` exists independently (persists after patient destruction). |
| **Operator Overloading**| Overloaded `>` operator compares `billAmount` between two `Patient` objects. |
| **Friend Functions** | `applyDiscount(Patient &p)` modifies protected billing values without breaking scope rules. |
| **Static Members** | `totalpatient` static counter and static tracking method `totalPatients()`. |

---

## 📂 Project Structure

```text
MediCareTracker/
├── .gitignore          # Git exclusion rules
├── medicaretracker.cpp # Main C++ source code file
├── medicaretracker.exe # Compiled executable binary
└── README.md           # Project documentation

💻 Local Setup & Execution
Prerequisites
A C++ compiler supporting C++11 or higher (g++, clang, or MSVC).

Git installed on your machine.

📄 License
Distributed under the MIT License. See LICENSE for details.

Made with ❤️ by Saad Ullah
