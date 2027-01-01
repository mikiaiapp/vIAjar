# vIAjar — Funcionamiento completo (referencia)

> Revisado contra el código el 1/1/2027. **Estado: en desarrollo** (MVP). Uso: [`../Manual_Usuario_vIAjar.md`](../Manual_Usuario_vIAjar.md). Mantenimiento: [`DESARROLLO.md`](DESARROLLO.md). Despliegue: [`../README.md`](../README.md).

## 1. Qué es
**vIAjar** (juego de palabras entre «viajar» e «IA») es una aplicación web para **preparar viajes con ayuda de la IA**: das un destino y unas fechas, y genera una lista de **puntos de interés** (monumentos, pueblos, miradores, museos, parques…) con descripción, coordenadas e imagen; después los **organizas por días** arrastrándolos en un planificador y los ves en un **mapa**. Cada usuario usa sus propias claves de IA.

## 2. Arquitectura
| Pieza | Detalle |
|---|---|
| Backend (`backend/`) | **Python 3.11 + FastAPI** (`app/main.py`), SQLAlchemy 2.1 con **PostgreSQL**; `app/api/auth.py` y `app/api/trips.py` (rutas), `app/core/orchestrator.py` (generación), `app/core/security.py` (JWT, contraseñas), `app/core/email.py` |
| Tareas | **Celery + Redis**: `app/worker.py` ejecuta la generación del viaje en segundo plano |
| Frontend (`frontend/`) | **React + Vite + TypeScript**, CSS propio; páginas `Home`, `Login`, `Register`, `Dashboard` (mis viajes), `TripGenerator` (progreso de la generación), `TripDetail` (planificador y mapa), `Profile` (2FA y claves); mapa con **Leaflet + OpenStreetMap** cargado desde un CDN; servido por **nginx**, que reenvía `/api` al backend |
| Contenedores | `db` (postgres:15), `redis` (redis:7), `backend`, `worker`, `frontend` y la red `viajar_network` |
| Puertos | **7070** (web) y **7071** (API y su documentación `/docs`) |
| Datos | PostgreSQL (volumen `db_data`) y Redis (volumen `redis_data`) en carpetas del servidor |
| Salud | `GET /health` del backend |

### Datos (PostgreSQL)
`users` (correo, contraseña con *hash*, nombre, 2FA y secreto TOTP, **claves de IA del usuario**), `trips` (título, destino, fechas, público, propietario, estado), `trip_logs` (registro de la generación), `days` (día del viaje, título, orden, alojamiento), `pois` (lugar: nombre, descripción, categoría, latitud, longitud, imagen, web, estado, origen) y `day_pois` (qué lugares van en cada día, con orden y notas).

## 3. Cómo se genera un viaje
1. **Crear el viaje** (`POST /api/trips`): título, destino y fechas; queda en marcha y se lanza la tarea `generate_trip_task`.
2. **Fase de descubrimiento** (`orchestrator.py`), con las claves **de quien lo crea** (Tavily, Groq y Gemini; si falta alguna, el viaje pasa a `error` con un aviso):
   1. **Tavily** hace tres búsquedas profundas (en español y en inglés) de monumentos, pueblos con encanto, miradores y parajes naturales del destino, con imágenes.
   2. **Gemini** procesa los resultados **por bloques de 8**: identifica lugares (excluye hoteles y restaurantes), redacta una descripción extensa y devuelve nombre, categoría, web y coordenadas. Elige el modelo entre los disponibles por orden de preferencia y reintenta con espera exponencial ante el límite de cuota (429).
   3. Se **deduplican** por nombre, se asigna una imagen del conjunto de imágenes de Tavily (o una por defecto) y se crean los **días vacíos** entre las fechas.
3. El estado pasa a `completed` y la pantalla muestra el **registro de progreso** (`GET /api/trips/{id}/logs`).
4. **Planificar:** en el detalle, los lugares están *pendientes*, *asignados* a un día o *descartados*; se **arrastran** a los días, se **reordenan** (subir y bajar), se asigna el **alojamiento** de cada día (inicio y fin) y se ven en el **mapa**.
5. **Añadir lugares:** búsqueda manual (`search-poi`) e **importar** una lista (`import`; los nuevos se enriquecen con una descripción breve de Gemini); **exportar** los lugares en JSON, CSV o KML.

