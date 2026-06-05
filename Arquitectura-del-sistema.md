## 🆔 Sistema de Identificación de Tareas

### Contexto Técnico
Originalmente, el sistema identificaba las tareas activas mediante su texto y hora programada. Esto generaba conflictos de ambigüedad si el usuario registraba tareas duplicadas (mismo nombre y misma hora), provocando fallos en el borrado de elementos y errores de duplicación en las notificaciones en segundo plano.

### Solución Implementada
Se migró la arquitectura hacia un modelo basado en identificadores únicos globales (UUID). 
* **Generación:** Cada tarea genera un ID único en el cliente usando `crypto.randomUUID()` al momento de ser creada.
* **Flujo de Comunicación:** El Service Worker (`sw.js`) recibe este ID y, al disparar una notificación, lo envía de vuelta a la interfaz principal a través de `postMessage`.
* **Beneficio:** Se garantiza que las operaciones de filtrado (`.filter()`) y actualización de estado (`.map()`) se ejecuten exclusivamente sobre la tarea correcta, eliminando colisiones de datos.