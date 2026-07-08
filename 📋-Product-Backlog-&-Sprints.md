Este documento detalla el plan de desarrollo ágil de la aplicación, dividido en Sprints incrementales para asegurar la calidad y el enfoque en el usuario.

## Sprint 1: Robustez de la Interfaz

### Historia de Usuario 1 (US-01): Identificadores Únicos para las Tareas
* **Como** usuario de la lista de tareas
* **Quiero** que cada tarea tenga un identificador interno único
* **Para** que el sistema pueda gestionar, notificar y eliminar tareas sin colisiones.

### ✅ Criterios de Aceptación
1. Uso de `crypto.randomUUID()` en la creación del objeto.
2. Borrado mediante la función de arreglos `.filter()`.
3. Sincronización del ID a través de `postMessage` con el Service Worker.

## Sprint 2: Soporte sin Conexión (Offline)

### Historia de Usuario 2 (US-02): Soporte Sin Conexión (Offline)
* **Como** usuario de la lista de tareas
* **Quiero** poder abrir y usar la aplicación cuando no tengo conexión a internet.
* **Para** poder revisar, agregar o gestionar mis pendientes en cualquier momento y lugar (como en el transporte público o zonas sin cobertura).

### ✅ Criterios de Aceptación
1. El Service Worker debe interceptar las peticiones de red.
2. Los activos estáticos base (`index.html, index.js, manifest.json`) deben almacenarse en la Cache Storage del navegador durante la fase de instalación.
3. Si el usuario no tiene internet, la aplicación debe responder sirviendo los archivos directamente desde la caché.
4. El proceso debe quedar registrado en una nueva rama de Git: `feat/soporte-offline`.

## Sprint 3: Persistencia Avanzada de Datos (IndexedDB)

### Historia de Usuario 3 (US-03): Persistencia Avanzada (IndexedDB)
* **Como** usuario de la lista de tareas
* **Quiero** que mis tareas se guarden en una base de datos local robusta e integrada
* **Para** asegurar que la aplicación funcione de manera fluida y pueda manejar la información de forma segura sin límites de almacenamiento ni bloqueos en la interfaz.

### ✅ Criterios de Aceptación
1. La aplicación principal (`index.js`) debe leer las tareas desde IndexedDB de forma asíncrona al iniciar, reemplazando completamente el uso de `localStorage.getItem`.
2. Las acciones de agregar y eliminar tareas deben reflejarse de forma persistente y asíncrona utilizando transacciones `readwrite` sobre IndexedDB.
3. El Service Worker (`sw.js`) debe consultar la base de datos IndexedDB directamente para sus operaciones periódicas de verificación de alarmas, eliminando la necesidad de recibir la lista mediante mensajes `postMessage` en tiempo de ejecución.
4. El Service Worker debe poder actualizar el estado de una tarea (`notificada = true`) directamente en la base de datos local, notificando opcionalmente a la interfaz si esta se encuentra abierta para redibujar la vista en tiempo real.
5. El proceso debe quedar registrado en una nueva rama de Git: `feat/persistencia-indexeddb`.

## Sprint 4

### Historia de Usuario 4 (US-04): Edición y Categorización de Tareas
* **Como** usuario de la lista de tareas
* **Quiero** poder asignar una categoría a mis nuevas tareas y editar la información de las que ya tengo guardadas
* **Para** mantener mis pendientes organizados por contexto (ej. Trabajo, Personal, Estudio) y corregir errores sin necesidad de eliminar y volver a crear el registro.

### ✅ Criterios de Aceptación
1. **Asignación de Categorías:** El formulario de creación de tareas debe incluir un campo de selección desplegable 🔽 con las opciones estáticas: Trabajo, Personal y Estudio.
2. **Visualización de Controles:** Cada elemento de la lista renderizado en el DOM debe mostrar su categoría asignada y un botón con el texto Editar 🔘 junto al botón de eliminar.
3. **Modificación de Datos:** Al interactuar con el botón Editar, la aplicación debe permitir al usuario reescribir el texto, la hora y la categoría actual de esa tarea específica.
4. **Persistencia Actualizada:** Los cambios confirmados deben actualizar el registro correspondiente en la base de datos de IndexedDB usando su identificador único (id) 💾.