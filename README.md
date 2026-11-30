<div align="center">

# ⚙️ C++ Language Course — NED University (2nd Semester)

### Object-Oriented Programming, STL, Labs & Cryptography Project

![C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Programs](https://img.shields.io/badge/Programs-196%20C%2B%2B%20Files-blue?style=for-the-badge)
![Labs](https://img.shields.io/badge/Weekly%20Labs-10%20Labs-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

*A complete record of my second-semester C++ and Object-Oriented Programming coursework at [NED University of Engineering and Technology](https://www.neduet.edu.pk/), featuring 10 weekly labs, 144 modular practice programs (Basics, OOP, File Handling, STL, Patterns), and a multi-algorithm Cryptography OOP Project.*

[Overview](#-overview) •
[Featured Project](#-featured-oop-project) •
[Curriculum](#-practice-code--labs) •
[Repository Structure](#-repository-structure) •
[Getting Started](#-getting-started)

</div>

---

## 📖 Overview

This repository documents my journey in **C++ and Object-Oriented Programming (OOP)** completed during my second semester at **NED University of Engineering and Technology**. It spans foundational C++ syntax, modern OOP design principles, generic programming with templates, the Standard Template Library (STL), file streams, and a real-world cryptographic application.

### 🎯 Key Learning Outcomes

- **Core C++ & Memory Management** — References, `const` correctness, `inline`/static functions, `new`/`delete`, and dynamic 1D/2D arrays
- **Object-Oriented Programming** — Classes, constructors/destructors, copy & move semantics (`moveConstructor`, `moveAssignment`), encapsulation, and `this` pointers
- **Inheritance & Polymorphism** — Single, multilevel, multiple, and virtual inheritance, ambiguity resolution, and operator overloading
- **Generic Programming** — Function and class templates (`Template/` and custom containers)
- **Standard Template Library (STL)** — `vector`, `list`, `map`, `unordered_map`, `set`, `stack`, `queue`, `deque`, `string`, `sstream`, and `<algorithm>` utilities
- **File I/O (`fstream`)** — Reading, writing, and combined stream operations for persistent storage
- **Applied System Design** — Modular header/source architecture (`.h` / `.cpp`) and UML class diagramming

---

## 🔐 Featured OOP Project

### [Encryption & Decryption Toolkit (`Projects/OOP Project/`)](./Projects/OOP%20Project)

A modular, object-oriented cryptography suite implementing three major encryption standards using a shared base cipher architecture:

| Component | Files | Description |
| :--- | :--- | :--- |
| 🧩 **Base Interface** | [`Cipher.h`](./Projects/OOP%20Project/Cipher.h) | Abstract/base cipher interface unifying encryption workflows |
| 🔒 **AES Implementation** | [`AES.h`](./Projects/OOP%20Project/AES.h), [`AES_Encryption.cpp`](./Projects/OOP%20Project/AES_Encryption.cpp) | Advanced Encryption Standard implementation |
| 🔑 **DES Implementation** | [`DES.h`](./Projects/OOP%20Project/DES.h), [`DES_Encryption.cpp`](./Projects/OOP%20Project/DES_Encryption.cpp) | Data Encryption Standard implementation |
| 🛡️ **RSA Implementation** | [`RSA.h`](./Projects/OOP%20Project/RSA.h), [`RSA_Encryption.cpp`](./Projects/OOP%20Project/RSA_Encryption.cpp) | Rivest–Shamir–Adleman public-key cryptography |
| 🚀 **Main Driver** | [`cryptography.cpp`](./Projects/OOP%20Project/cryptography.cpp) | Entry point integrating all ciphers |
| 📐 **Design & Docs** | [`UML Class Diagram.jpg`](./Projects/OOP%20Project/UML%20Class%20Diagram.jpg), [`OOP Project.pdf`](./Projects/OOP%20Project/OOP%20Project.pdf) | Full UML architecture diagram and project documentation |

---

## 🧠 Practice Code & Labs

### 📚 Practice Code (`144` C++ Programs)

| Category | Subfolders / Focus | Files | Key Concepts Covered |
| :--- | :--- | :---: | :--- |
| [**OOP**](./Practice%20Code/C%2B%2B/OOP) | Classes, Inheritance, Move Semantics | `46` | Constructors, move semantics, multiple & virtual inheritance, operator overloading, object pointers |
| [**Basics**](./Practice%20Code/C%2B%2B/Basics) | Array, Loop, Math, Others, Pointer, Recursion, String, Template | `48` | Dynamic arrays, subarrays, templates, Tower of Hanoi, Pascal's triangle, input validation, enums/unions |
| [**STL**](./Practice%20Code/C%2B%2B/STL) | Algorithm, Functional, List, Map, Queue, Set, Stack, String, Vector | `35` | STL containers, sorting, set union/intersection, string manipulation, dynamic vectors |
| [**File Handling**](./Practice%20Code/C%2B%2B/File%20Handling) | `ifstream`, `ofstream`, `fstream` | `11` | File reading, writing, and bidirectional file stream operations |
| [**C++ Patterns**](./Practice%20Code/C%2B%2B%20Patterns) | Star & Geometric Patterns | `4` | Rectangles, hollow rectangles, left & upper-left triangle patterns |

### 🧪 Weekly Labs (`Lab 1` – `Lab 10` | `48` C++ Programs)

| Lab | Files | Highlights |
| :--- | :---: | :--- |
| [**Lab 1**](./Labs/Lab%201) | `8` | Matrices, Bank Management System (`bms.cpp`), sphere calculations, temperature conversion |
| [**Lab 2**](./Labs/Lab%202) | `5` | Classes & objects: `bms.cpp`, `employee.cpp`, `student.cpp`, `hittinggame.cpp` |
| [**Lab 3**](./Labs/Lab%203) | `4` | `bookType.cpp`, `complex.cpp`, `epicClash.cpp`, `tollBooth.cpp` |
| [**Lab 4**](./Labs/Lab%204) | `5` | `const` keyword, dynamic arrays, `account.cpp`, `hotel.cpp`, `employee.cpp` |
| [**Lab 5**](./Labs/Lab%205) | `4` | Inheritance & composition: `backery.cpp`, `teacher.cpp`, `weapons.cpp`, `int.cpp` |
| [**Lab 6**](./Labs/Lab%206) | `3` | Polymorphism & operator overloading: `calculator.cpp`, `shape.cpp`, `vector.cpp` |
| [**Lab 7**](./Labs/Lab%207) | `4` | Dynamic 2D arrays, matrix search, `employee.cpp` / `employee2.cpp` |
| [**Lab 8**](./Labs/Lab%208) | `5` | `gameEngine.cpp`, `libraryApplication.cpp`, `account.cpp`, `person.cpp`, `vehicle.cpp` |
| [**Lab 9**](./Labs/Lab%209) | `5` | `carRentalSystem.cpp`, `encryption.cpp`, `decryption.cpp`, `store.cpp`, `arrayMultiplier.cpp` |
| [**Lab 10**](./Labs/Lab%2010) | `5` | Templates & generic structures: `dynamicQueue.cpp`, `myContainer.cpp`, `printShop.cpp`, `calculator.cpp` |

---

## 📁 Repository Structure

```plaintext
CXX-Language-Course/
├── Labs/                            # 10 weekly labs (48 C++ programs)
│   └── Lab 1/  ...  Lab 10/
├── Practice Code/
│   ├── C++/
│   │   ├── Basics/                  # 48 files across 8 core topics
│   │   ├── File Handling/           # 11 files
│   │   ├── OOP/                     # 46 files
│   │   └── STL/                     # 35 files across 9 STL modules
│   └── C++ Patterns/                # 4 pattern programs
├── Projects/
│   └── OOP Project/                 # AES, DES, RSA Cryptography Toolkit + UML & Docs
├── .gitignore
├── LICENSE
└── README.md
```

<details>
<summary><strong>📂 Click to expand the complete directory tree (196 C++ files + headers & docs)</strong></summary>

```plaintext
CXX-Language-Course/
├── Labs/
│   ├── Lab 1/
│   │   ├── bms.cpp
│   │   ├── matrices.cpp
│   │   ├── matrices2.cpp
│   │   ├── new.cpp
│   │   ├── result.cpp
│   │   ├── sphere.cpp
│   │   ├── swap.cpp
│   │   └── tempconvert.cpp
│   ├── Lab 2/
│   │   ├── bms.cpp
│   │   ├── employee.cpp
│   │   ├── hittinggame.cpp
│   │   ├── student.cpp
│   │   └── student2.cpp
│   ├── Lab 3/
│   │   ├── bookType.cpp
│   │   ├── complex.cpp
│   │   ├── epicClash.cpp
│   │   └── tollBooth.cpp
│   ├── Lab 4/
│   │   ├── account.cpp
│   │   ├── constantKeyword.cpp
│   │   ├── dynamicArray.cpp
│   │   ├── employee.cpp
│   │   └── hotel.cpp
│   ├── Lab 5/
│   │   ├── backery.cpp
│   │   ├── int.cpp
│   │   ├── teacher.cpp
│   │   └── weapons.cpp
│   ├── Lab 6/
│   │   ├── calculator.cpp
│   │   ├── shape.cpp
│   │   └── vector.cpp
│   ├── Lab 7/
│   │   ├── dynamic2DArray.cpp
│   │   ├── employee.cpp
│   │   ├── employee2.cpp
│   │   └── searchMatrix.cpp
│   ├── Lab 8/
│   │   ├── account.cpp
│   │   ├── gameEngine.cpp
│   │   ├── libraryApplication.cpp
│   │   ├── person.cpp
│   │   └── vehicle.cpp
│   ├── Lab 9/
│   │   ├── arrayMultiplier.cpp
│   │   ├── carRentalSystem.cpp
│   │   ├── decryption.cpp
│   │   ├── encryption.cpp
│   │   └── store.cpp
│   └── Lab 10/
│       ├── calculator.cpp
│       ├── dynamicQueue.cpp
│       ├── myContainer.cpp
│       ├── printShop.cpp
│       └── swap.cpp
├── Practice Code/
│   ├── C++/
│   │   ├── Basics/
│   │   │   ├── Array/ (10 files)
│   │   │   ├── Loop/ (5 files)
│   │   │   ├── Math/ (9 files)
│   │   │   ├── Others/ (14 files)
│   │   │   ├── Pointer/ (1 file)
│   │   │   ├── Recursion/ (1 file)
│   │   │   ├── String/ (3 files)
│   │   │   └── Template/ (5 files)
│   │   ├── File Handling/ (11 files)
│   │   ├── OOP/ (46 files)
│   │   └── STL/
│   │       ├── Algorithm/ (5 files)
│   │       ├── Functional/ (1 file)
│   │       ├── List/ (2 files)
│   │       ├── Map/ (3 files)
│   │       ├── Queue/ (2 files)
│   │       ├── Set/ (1 file)
│   │       ├── Stack/ (1 file)
│   │       ├── String/ (6 files)
│   │       └── Vector/ (14 files)
│   └── C++ Patterns/
│       ├── hollowrectangle.cpp
│       ├── lefttriangle.cpp
│       ├── rectangle.cpp
│       └── upperlefttriangle.cpp
├── Projects/
│   └── OOP Project/
│       ├── AES.h
│       ├── AES_Encryption.cpp
│       ├── Cipher.h
│       ├── DES.h
│       ├── DES_Encryption.cpp
│       ├── RSA.h
│       ├── RSA_Encryption.cpp
│       ├── cryptography.cpp
│       ├── UML Class Diagram.jpg
│       ├── Assignment1.docx
│       ├── Assignment1 pdf version.pdf
│       ├── OOP COURSE PROJECT.docx
│       ├── OOP Project.pdf
│       ├── OOP Project Schedule.pdf
│       └── Viva Schedule.pdf
├── .gitignore
├── LICENSE
└── README.md
```

</details>

---

## 🚀 Getting Started

### Prerequisites

- A standard C++ compiler such as **G++** (`g++`, C++17 or newer recommended), **Clang++**, or **MinGW** installed and added to your system `PATH`.

### Compile & Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/RazaJavaid2004/CXX-Language-Course.git
   ```

2. **Navigate into the repository**
   ```bash
   cd CXX-Language-Course
   ```

3. **Compile and run any standalone program**
   ```bash
   # Example: Run an OOP or STL practice script
   g++ -std=c++17 "Practice Code/C++/OOP/virtualInheritance.cpp" -o virtualInheritance
   ./virtualInheritance
   ```

4. **Compile and run the Cryptography OOP Project**
   ```bash
   cd "Projects/OOP Project"
   g++ -std=c++17 cryptography.cpp AES_Encryption.cpp DES_Encryption.cpp RSA_Encryption.cpp -o cryptography
   ./cryptography
   ```

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository and submit a Pull Request for:
- ⚡ Code optimizations or modern C++ improvements
- 📝 Additional edge-case handling or inline documentation
- 🐛 Bug fixes or README enhancements

---

## 📜 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

<div align="center">

Developed and maintained by [**Muhammad Raza**](https://github.com/RazaJavaid2004)  
*NED University of Engineering and Technology — Second Semester*

</div>
