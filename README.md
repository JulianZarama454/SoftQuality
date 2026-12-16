# SoftQuality 🚀

**Plataforma inteligente para la evaluación y monitoreo de la calidad de proyectos de software basada en estándares, modelos y métricas.**

> **Contexto Académico:** Proyecto desarrollado en 2026 para el programa de Ingeniería de Sistemas de la Facultad de Ingeniería de la **Corporación Universitaria Comfacauca (Unicomfacauca)**, presentado al Ingeniero **Gabriel Ángel Osorio Hoyos**.
>
> **Aviso de Alcance:** SoftQuality es una herramienta académica de diagnóstico y mejora continua; **no otorga certificaciones oficiales** del estándar ISO/IEC 25010 ni del modelo CMMI.

---

## 👥 Equipo de Desarrollo
* **Juan Camilo Solarte Trochez**
* **Juan Sebastián Rojas Bravo**
* **Julián David Zarama Fernández**

---

## 📋 Descripción General

SoftQuality centraliza el análisis técnico del código fuente y la evaluación de la madurez de los procesos del equipo en una sola plataforma web. Permite registrar proyectos, subir múltiples versiones empaquetadas en formato `.zip`, calcular métricas de calidad de forma determinística y visualizar la evolución histórica en un Dashboard interactivo con recomendaciones generadas por Inteligencia Artificial.

### 🧠 Regla de Oro de la IA (Arquitectura Anti-Alucinaciones)
El motor de Inteligencia Artificial (`google-genai`) **tiene estrictamente prohibido calcular o inventar métricas**. El backend en Python ejecuta todos los cálculos matemáticos y estáticos de forma determinística y persiste los resultados en PostgreSQL; posteriormente, la IA únicamente interpreta esos datos reales y el checklist CMMI para redactar recomendaciones cualitativas estructuradas.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnologías Principales |
| :--- | :--- |
| **Backend** | Python 3.12, FastAPI, Uvicorn, SQLAlchemy, Pydantic, Radon, JWT/bcrypt |
| **Frontend** | React, Vite, Axios, React Router DOM, Recharts |
| **Base de Datos** | PostgreSQL 15 (modelo relacional con columnas `JSONB`) |
| **Inteligencia Artificial** | SDK `google-genai` (`gemini-3.6-flash` / `gemini-3.8-flash` + motor de respaldo local determinístico) |
| **Infraestructura** | Docker y Docker Compose (3 contenedores: `db`, `backend`, `frontend`) |

---

## 📐 Estándares y Modelos Aplicados

### 1. Calidad del Producto — ISO/IEC 25010:2023 (Escala 0 a 100)
El motor de análisis estático (`backend/app/services/motor_analisis.py`) evalúa de forma automática cuatro características clave a partir del archivo `.zip` del proyecto:

* **🛠️ Mantenibilidad:** Calculada con `radon` combinando el Índice de Mantenibilidad (60%) y la Complejidad Ciclomática promedio (40%).
* **🛡️ Seguridad:** Auditoría estática (SAST) mediante AST y expresiones regulares en archivos `.py` (detección de funciones peligrosas, posibles inyecciones SQL y credenciales expuestas) más validación de dependencias en `requirements.txt`.
* **🧩 Flexibilidad:** Análisis del Árbol de Sintaxis Abstracta (AST) midiendo acoplamiento por importaciones, profundidad de herencia y exceso de parámetros en funciones.
* **✅ Fiabilidad:** Lectura del porcentaje de cobertura de pruebas en `coverage.xml` (con modo de respaldo AST basado en manejo de excepciones `try/except` si no se incluye el reporte).

### 2. Madurez de Procesos — Modelo CMMI
Mediante un cuestionario interactivo en el Dashboard (`FormularioCMMI.jsx`), el equipo evalúa 5 áreas de proceso adaptadas a proyectos académicos (**REQM, PP, PMC, CM y VER/VAL**). Las respuestas se almacenan en formato `JSONB` y clasifican el proyecto en un nivel de madurez referencial:
* **Nivel 1 (Inicial)**
* **Nivel 2 (Gestionado)**
* **Nivel 3 (Definido)**

---

## 📦 Estructura Esperada del Archivo `.zip`