## 4. Rutas
Todas cuelgan de `/api` salvo la salud. Exigen sesión (`Authorization: Bearer <token>`) salvo registro y entrada.

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/` y `/health` | Comprobación del backend |
| POST | `/api/auth/register` · `/api/auth/login` | Alta y entrada (JWT) |
| GET | `/api/auth/me` | Usuario actual |
| PUT | `/api/auth/keys` | Guarda las claves de IA (Tavily, Groq, Gemini) |
| GET | `/api/auth/2fa/setup` · POST `/api/auth/2fa/verify` | Doble factor (TOTP) |
| GET / POST | `/api/trips` | Listar mis viajes / crear uno y lanzar la generación |
| GET / DELETE | `/api/trips/{id}` | Detalle (días, lugares) / borrar |
| GET | `/api/trips/{id}/logs` | Registro de la generación |
| POST | `/api/trips/{id}/move-poi` | Mover un lugar a un día |
| POST | `/api/trips/{id}/reorder-poi` | Subir o bajar un lugar dentro del día |
| POST | `/api/trips/{id}/poi/{poi_id}/status` | Cambiar el estado (`pending`, `assigned`, `discarded`) |
| POST | `/api/trips/{id}/search-poi` | Buscar un lugar a mano |
| GET | `/api/trips/{id}/export?format=json|csv|kml` | Exportar lugares |
| POST | `/api/trips/{id}/import` | Importar lugares |

## 5. Usuarios y seguridad
- Registro y entrada con correo y contraseña (*hash* con bcrypt), **JWT** firmado con `SECRET_KEY` y duración `ACCESS_TOKEN_EXPIRE_MINUTES`, **2FA TOTP** opcional.
- Cada viaje solo lo ve su propietario (las consultas filtran por `owner_id`).
- Las **claves de IA de cada usuario** se guardan en la base de datos (columnas de `users`).
- Correo (alta de usuarios) por SMTP.

## 6. Variables de entorno
`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` (base de datos); `SECRET_KEY` y `ACCESS_TOKEN_EXPIRE_MINUTES` (sesiones); `SMTP_SERVER`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` y `SMTP_FROM` (correo, **los nombres que lee el código**); `DATABASE_URL` y `CELERY_BROKER_URL` los compone el `docker-compose.yml`. La plantilla `.env.template` usa otros nombres para el correo (`SMTP_HOST`, `SMTP_PASSWORD`, `SMTP_TLS`), que el código no lee.

## 7. Integración con el agente del NAS
Ninguna.

## 8. Limitaciones conocidas
- **En desarrollo:** solo existe la fase de descubrimiento; la generación automática de la ruta día a día y de la guía ilustrada no está hecha.
- **El PDF «estilo revista» del README no está implementado:** hoy solo se exporta la lista de lugares (JSON, CSV, KML).
- **Nombres de modelos de IA fijos en el código** (`gemini-flash-latest`, `gemini-1.5-flash`, `gemini-pro`, `gemini-2.0-flash-lite` y `gemini-2.0-flash` al importar): si Google los retira hay que actualizarlos. La generación exige **tres claves** (Tavily, Groq y Gemini) aunque Groq no se usa en la fase actual.
- **Claves de IA guardadas sin cifrar** en la base de datos.
- Si se reinicia el *worker* durante una generación, el viaje puede quedarse «en marcha»; no hay reintento ni recuperación.
- **El correo no se configura con la plantilla:** `.env.template` y el código usan nombres distintos para las variables SMTP (ver §6).
- Sin pruebas automáticas; `test.py` y `build.log` son restos de trabajo.
- El mapa depende de un CDN externo (Leaflet) y de los mosaicos de OpenStreetMap.
- El repositorio incluye un PDF de prueba y su texto extraído (`Noruega 2024.pdf`, `pdf_text.txt`).

## 9. Mantenimiento de la documentación
Todo cambio se refleja en este documento, en el manual, en `CHANGELOG.md` y, si cambia el despliegue, en el `README`.
