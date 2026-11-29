# 6. Inheritance in Object-Oriented Programming (OOP)

> **Course Context:** Love Babbar OOPs Series  
> **Prerequisites:** OOP Basics & Encapsulation  
> **Purpose:** Complete, structured revision notes with exact lecture points, UML diagrams, and C++ / Java implementations.

---

## Table of Contents
1. [What is Inheritance?](#1-what-is-inheritance)
2. [When Do We Use Inheritance?](#2-when-do-we-use-inheritance)
3. [General "IS-A" Relationship Examples](#3-general-is-a-relationship-examples)
4. [Classic Example: Vehicle Class Hierarchy](#4-classic-example-vehicle-class-hierarchy)
5. [Access Specifiers & Mode of Inheritance](#5-access-specifiers--mode-of-inheritance)
6. [Protected Members Deep Dive](#6-protected-members-deep-dive)
7. [Types of Inheritance](#7-types-of-inheritance)
8. [Real-World Complex Hierarchy (Employee Org Chart)](#8-real-world-complex-hierarchy-employee-org-chart)
9. [Advantages of Inheritance](#9-advantages-of-inheritance)
10. [C++ Implementation (Complete Code Examples)](#10-c-implementation-complete-code-examples)
11. [Java Implementation Note](#11-java-implementation-note)
12. [Quick Revision Cheat Sheet](#12-quick-revision-cheat-sheet)

---

## 1. What is Inheritance?

### Key Lecture Points
1. **Similar to Inheritance in Real Life:** Just as children inherit traits, properties, and behaviors from their parents, classes in programming can inherit features from existing classes.
2. **Attribute & Behavior Sharing:** A Child class inherits attributes (data members/variables) and behaviors (member functions/methods) from a Parent class.
3. **Creating New Classes from Existing Ones:** Inheritance is a mechanism to create a new class from an existing class without rewriting existing code.
4. **Terminology:**
   - **Base Class / Parent Class / Super Class:** The existing class whose properties and behaviors are inherited.
   - **Derived Class / Child Class / Sub Class:** The new class that inherits attributes and behaviors from the Base class, and can also define its own **more specialized** attributes and behaviors.

### Simple Explanation
Think of Inheritance as **code reuse with specialization**. Instead of writing common variables and functions repeatedly for similar objects, you put the common logic in one **Parent** class and let **Child** classes inherit it and add their own unique features.

---

## 2. When Do We Use Inheritance?

### Key Lecture Points
1. **The Pivotal Question:** After grasping the definition, ask: *"When should we use inheritance?"*
2. **IS-A Relationship:** Use inheritance whenever an **IS-A relationship** is identified between objects (e.g., *a Car **is a** Vehicle*, *a Dog **is an** Animal*).
3. **Hierarchical Relationship:** Inheritance is applied where objects exhibit a hierarchical relationship, signifying a **specialized-generalized** connection:
   - **Generalized (Top):** Broad category (e.g., `Vehicle`)
   - **Specialized (Bottom):** Specific category (e.g., `Car`, `Motorcycle`)
4. **DRY Principle — "Do Not Reinvent the Wheel":** Never rewrite code that already exists and works. Reuse existing tested code through inheritance.

---

## 3. General "IS-A" Relationship Examples

| # | Base Class (Generalized) | Derived Classes (Specialized) | Explanation ("IS-A" Connection) |
| :--- | :--- | :--- | :--- |
| **1** | `Animal` | `Mammal`, `Reptile`, `Bird` | Mammals, reptiles, and birds are all types of animals. |
| **2** | `Vehicle` | `Car`, `Motorcycle`, `Truck` | Cars, motorcycles, and trucks are specific types of vehicles. |
| **3** | `Employee` | `Manager`, `Developer`, `HR Specialist` | Managers, developers, and HR specialists are employees with specific roles. |
| **4** | `Shape` | `Circle`, `Square`, `Triangle` | Circles, squares, and triangles are different geometric shapes. |
| **5** | `Device` | `Smartphone`, `Laptop`, `Tablet` | Smartphones, laptops, and tablets are all electronic devices. |

---

## 4. Classic Example: Vehicle Class Hierarchy

### Problem Without Inheritance
Suppose we want to represent different vehicles like `Car`, `Motorcycle`, and `Truck`:
- **`Car`** needs: `name`, `model`, `noOfTyres`, `noOfDoors`, `transmissionType`, `start_engine()`, `stop_engine()`, `startAC()`.
- **`Motorcycle`** needs: `name`, `model`, `noOfTyres`, `handleBarStyle`, `suspensionType`, `start_engine()`, `stop_engine()`, `wheelie()`.

Notice that `name`, `model`, `noOfTyres`, `start_engine()`, and `stop_engine()` are **duplicated** in every class!

### Solution With Inheritance
1. Create a superclass **`Vehicles`** containing all general attributes and methods.
2. Let **`Car`**, **`Motorcycle`**, and **`Truck`** inherit from **`Vehicles`** and add only their specialized features.

### UML Diagram (From Lecture Notes)

> **UML Access Legend:**  
> `+` = **Public** | `-` = **Private** | `#` = **Protected**

```text
                  +---------------------------+
                  |         Vehicles          |  <-- Base / Super Class
                  +---------------------------+
                  | + name                    |
                  | + model                   |
                  | + noOfTyres               |
                  | # xyz                     |
                  +---------------------------+
                  | + start_engine()          |
                  | + stop_engine()           |
                  +---------------------------+
                    ^           ^           ^
                    |           |           |
       +------------+           |           +------------+
       |                        |                        |
+------+-------------+   +------+-------------+   +------+-------------+
|        Car         |   |     Motorcycle     |   |       Truck        |
+--------------------+   +--------------------+   +--------------------+
| + noOfDoors        |   | + handleBarStyle   |   | + truckType        |
| + transmissionType |   | + suspensionType   |   | + bigTankType      |
| (# xyz inherited)  |   | (# xyz inherited)  |   | (# xyz inherited)  |
+--------------------+   +--------------------+   +--------------------+
| + startAC()        |   | + wheelie()        |   |                    |
+--------------------+   +--------------------+   +--------------------+
```

---

## 5. Access Specifiers & Mode of Inheritance

### Key Question
> *"What scope of attributes of parents will be inherited to the child class, and with what scope?"*

When a child class inherits from a parent class, the **Mode of Inheritance** (`public`, `protected`, or `private`) determines the visibility of inherited members inside the child class.

### Inheritance Access Matrix

| Base Class Member Access | Derived Class (`Private` Mode) | Derived Class (`Protected` Mode) | Derived Class (`Public` Mode) |
| :--- | :--- | :--- | :--- |
| **`Private`** (`-`) | **Not Inherited** | **Not Inherited** | **Not Inherited** |
| **`Protected`** (`#`) | `Private` | `Protected` | `Protected` |
| **`Public`** (`+`) | `Private` | `Protected` | `Public` |

### Easy Rules to Remember for Revision
1. **`Private` members of Base Class** are **NEVER** directly accessible in any Derived Class (regardless of inheritance mode).
2. **`Public` Mode** keeps permissions **unchanged** (`Public` stays `Public`, `Protected` stays `Protected`). *(Most commonly used in real-world programming).*
3. **`Protected` Mode** downgrades `Public` members to `Protected`.
4. **`Private` Mode** downgrades both `Public` and `Protected` members to `Private` (blocking further inheritance down the chain).

---

## 6. Protected Members Deep Dive

### Definition
Members declared as `protected` are accessible:
1. **Within the class itself**, AND
2. **Inside its derived (child) classes**.

*(They are **not** accessible directly from outside the class, such as inside `main()`).*

### Two Primary Purposes of `protected`
1. **Encapsulation (Data Hiding):**
   - Just like `private`, `protected` ensures that sensitive class members cannot be accessed or modified directly by external code (like `main()`).
2. **Controlled Inheritance:**
   - Unlike `private`, `protected` members **can be inherited** by derived classes. This allows child classes to build upon and use the parent class's internal state while still keeping it hidden from the outside world.

---

## 7. Types of Inheritance

There are **5 types of inheritance** in Object-Oriented Programming:

### 1. Single Inheritance
One derived class inherits from a single base class.
```text
+--------+
| ClassA |  (Base Class)
+--------+
    ^
    |
+--------+
| ClassB |  (Derived Class)
+--------+
```

### 2. Multilevel Inheritance
A derived class acts as a base class for another derived class (chain of inheritance).
```text
+--------+
| ClassA |  (Grandparent)
+--------+
    ^
    |
+--------+
| ClassB |  (Parent)
+--------+
    ^
    |
+--------+
| ClassC |  (Child)
+--------+
```

### 3. Hierarchical Inheritance
Multiple derived classes inherit from a **single** base class.
```text
       +--------+
       | ClassA |  (Single Base Class)
       +--------+
         ^    ^
         |    |
    +----+    +----+
    |              |
+--------+    +--------+
| ClassB |    | ClassC |  (Multiple Derived Classes)
+--------+    +--------+
```

### 4. Multiple Inheritance
A single derived class inherits from **more than one** base class.
```text
+--------+    +--------+
| ClassA |    | ClassB |  (Multiple Base Classes)
+--------+    +--------+
    ^              ^
    |              |
    +----+    +----+
         |    |
       +--------+
       | ClassC |  (Single Derived Class)
       +--------+
```

### 5. Hybrid Inheritance
A combination of two or more types of inheritance (e.g., Hierarchical + Multiple inheritance, often forming a **Diamond Structure**).
```text
       +--------+
       | ClassA |
       +--------+
         ^    ^
         |    |
    +----+    +----+
    |              |
+--------+    +--------+
| ClassB |    | ClassC |
+--------+    +--------+
    ^              ^
    |              |
    +----+    +----+
         |    |
       +--------+
       | ClassD |
       +--------+
```

---

## 8. Real-World Complex Hierarchy (Employee Org Chart)

This diagram from the lecture illustrates how **Hierarchical**, **Multilevel**, **Multiple**, and **Hybrid** inheritance work together in an organization:

```text
                                 +--------------------+
                                 |      Employee      |
                                 +--------------------+
                                 | # name             |
                                 | # employeeId       |
                                 +--------------------+
                                 | + display()        |
                                 +--------------------+
                                  ^   ^    ^    ^    ^
         +------------------------+   |    |    |    +-------------------------+
         |               +------------+    |    +------------+                 |
         |               |                 |                 |                 |
+----------------+ +--------------------+ +-----------+ +-----------+ +---------------+
|  SalesManager  | |  MarketingManager  | | Executive | | Developer | |   HRManager   |
+----------------+ +--------------------+ +-----------+ +-----------+ +---------------+
| +boostSales()  | | +createMarketing   | | +makeExe  | | -progLang | | +handleHR     |
|                | |  Strategy()        | | Decision()| | +show()   | |  Duties()     |
+----------------+ +--------------------+ +-----------+ +-----------+ +---------------+
         ^               ^                      ^                              ^
         |               |                      |                              |
         +-------+-------+                      |                              |
                 |                              |                              |
  +-----------------------------+         +-----------+                 +-------------+
  | BusinessDevelopmentManager  |         |    CEO    |                 | HRDirector  |
  +-----------------------------+         +-----------+                 +-------------+
  | +coordinateBusinessDev()    |         | +lead     |                 | +manage     |
  |                             |         |  Company()|                 |  HRDep()    |
  +-----------------------------+         +-----------+                 +-------------+


  --- Additional Multiple / Hybrid Inheritance Branch for TechLead ---

  +--------------+      +----------------+      +------------+
  |   Employee   |      | ProjectManager |      |  TeamLead  |
  +--------------+      +----------------+      +------------+
         ^              | #projectManaged|      | #teamSize  |
         |              | +manageProject |      | +leadTeam()|
         |              +----------------+      +------------+
         |                      ^                      ^
         |                      |                      |
         +----------------------+----------------------+
                                |
                         +--------------+
                         |   TechLead   |
                         +--------------+
                         | +displayInfo |
                         +--------------+
```

### Relationships Identified in This Diagram
- **Hierarchical Inheritance:** `SalesManager`, `MarketingManager`, `Executive`, `Developer`, `HRManager`, and `TechLead` all inherit from `Employee`.
- **Multilevel Inheritance:**
  - `Employee` $\rightarrow$ `Executive` $\rightarrow$ `CEO`
  - `Employee` $\rightarrow$ `HRManager` $\rightarrow$ `HRDirector`
- **Multiple & Hybrid Inheritance:**
  - `BusinessDevelopmentManager` inherits from both `SalesManager` and `MarketingManager`.
  - `TechLead` inherits from `Employee`, `ProjectManager`, and `TeamLead`.

---

## 9. Advantages of Inheritance

1. **Reusability:** Avoids duplicating attributes and methods in child classes that already exist in parent classes.
2. **Code Modification:** Localizes changes in one place (the base class), preventing bugs and inconsistencies throughout the program.
3. **Extensibility:** Allows easy enhancement or upgrade of specific parts of a product/system by creating new subclasses without altering core base attributes.
4. **Data Hiding:** Supports encapsulation by keeping sensitive data `private` in the base class, preventing accidental alteration by derived classes.

---

## 10. C++ Implementation (Complete Code Examples)

### Syntax of Inheritance in C++
```cpp
class DerivedClass : access_specifier BaseClass {
    // Members of DerivedClass
};
```

### Example 1: Classic Vehicle Example (Single & Hierarchical Inheritance)
```cpp
#include <iostream>
#include <string>
using namespace std;

// Base Class / Superclass
class Vehicle {
public:
    string name;
    string model;
    int noOfTyres;

    Vehicle(string _name, string _model, int _noOfTyres) {
        this->name = _name;
        this->model = _model;
        this->noOfTyres = _noOfTyres;
    }

    void start_engine() {
        cout << "Engine started for " << name << " (" << model << ")" << endl;
    }

    void stop_engine() {
        cout << "Engine stopped for " << name << endl;
    }
};

// Derived Class 1: Car
class Car : public Vehicle {
public:
    int noOfDoors;
    string transmissionType;

    Car(string _name, string _model, int _noOfTyres, int _noOfDoors, string _transmissionType)
        : Vehicle(_name, _model, _noOfTyres) {
        this->noOfDoors = _noOfDoors;
        this->transmissionType = _transmissionType;
    }

    void startAC() {
        cout << "AC started in " << name << endl;
    }
};

// Derived Class 2: Motorcycle
class Motorcycle : public Vehicle {
public:
    string handleBarStyle;
    string suspensionType;

    Motorcycle(string _name, string _model, int _noOfTyres, string _handleBarStyle, string _suspensionType)
        : Vehicle(_name, _model, _noOfTyres) {
        this->handleBarStyle = _handleBarStyle;
        this->suspensionType = _suspensionType;
    }

    void wheelie() {
        cout << name << " is doing a wheelie!" << endl;
    }
};

int main() {
    Car c("Honda City", "ZX", 4, 4, "Automatic");
    c.start_engine(); // Inherited from Vehicle
    c.startAC();      // Specific to Car
    c.stop_engine();  // Inherited from Vehicle

    cout << "-------------------" << endl;

    Motorcycle m("Royal Enfield", "Classic 350", 2, "Cruiser", "Telescopic");
    m.start_engine(); // Inherited from Vehicle
    m.wheelie();      // Specific to Motorcycle
    m.stop_engine();  // Inherited from Vehicle

    return 0;
}
```

### Example 2: Demonstrating `protected` Access Specifier
```cpp
#include <iostream>
using namespace std;

class Base {
protected:
    int secretValue = 42; // Accessible in Base & Derived, NOT in main()
};

class Derived : public Base {
public:
    void showSecret() {
        // Allowed because secretValue is protected
        cout << "Secret Value from Base: " << secretValue << endl;
    }
};

int main() {
    Derived obj;
    obj.showSecret(); // Works!
    // cout << obj.secretValue; // Compilation Error: secretValue is protected
    return 0;
}
```

### Example 3: All 5 Types of Inheritance Syntax in C++
```cpp
#include <iostream>
using namespace std;

// 1. Single Inheritance
class Animal {
public:
    void eat() { cout << "Eating..." << endl; }
};
class Dog : public Animal {
public:
    void bark() { cout << "Barking..." << endl; }
};

// 2. Multilevel Inheritance
class Puppy : public Dog {
public:
    void weep() { cout << "Weeping..." << endl; }
};

// 3. Hierarchical Inheritance (Cat also inherits from Animal)
class Cat : public Animal {
public:
    void meow() { cout << "Meowing..." << endl; }
};

// 4. Multiple Inheritance
class Father {
public:
    void teach() { cout << "Teaching..." << endl; }
};
class Mother {
public:
    void care() { cout << "Caring..." << endl; }
};
class Child : public Father, public Mother {
public:
    void play() { cout << "Playing..." << endl; }
};
```

### Bonus Interview Note: The Diamond Problem (Hybrid / Multipath Inheritance)
When `ClassB` and `ClassC` inherit from `ClassA`, and `ClassD` inherits from both `ClassB` and `ClassC`, `ClassD` receives **two copies** of `ClassA`'s members, causing ambiguity.
- **Solution in C++:** Use **Virtual Inheritance** (`class ClassB : virtual public ClassA`). This ensures only **one shared copy** of `ClassA` is inherited.

```cpp
class A {
public:
    void func() { cout << "Function of A" << endl; }
};

class B : virtual public A {};
class C : virtual public A {};
class D : public B, public C {}; // No ambiguity when calling d.func()!
```

---

## 11. Java Implementation Note

- In Java, inheritance is implemented using the `extends` keyword:
  ```java
  class Vehicle {
      void startEngine() {
          System.out.println("Engine started");
      }
  }

  class Car extends Vehicle {
      void startAC() {
          System.out.println("AC started");
      }
  }
  ```
- **Crucial Rule (From Lecture Slide 13):**
  > **Java does NOT support Multiple Inheritance with classes** (e.g., `class C extends A, B` is invalid in Java) in order to avoid the Diamond Problem ambiguity. Instead, Java achieves multiple inheritance behavior using **Interfaces** (`implements`).

---

## 12. Quick Revision Cheat Sheet

- **Core Definition:** Creating a new class (Derived/Child/Sub) from an existing class (Base/Parent/Super).
- **Relationship Type:** **IS-A** relationship (e.g., *Car IS-A Vehicle*).
- **Key Principle:** Do not reinvent the wheel (Code Reusability).
- **`private` members:** Never inherited directly into child classes.
- **`protected` members:** Hidden from `main()` (Encapsulation), but accessible inside child classes (Inheritance).
- **Default Inheritance Mode in C++:** `private` (for `class`), `public` (for `struct`).
- **Java Rule:** Does not support multiple inheritance via classes.
- **Top 4 Benefits:** Reusability, Localized Code Modification, Extensibility, Data Hiding.