Para obtener una evaluación completa de las 4 características ISO/IEC 25010 sobre proyectos en Python, el archivo `.zip` que sube el usuario debe contener:
1. **Código fuente (`.py`):** Archivos y módulos del proyecto.
2. **Dependencias (`requirements.txt`):** Listado de librerías con versiones fijadas (opcional, pero su ausencia penaliza Seguridad).
3. **Reporte de pruebas (`coverage.xml`):** Generado con `pytest-cov` (opcional, pero necesario para alcanzar el puntaje máximo en Fiabilidad).

---

## 🗂️ Estructura del Repositorio

```text
Softquality/
├── backend/                     # API REST en FastAPI
│   ├── app/
│   │   ├── api/routes/          # Endpoints (auth.py, analisis.py)
│   │   ├── core/                # Configuración y seguridad JWT
│   │   ├── models/              # Modelos SQLAlchemy (PROYECTO → VERSION → ANALISIS)
│   │   ├── schemas/             # Esquemas Pydantic
│   │   ├── services/            # motor_analisis.py y motor_ia.py
│   │   ├── database.py          # Conexión a PostgreSQL
│   │   └── main.py              # Punto de entrada FastAPI
│   ├── Dockerfile
│   ├── requirements.txt
│   └── .env                     # Variables de entorno (no subir a Git)
├── frontend-src/                # Aplicación Web en React + Vite
│   ├── components/              # AuthUI.jsx, RutaProtegida.jsx, FormularioCMMI.jsx
│   ├── context/                 # AuthContext.jsx
│   ├── pages/                   # Login, Registrarse, SubirProyecto, HistorialProyectos, Dashboard
│   ├── services/                # api.js (Cliente Axios con interceptores JWT)
│   ├── App.jsx                  # Enrutamiento principal
│   └── Dockerfile
└── docker-compose.yml           # Orquestación de db, backend y frontend
```

---

## ⚙️ Configuración de Variables de Entorno

Antes de iniciar el proyecto, crea o verifica el archivo `backend/.env` con las siguientes variables:

```env
DATABASE_URL=postgresql://softquality_user:tu_password@localhost:5432/softquality_db
GEMINI_API_KEY=tu_api_key_de_google_gemini
SECRET_KEY=tu_clave_secreta_generada_con_secrets
ACCESS_TOKEN_EXPIRE_MINUTES=60
CORS_ORIGINS=http://localhost:5173
```

> **Tip:** Puedes generar una `SECRET_KEY` segura ejecutando:
> `python3 -c "import secrets; print(secrets.token_urlsafe(64))"`

---

## 🚀 Guía de Ejecución

### Opción A: Ejecución con Docker Compose (Recomendada)

1. Ubícate en la raíz del proyecto:
   ```bash
   cd ~/Documentos/SoftQuality/Softquality
   ```
2. Detén el servicio local de PostgreSQL (en Linux) para evitar conflictos en el puerto `5432`:
   ```bash
   sudo systemctl stop postgresql
   ```
3. Construye y levanta los contenedores (`db`, `backend` y `frontend`):
   ```bash
   sudo docker compose up --build
   ```
   *(Para ejecuciones posteriores basta con `sudo docker compose up`)*.
4. Para detener los contenedores al finalizar:
   ```bash
   sudo docker compose down
   ```

---

### Opción B: Ejecución Manual en Entorno Local (Sin Docker)

#### 1. Base de Datos (PostgreSQL)
Enciende el servicio local de PostgreSQL:
```bash
sudo systemctl start postgresql
```

#### 2. Backend (Terminal 1)
```bash
cd ~/Documentos/SoftQuality/Softquality/backend
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

#### 3. Frontend (Terminal 2)
```bash
cd ~/Documentos/SoftQuality/Softquality/frontend-src
npm install
npm run dev
```

---

## 🌐 Accesos del Sistema

* **Plataforma Web (Frontend):** [http://localhost:5173](http://localhost:5173)
* **Documentación Interactiva API (Swagger UI):** [http://localhost:8000/docs](http://localhost:8000/docs)

### Rutas Principales de la Interfaz
* `/login` y `/registrarse` — Autenticación de usuarios (JWT).
* `/subir` — **Subir Proyecto:** Crear/renombrar proyectos y subir nuevas versiones `.zip`.
* `/proyectos` — **Mirar Proyectos:** Gestión jerárquica de proyectos y sus versiones históricas.
* `/dashboard/:id` — **Dashboard:** Gráfica de evolución ISO/IEC 25010, tarjetas 2×2, checklist CMMI y recomendaciones de IA.
