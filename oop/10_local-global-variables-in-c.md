# 🚀 C++ Fundamentals & OOPs Prep: Local vs Global Variables & Scope Resolution (`::`)

> **Course Context:** Love Babbar DSA / OOPs Series\
> **Target:** Deep Understanding, OA (Online Assessment) Output Tracing & Technical Interviews\
> **Language:** Simple Hinglish + Clear C++ Code

---

## 📌 Table of Contents

1. [Global Variables Kya Hote Hain?](#1-global-variables-kya-hote-hain)
2. [Local Variables Kya Hote Hain?](#2-local-variables-kya-hote-hain)
3. [Local vs Global Variables (Comparison Table)](#3-local-vs-global-variables-comparison-table)
4. [Scope Resolution Operator (`::`) & Variable Shadowing](#4-scope-resolution-operator--variable-shadowing)
5. [Complete Code Walkthrough & Dry Run](#5-complete-code-walkthrough--dry-run)
6. [Top Interview & OA Trick Questions](#6-top-interview--oa-trick-questions)

---

## 1. Global Variables Kya Hote Hain?

1. **Written outside a function:** Ye sabhi functions (`main()`, `fun()`, etc.) ke bahar declare kiye jaate hain.
2. **Accessible to all functions (`same copy`):** Poore program mein koi bhi function is variable ko access aur modify kar sakta hai. Iski sirf **ek hi copy** memory (Data Segment) mein banti hai — agar ek function iski value change karega, toh doosre functions ko bhi updated value milegi.
3. **Default Value:** Agar initialize na karo, toh global variable automatically **`0`** se initialize hota hai.
4. **Lifetime:** Jab tak program chalta hai, tab tak memory mein rehta hai.

---

## 2. Local Variables Kya Hote Hain?

1. **Written inside a function (or block `{ }`):** Ye kisi function, loop, ya `{ }` block ke andar declare kiye jaate hain.
2. **Accessible inside that scope only:** Inhe sirf ussi function ya `{ }` block ke andar access kar sakte hain jahan ye banaye gaye hain.
3. **Scoped:** Jaise hi `{ }` block khatam hota hai, local variable memory (Stack) se destroy ho jata hai.
4. **Default Value:** Agar initialize na karo, toh isme **garbage value** hoti hai.

---

## 3. Local vs Global Variables (Comparison Table)

| Feature | Global Variable | Local Variable |
| :--- | :--- | :--- |
| **Kahan declare hota hai?** | Functions ke bahar | Function ya `{ }` block ke andar |
| **Scope (Kahan access hoga?)** | Poore program mein (All functions) | Sirf uss function / block ke andar |
| **Memory Copy** | Sabke liye **same single copy** | Har function call / block ki apni alag copy |
| **Memory Area** | Data / BSS Segment | Stack Memory |
| **Default Value** | `0` | Garbage value |
| **Lifetime** | Start se End of program tak | Sirf block `{ }` execution tak |

---

## 4. Scope Resolution Operator (`::`) & Variable Shadowing

* **Variable Shadowing:** Jab kisi local scope mein same naam ka variable ho jo global scope mein bhi hai (e.g., dono ka naam `x`), toh local variable, global variable ko **hide (shadow)** kar deta hai.
  * Normal `x` likhne par hamesha **nearest (most local)** variable access hota hai.
* **Scope Resolution Operator (`::`):** Agar local scope ke andar rehkar **global variable** ko access ya modify karna ho, toh **`::x`** likhte hain.

---

## 5. Complete Code Walkthrough & Dry Run

Ye wahi code hai jo aapke screenshot (`4. Global vs Local variables.cpp`) mein hai:

```cpp
#include <iostream>
using namespace std;

int x = 2; // GLOBAL VARIABLE (ek hi copy poore program ke liye)

void fun() {
    int x = 60;         // Local to fun()
    cout << x << endl;  // Nearest local x -> 60
    ::x = 40;           // Global x ko 40 kar diya!
    cout << ::x << endl; // Global x -> 40
}

int main() {
    ::x = 4;      // Global x ab 2 se 4 ho gaya
    int x = 20;   // Local to main()

    // cout << x << endl;    // Print karta: 20
    // cout << ::x << endl;  // Print karta: 4 (accessing Global with ::)

    { // Block 1 start
        int x = 50; // Local to Block 1

        { // Block 2 start (Nested Block)
            int x = 44;         // Local to Block 2
            cout << x << endl;  // Output 1: 44 (nearest scope)
        } // Block 2 end (x = 44 destroyed)

        cout << x << endl;   // Output 2: 50 (Block 1 ka x)
        cout << ::x << endl; // Output 3: 4  (Global x)
    } // Block 1 end (x = 50 destroyed)

    // fun(); // Agar ise uncomment karo toh print karega: 60, phir 40
    return 0;
}
```

### ✅ Exact Output (Current Code):

```text
44
50
4
```

### ✅ Output Agar `fun();` Uncomment Kar Dein:

```text
44
50
4
60
40
```

### 🧠 Step-by-Step Trace:

1. Start mein global `x = 2`.
2. `main()` mein `::x = 4;` se global `x` update hokar **`4`** ho gaya.
3. `int x = 20;` `main()` ka local variable bana (isne global `x` ko shadow kiya, par change nahi kiya).
4. Block 1 mein `int x = 50;` bana.
5. Block 2 mein `int x = 44;` bana aur `cout << x` ne **`44`** print kiya.
6. Block 2 khatam hote hi `44` destroy ho gaya. Ab nearest `x` Block 1 wala hai, isliye `cout << x` ne **`50`** print kiya.
7. `cout << ::x` ne seedha global variable access kiya aur **`4`** print kiya.

---

## 6. Top Interview & OA Trick Questions

### Q1. Kya `::x` se bahar wale local block (parent block) ka variable access ho sakta hai?

**Answer:** **Nahi.** `::x` sirf **Global (namespace) scope** ke variable ko access karta hai. In Block 2 above, aap `main()` ke `x = 20` ya Block 1 ke `x = 50` ko `::x` se access **nahi** kar sakte.

### Q2. Agar ek function global variable ko bina `::` ke modify kare (jab koi local variable na ho), toh kya change poore program mein dikhega?

**Answer:** **Haan!** Kyunki global variable ki sirf ek hi copy hoti hai.

### Q3. Best Practice: Global variables kam kyun use karne chahiye?

**Answer:**

1. **Unpredictable Bugs:** Koi bhi function value change kar sakta hai, debug karna mushkil hota hai.
2. **Thread Safety Issues:** Multi-threading mein race conditions aati hain.
3. **Breaks Encapsulation:** OOPs mein data ko classes ke andar `private` rakhna better hai.
