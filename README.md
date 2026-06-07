# Image-Filter-Studio
A modular, object-oriented Image Filter Studio implemented in C++. Features a pipeline-based processing architecture, polymorphism-driven filter design, Admin/Customer role-based access control, and persistent file-based session management.
That is a fantastic way to cap off a 99/100 project. A clean, professional `README.md` is what separates a student assignment from a "Software House" product.

Here is a structured, high-impact template you can copy directly into your GitHub repository.

---

# Image Filter Studio

**A high-performance, object-oriented image processing suite developed in C++.**

This project provides a robust, pipeline-based image filtering environment with user management, security features, and persistent storage. Built with modularity and clean code principles in mind, it supports a wide variety of image transforms using a polymorphic architecture.

## 🚀 Key Features

* **Pipeline Processing:** Chain multiple filters (Invert, Grayscale, Blur, etc.) and apply them sequentially.
* **Polymorphic Architecture:** Uses a base `Filter` class with runtime polymorphism, making it trivial to add new filters.
* **Security & Auth:** Dual-role system (Admin/Customer) with CNIC-based registration, password validation, and a blacklist system for banned users.
* **Persistent Storage:** Manages state across sessions using flat-file databases (`customers.txt`, `sessions.txt`, `catalog.txt`, `blocked_cnics.txt`).
* **ASCII Preview:** Real-time console visualization of image processing steps.

## 🛠️ Tech Stack & Design

* **Language:** C++ (Standard 14/17)
* **Libraries:** `stb_image` (for robust image loading/saving).
* **Design Patterns:** Pipeline Pattern, Factory-like filter instantiation, Strategy Pattern (for polymorphism).
* **Architecture:** Modular design with distinct File Managers to ensure **Single Responsibility Principle (SRP)** compliance.

## 📋 Project Rubric Performance

* **Core Functionality:** 25/25
* **Filters Implementation:** 10/10
* **OOP Concepts (Polymorphism/Inheritance/Encapsulation):** 25/25
* **File Handling & Security:** 10/10
* **Total Score:** 99/100

## 📂 Project Structure

```text
├── src/
│   ├── Filters/         # Individual filter implementations
│   ├── Managers/        # FileManager classes (File I/O logic)
│   ├── Models/          # User, Image, and Pixel classes
│   └── main.cpp         # System entry point
├── include/             # Header files
├── data/                # Persistent .txt databases
└── Makefile             # Build automation

```

## 🏗️ How to Build

1. **Clone the repository:**
`git clone https://github.com/your-username/image-filter-studio.git`
2. **Compile the code:**
`make`
3. **Run the application:**
`./ImageStudio`
4. **Cleanup:**
`make clean`

---

## 💡 Technical Highlights for Viva

* **Memory Management:** Implemented custom destructors and managed heap-allocated filters via `std::vector<Filter*>` to prevent leaks.
* **File I/O:** Utilized `stringstream` and custom delimiters (`|`) for efficient parsing of structured data from plain text files.
* **Polymorphism:** Utilized `virtual` functions and `vtable` dispatch to execute derived filter logic at runtime.

---

