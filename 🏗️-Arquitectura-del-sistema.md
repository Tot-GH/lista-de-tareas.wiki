La estructura técnica de la PWA está diseñada siguiendo un principio de desacoplamiento de componentes y tolerancia a fallos offline.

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

## 💾 Persistencia Avanzada (Base de Datos Compartida con IndexedDB)

### Contexto (Sprint 3)

El almacenamiento original con `localStorage` limitaba la escalabilidad y consistencia del sistema por dos motivos fundamentales:

1. **Bloqueo del Hilo Principal:** Las operaciones de lectura/escritura en `localStorage` son de naturaleza síncrona, restándole fluidez al renderizado visual de la aplicación.

2. **Aislamiento del Service Worker:** El Service Worker no tiene acceso a `localStorage` por especificación del navegador, lo que obligaba a mantener un flujo constante de mensajería síncrona en tiempo de ejecución para sincronizar el estado en memoria en segundo plano.

### Implementación

Se ha implementado una base de datos local asíncrona utilizando IndexedDB (`lista-tareas-db`, versión 1) con un almacén de objetos (`Object Store`) llamado `tareas` cuya clave primaria (`keyPath`) es la propiedad `id` de cada tarea.

* **Acceso Compartido Directo:** Tanto el hilo principal (`index.js`) como el Service Worker (`sw.js`) abren una conexión directa a la base de datos local de manera asíncrona.

* **Operaciones de la Interfaz:**

    - Al iniciar, la app abre una transacción `readonly` y ejecuta `.getAll()` para popular la lista gráfica de tareas.

    - Al crear una tarea, ejecuta `.add(nuevaTarea)` en una transacción `readwrite` y limpia los inputs al dispararse el evento `onsuccess`.

    - Al eliminar, ejecuta `.delete(id)` directamente.

* **Operaciones del Service Worker (Segundo Plano):**

    - El ciclo de reloj ejecutado por `setInterval` en segundo plano abre su propia conexión a la base de datos de manera periódica.

    - Lee la lista de tareas usando `.getAll()` de forma asíncrona.

    - Si una tarea cumple la hora establecida, actualiza localmente la propiedad `tarea.notificada = true` e impacta los cambios directamente en IndexedDB con `.put(tarea)`.

    - Se comunica de forma reactiva con la interfaz mediante un mensaje ligero (`TAREA_NOTIFICADA_GLOBAL`) para que el cliente simplemente vuelva a consultar IndexedDB y actualice la vista.