# Planificación del proyecto

## Organización del desarrollo

El proyecto SmartBooking Solutions se organizó en etapas para facilitar el desarrollo, las pruebas y la integración entre la aplicación móvil y el backend.

## Etapas de trabajo

1. **Análisis y planificación:** identificación de los requisitos funcionales y no funcionales.
2. **Desarrollo del backend:** creación de la API REST, autenticación, gestión de usuarios, salas y reservas.
3. **Desarrollo de la aplicación móvil:** implementación de las pantallas y funcionalidades utilizando Java y Android Studio.
4. **Integración:** conexión de la aplicación Android con el backend mediante Retrofit y Gson.
5. **Pruebas:** verificación de endpoints, autenticación, permisos, validaciones y funcionamiento general.
6. **Despliegue y documentación:** publicación del backend en Railway y preparación de la documentación técnica.

## Metodología de trabajo

Se utilizó una organización basada en tareas, dividiendo el desarrollo en funcionalidades e incidencias.

Las tareas se pueden organizar mediante los siguientes estados:

- **Pendiente:** tareas que todavía no comenzaron.
- **En progreso:** tareas que se encuentran en desarrollo.
- **En revisión:** tareas que requieren comprobación.
- **Completada:** tareas finalizadas y verificadas.

## Estrategia de control de versiones

Se utilizó Git y GitHub para administrar los cambios del proyecto.

La estrategia de ramas contempla:

- `main`: versión estable y destinada a la entrega.
- `develop`: integración de funcionalidades.
- `feature/*`: desarrollo de funcionalidades específicas.

Los cambios se integran mediante Pull Requests para mantener organizado el historial del proyecto.

## Repositorios

- Backend: smartbooking-backend.
- Aplicación móvil: smartbooking-app.

## Objetivo de la planificación

Mantener un desarrollo organizado, facilitar el seguimiento de las tareas y asegurar la integración correcta entre los componentes de SmartBooking.