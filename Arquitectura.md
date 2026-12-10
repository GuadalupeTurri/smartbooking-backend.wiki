# Arquitectura del sistema

## Descripción general

SmartBooking utiliza una arquitectura cliente-servidor. La aplicación móvil Android se comunica con un backend mediante una API REST.

El backend procesa las solicitudes, aplica las validaciones correspondientes y accede a la base de datos.

## Componentes principales

### 1. Aplicación móvil Android

Desarrollada en Java utilizando Android Studio.

Sus responsabilidades son:
- Permitir el registro e inicio de sesión.
- Consultar las salas disponibles.
- Crear y consultar reservas.
- Consultar y administrar el perfil del usuario.
- Mostrar funcionalidades según el rol.

### 2. Backend

Desarrollado con Python y Django REST Framework.

Sus responsabilidades son:
- Gestionar usuarios.
- Autenticar y autorizar solicitudes.
- Administrar salas.
- Gestionar reservas.
- Validar fechas y superposición de reservas.
- Aplicar permisos según el rol del usuario.

### 3. API REST

La comunicación entre Android y el backend se realiza mediante solicitudes HTTP y respuestas JSON.

Se utiliza Retrofit y Gson en Android para consumir y procesar los datos de la API.

### 4. Base de datos

El sistema utiliza MySQL en el entorno de producción y SQLite como alternativa para el entorno local.

## Seguridad

La autenticación utiliza JSON Web Tokens (JWT).

- El usuario inicia sesión y obtiene tokens de acceso y renovación.
- Las solicitudes protegidas utilizan el token de acceso mediante el encabezado Authorization: Bearer.
- El backend verifica la identidad y los permisos antes de permitir operaciones protegidas.
- Las funcionalidades administrativas están restringidas al rol correspondiente.

## Despliegue

El backend se encuentra desplegado en Railway.

URL:
https://smartbooking-backend-production.up.railway.app/

## Flujo de comunicación

1. El usuario realiza una acción desde la aplicación Android.
2. Android envía una solicitud a la API REST.
3. El backend valida la solicitud y los permisos.
4. Se realizan las operaciones necesarias sobre la base de datos.
5. El backend devuelve una respuesta JSON.
6. Android procesa y muestra el resultado al usuario.