# Espacio de práctica de Python y seguridad 🐍

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data_Analysis-Algorithms_&_AI-orange?style=for-the-badge)
![Red Team](https://img.shields.io/badge/Red_Team-Offensive_Ops-darkred?style=for-the-badge&logo=kalilinux&logoColor=white)
![Blue Team](https://img.shields.io/badge/Blue_Team-Defensive_Ops-blue?style=for-the-badge&logo=fortinet&logoColor=white)

Este repositorio es mi espacio personal de práctica en Python, análisis de datos y ciberseguridad: aquí pruebo ideas, resuelvo retos y voy armando mi **arsenal técnico**. No es un proyecto cerrado: crece conforme practico nuevas herramientas.

## 🗂️ Arquitectura y alcance del repositorio

En lugar de una sola aplicación, contiene proyectos modulares e independientes, clasificados por disciplina y nivel de complejidad:

* **🛡️ Ciberseguridad (Red y Blue Team):** herramientas de seguridad aplicada para operaciones de **Red Team** (scripting ofensivo, reconocimiento, escáneres de red concurrentes) y de **Blue Team** (auditoría defensiva, protocolos seguros, endurecimiento del entorno local).
* **📊 Análisis de datos e IA:** procesamiento de datos con módulos dedicados a **algoritmos** y **redes neuronales**.
* **🧠 Ejercicios y retos:** scripts por nivel (`Principiante`, `Intermedio`, `Avanzado`) y un reto de `100 días de código` sobre la mecánica central de Python, manejo de memoria y estructuras de datos.
* **🛠️ Utilidades (generadores de QR):** scripts para generar y gestionar códigos QR de enlaces, imágenes y texto.
* **💾 Bases de datos:** persistencia local con operaciones CRUD relacionales en `SQLite3` (por ejemplo, inventarios y seguimiento de URL).

## 💻 Arsenal técnico

* **Lenguaje:** Python 3.x (POO, multihilo)
* **Datos e IA:** `TensorFlow`, `NumPy`, `Pandas`, `Matplotlib`
* **Seguridad y redes:** `cryptography`, `socket`, `threading`
* **Manejo de datos:** `sqlite3`, `requests`, `bs4` (BeautifulSoup)
* **Automatización del sistema:** `os`, `sys` y registro interno propio

## 🚀 Primeros pasos

Para explorar o ejecutar estos scripts en Windows:

1. Clona el repositorio:
   ```bash
   git clone https://github.com/jp-software-dev/python-practice.git
   ```

2. Entra a la carpeta del proyecto:
   ```bash
   cd python-practice
   ```

3. Instala las bibliotecas externas que usan algunos scripts (los demás solo requieren la biblioteca estándar):
   ```bash
   pip install requests beautifulsoup4 "qrcode[pil]" pillow pygame psutil colorama
   ```

4. Ejecuta cualquier script (usa comillas, muchas rutas tienen espacios):
   ```bash
   python "Ejercicios Intermedio/juego_snake.py"
   ```

> Para el chat con sockets, inicia primero `servidor.py` y después uno o más `cliente.py` en terminales separadas.

## 🧭 Qué hay en cada carpeta

| Carpeta | Qué practico |
| --- | --- |
| `Curso Python/` | Lo básico: variables, entrada, conversión de tipos, cadenas, índices, listas, tuplas, conjuntos, diccionarios, `if`, ciclos `for` / `while` y `break` / `continue`. |
| `Reto de 100 Dias/` | Práctica diaria con ejercicios cortos (`P1.py`, `P2.py`…) que van de matemáticas simples a funciones, `lambda`, `map` y clases. |
| `Ejercicios Principiante/` | Programas completos: juegos (ahorcado, piedra papel o tijera, adivinanzas), calculadora de propinas, conversor de unidades, lista de tareas, temporizador Pomodoro, organizador de archivos y apps que consultan APIs públicas. |
| `Ejercicios Intermedio/` | Herramientas del mundo real: bases SQLite (acortador de URL, inventario), extracción de datos web, visor de precios de criptomonedas, editor de imágenes con Pillow, juego Snake con Pygame, app de notas con hash de contraseñas y sistema de votación. |
| `Ejercicios Intermedio/Ejercicios con Sockets/` | Redes desde cero: sockets TCP y UDP, consultas DNS, conversión de IP y XML-RPC. Los archivos que terminan en `.1` son el cliente del servidor con el mismo número (ejecuta `3.py` y después `3.1.py`). |
| `Ejercicios Intermedio/Aplicación de Chat con Sockets/` | Un chat con varios clientes usando sockets e hilos. |
| `Ejercicios Avanzado/` | Multihilo con un escáner de puertos y un calendario gráfico con Tkinter. |
| `Qr-Enlaces/`, `Qr-Imagenes/`, `Qr-Texto/` | Pequeñas utilidades que generan códigos QR. |

> Los comentarios, nombres de variables y mensajes de consola están en su mayoría en **español**.

### ⚠️ Sobre los scripts de seguridad

Los scripts de redes y seguridad (como el escáner de puertos) son para aprender cómo funcionan los sistemas. Úsalos solo en tu computadora o en redes y equipos donde tengas permiso explícito.

### 🤝 Comentarios

¿Encontraste un error o tienes una idea? Abre un *issue* o un pull request. Las sugerencias son bienvenidas.
