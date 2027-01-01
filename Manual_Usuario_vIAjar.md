# 🌍 Manual de Usuario: vIAjar

**Versión enero de 2027 — aplicación en desarrollo.** Cómo se usa hoy. Instalación: [`README.md`](README.md). Funcionamiento por dentro: [`docs/FUNCIONAMIENTO.md`](docs/FUNCIONAMIENTO.md).

---

## 1. Qué hace
vIAjar te ayuda a **preparar un viaje**: le das un destino y unas fechas y la IA te propone un montón de **lugares que visitar** (monumentos, pueblos, miradores, museos, parques naturales…) con su descripción, su posición en el mapa y una imagen. Después tú los **organizas por días**.

> [!TIP]
> Es una versión en desarrollo: hoy genera y organiza los lugares; la ruta completa día a día y la guía en PDF todavía no están.

---

## 2. Empezar
1.  **Regístrate** y entra.
2.  Ve a **Perfil** y guarda tus tres **claves de IA**: **Tavily** (búsqueda en la web), **Groq** y **Gemini** (Google AI Studio). Son obligatorias para generar viajes.
3.  Opcional: activa el **doble factor** escaneando el código QR con una app autenticadora.

---

## 3. Crear un viaje
1.  En **Mis viajes** pulsa **Nuevo viaje**: título, destino y fechas de inicio y fin.
2.  Se abre la pantalla de **progreso**: verás el registro («Rastreo…», «Documentando puntos de interés…», «N lugares únicos consolidados»). Puede tardar unos minutos y, si Google limita el ritmo, espera y reintenta solo.
3.  Al terminar, el viaje pasa a *completado* y se crean los **días** entre tus fechas.

---

## 4. Organizar el viaje
En el detalle del viaje:
*   **Lugares pendientes:** la lista de lo encontrado, con foto, descripción y enlace a su web.
*   **Arrastra** un lugar a un día para asignarlo; dentro del día, **sube o baja** su orden.
*   **Descarta** los que no te interesan (o devuélvelos a pendientes).
*   **Alojamiento:** elige dónde duermes al inicio y al final de cada día.
*   **Mapa:** pulsa el botón del mapa para ver los lugares en OpenStreetMap.
*   **Buscar un lugar a mano** y **añadirlo**; **importar** una lista de lugares (se les añade una descripción breve con IA).

---

## 5. Exportar
Descarga los lugares del viaje en **JSON**, **CSV** o **KML** (para Google Earth o Google Maps).

---

## 6. Solución de problemas
*   **«Faltan claves de API en el perfil»:** guarda las tres claves en *Perfil*.
*   **El viaje queda en error y dice «Revisa tu clave de Tavily»:** comprueba esa clave.
*   **Va muy lento o dice «Límite de cuota alcanzado»:** la cuota gratuita de Gemini se agota; la app espera y reintenta.
*   **El viaje se queda «en marcha» mucho tiempo:** puede haberse interrumpido; bórralo y crea otro.
*   **El mapa no carga:** necesita conexión a internet (usa Leaflet y OpenStreetMap).

---
*Manual de vIAjar — enero de 2027 (en desarrollo).*
