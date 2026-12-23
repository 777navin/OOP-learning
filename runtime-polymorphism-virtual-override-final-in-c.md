# 🚀 Object-Oriented Programming (OOPs) in C++: Runtime Polymorphism, `virtual`, `override` & `final`

> **Course Context:** Love Babbar DSA / OOPs Series\
> **Target:** Deep Understanding & Interview Preparation (Sasken, Embedded C++ & Product Companies)\
> **Language:** Simple Hinglish + Clear C++ Code

---

## 📌 Table of Contents

1. [Runtime Polymorphism Kya Hota Hai?](#1-runtime-polymorphism-kya-hota-hai)
2. [Early Binding vs Late Binding](#2-early-binding-vs-late-binding)
3. [Function Overriding & `virtual` Keyword](#3-function-overriding--virtual-keyword)
   * [Case 1: Without `virtual` Keyword](#case-1-without-virtual-keyword)
   * [Case 2: With `virtual` Keyword](#case-2-with-virtual-keyword)
   * [Case 3: `override` Without `virtual`](#case-3-override-without-virtual)
4. [`override` Keyword: Zaroori Hai Ya Optional?](#4-override-keyword-zaroori-hai-ya-optional)
   * [Without `override` Keyword](#without-override-keyword)
   * [Typo Bug Catcher (`drwa()` vs `draw()`)](#typo-bug-catcher-drwa-vs-draw)
   * [Summary Table: `virtual` vs `override`](#summary-table-virtual-vs-override)
5. [Upcasting & Downcasting (`dynamic_cast`)](#5-upcasting--downcasting-dynamic_cast)
   * [Valid vs Invalid Pointer Conversions](#valid-vs-invalid-pointer-conversions)
   * [Complete Code: `Shape`, `Circle`, `Rectangle`, `Triangle`](#complete-code-shape-circle-rectangle-triangle)
6. [`final` Keyword in C++](#6-final-keyword-in-c)
   * [Use 1: Prevent Class Inheritance](#use-1-prevent-class-inheritance)
   * [Use 2: Prevent Function Overriding](#use-2-prevent-function-overriding)
   * [Interview Trick with `final`](#interview-trick-with-final)
   * [Difference Between `virtual`, `override`, and `final`](#difference-between-virtual-override-and-final)
7. [Behind the Scenes (Interview Deep Dive): V-Table & V-Ptr](#7-behind-the-scenes-interview-deep-dive-v-table--v-ptr)
8. [Top Interview Questions (Sasken & Other Companies)](#8-top-interview-questions-sasken--other-companies)

---

## 1. Runtime Polymorphism Kya Hota Hai?

**Runtime Polymorphism** (jise **Dynamic Polymorphism** ya **Late Binding** bhi kehte hain) ka matlab hai ki **program run hone ke time (runtime)** ye decide hota hai ki kaunsa function execute hoga.

Iske 5 main pillars hain:

1. **Function Overriding:** Parent aur Child class mein same function name, same parameters, aur same return type hona. Child class apna khud ka implementation deti hai.
2. **Early vs Late Binding:** Compile time par bind hona (Early) vs Run time par bind hona (Late).
3. **`virtual` Keyword:** Runtime polymorphism enable karne ke liye parent class ke function ke aage `virtual` lagate hain.
4. **`override` Keyword:** Compiler se check karwane ke liye ki hum sahi function override kar rahe hain (safety ke liye).
5. **Upcasting / Downcasting:** Parent pointer mein Child object ka address store karna (**Upcasting**).

---

## 2. Early Binding vs Late Binding

| Feature | Early Binding (Compile-Time) | Late Binding (Runtime) |
| :--- | :--- | :--- |
| **Kab resolve hota hai?** | Compile time par | Runtime (execution) ke time par |
| **Kis par depend karta hai?** | Pointer/Reference ke **declared type** par (Left side) | **Actual object** par jo memory mein bana hai (Right side) |
| **Keyword** | Bina `virtual` ke | `virtual` keyword ke sath |
| **Speed** | Fast (direct function call) | Thoda slow (V-Table lookup hota hai) |

> 🔥 **Golden Rule (Yaad Rakhna):**
>
> * **Without `virtual`:** Left side mein jo type likha hai (`Shape*`), uska function chalega.
> * **With `virtual`:** Right side mein jo **actual object** store hai (`new Circle()`), uska function chalega.

---

## 3. Function Overriding & `virtual` Keyword

### Case 1: Without `virtual` Keyword

Agar parent class mein `virtual` keyword nahi lagaya, toh runtime polymorphism **nahi hoga**. Lekin child class ka object banakar uska function directly call kar sakte ho.

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    void draw() {
        cout << "Shape Drawing" << endl;
    }
};

class Circle : public Shape {
public:
    void draw() {
        cout << "Circle Drawing" << endl;
    }
};

int main() {
    Circle c;
    c.draw();          // Direct call: c ka type Circle hai

    Shape *s = &c;     // Upcasting
    s->draw();         // Pointer ka type Shape* hai, draw() virtual nahi hai

    return 0;
}
```

**✅ Output:**

```text
Circle Drawing
Shape Drawing
```

**🧠 Why?**

* First call `c.draw();` -> `c` ka type `Circle` hai, isliye `Circle::draw()` chalega.
* Second call `s->draw();` -> `s` ka type `Shape*` hai aur `draw()` virtual nahi hai. Compiler ne compile time par hi `Shape::draw()` bind kar diya!

---

### Case 2: With `virtual` Keyword

Bas parent class mein `virtual` laga do:

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    virtual void draw() { // 👈 virtual laga diya
        cout << "Shape Drawing" << endl;
    }
};

class Circle : public Shape {
public:
    void draw() {
        cout << "Circle Drawing" << endl;
    }
};

int main() {
    Circle c;
    c.draw();

    Shape *s = &c; // Upcasting
    s->draw();     // Ab actual object (Circle) ka function chalega!

    return 0;
}
```

**✅ Output:**

```text
Circle Drawing
Circle Drawing
```

---

### Case 3: `override` Without `virtual`

```cpp
class Shape {
public:
    void draw() {} // virtual nahi hai!
};

class Circle : public Shape {
public:
    void draw() override {} // ❌ COMPILATION ERROR!
};
```

**❌ Compilation Error!**\
**Reason:** `override` keyword lagane ke liye parent class mein matching **`virtual`** function hona zaroori hai.

---

## 4. `override` Keyword: Zaroori Hai Ya Optional?

### Without `override` Keyword

Agar `override` keyword nahi lagaya, tab bhi code perfectly work karega! Bas parent class mein `virtual` hona chahiye.

```cpp
class Shape {
public:
    virtual void draw() {
        cout << "Shape Drawing" << endl;
    }
};

class Circle : public Shape {
public:
    void draw() { // override nahi likha, phir bhi override ho gaya
        cout << "Circle Drawing" << endl;
    }
};
```

**Output (`Shape *s = &c; s->draw();`):** `Circle Drawing`

### Typo Bug Catcher (`drwa()` vs `draw()`)

Toh phir `override` use kyun karte hain? **Compiler se apni mistakes pakadwane ke liye!**

Maan lo galti se spelling galat ho gayi:

```cpp
class Circle : public Shape {
public:
    void drwa() { // ⚠️ Typo! Compiler error nahi dega, naya function bana dega.
        cout << "Circle Drawing";
    }
};
```

Isse `Shape::draw()` override nahi hoga aur bug dhoondhna mushkil ho jayega.

Lekin agar tum likhte ho:

```cpp
void drwa() override { // ❌ Compiler turant ERROR dega!
    cout << "Circle Drawing";
}
```

Kyunki parent class mein `drwa()` naam ka koi `virtual` function nahi hai.

### Summary Table: `virtual` vs `override`

| `virtual` (Parent) | `override` (Child) | Result |
| :---: | :---: | :--- |
| ✅ Yes | ✅ Yes | Runtime Polymorphism + Compiler Safety Check (Best Practice) |
| ✅ Yes | ❌ No | Runtime Polymorphism works (No typo checking) |
| ❌ No | ❌ No | No Runtime Polymorphism (Early Binding) |
| ❌ No | ✅ Yes | **Compilation Error** |

> ✅ **Conclusion:** `override` optional hai (but recommended), par `virtual` runtime polymorphism ke liye **compulsory** hai.

---

## 5. Upcasting & Downcasting (`dynamic_cast`)

* **Upcasting:** Child object ko Parent class ke pointer se access karna. (Safe & Automatic)

  ```cpp
  Shape *s = new Circle(); // ✅ Upcasting
  ```
* **Downcasting:** Parent pointer ko wapas Child pointer mein safely convert karna using `dynamic_cast`.

  ```cpp
  Circle *c = dynamic_cast<Circle*>(s); // ✅ Safe Checked Downcasting (fail hone par nullptr return karta hai)
  ```

### Valid vs Invalid Pointer Conversions

| Code | Valid? | Concept |
| :--- | :---: | :--- |
| `Shape *s = new Shape();` | ✅ | Base object |
| `Shape *s = new Circle();` | ✅ | **Upcasting** |
| `Circle *c = new Circle();` | ✅ | Derived object |
| `Circle *c = new Shape();` | ❌ | **Invalid conversion** (Actual object `Shape` hai, `Circle` nahi) |
| `Circle *c = dynamic_cast<Circle*>(s);` | ✅ | **Checked Downcasting** (Note: `s` ka type polymorphic/virtual hona chahiye) |

---

### Complete Code: `Shape`, `Circle`, `Rectangle`, `Triangle`

Is code mein `virtual` lagane par `Shapedrawing()` function har shape ke liye uska actual `draw()` call karega!

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    virtual void draw() {
        cout << "Generic Drawing..." << endl;
    }
    // Best Practice: Hamesha virtual destructor lagao jab base pointer se delete karo!
    virtual ~Shape() {}
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Circle Drawing..." << endl;
    }
};

class Rectangle : public Shape {
public:
    void draw() override {
        cout << "Rectangle Drawing..." << endl;
    }
};

class Triangle : public Shape {
public:
    void draw() override {
        cout << "Triangle Drawing..." << endl;
    }
};

// Ek hi function sabhi shapes ko handle kar raha hai (Runtime Polymorphism!)
void Shapedrawing(Shape *s) {
    s->draw();
}

int main() {
    // 1. Base class object
    Shape *s1 = new Shape();
    s1->draw(); // Generic Drawing...

    // 2. Upcasting
    Shape *s2 = new Circle();
    s2->draw(); // Circle Drawing...

    // 3. Derived class object
    Circle *c = new Circle();
    c->draw();  // Circle Drawing...

    // 4. Upcasting
    Shape *s3 = new Triangle();
    s3->draw(); // Triangle Drawing...

    // 5. Direct object calls
    Rectangle r;
    Triangle t;
    r.draw();   // Rectangle Drawing...
    t.draw();   // Triangle Drawing...

    // 6. Base pointer function calls
    Shapedrawing(&r); // Rectangle Drawing...
    Shapedrawing(&t); // Triangle Drawing...

    // Memory cleanup
    delete s1;
    delete s2;
    delete c;
    delete s3;

    return 0;
}
```

---

## 6. `final` Keyword in C++

`final` keyword ka matlab hai **aage inheritance ya function overriding ko STOP karna (lock kar dena)**.

C++ mein `final` ke **2 main uses** hain:

### Use 1: Prevent Class Inheritance

Jab hum kisi class ko `final` bana dete hain, toh koi doosri class usse inherit nahi kar sakti.

```cpp
#include <iostream>
using namespace std;

class Shape final {
public:
    void draw() {
        cout << "Shape Drawing" << endl;
    }
};

class Circle : public Shape { // ❌ COMPILATION ERROR: cannot derive from 'final' base 'Shape'
public:
    void draw() {
        cout << "Circle Drawing" << endl;
    }
};
```

### Use 2: Prevent Function Overriding

Agar parent class mein `virtual void draw() final` likh dein, toh Child class `Shape` ko **inherit toh kar sakti hai**, lekin `draw()` ko **override nahi kar sakti**.

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    virtual void draw() final {
        cout << "Shape Drawing" << endl;
    }
};

class Circle : public Shape {
public:
    void draw() { // ❌ COMPILATION ERROR: overriding final function
        cout << "Circle Drawing" << endl;
    }
};
```

### Interview Trick with `final`

```cpp
class Shape {
public:
    virtual void draw() final {
        cout << "Shape Drawing";
    }
};

class Circle : public Shape {
    // draw() ko override nahi kiya
};

int main() {
    Circle c;
    c.draw(); // Kya ye chalega?
}
```

**✅ Output:** `Shape Drawing`\
**Reason:** `final` function ko **inherit karna aur call karna allowed hai**, bas usko child class mein **override nahi** kar sakte.

### Difference Between `virtual`, `override`, and `final`

| Keyword | Purpose |
| :--- | :--- |
| **`virtual`** | Runtime polymorphism enable karta hai |
| **`override`** | Compiler check karta hai ki overriding sahi hui hai ya nahi |
| **`final` (on class)** | Class ki inheritance ko rokta hai |
| **`final` (on function)** | Function ki further overriding ko rokta hai |

---

## 7. Behind the Scenes (Interview Deep Dive): V-Table & V-Ptr

**Sasken aur Core C++ interviews mein ye zaroor puchte hain: *"`virtual` function internally kaise kaam karta hai?"***

1. **V-Table (Virtual Table):**
   * Har uss class ke liye jisme kam se kam ek `virtual` function hai, compiler ek static **function pointers ki table** banata hai, jise **V-Table** kehte hain.
   * Ye per-class hoti hai (har object ke liye alag nahi banti).
2. **V-Ptr (Virtual Pointer):**
   * Jab uss class ka object banta hai, toh compiler chupke se uss object ke andar ek hidden pointer **`vptr`** add kar deta hai.
   * Ye `vptr` uss class ki **V-Table** ko point karta hai.
3. **Size Impact:**
   * Agar kisi empty class mein ek `virtual` function daal do, toh `sizeof(Class)` 1 byte se badhkar pointer size (4 bytes on 32-bit, **8 bytes on 64-bit**) ho jayega — **`vptr` ki wajah se!**

---

## 8. Top Interview Questions (Sasken & Other Companies)

### Q1. Kya `virtual` destructor zaroori hota hai? Kyun?

**Answer:** **Haan!** Jab hum Base class pointer se Derived class ka object delete karte hain (`Shape *s = new Circle(); delete s;`), aur agar Base class ka destructor `virtual` nahi hai, toh sirf `Shape` ka destructor chalega, `Circle` ka nahi. Isse **Memory Leak** ho sakta hai.

### Q2. Kya Constructor ko `virtual` bana sakte hain?

**Answer:** **Nahi.** Kyunki jab constructor chalta hai, tab object puri tarah bana hi nahi hota aur **`vptr` initialize nahi hua hota**.

### Q3. Kya `static` function `virtual` ho sakta hai?

**Answer:** **Nahi.** `static` function class se belong karta hai, object se nahi. Iske paas `this` pointer nahi hota, isliye `vptr` access nahi kar sakta.

### Q4. Pure Virtual Function & Abstract Class kya hoti hai?

**Answer:**

```cpp
class Shape {
public:
    virtual void draw() = 0; // Pure Virtual Function
};
```

* Jisme kam se kam ek pure virtual function ho, use **Abstract Class** kehte hain.
* Iska direct object nahi bana sakte (`Shape s;` ❌ Error), sirf pointer/reference (`Shape *s;`) bana sakte hain.