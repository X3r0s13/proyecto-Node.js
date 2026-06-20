# Bitácora de cierre - Semana 9 - Clase 45

## Datos generales

Nombre: David Casanova
Fecha: 19 de junio del 2026
Entorno: GitHub Codespaces
Rama de trabajo: clase-45-cierre-git-integrador

## 1. Verificación de aplicación

Comando usado para levantar la aplicación:

npm start

Respuesta de /estado:

{
  "estado": "activo",
  "mensaje": "La aplicación está disponible"
}

Respuesta de /diagnostico:

{
  "entorno": "development",
  "telegramConfigurado": true,
  "nota": "Esta ruta es de práctica. No muestra tokens ni credenciales."
}

Respuesta de /api/info:

{
  "programa": "Capacitación en Democracia y Tecnología",
  "alias": "Programadores para la Paz",
  "semana": 9,
  "clase": 42,
  "tema": "Seguridad operativa aplicada"
}

## 2. Variables de entorno

¿Qué variables se usaron?

PORT, APP_NAME, APP_ENV, TELEGRAM_BOT_TOKEN y REQUIRE_TELEGRAM.

¿Por qué .env no debe subirse?

Porque contiene información sensible como tokens, claves y configuraciones privadas que podrían comprometer la seguridad de la aplicación.

## 3. Seguridad operativa

¿Qué medidas de seguridad se aplicaron durante la semana?

Uso de variables de entorno para almacenar información sensible, validación del token de Telegram cuando REQUIRE_TELEGRAM está activo, 
ocultamiento del token en consola, protección de credenciales en la ruta /diagnostico y manejo controlado de errores.

## 4. Diagnóstico

¿Qué error simulado se trabajó durante la semana?

El error simulado de la ruta /fallo-controlado.

¿Cómo se corrigió?

Se revisó el mensaje de error generado en consola, se verificó que era un error 
intencional y se comprobó que el resto de las rutas funcionaran correctamente.

## 5. Documentación

¿Qué documento explica el procedimiento de despliegue?

El archivo README.md del proyecto.

## 6. Git

¿Qué aprendí sobre ramas?

Que las ramas permiten desarrollar nuevas funciones o realizar cambios sin afectar la rama principal del proyecto.

¿Qué aprendí sobre stash?

Que git stash permite guardar temporalmente cambios sin hacer commit para retomarlos después.

¿Qué aprendí sobre merge fast-forward?

Que Git integra una rama avanzando el puntero de la rama principal sin crear un commit de merge.

¿Qué aprendí sobre merge no-fast-forward?

Que Git crea un commit de merge para conservar el historial completo de integración.

¿Qué aprendí sobre conflictos?

Que los conflictos ocurren cuando dos ramas modifican la misma parte de un archivo y deben resolverse manualmente.

## 7. Reflexión final

¿Qué fue lo más importante de la Semana 9?

Aprender a aplicar seguridad operativa mediante variables de entorno, proteger información 
sensible y utilizar Git para administrar cambios y resolver problemas de manera organizada.