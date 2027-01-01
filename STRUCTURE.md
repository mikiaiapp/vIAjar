# 📁 Estructura del proyecto

> Al día con el 1/1/2027. Cómo funciona: [`docs/FUNCIONAMIENTO.md`](docs/FUNCIONAMIENTO.md).

```
viajar/                           # repositorio vIAjar
├── backend/                      # FastAPI + Celery (Python 3.11)
│   ├── app/
│   │   ├── main.py               # aplicación y salud
│   │   ├── database.py · models.py · schemas.py
│   │   ├── worker.py             # tarea Celery que genera el viaje
│   │   ├── api/                  # auth.py (usuarios, 2FA, claves) y trips.py (viajes, lugares, importar y exportar)
│   │   └── core/                 # orchestrator.py (generación con Tavily y Gemini), security.py, email.py
│   ├── Dockerfile · requirements.txt
├── frontend/                     # React + Vite + TypeScript
│   ├── src/                      # Home, Login, Register, Dashboard, TripGenerator, TripDetail, Profile, Layout
│   ├── nginx.conf · Dockerfile · package.json
├── docker-compose.yml            # db (Postgres), redis, backend, worker, frontend
├── .env.template                 # plantilla de variables
├── README.md
├── Manual_Usuario_vIAjar.md · Manual_Usuario.html
├── CHANGELOG.md · AGENTS.md
├── docs/
│   ├── FUNCIONAMIENTO.md         # referencia completa
│   └── DESARROLLO.md             # cómo probar y mantener
└── restos de trabajo: test.py · build.log · pdf_text.txt · «Noruega 2024.pdf» · logo.PNG
```
