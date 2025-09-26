## Comparativa de Arquitecturas

A continuación se presenta una tabla que resume las ventajas y desventajas de la solución final implementada (Django + Huey) frente a otras arquitecturas analizadas durante el desarrollo.

| Característica | Solución Django + Huey (Implementada) | Alternativa con Flask | Alternativa con `asyncio` (Script Único) |
| :--- | :--- | :--- | :--- |
| **Estructura y Escalabilidad** | ✅ Arquitectura robusta y escalable ("baterías incluidas"). Ideal para crecer. | 🆗 Flexible y modular. La escalabilidad depende de los componentes elegidos. | ❌ Sin estructura de aplicación. Ideal para scripts, pero difícil de mantener y escalar. |
| **Gestión de Base de Datos** | ✅ ORM incorporado y sistema de migraciones automáticas. Interacción simple y segura. | 🆗 Requiere librerías externas (ej. SQLAlchemy) con configuración e integración manual. | ❌ Manejo manual. Requiere escribir SQL o usar librerías de bajo nivel. |
| **Panel de Administración** | ✅ Generado automáticamente, muy potente y personalizable. Permite gestionar datos sin esfuerzo. | ❌ Inexistente. Se debe construir manualmente o añadir librerías externas (ej. `Flask-Admin`). | ❌ Inexistente. No tiene ninguna interfaz de usuario. |
| **Procesamiento Asíncrono** | ✅ Sistema de workers multiproceso/multihilo, diseñado para escalar en paralelo. | ✅ Muy similar a Django. Se integra perfectamente con Huey o Celery. | 🆗 Concurrencia en un solo proceso. Eficiente para I/O, pero no escala con múltiples workers. |