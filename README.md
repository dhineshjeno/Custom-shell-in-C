# Custom-shell-in-C
Probably my gateway to systems programming. Custom-built Unix-like shell developed in C that mimics the core functionality of traditional command-line interpreters like GNU Bash. It provides an interactive environment where users can execute system commands, manage processes, and perform input/output operations.
# Advanced Mini Shell in C

## Overview

This project is a custom-built Unix-like shell developed in C. It replicates core functionalities of traditional command-line interpreters by allowing users to execute commands, manage processes, and perform file operations through a simple interactive interface.

---

##  Features

* Execute system commands (`ls`, `pwd`, `cat`, etc.)
* Built-in commands:

  * `cd` – change directory
  * `exit` – terminate the shell
* Command parsing and tokenization
* Background process execution using `&`
* Input/Output redirection:

  * `>` redirect output to file
  * `<` take input from file
* Pipe support (`|`) for inter-process communication
* Process handling using `fork()`, `execvp()`, and `wait()`

---

##  Concepts Covered

* Process Creation & Management
* System Calls in C
* File Descriptors
* Input/Output Redirection
* Pipes and IPC (Inter-Process Communication)
* Command Parsing

---

##  Installation & Compilation

Make sure you have GCC installed.

```bash
gcc shell.c -o shell
```

---

##  Usage

Run the shell:

```bash
./shell
```

---

## 💻 Example Commands

```bash
ls -l
pwd
sleep 5 &
ls | grep .c
echo Hello > file.txt
cat < file.txt
```

---

## Limitations

* Supports only a single pipe
* No command history
* No auto-completion
* Basic error handling

---

## Future Improvements

* Multiple pipe support
* Command history (arrow keys)
* Auto-suggestions
* Custom shell prompt
* Job control (`fg`, `bg`)

---

##  Learning Outcome

This project provides a deep understanding of how shells work internally in Unix/Linux systems and strengthens knowledge of low-level programming and operating system concepts.

---


---
