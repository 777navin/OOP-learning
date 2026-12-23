# 🚀 Object-Oriented Programming (OOPs) in C++: Polymorphism & Compile-Time Polymorphism

> **Course Context:** Love Babbar DSA / OOPs Series  
> **Topic:** Polymorphism (Static / Compile-Time Polymorphism)

---

## 📌 Table of Contents
1. [What is Polymorphism?](#1-what-is-polymorphism)
2. [Real-Life Analogy](#2-real-life-analogy)
3. [Types of Polymorphism](#3-types-of-polymorphism)
4. [Compile-Time (Static) Polymorphism](#4-compile-time-static-polymorphism)
5. [Type 1: Function Overloading](#5-type-1-function-overloading)
   - [Definition & Rules](#definition--rules)
   - [Code Example: `Add` Class](#code-example-add-class)
6. [Type 2: Operator Overloading](#6-type-2-operator-overloading)
   - [Definition & Syntax](#definition--syntax)
   - [Understanding the Problem (Without Overloading)](#code-1-the-problem-compilation-error)
   - [Understanding Complex Numbers Math](#mathematical-logic-behind-complex-numbers)
   - [Overloading `+` Operator](#code-2-overloading-the--operator)
   - [Overloading `+` and `-` Operators Together](#code-3-overloading-both--and---operators)
   - [Overloading `==` (Relational) Operator](#code-4-overloading-the--relational-operator)
7. [List of Overloadable & Non-Overloadable Operators in C++](#7-list-of-overloadable--non-overloadable-operators-in-c)
8. [Top Interview Questions (Theoretical & Tricky)](#8-top-interview-questions-theoretical--tricky)
9. [Low-Level Design (LLD) Use-Cases](#9-low-level-design-lld-use-cases)
10. [Practice Assignments](#10-practice-assignments)

---

## 1. What is Polymorphism?

* **Etymology:** The word **Polymorphism** is derived from two Greek words:
  * **Poly** = *Many*
  * **Morphism** = *Forms*
  * Therefore, **Polymorphism = Many Forms**.
* **Technical Definition:**
  1. It is the ability of a single function, method, or operator to behave in different ways based on the object it is acting upon or the actual requirement.
  2. It is a core OOP phenomenon that allows an entity (function, operator, or object) to take on several different forms and behaviors.

---

## 2. Real-Life Analogy

Consider a person named **Rahul**:
* When Rahul is with his **Parents**, he acts as a **Son**.
* When Rahul is with his **Siblings**, he acts as a **Brother**.
* When Rahul is with his **Wife**, he acts as a **Husband**.
* When Rahul is with his **Child**, he acts as a **Father**.

Notice that **Rahul is the same single person**, yet his behavior and role dynamically adapt depending on the situation and the person he is interacting with. This exact concept in programming is called **Polymorphism**.

---

## 3. Types of Polymorphism

Polymorphism in C++ is broadly categorized into two types:

```text
                        Polymorphism
                             │
             ┌───────────────┴───────────────┐
             ▼                               ▼
1. Compile-Time Polymorphism      2. Runtime Polymorphism
   (Static Polymorphism)             (Dynamic Polymorphism)
             │                               │
     ┌───────┴───────┐               (Covered in next
     ▼               ▼                lecture: Virtual 
Function         Operator             Functions & 
Overloading      Overloading          Overriding)
```

---

## 4. Compile-Time (Static) Polymorphism

* **Also Known As:** **Static Polymorphism** or **Early Binding**.
* **Why "Compile-Time"?** Because the compiler determines which specific function or operator implementation to execute **during compilation** (before the program even runs), based on the number and data types of the arguments passed.
* **Advantage:** Execution is very fast because the binding happens at compile time rather than runtime.
* **Ways to achieve Compile-Time Polymorphism in C++:**
  1. **Function Overloading**
  2. **Operator Overloading**

---

## 5. Type 1: Function Overloading

### Definition & Rules
**Function Overloading** occurs when a class (or scope) contains multiple functions/methods sharing the **exact same name**, but differing in:
1. **Argument Count** (Number of parameters), **OR**
2. **Argument Type** (Data types of parameters), **OR**
3. **Sequence of Argument Types** (e.g., `(int, double)` vs `(double, int)`).

> ⚠️ **Important Rule:** Functions **cannot** be overloaded solely by changing their **return type** (e.g., `int sum(int a, int b)` and `double sum(int a, int b)` will cause a compilation error because the compiler cannot decide which one to call just from arguments).

### Code Example: `Add` Class

```cpp
#include <iostream>
using namespace std;

class Add {
public: 
    // 1. Function taking 2 integers
    int sum(int x, int y) {
        cout << "[Calling int sum(int, int)] -> ";
        return x + y;
    }

    // 2. Function overloaded by ARGUMENT COUNT (3 integers)
    int sum(int x, int y, int z) {
        cout << "[Calling int sum(int, int, int)] -> ";
        return x + y + z;
    }

    // 3. Function overloaded by ARGUMENT TYPE (2 doubles)
    double sum(double x, double y) {
        cout << "[Calling double sum(double, double)] -> ";
        return x + y;
    }
};

int main() {
    int x = 5, y = 5, z = 2;

    Add add;
    
    // Calls sum(int, int)
    cout << add.sum(x, y) << endl;       // Output: 10
    
    // Calls sum(int, int, int)
    cout << add.sum(x, y, z) << endl;    // Output: 12
    
    // Note: 5.4 is double, 4 is implicitly promoted to double (4.0)
    // Calls sum(double, double)
    cout << add.sum(5.4, 4.0) << endl;   // Output: 9.4

    return 0;
}
```
> **Note on `add.sum(5.4, 4)`:** In C++, passing `(double, int)` when `(double, double)` and `(int, int)` exist works because `int` (`4`) can be implicitly promoted to `double` (`4.0`), matching `sum(double, double)`. However, if you also had `sum(double, int)`, that exact match would be preferred.

---

## 6. Type 2: Operator Overloading

### Definition & Syntax
In C++, operators like `+`, `-`, `*`, `==` are natively built to work with primitive data types (`int`, `float`, `double`). However, when we want these operators to work with **User-Defined Data Types (Classes/Objects)**, we use **Operator Overloading**.

* **Definition:** When operators are overloaded, they execute user-defined functions whenever used on objects, allowing customized behavior.

#### General Syntax:
```cpp
return_type operator<operator_symbol>(parameters) {
    // Custom logic
    return value;
}
```
* `operator` is a reserved keyword in C++.
* When you write `C = A + B;` for objects, the compiler internally translates it to:
  ```cpp
  C = A.operator+(B);
  ```
  Here, `A` is the calling object (`this`), and `B` is passed as an argument.

---

### Code 1: The Problem (Compilation Error)
If we try to add two `Complex` class objects directly without overloading the `+` operator, the compiler throws an error because it doesn't know how to add two custom objects.

```cpp
#include <iostream>
using namespace std;

class Complex {
public:
    int real;
    int img;

    Complex() {
        real = img = -1;
    }
    
    Complex(int r, int i) : real(r), img(i) {}

    void print() {
        printf("[%d + i%d]\n", this->real, this->img);
    }
};

int main() {
    Complex A(2, 5);
    A.print();
    
    Complex B(2, 3);
    B.print();

    // ❌ COMPILATION ERROR HERE:
    // error: no match for 'operator+' (operand types are 'Complex' and 'Complex')
    Complex C = A + B; 
    
    return 0;
}
```

---

### Mathematical Logic Behind Complex Numbers
A complex number is represented as:
$$\text{Complex Number} = \text{real} + i(\text{img})$$

* **Addition Rule:**
  * Real parts are added together: $\text{real}_1 + \text{real}_2$
  * Imaginary parts are added together: $\text{img}_1 + \text{img}_2$
  * **Example:** If $A = 2 + i5$ and $B = 2 + i3$, then:
    $$C = A + B = (2 + 2) + i(5 + 3) = 4 + i8$$

* **Subtraction Rule:**
  * Real parts are subtracted: $\text{real}_1 - \text{real}_2$
  * Imaginary parts are subtracted: $\text{img}_1 - \text{img}_2$
  * **Example:** If $A = 2 + i5$ and $B = 2 + i3$, then:
    $$D = A - B = (2 - 2) + i(5 - 3) = 0 + i2$$

---

### Code 2: Overloading the `+` Operator
Here, we define `operator+` inside the `Complex` class to return a new `Complex` object containing the sum.

```cpp
#include <iostream>
using namespace std;

class Complex {
public:
    int real;
    int img;

    Complex() {
        real = img = -1;
    }

    Complex(int r, int i) : real(r), img(i) {}

    // Operator Overloading for '+'
    // 'this' points to object A, 'b' is a const reference to object B
    Complex operator+(const Complex &b) {
        Complex temp;
        temp.real = this->real + b.real;
        temp.img = this->img + b.img;
        return temp;
    }

    void print() {
        cout << "[" << real << " + i" << img << "]";
    }
};

int main() {
    Complex A(2, 5);
    Complex B(2, 3);

    cout << "A = ";
    A.print();

    cout << "\nB = ";
    B.print();

    // Internally calls: A.operator+(B)
    Complex C = A + B;

    cout << "\nC = ";
    C.print(); // Output: [4 + i8]

    return 0;
}
```

---

### Code 3: Overloading Both `+` and `-` Operators

```cpp
#include <iostream>
using namespace std;

class Complex {
public:
    int real;
    int img;

    Complex() {
        real = img = -1;
    }

    Complex(int r, int i) : real(r), img(i) {}

    // Overloading '+' Operator
    Complex operator+(const Complex &b) {
        Complex temp;
        temp.real = this->real + b.real;
        temp.img = this->img + b.img;
        return temp;
    }

    // Overloading '-' Operator
    Complex operator-(const Complex &b) {
        Complex temp;
        temp.real = this->real - b.real;
        temp.img = this->img - b.img;
        return temp;
    }

    void print() {
        cout << "[" << real << " + i" << img << "]";
    }
};

int main() {
    Complex A(2, 5);
    Complex B(2, 3);

    cout << "A = ";
    A.print();

    cout << "\nB = ";
    B.print();

    Complex C = A + B;
    cout << "\nC = ";
    C.print(); // Output: [4 + i8]

    Complex D = A - B;
    cout << "\nD = ";
    D.print(); // Output: [0 + i2]

    return 0;
}
```

---

### Code 4: Overloading the `==` (Relational) Operator
To compare two `Complex` objects directly using `A == B`, we overload the `==` operator to return a `bool` (`true` if both `real` and `img` parts match, otherwise `false`).

```cpp
#include <iostream>
using namespace std;

class Complex {
public:
    int real;
    int img;

    Complex(int r, int i) : real(r), img(i) {}

    // Overloading '==' Operator
    // 'const' at the end ensures this function does not modify the calling object 'A'
    bool operator==(const Complex &b) const {
        return (this->real == b.real && this->img == b.img);
    }
};

int main() {
    Complex A(2, 5);
    Complex B(2, 5);
    Complex C(3, 4);

    cout << (A == B) << endl; // Output: 1 (true)
    cout << (A == C) << endl; // Output: 0 (false)

    return 0;
}
```

---

## 7. List of Overloadable & Non-Overloadable Operators in C++

### ✅ Operators That CAN Be Overloaded:
| Category | Operators |
| :--- | :--- |
| **Arithmetic Operators** | `+`, `-`, `*`, `/`, `%` |
| **Relational Operators** | `==`, `!=`, `<`, `>`, `<=`, `>=` |
| **Logical Operators** | `&&`, `||`, `!` |
| **Assignment Operators** | `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `<<=`, `>>=`, `&=`, `^=`, `|=` |
| **Increment & Decrement** | `++`, `--` |
| **Subscript Operator** | `[]` |
| **Function Call Operator** | `()` (Used to create **Functors**) |
| **Member Access Operators** | `->`, `->*` |
| **Memory Allocation** | `new`, `new[]`, `delete`, `delete[]` |
| **Bitwise Operators** | `&`, `|`, `^`, `~`, `<<`, `>>` |
| **Comma Operator** | `,` |

### ❌ Operators That CANNOT Be Overloaded (Crucial for Interviews!):
1. `::` (Scope Resolution Operator)
2. `.` (Member Access / Dot Operator)
3. `.*` (Pointer-to-member Operator)
4. `?:` (Ternary / Conditional Operator)
5. `sizeof` (Object Size Operator)
6. `typeid` (Object Type Operator)

---

## 8. Top Interview Questions (Theoretical & Tricky)

### Q1. Why is Compile-Time Polymorphism also called Static Binding or Early Binding?
**Answer:** Because the association (binding) between a function call and its actual function definition is resolved completely by the compiler at compile time using function signatures (name + parameter types). No lookup is needed at runtime.

### Q2. Can we overload the `main()` function in C++?
**Answer:** 
* **No**, you cannot directly overload the global `main()` function because the C++ standard reserves `main()` as the single entry point of the program. 
* **Yes (Tricky Answer):** You *can* overload `main()` if you place it inside a **class** or a **struct** as a member function (e.g., `obj.main(5)`), because it is then scoped to that class, not the global namespace.

### Q3. What happens if we overload functions using Default Arguments?
**Answer:** It can cause **Ambiguity Errors** at compile time.
```cpp
void print(int a) { cout << a; }
void print(int a, int b = 10) { cout << a + b; }

int main() {
    print(5); // ❌ COMPILATION ERROR: call of overloaded 'print(int)' is ambiguous!
}
```
The compiler doesn't know whether to call `print(int)` or `print(int, int)` with default `b = 10`.

### Q4. Why do we pass objects by `const reference` (`const Complex &b`) in Operator Overloading?
**Answer:**
1. **Avoids Infinite Recursion / Extra Copy:** Passing by value calls the Copy Constructor, creating unnecessary memory overhead. Passing by reference (`&`) avoids copying.
2. **Safety (`const`):** Ensures that the right-hand side operand (`b`) is not accidentally modified inside the operator function, and allows passing temporary (r-value) objects like `A + Complex(1, 2)`.

### Q5. Can we overload `<<` (Insertion) and `>>` (Extraction) operators as member functions of a class?
**Answer:** **No**, they must be overloaded as **non-member (friend) functions**. Because in `cout << A;`, the left-hand operand is `cout` (an object of `ostream` class), not our `Complex` class. If made a member of `Complex`, you would have to write `A << cout;`, which breaks standard syntax.

### Q6. Does C++ support Function Overloading across Base and Derived classes?
**Answer:** **No, by default it causes Function Hiding!** If a Derived class defines a function with the same name as a Base class function (even with different parameters), it hides *all* overloaded versions in the Base class unless you explicitly bring them into scope using `using Base::funcName;`.

---

## 9. Low-Level Design (LLD) Use-Cases

Where do software engineers actually use Compile-Time Polymorphism in real-world Low-Level Design?

1. **Custom Smart Pointers (`unique_ptr`, `shared_ptr`):**
   * Smart pointers overload the `*` (dereference) and `->` (member access) operators so that a wrapper class object behaves identically to a raw C++ pointer while managing memory automatically.
2. **Functors (Function Objects) in STL & Custom Comparators:**
   * Overloading the `()` operator allows objects to be called like functions. Used heavily in Priority Queues, `std::sort`, and Thread Pools to pass stateful callbacks.
3. **Logging & Notification Systems (`Logger` Class):**
   * Overloading `log()` methods to accept different payloads cleanly:
     * `logger.log(string message)`
     * `logger.log(int errorCode, string message)`
     * `logger.log(Exception &ex)`
4. **Matrix / Vector Math Engines (Game Dev & ML Libraries like Eigen):**
   * Overloading `+`, `-`, `*`, and `[]` so developers can write clean mathematical expressions like `Matrix C = A * B + D;` instead of `Matrix C = A.multiply(B).add(D);`.
5. **Custom String / BigInteger Classes:**
   * Overloading `+` for string concatenation (`str1 + str2`), `[]` for character indexing (`str[0]`), and `<`, `==` for lexicographical comparison.

---

## 10. Practice Assignments

Try implementing these in your IDE to solidify your understanding:

### Assignment 1: Overload `*` (Multiplication) for `Complex` Class
* **Formula:** $(a + ib) \times (c + id) = (ac - bd) + i(ad + bc)$
* **Task:** Add `Complex operator*(const Complex &b)` to your `Complex` class and verify that `(2 + i5) * (2 + i3)` outputs `[-11 + i16]`.

### Assignment 2: Overload Unary `++` (Pre-increment & Post-increment)
* **Task:** Create a `Counter` class with an `int count` variable.
  * Overload Pre-increment (`++obj`): increments `count` and returns the updated object.
  * Overload Post-increment (`obj++`): use a dummy `int` parameter `Counter operator++(int)` to return the old state before incrementing.

### Assignment 3: Overload `<<` (ostream) to Print `Complex` Directly
* **Task:** Instead of calling `C.print()`, make `cout << C;` work directly using a `friend` function:
  ```cpp
  friend ostream& operator<<(ostream &os, const Complex &c);
  ```

### Assignment 4: Design a `Calculator` / `Area` Class (Function Overloading)
* **Task:** Create a class `Geometry` with overloaded `calculateArea()` functions:
  1. `calculateArea(double radius)` $\rightarrow$ Area of Circle ($\pi r^2$)
  2. `calculateArea(int length, int breadth)` $\rightarrow$ Area of Rectangle ($l \times b$)
  3. `calculateArea(double base, double height, bool isTriangle)` $\rightarrow$ Area of Triangle ($0.5 \times b \times h$)
