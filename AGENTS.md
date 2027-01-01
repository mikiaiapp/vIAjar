# vIAjar — guía para asistentes de IA y mantenedores

**Lee primero** [`docs/FUNCIONAMIENTO.md`](docs/FUNCIONAMIENTO.md) y [`docs/DESARROLLO.md`](docs/DESARROLLO.md). Despliegue: [`README.md`](README.md).

## Reglas de trabajo
- Puedes ejecutar comandos y scripts sin pedir confirmación, salvo acciones destructivas (borrar datos o ficheros, `push --force`) o que afecten a secretos.
- La app está **en desarrollo**: no presentes como hecho lo que no lo está (ruta día a día, PDF tipo revista).
- **Cada viaje solo lo ve su propietario**: toda ruta de viajes filtra por `owner_id`.
- La generación va en el **worker**, con reintentos y espera exponencial ante el límite de cuota de Gemini.
- Las variables SMTP de `.env.template` deben coincidir con las que lee `core/email.py`.
- Nunca subas `.env`, claves de IA ni datos de usuarios. No subas documentos personales al repositorio.
- Tras un cambio: `py_compile` del backend, `npm run lint && npm run build` del frontend y las comprobaciones de `docs/DESARROLLO.md`.
- **Documenta en el mismo cambio:** `docs/FUNCIONAMIENTO.md`, manual, `CHANGELOG.md`, `STRUCTURE.md` y README según corresponda.
- Idioma de la interfaz y de la documentación: **castellano**.
