<html>
<body>
<!--StartFragment--><h1><span>Casos de prueba</span></h1><h2><span>Objetivo</span></h2><p><span>Verificar el correcto funcionamiento de la API REST de SmartBooking, incluyendo autenticación, gestión de usuarios, reservas, consulta de salas y controles de seguridad.</span></p><h2><span>Herramientas utilizadas</span></h2><ul><li><p><span>Postman: diseño y ejecución de solicitudes HTTP.</span></p></li><li><p><span>Newman: ejecución automatizada de la colección.</span></p></li><li><p><span>Railway: entorno de producción utilizado para las pruebas.</span></p></li></ul><h2><span>Casos contemplados</span></h2>
N.º | Caso de prueba | Resultado esperado
-- | -- | --
1 | Inicio de sesión del administrador | Autenticación correcta y obtención de tokens.
2 | Registro de un usuario | Usuario registrado correctamente.
3 | Inicio de sesión del usuario | Autenticación correcta.
4 | Reserva con fecha de fin anterior al inicio | Solicitud rechazada.
5 | Consulta de reservas propias | Se muestran las reservas del usuario autenticado.
6 | Reserva con fecha pasada | Solicitud rechazada.
7 | Registro de un segundo usuario | Segundo usuario registrado correctamente.
8 | Consulta de reservas del segundo usuario | Acceso limitado a sus propias reservas.
9 | Consulta administrativa de usuarios | El administrador puede consultar los usuarios.
10 | Acceso administrativo con usuario común | Acceso denegado.
11 | Consulta sin autenticación | Solicitud rechazada.
12 | Renovación del token | Obtención de un nuevo token de acceso.
13 | Consulta de salas disponibles | Respuesta correcta con las salas.
14 | Intento de cerrar la sesión de otro usuario | Operación rechazada.
15 | Cierre de sesión del administrador | Sesión cerrada correctamente.

<h2><span>Resultado de la ejecución</span></h2><p><span>La colección de pruebas se ejecutó contra el backend desplegado en Railway.</span></p><ul><li><p><span>Pruebas aprobadas: 15.</span></p></li><li><p><span>Pruebas fallidas: 0.</span></p></li><li><p><span>Herramienta de ejecución: Newman.</span></p></li><li><p><span>Reporte generado: </span><code><span>Informe_Pruebas_SmartBooking_Railway.html</span></code><span>.</span></p></li></ul><h2><span>Evidencias</span></h2><p><span>El informe HTML se encuentra en el repositorio del backend:</span></p><p><code><span>documentacion/evidencias/Informe_Pruebas_SmartBooking_Railway.html</span></code></p><p><span>También se conserva la colección de Postman utilizada para ejecutar las pruebas.</span></p><h2><span>Conclusión</span></h2><p><span>Las pruebas ejecutadas permitieron verificar los principales flujos funcionales y controles de seguridad de la API de SmartBooking. En la ejecución documentada, los 15 casos finalizaron correctamente y no se registraron fallos.</span></p><!--EndFragment-->
</body>
</html>