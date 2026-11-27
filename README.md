STUDENT RECORD MANAGEMENT SYSTEM

A modular, menu-driven Student Record Management System built in C using a Singly Linked List (SLL). It supports dynamic memory allocation, in-memory list manipulation, and persistent file storage (student.dat).


FEATURES

- Record Management: Add, view, modify, and delete individual student records.
- Sorting and List Operations: Sort records by name or percentage, reverse the linked list in place, and clear all records safely from memory.
- Persistent Storage: Save student records to student.dat and reload them across sessions.
- Modular Architecture: Separated into clean header and source files compiled via Makefile.


TECH STACK

- Language: C (C11 standard)
- Build System: GNU Make (Makefile) and GCC
- Platform: Linux (Ubuntu)
- Core Concepts: Singly Linked Lists, Dynamic Memory Allocation (malloc/free), File I/O, Modular Programming


PROJECT STRUCTURE

student-management-SLL/
├── Makefile          (Build automation rules)
├── student.h         (Data structures and function prototypes)
├── stud_main.c       (Entry point and interactive menu loop)
├── stud_add.c        (Insert new student records)
├── stud_show.c       (Display stored student records)
├── stud_mod.c        (Search and modify existing records)
├── stud_del.c        (Delete single or all records)
├── stud_sort.c       (Sort records by name or percentage)
├── stud_reverse.c    (Reverse the singly linked list)
├── stud_save.c       (File handling - save/load with student.dat)
└── README.md         (Project documentation)


GETTING STARTED

Prerequisites
Ensure you have gcc and make installed on your Linux system:

  sudo apt update
  sudo apt install build-essential


Build and Run

1. Clone the repository:
   git clone https://github.com/SIBY007/student-management-SLL.git
   cd student-management-SLL

2. Compile the project using Make:
   make

3. Run the executable:
   ./student

4. Clean build artifacts (optional):
   make clean


AUTHOR

A SIBY RAJ (SIBY007)
https://github.com/SIBY007

