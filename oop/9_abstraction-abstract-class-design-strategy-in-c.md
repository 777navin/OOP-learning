# 🚀 Object-Oriented Programming (OOPs) in C++: Abstraction, Abstract Class & Design Strategy

> **Course Context:** Love Babbar DSA / OOPs Series\
> **Target:** Deep Understanding, OA (Online Assessment) & Technical Interviews (Sasken, Product & Core C++ Companies)\
> **Language:** Simple Hinglish + Clear C++ Code

---

## 📌 Table of Contents

1. [What is Abstraction? (Real-Life + Technical)](#1-what-is-abstraction)
2. [Design Strategy: Interface vs Implementation](#2-design-strategy-interface-vs-implementation)
3. [Abstraction in Header Files (`<algorithm>` & `sort()`)](#3-abstraction-in-header-files)
4. [Abstraction Using Classes (Access Specifiers)](#4-abstraction-using-classes)
5. [Abstract Class & Pure Virtual Function (Interface in C++)](#5-abstract-class--pure-virtual-function)
6. [Complete Code Walkthrough: `bird.h` & `main.cpp`](#6-complete-code-walkthrough-birdh--maincpp)
7. [Abstraction vs Encapsulation (Interview Favorite)](#7-abstraction-vs-encapsulation)
8. [Top Interview & OA Questions (Must Practice)](#8-top-interview--oa-questions)
9. [Practice Assignments](#9-practice-assignments)

---

## 1. What is Abstraction?

**Abstraction** ka simple matlab hai: **sirf zaroori cheezein (essential details / interface) user ko dikhana, aur andar ki complex working (implementation) ko hide kar dena.**

### Real-Life Example:

* **Car:** Tumhe sirf steering, brake, accelerator use karna aata hai (**Interface**). Andar engine mein fuel kaise burn ho raha hai ya gear box kaise ghoom raha hai, ye tumhe jaanne ki zaroorat nahi hai (**Hidden Implementation**).
* **ATM Machine:** Tum PIN daalte ho aur paisa nikalta hai. Backend mein server kaise check kar raha hai, bank database kaise update ho raha hai — ye sab hidden hai.

---

## 2. Design Strategy: Interface vs Implementation

Software engineering aur LLD (Low-Level Design) mein Abstraction ka main **Design Strategy** ye hai:

1. **Divide Code into Two Parts:**
   * **Interface:** *What* the system does (function signatures, headers, abstract base classes).
   * **Implementation:** *How* the system does it (actual logic, algorithms, `.cpp` files, derived classes).
2. **Keep Them Separate:**
   * Component banate waqt **Interface ko Implementation se alag rakho**.
   * Isse fayda ye hota hai ki agar kal ko andar ka **implementation change** ho jaye (e.g., koi fast algorithm aa jaye), toh **interface same rehta hai**.
3. **Zero Impact on Client Code:**
   * Jo programs us interface ko use kar rahe hain (`main.cpp`), unhe koi change karne ki zaroorat nahi padti — woh **unaffected** rehte hain. Bas latest implementation ke sath **recompilation** karne se sab kaam karta hai.

---

## 3. Abstraction in Header Files

C++ mein hum roz **Header Files** ke through abstraction use karte hain:

* Function ka actual code/implementation header files (ya compiled libraries) mein hidden hota hai.
* Hum bina andar ki working jaane use directly call kar sakte hain.

### Example: `std::sort()` in `<algorithm>`

Hum `sort(v.begin(), v.end())` call karte hain aur hume pata hai ki vector sort ho jayega. Par hume nahi pata ki andar kaunsa algorithm chal raha hai (*Introsort* = QuickSort + HeapSort + InsertionSort).

```cpp
#include <iostream>
#include <vector>
#include <algorithm> // sort() ka implementation is header ke through hidden hai
using namespace std;

int main() {
    vector<int> v = {3, 4, 1, 2};
    
    // Interface: Sirf begin() aur end() pass karo
    sort(v.begin(), v.end());
    
    for (auto i : v) {
        cout << i << endl;
    }
    return 0;
}
```

> **Note (Compiler Tip):** Agar old compiler par `vector<int> v = {3, 4, 1, 2};` ya `auto` mein error aaye, toh C++11 flag ke sath compile karo:
>
> ```bash
> g++ -std=c++11 7_abstraction_in_header_files.cpp -o output && ./output
> ```
>
> **Output:**
>
> ```text
> 1
> 2
> 3
> 4
> ```

---

## 4. Abstraction Using Classes

Class ke andar **Access Specifiers (`private`, `public`, `protected`)** ka use karke hum decide karte hain ki kaunsa data bahar ki duniya ko dikhega aur kaunsa hidden rahega.

```cpp
#include <iostream>
using namespace std;

class AbstractionExample {
private:
    // Private members: Bahar se directly access nahi kar sakte (Hidden)
    int num;
    char ch;

public:
    // Public functions: Sirf inke through hi values set/get kar sakte hain (Interface)
    void setMyValues(int n, char c) {
        num = n;
        ch = c;
    }

    void getMyValues() {
        cout << "Number is: " << num << endl;
        cout << "Char is: " << ch << endl;
    }
};

int main() {
    AbstractionExample obj;
    obj.setMyValues(100, 'A');
    obj.getMyValues();
    return 0;
}
```

---

## 5. Abstract Class & Pure Virtual Function

**Abstract Class** Abstraction ke idea se hi aayi hai. Ise C++ mein **Interface** ki tarah use kiya jata hai.

### Pure Virtual Function:

Ek aisa `virtual` function jiski base class mein koi body/implementation nahi hoti aur jise `= 0` likh kar declare kiya jata hai:

```cpp
virtual void eat() = 0; // Pure Virtual Function
```

### Abstract Class Rules (Super Important for OA & Interviews!):

1. Jis class mein **kam se kam ek Pure Virtual Function (`= 0`)** ho, usse **Abstract Class** kehte hain.
2. **Object nahi ban sakta (Cannot be Instantiated):**

   ```cpp
   Bird b;            // ❌ COMPILATION ERROR!
   Bird *b = new Bird(); // ❌ COMPILATION ERROR!
   ```
3. **Pointer ya Reference ban sakta hai:**

   ```cpp
   Bird *b = new Sparrow(); // ✅ VALID! (Upcasting)
   ```
4. **Child Class Responsibility:** Jo bhi class ek Abstract Class ko inherit karegi, use **saare pure virtual functions ko override/implement karna hi padega**. Agar nahi kiya, toh wo child class bhi **Abstract Class** ban jayegi (aur uska bhi object nahi ban payega!).

---

## 6. Complete Code Walkthrough: `bird.h` & `main.cpp`

Yahan `bird.h` mein **Interface (`Bird`)** aur alag-alag **Implementations (`Sparrow`, `Eagle`, `Pigeon`)** hain.

### File 1: `bird.h` (Header File with Interface & Implementations)

```cpp
#if !defined(BIRD_H)
#define BIRD_H

#include <iostream>

// Abstract Class (Interface)
class Bird {
public:
    // Pure virtual functions = Interface
    virtual void eat() = 0;
    virtual void fly() = 0;

    // Best Practice: Abstract base class mein virtual destructor hamesha lagao
    virtual ~Bird() {}
};

// Concrete Class 1: Sparrow
class Sparrow : public Bird {
public:
    void eat() override {
        std::cout << "Sparrow is eating\n";
    }
    void fly() override {
        std::cout << "Sparrow is flying\n";
    }
};

// Concrete Class 2: Eagle
class Eagle : public Bird {
public:
    void eat() override {
        std::cout << "Eagle is eating\n";
    }
    void fly() override {
        std::cout << "Eagle is flying\n";
    }
};

// Concrete Class 3: Pigeon
class Pigeon : public Bird {
public:
    void eat() override {
        std::cout << "Pigeon is eating\n";
    }
    void fly() override {
        std::cout << "Pigeon is flying\n";
    }
};

#endif // BIRD_H
```

### File 2: `main.cpp` (Client Code)

```cpp
#include <iostream>
#include "bird.h"
using namespace std;

// Interface same hai! Chahe Sparrow aaye, Eagle ya Pigeon,
// is function mein koi change karne ki zaroorat nahi hai.
void birdDoesSomething(Bird *&bird) {
    bird->eat();
    bird->fly();
}

int main() {
    // Bird *bird = new Sparrow();
    // Bird *bird = new Eagle();
    Bird *bird = new Pigeon();

    birdDoesSomething(bird);

    delete bird; // Memory cleanup
    return 0;
}
```

**✅ Output:**

```text
Pigeon is eating
Pigeon is flying
```

---

## 7. Abstraction vs Encapsulation

| Feature | Abstraction | Encapsulation |
| :--- | :--- | :--- |
| **Definition** | Implementation details hide karke sirf essential **Interface** dikhana. | Data aur methods ko ek single unit (Class) mein **bundle** karna aur access control karna. |
| **Focus** | **Design Level** (*What* an object does). | **Implementation Level** (*How* data is protected/hidden). |
| **Achieved Using** | Abstract classes, Pure virtual functions, Interfaces, Header files. | Classes, Access specifiers (`private`, `protected`, `public`), Getters/Setters. |
| **Goal** | Complexity kam karna & decoupling badhana. | Data security & integrity maintain karna. |

---

## 8. Top Interview & OA Questions

### Q1. Kya Abstract Class ka object ban sakta hai?

**Answer:** **Nahi.** Abstract class ko instantiate nahi kar sakte (`Bird b;` → Compile Error). Lekin uska **pointer** (`Bird *b;`) ya **reference** (`Bird &b`) bana sakte hain taaki Runtime Polymorphism achieve kar sakein.

### Q2. Kya Abstract Class mein Constructor ho sakta hai?

**Answer:** **Haan!** Bhale hi abstract class ka direct object nahi banta, par jab uski Derived (child) class ka object banta hai, tab Base (abstract) class ka constructor call hota hai uske member variables ko initialize karne ke liye.

### Q3. Kya hoga agar Derived class, Base class ke Pure Virtual Function ko implement na kare?

**Answer:** Koi error nahi aayega jab tak aap Derived class ka object nahi banate. Derived class bhi automatically **Abstract Class** ban jayegi, aur uska object banate hi **Compilation Error** aayega.

### Q4. Header Guard (`#if !defined(BIRD_H)` / `#define BIRD_H` / `#endif`) kyun lagate hain?

**Answer:** Taaki agar `bird.h` file kisi project mein galti se 2 baar `#include` ho jaye, toh **redefinition compilation error** na aaye.

### Q5. Kya C++ mein `interface` keyword hota hai?

**Answer:** **Nahi.** Java/C# ki tarah C++ mein alag se `interface` keyword nahi hota. C++ mein **sirf pure virtual functions** wali **Abstract Class** ko hi Interface maana jata hai.

---

## 9. Practice Assignments

1. **Extend `bird.h`:** Ek nayi class `Penguin` add karo jo `Bird` ko inherit kare (`eat()` aur `fly()` implement karo) aur `main.cpp` mein bina `birdDoesSomething()` ko change kiye test karo.
2. **Payment Gateway Design (LLD Mini-Task):**
   * Ek Abstract Class `Payment` banao jisme pure virtual function `virtual void pay(double amount) = 0;` ho.
   * Isse `UPIPayment`, `CreditCardPayment`, aur `NetBankingPayment` classes derive karo.
   * Ek `checkout(Payment *p, double amount)` function banao jo kisi bhi payment method ko runtime par handle kare.
