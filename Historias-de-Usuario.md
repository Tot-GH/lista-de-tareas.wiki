# 📋 Product Backlog & Sprints

## Sprint 1: Robustez de la Interfaz

### US-01: Identificadores Únicos para las Tareas
* **Como** usuario de la lista de tareas
* **Quiero** que cada tarea tenga un identificador interno único
* **Para** que el sistema pueda gestionar, notificar y eliminar tareas sin colisiones.

### ✅ Criterios de Aceptación
1. Uso de `crypto.randomUUID()` en la creación del objeto.
2. Borrado mediante la función de arreglos `.filter()`.
3. Sincronización del ID a través de `postMessage` con el Service Worker.

## Planificación del Sprint 2

### Historia de Usuario 2 (US-02): Soporte Sin Conexión (Offline)
* **Como** usuario de la lista de tareas
* **Quiero** poder abrir y usar la aplicación cuando no tengo conexión a internet.
* **Para** poder revisar, agregar o gestionar mis pendientes en cualquier momento y lugar (como en el transporte público o zonas sin cobertura).

### ✅ Criterios de Aceptación
1. El Service Worker debe interceptar las peticiones de red.
2. Los activos estáticos base (index.html, index.js, manifest.json) deben almacenarse en la Cache Storage del navegador durante la fase de instalación.
3. Si el usuario no tiene internet, la aplicación debe responder sirviendo los archivos directamente desde la caché.
4. El proceso debe quedar registrado en una nueva rama de Git: feat/soporte-offline.