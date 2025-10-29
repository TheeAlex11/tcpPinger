# 💔 Alex Pinger

Alex Pinger es un proyecto de ejemplo para mostrar cómo usar **sockets TCP**, **colores en consola** y **efectos visuales** en Python.  
No debe usarse para realizar escaneos o conexiones hacia equipos ajenos sin autorización. ⚠️

> Herramienta de diagnóstico de conectividad TCP y demostración de interfaz CLI en Python.  
> Creada con fines **educativos** para aprender sobre `socket`, `colorama` y diseño de menús visuales en consola.

---

![Alex Pinger Captura](capUno.png)

---

## ✨ Características
- Ping TCP visual con mensajes coloridos.
- Efectos animados con `fade` y `colorama`.
- Detección básica de conectividad a IP y puerto.
- Loop continuo con actualización en tiempo real.
- Interfaz compatible con consola de Windows.

---

## 🧩 Requisitos

- Python 3.8 o superior  
- Dependencias:
  - `colorama`
  - `fade`

---

## ▶️ Demo rápido

```bash
# Crear y activar entorno virtual (recomendado)
python -m venv venv
# Linux / macOS
source venv/bin/activate
# Windows
venv\Scripts\activate

pip install -r requirements.txt
python main.py

