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