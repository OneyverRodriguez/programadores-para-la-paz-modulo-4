# programadores-para-la-paz-modulo-4

Repositorio de materiales, ejercicios y reflexiones del Modulo 4 del programa "Programadores para la Paz".

## Tabla de contenidos

- [Descripcion](#descripcion)
- [Objetivo del repositorio](#objetivo-del-repositorio)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Resumen por semana](#resumen-por-semana)
- [Ejecucion del servidor (semana 9)](#ejecucion-del-servidor-semana-9)
- [Uso rapido en PowerShell](#uso-rapido-en-powershell)
- [Contribuciones](#contribuciones)
- [Licencia](#licencia)
- [Contacto](#contacto)

## Descripcion

Este repositorio centraliza actividades del modulo relacionadas con seguridad digital, administracion basica del sistema y fundamentos de servidores con Node.js y Express.

## Objetivo del repositorio

- Organizar los entregables por semana.
- Facilitar la consulta de respuestas, reflexiones y practicas.
- Mantener una base comun de aprendizaje para trabajo colaborativo.

## Estructura del proyecto

```text
programadores-para-la-paz-modulo-4/
|- README.md
|- semana8/
|  |- preguntas-semana8.txt
|  |- reflexion-semana8.txt
|  |- seguridad-plataformas.txt
|  |- sistema.txt
|  \- seguridad/
|     \- buenas-practicas.txt
\- semana9/
   |- componentes-servidor.txt
   |- ejecucion-servidor.txt
   |- preguntas-semana9.txt
   |- reflexion-semana9.txt
   |- server.js
   |- package.json
   |- package-lock.json
   \- node_modules/
```

## Resumen por semana

### Semana 8

- `semana8/preguntas-semana8.txt`: contiene respuestas del cuestionario (1:B, 2:A, 3:B, 4:B).
- `semana8/reflexion-semana8.txt`: reflexion sobre la importancia de la seguridad digital en comunidades.
- `semana8/seguridad-plataformas.txt`: medidas de proteccion como respaldos, validacion de entradas, expiracion de sesiones, 2FA y actualizacion de dependencias.
- `semana8/sistema.txt`: explicacion de los comandos `uname -a` y `whoami` para entender entorno y usuario activo.
- `semana8/seguridad/buenas-practicas.txt`: recomendaciones para usuarios; el archivo presenta problemas de codificacion en algunos caracteres.

### Semana 9

- `semana9/preguntas-semana9.txt`: respuestas del cuestionario (1:B, 2:B, 3:B, 4:A).
- `semana9/componentes-servidor.txt`: descripcion de componentes clave de un entorno servidor (sistema operativo, Node.js, `server.js`, puerto y logs).
- `semana9/ejecucion-servidor.txt`: registro de ejecucion del servidor y comportamiento de rutas.
- `semana9/reflexion-semana9.txt`: reflexion sobre la importancia de la estabilidad y seguridad en plataformas comunitarias.
- `semana9/server.js`: servidor Express con dos rutas:
  - `GET /` devuelve `Servidor activo y funcionando`.
  - `GET /estado` devuelve un JSON con:
    - `estado: "Servidor funcionando"`
    - `servicio: "API comunitaria"`

## Ejecucion del servidor (semana 9)

Desde la carpeta `semana9/`:

```powershell
npm install
node .\server.js
```

Luego se puede probar en el navegador:

- `http://localhost:3000/`
- `http://localhost:3000/estado`

## Uso rapido en PowerShell

```powershell
Get-ChildItem -Recurse -Force
Get-Content .\semana8\preguntas-semana8.txt -Raw
Get-Content .\semana9\componentes-servidor.txt -Raw
Get-Content .\semana9\ejecucion-servidor.txt -Raw
```

## Contribuciones

- Crear una rama con nombre descriptivo.
- Mantener el contenido en espanol y conservar la estructura de carpetas.
- Abrir un Pull Request explicando el objetivo y el alcance de los cambios.

## Licencia

El repositorio actualmente no incluye archivo de licencia.
Si se desea, se puede agregar un archivo `LICENSE` (por ejemplo, MIT).

## Contacto

Para dudas o mejoras, abrir un issue en el repositorio o contactar al responsable del curso.
