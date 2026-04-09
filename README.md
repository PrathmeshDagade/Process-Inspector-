Project Documentation: Process Inspector in C
(Linux /proc File System)

1. Project Overview
The Process Inspector is a Linux-based utility written in C that inspects a running process using the
/proc file system.
The program accepts a Process ID (PID) from the user and displays important process information
along with its complete memory layout.
It reads system files such as /proc/[pid]/status and /proc/[pid]/maps to extract live information about
the process.

2. Objectives
• Understand the Linux /proc virtual file system
• Learn how process information is stored by the OS
• Analyze memory layout of a running process
• Practice file handling and string parsing in C
• Understand segments like TEXT, DATA, HEAP, STACK, VDSO, VVAR

3. Working Principle
Step 1: User enters a PID.
Step 2: Program opens /proc/PID/status to fetch basic process information.
Step 3: Program opens /proc/PID/maps to fetch memory layout.
Step 4: Each memory region is parsed and classified into sections.
Step 5: Information is displayed in a readable format.

4. Process Information Displayed
From /proc/PID/status:
• Process Name
• Process State
• PID
• Number of Threads

5. Memory Layout Analysis
From /proc/PID/maps, the program extracts:
• Start and End memory addresses
• Size of memory region in KB
• Permissions (read, write, execute)
• Section type (TEXT, DATA, HEAP, STACK, VDSO, VVAR, OTHER)
• Region details or file mapping

6. Section Classification Logic
HEAP : Identified by [heap]
STACK : Identified by [stack]
VDSO : Identified by [vdso]
VVAR : Identified by [vvar]
TEXT : If execute permission is present
DATA : If write permission is present
OTHER : Any remaining regions

7. Key Concepts Used
• Linux /proc file system
• File handling using fopen(), fgets(), sscanf()
• String manipulation functions
• Memory address calculations
• Understanding process memory segments

8. Compilation and Execution
Compile:
gcc process_inspector.c -o inspector
Run:
./inspector
Enter a valid PID when prompted.

9. Features
• Live process inspection
• Detailed memory layout visualization
• Section-wise memory classification
• Lightweight and fast execution
• Pure C implementation on Linux

11. Conclusion
This project provides deep insight into how Linux manages process memory and stores process
metadata.
It strengthens understanding of operating system internals, memory management, and file parsing
using C.

12. Author
Prathmesh Dagade
BTech IT TY
Operating Systems / Linux System Programming Project
