# 🔎 Buscador Web de Similitud Semántica

Este proyecto implementa un motor de búsqueda eficiente para encontrar títulos de páginas web similares dentro de un conjunto de datos masivo.  
Se utilizan técnicas de **Shingling**, **MinHash**, **LSH Forest** y compresión de datos para optimizar tiempos de respuesta y consumo de memoria.

---

## 🚀 Tecnologías utilizadas

- **Python 3.9+**
- [Datasketch](https://ekzhu.github.io/datasketch/) → MinHash y LSH Forest
- **FastAPI** → Backend
- **Next.js (React)** → Frontend
- **Huffman Compressor** → Compresión de CSV
- **Vercel / Render** → Hosting gratuito

---

## 📂 Estructura del proyecto

---

## ⚙️ Backend (FastAPI en Python)

Ejemplo de `main.py`:

```python
from fastapi import FastAPI
from search_engine import run_search

app = FastAPI()

@app.get("/search")
def search(query: str):
    results = run_search(query)
    return {"query": query, "results": results}

cd backend
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

pip install -r requirements.txt
uvicorn main:app --reload
