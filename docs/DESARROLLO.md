# vIAjar — Guía de desarrollo y mantenimiento

> Qué hace: [`FUNCIONAMIENTO.md`](FUNCIONAMIENTO.md). Uso: [`../Manual_Usuario_vIAjar.md`](../Manual_Usuario_vIAjar.md).

## Ejecutar en local
    cp .env.template .env        # y rellenar las variables (NO se sube)
    docker compose up -d --build # web en http://localhost:7070, API en http://localhost:7071/docs

Sin Docker: backend (`cd backend && pip install -r requirements.txt && uvicorn app.main:app --reload`, con Postgres y Redis disponibles y `DATABASE_URL`/`CELERY_BROKER_URL`), worker (`celery -A app.worker worker`) y frontend (`cd frontend && npm install && npm run dev`).

## Comprobar un cambio
1. **Backend:** `python -m py_compile backend/app/*.py backend/app/*/*.py` y abrir `/docs` (debe listar todas las rutas).
2. **Frontend:** `cd frontend && npm run lint && npm run build`.
3. **A mano:** registrarse → guardar las claves (Tavily, Groq, Gemini) en el perfil → crear un viaje → ver el registro de progreso → arrastrar lugares a un día → exportar.
4. Comprobar que un usuario **no ve** viajes de otro (404).
5. No hay pruebas automáticas.

## Reglas del código
- Toda ruta de viajes filtra por `owner_id = usuario actual`; no añadir rutas sin esa comprobación.
- Las llamadas a Gemini van con **reintentos y espera exponencial** ante 429 y con pausa entre bloques; no aumentar el ritmo sin comprobar la cuota.
- La generación corre en el **worker** (Celery), nunca en la petición web.
- No guardar claves en el repositorio ni en el `docker-compose.yml`; van en variables de entorno o en el perfil del usuario.
- Los nombres de modelos están en `orchestrator.py` y `trips.py`: si se actualizan, actualizar también `docs/FUNCIONAMIENTO.md`.

## Despliegue
Stack de Portainer desde el repositorio (`docker-compose.yml`), con las variables definidas en el stack. Los datos de Postgres y Redis van a carpetas del servidor (volúmenes del compose). Tras desplegar, abrir `/health` y entrar en la web.

## Documentación: qué tocar con cada cambio
| Si cambia… | Actualizar |
|---|---|
| Cómo funciona, datos o rutas | `docs/FUNCIONAMIENTO.md` |
| Lo que ve o hace el usuario | `Manual_Usuario_vIAjar.md` y `Manual_Usuario.html` |
| Despliegue o variables | `README.md` y `.env.template` (los nombres SMTP de la plantilla deben coincidir con los del código) |
| Cualquier versión | `CHANGELOG.md` |
| Archivos o carpetas | `STRUCTURE.md` |
