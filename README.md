# Python and Security Workspace 🐍

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data_Analysis-Algorithms_&_AI-orange?style=for-the-badge)
![Red Team](https://img.shields.io/badge/Red_Team-Offensive_Ops-darkred?style=for-the-badge&logo=kalilinux&logoColor=white)
![Blue Team](https://img.shields.io/badge/Blue_Team-Defensive_Ops-blue?style=for-the-badge&logo=fortinet&logoColor=white)

This repository is a workspace dedicated to advanced Python programming, data analysis and cybersecurity. It is organized to show a progression from basic logic challenges to neural networks and applied security tools.

## 🗂️ Repository architecture and scope

Instead of a single application, it contains modular, independent projects, classified by discipline and level of complexity:

* **🛡️ Cybersecurity (Red and Blue Team):** applied security tools for **Red Team** operations (offensive scripting, reconnaissance, concurrent network scanners) and **Blue Team** operations (defensive auditing, secure protocols, local environment hardening).
* **📊 Data analysis and AI:** advanced data processing with modules dedicated to **algorithms** and **neural networks**.
* **🧠 Exercises and challenges:** an ordered learning path with scripts by level (`Principiante`, `Intermedio`, `Avanzado`) and a full `100 days of code` challenge on core Python mechanics, memory handling and data structures.
* **🛠️ Utilities (QR generators):** scripts to generate and manage QR codes for links, images and text.
* **💾 Databases:** local persistence with relational CRUD operations in `SQLite3` (for example, inventories and URL tracking).

## 💻 Technologies and libraries

* **Language:** Python 3.x (OOP, multithreading)
* **Data and AI:** `TensorFlow`, `NumPy`, `Pandas`, `Matplotlib`
* **Security and networking:** `cryptography`, `socket`, `threading`
* **Data handling:** `sqlite3`, `requests`, `bs4` (BeautifulSoup)
* **System automation:** `os`, `sys` and own internal logging

## 🚀 Getting started

To explore or run these scripts on Windows:

1. Clone the repository:
   ```bash
   git clone https://github.com/jp-software-dev/python-practice.git
   ```

2. Enter the project folder:
   ```bash
   cd python-practice
   ```

3. Install the external libraries used by some scripts (the rest only require the standard library):
   ```bash
   pip install requests beautifulsoup4 "qrcode[pil]" pillow pygame psutil colorama
   ```

4. Run any script (use quotes, many paths contain spaces):
   ```bash
   python "Ejercicios Intermedio/juego_snake.py"
   ```

> For the socket chat, start `servidor.py` first and then one or more `cliente.py` in separate terminals.

## 📚 How to learn with this repository

This repository is my own learning path, shared so anyone can follow it. If you are just starting with Python, use it as a step-by-step guide: every script is short, independent and focused on one idea, so you can open it, read it, run it and change it without setting anything else up.

> Comments, variable names and console messages are mostly in **Spanish**.

### 🧭 Suggested path

Follow the folders in this order. Each stage builds on the previous one.

| Step | Folder | What you will learn |
| --- | --- | --- |
| 1 | `Curso Python/` | The basics: variables, input, type conversion, strings, indexes, lists, tuples, sets, dictionaries, `if`, `for` / `while` loops and `break` / `continue`. |
| 2 | `Reto de 100 Dias/` | Daily practice. Short exercises (`P1.py`, `P2.py`…) that start with simple math and reach functions, `lambda`, `map` and classes. Do one per day. |
| 3 | `Ejercicios Principiante/` | Your first complete programs: games (hangman, rock paper scissors, guessing), tip calculator, unit converter, to-do list, Pomodoro timer, file organizer and apps that query public APIs. |
| 4 | `Ejercicios Intermedio/` | Real-world tools: SQLite databases (URL shortener, inventory), web scraping, cryptocurrency price viewer, image editor with Pillow, Snake game with Pygame, notes app with password hashing and a voting system. |
| 5 | `Ejercicios Intermedio/Ejercicios con Sockets/` | Networking from scratch: TCP and UDP sockets, DNS queries, IP conversion and XML-RPC. Files ending in `.1` are the client of the server with the same number (run `3.py` and then `3.1.py`). |
| 6 | `Ejercicios Intermedio/Aplicación de Chat con Sockets/` | Puts the networking together: a chat with several clients using sockets and threads. |
| 7 | `Ejercicios Avanzado/` | Multithreading with a port scanner and a graphical calendar with Tkinter. |
| 8 | `Qr-Enlaces/`, `Qr-Imagenes/`, `Qr-Texto/` | Small utilities that generate QR codes. |

### 💡 Tips to get the most out of it

1. **Read before you run.** Try to predict what the script will print, run it and compare.
2. **Change one thing at a time.** Modify a value, a condition or a loop and observe. Breaking the code on purpose teaches fast.
3. **Rewrite it from scratch.** After understanding a script, close it and write your own version without looking.
4. **Add a feature.** Every project can grow: a score in a game, a new table or a menu option.
5. **Keep your own notes.** Write down what each script taught you; they will be your cheat sheet.

### ⚠️ About the security scripts

The networking and security scripts (such as the port scanner) are for learning how systems work. Use them only on your own computer or on networks and devices where you have explicit permission.

### 🤝 Feedback

Found a bug, have an idea for another exercise or a better way to solve one? Open an *issue* or a pull request. Suggestions are welcome.
