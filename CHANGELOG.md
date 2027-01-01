# 📋 CHANGELOG

> Sin versiones (en desarrollo). Historial reconstruido desde el repositorio el 1/1/2027 (63 cambios, abril y noviembre de 2026). Detalle en [`docs/FUNCIONAMIENTO.md`](docs/FUNCIONAMIENTO.md).

## 2026-11
- Deslizar hacia abajo para actualizar en el móvil; marca «En desarrollo» y sección «Sobre el autor» en el README.
- Corrección del arranque del backend (`psycopg` para SQLAlchemy 2.1).

## 2026-04
- **Primera versión (MVP):** usuarios con JWT y 2FA, claves de IA por usuario, generación de lugares con **Tavily + Gemini** (búsquedas en español e inglés, procesado por bloques, deduplicación, registro de progreso), **planificador por días** con arrastrar y soltar, reordenación y botones de planificación, alojamiento de inicio y fin de día, **mapa** con Leaflet, importación y exportación de lugares (JSON, CSV, KML), búsqueda manual y despliegue con Docker Compose (Postgres, Redis, Celery).
- Selección dinámica de modelo de Gemini, límite de ritmo y **reintentos con espera exponencial** ante la cuota; descripciones más largas e imágenes mejoradas; colores e interfaz según el logotipo.
