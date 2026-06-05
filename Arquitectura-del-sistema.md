## 🆔 Sistema de Identificación de Tareas

### Contexto Técnico
Originalmente, el sistema identificaba las tareas activas mediante su texto y hora programada. Esto generaba conflictos de ambigüedad si el usuario registraba tareas duplicadas (mismo nombre y misma hora), provocando fallos en el borrado de elementos y errores de duplicación en las notificaciones en segundo plano.

### Solución Implementada
Se migró la arquitectura hacia un modelo basado en identificadores únicos globales (UUID). 
* **Generación:** Cada tarea genera un ID único en el cliente usando `crypto.randomUUID()` al momento de ser creada.
* **Flujo de Comunicación:** El Service Worker (`sw.js`) recibe este ID y, al disparar una notificación, lo envía de vuelta a la interfaz principal a través de `postMessage`.
* **Beneficio:** Se garantiza que las operaciones de filtrado (`.filter()`) y actualización de estado (`.map()`) se ejecuten exclusivamente sobre la tarea correcta, eliminando colisiones de datos.

## 📦 Estrategia Offline (Cache-First)

### Contexto
La aplicación requería capacidades de funcionamiento autónomo sin depender de conectividad activa a internet para mitigar tiempos de carga prolongados y fallos en entornos de baja cobertura.

### Implementación
Se programó el Service Worker (`sw.js`) bajo un enfoque de interceptación de red:
* **Fase de Instalación:** Se realiza el *pre-caching* del núcleo de la app (`./`, `index.html`, `index.js`, `manifest.json`) en un contenedor estático persistente denominado `cache-tareas-v1`.
* **Fase de Petición (Fetch):** Se aplica la política **Cache First**. El SW actúa de proxy; si el recurso existe en el contenedor local, se retorna de inmediato; si resulta ausente (`undefined`), se delega la resolución a la red pública vía `fetch()`.