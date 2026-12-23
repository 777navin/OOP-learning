# 🚀 C++ & OS Fundamentals: Memory Layout of a Program (RAM)

> **Course Context:** Love Babbar DSA / OOPs Series\
> **Target:** Deep Understanding, OS/Core C++ Interviews (Sasken, Embedded, Product Companies) & OA\
> **Language:** Simple Hinglish + Clear C++ Code & Diagrams

---

## 📌 Table of Contents

1. [Program Execution Flow: Code se RAM tak ka Safar](#1-program-execution-flow-code-se-ram-tak-ka-safar)
2. [Memory Layout Diagram (High Address to Low Address)](#2-memory-layout-diagram-high-address-to-low-address)
3. [Har Memory Segment ka Detailed Breakdown](#3-har-memory-segment-ka-detailed-breakdown)
   * [1. Command-Line Arguments & Environment Variables](#1-command-line-arguments--environment-variables)
   * [2. Stack Segment](#2-stack-segment)
   * [3. Heap Segment](#3-heap-segment)
   * [4. BSS Segment (Uninitialized Data)](#4-bss-segment-uninitialized-data)
   * [5. Initialized Data Segment](#5-initialized-data-segment)
   * [6. Text Segment (Code Segment)](#6-text-segment-code-segment)
4. [Code Example: Kaunsa Variable Kahan Store Hota Hai?](#4-code-example-kaunsa-variable-kahan-store-hota-hai)
5. [Stack vs Heap (Comparison Table)](#5-stack-vs-heap-comparison-table)
6. [Top Interview Questions (Must Prepare)](#6-top-interview-questions-must-prepare)

---

## 1. Program Execution Flow: Code se RAM tak ka Safar

Jab aap ek C++ file likhte ho aur run karte ho, toh peeche ye steps hote hain:

```text
hello.cpp  ──(Compile)──►  Assembly Code (ASM)  ──(Assemble & Link)──►  Executable (a.out / .exe)
                                                                                 │
                                                                    OS calls exec() system call
                                                                                 │
                                                                                 ▼
                                                                      Loaded into RAM (Process)
```

1. **`hello.cpp`:** Ye aapka source code hai (Hard Disk par).
2. **Compilation & Linking:** Compiler isko pehle Assembly (`.s`), phir Machine Code / Object file, aur finally Executable (`a.out` on Linux/Mac ya `.exe` on Windows) mein convert karta hai.
3. **`exec()` System Call (OS / Kernel):** Jab aap `./a.out` run karte ho, toh OS ka **Kernel** `exec()` ke through us executable ko **RAM (Main Memory)** mein load karta hai.
4. **Process Creation:** RAM mein load hone ke baad wahi program ek **Process** ban jata hai aur use ek structured **Memory Layout** milta hai.

---

## 2. Memory Layout Diagram (High Address to Low Address)

```text
High Address (e.g., 256 KB / Max Virtual Address)
┌───────────────────────────────────────────┐
│  Command-Line Arguments (argc, argv) &    │
│  Environment Variables                    │
├───────────────────────────────────────────┤
│                  STACK                    │
│   (Local vars, Function calls, params)    │
│                    │                      │
│                    ▼  (Grows Downwards)   │
│                                           │
│               (Free Space)                │
│                                           │
│                    ▲  (Grows Upwards)     │
│                    │                      │
│                  HEAP                     │
│      (Dynamic memory: new, malloc)        │
├───────────────────────────────────────────┤
│         BSS (Uninitialized Data)          │ ◄── OS initializes all to 0
│   (Uninitialized global & static vars)    │
├───────────────────────────────────────────┤
│            Initialized Data               │ ◄── Read from program file
│    (Initialized global & static vars)     │     (a.out) by exec()
├───────────────────────────────────────────┤
│          Text (Code Segment)              │ ◄── Read-only executable
│      (Machine instructions / ASM)         │     instructions (a.out)
└───────────────────────────────────────────┘
Low Address (0)
```

---

## 3. Har Memory Segment ka Detailed Breakdown

### 1. Command-Line Arguments & Environment Variables

* **Kahan hota hai?** Sabse upar (**High Address**).
* **Kya store hota hai?** `int main(int argc, char* argv[])` mein pass kiye gaye arguments aur OS environment variables (jaise `PATH`).

### 2. Stack Segment

* **Direction:** High Address se Low Address ki taraf grow karta hai (**Downwards**).
* **Kya store hota hai?**
  * Local variables
  * Function parameters
  * Function call frames (Activation Records) aur return addresses
* **Memory Management:** Automatic (LIFO - Last In, First Out). Function return hote hi uska stack frame automatically destroy ho jata hai.
* **Risk:** Agar recursion infinite ho jaye ya bahut bade local arrays bana do, toh **Stack Overflow** error aa jata hai.

### 3. Heap Segment

* **Direction:** Low Address se High Address ki taraf grow karta hai (**Upwards**), Stack ke opposite.
* **Kya store hota hai?** Dynamically allocated memory jo runtime par **`new` / `malloc()` / `calloc()`** se maangi jati hai.
* **Memory Management:** Programmer ko khud **`delete` / `free()`** karke memory wapas karni padti hai.
* **Risk:**
  * Agar `delete` karna bhool jao → **Memory Leak**.
  * Agar Heap full ho jaye → `std::bad_alloc` / `nullptr`.

### 4. BSS Segment (Block Started by Symbol)

* **Full Form:** **Block Started by Symbol** (ya Uninitialized Data Segment).
* **Kya store hota hai?** Wo saare **Global** aur **`static`** variables jo programmer ne **initialize nahi** kiye hain (e.g., `int x;`, `static int y;`).
* **Super Important Point:** Program start hone se pehle **OS (Kernel) is pure segment ko `0` se initialize kar deta hai!**
* **Disk Space Saving:** Ye executable file (`a.out`) mein actual jagah nahi leta — file mein sirf iska size likha hota hai.

### 5. Initialized Data Segment

* **Kya store hota hai?** Wo saare **Global** aur **`static`** variables jo programmer ne **explicitly initialize** kiye hain (e.g., `int x = 10;`, `static int y = 5;`).
* **Note:** Isme **Read-Write** area bhi hota hai aur **Read-Only** area bhi (jaise string literals `"hello"` ya `const` globals).
* Ye executable file (`a.out`) se `exec()` ke through directly RAM mein read hota hai.

### 6. Text Segment (Code Segment)

* **Kahan hota hai?** Sabse neeche (**Low Address**).
* **Kya store hota hai?** Compiled **Machine Instructions (Assembly / Binary code)** jo CPU execute karta hai.
* **Read-Only:** Is segment ko **Read-Only** rakha jata hai taaki koi program galti se ya jaan-bujh kar apna khud ka code modify na kar sake.
* **Sharable:** Agar ek hi program (e.g., Chrome ya Terminal) ki 2 instances open hain, toh OS same Text Segment dono processes ke beech **share** kar sakta hai RAM bachane ke liye.

---

## 4. Code Example: Kaunsa Variable Kahan Store Hota Hai?

```cpp
#include <iostream>
using namespace std;

int global_init = 10;      // ──► Initialized Data Segment
int global_uninit;         // ──► BSS Segment (OS sets it to 0)
const int global_const = 5;// ──► Read-Only Data / Text Segment

void fun() {
    static int s_init = 20;   // ──► Initialized Data Segment
    static int s_uninit;      // ──► BSS Segment (OS sets it to 0)
    int local_var = 30;       // ──► Stack Segment (fun() ke stack frame mein)

    cout << "s_uninit = " << s_uninit << endl; // Output: 0
}

int main() {
    int a = 5;                // ──► Stack Segment
    int *p = new int(100);    // 'p' pointer ──► Stack Segment
                              // '100' value ──► Heap Segment

    fun();

    delete p;                 // Heap memory freed!
    return 0;
}
```

> **Note:** Saara compiled code (`main()`, `fun()` ki machine instructions) **Text (Code) Segment** mein store hota hai.

---

## 5. Stack vs Heap (Comparison Table)

| Feature | Stack | Heap |
| :--- | :--- | :--- |
| **Growth Direction** | Downwards (High → Low) | Upwards (Low → High) |
| **Allocation** | Automatic (Compile-time size) | Manual (`new` / `malloc` at Runtime) |
| **Deallocation** | Automatic (scope khatam hote hi) | Manual (`delete` / `free`) |
| **Speed** | Bahut Fast | Stack se thoda Slow |
| **Size** | Limited (usually few MBs) | Bahut bada (RAM / Virtual Memory tak) |
| **Common Errors** | Stack Overflow | Memory Leak, Dangling Pointer, Fragmentation |

---

## 6. Top Interview Questions (Must Prepare)

### Q1. BSS aur Initialized Data segment mein kya difference hai?

**Answer:** Dono mein **global aur static** variables store hote hain.

* **Initialized Data** mein wo variables jinko programmer ne koi non-zero value di hai (`int x = 10;`). Ye `a.out` file mein space lete hain.
* **BSS** mein uninitialized (ya `0` initialized) variables (`int x;`). Ye `a.out` file mein space nahi lete; program load hote waqt OS inhe `0` se fill kar deta hai.

### Q2. `Stack` aur `Heap` ek doosre ki taraf kyun grow karte hain?

**Answer:** Taaki unke beech ka **free space efficiently share** ho sake. Agar koi program zyada Heap use kare aur kam Stack, toh bhi space waste nahi hota — dono tab tak grow kar sakte hain jab tak wo beech mein takra na jayein (Out of Memory).

### Q3. `static` local variable function khatam hone ke baad bhi destroy kyun nahi hota?

**Answer:** Kyunki `static` local variable **Stack** par nahi, balki **Data/BSS Segment** mein store hota hai. Isliye uski lifetime poore program ki hoti hai, bas uska *scope* us function tak limited rehta hai.

### Q4. Agar main `int *p = new int(10);` likhun, toh kya cheez kahan store hoti hai?

**Answer:** Pointer variable `p` (jo address hold karta hai) **Stack** par store hota hai, aur actual integer `10` (jise `new` ne banaya hai) **Heap** par store hota hai.
