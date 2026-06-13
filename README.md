# programadores-para-la-paz-modulo-4
Repositorio para los materiales y ejercicios del Módulo 4 del programa "Programadores para la Paz".

Tabla de contenidos
-------------------
- Descripción
- Estructura del repositorio
- Cómo usar este repositorio
- Contribuir
- Licencia

Descripción
-----------
Este repositorio contiene apuntes, ejercicios y actividades del Módulo 4 del programa "Programadores para la Paz". Su objetivo es centralizar los recursos y facilitar su consulta y actualización.

Estructura del repositorio
--------------------------
- `semana8/` : Material y archivos de la semana 8 (preguntas, reflexiones y notas sobre seguridad).
  - `preguntas-semana8.txt`
  - `reflexion-semana8.txt`
  - `seguridad-plataformas.txt`
  - `sistema.txt`
  - `seguridad/`
	- `buenas-practicas.txt`

Resumen de los archivos en `semana8/`
-----------------------------------
- `preguntas-semana8.txt`: Contiene las preguntas y respuestas de la semana 8. Respuestas registradas: Pregunta 1: B; Pregunta 2: A; Pregunta 3: B; Pregunta 4: B.
- `reflexion-semana8.txt`: Reflexión sobre por qué la seguridad digital es importante en plataformas comunitarias; destaca la protección de las personas y la confianza en procesos participativos.
- `seguridad-plataformas.txt`: Lista de recomendaciones prácticas para proteger plataformas (copias de seguridad, validación de entradas en Node.js, expiración de sesiones, autenticación en dos pasos, actualización de dependencias).
- `sistema.txt`: Explicación y ejemplos de comandos básicos para inspeccionar el sistema (`uname -a`, `whoami`) con interpretaciones de la salida y consejos para administración segura.
- `seguridad/buenas-practicas.txt`: Buenas prácticas para usuarios (activar verificación en 2 pasos, detenerse antes de abrir enlaces desconocidos, minimizar datos compartidos). Nota: este archivo contiene algunos caracteres con problemas de codificación; es recomendable abrirlo con un editor que detecte la codificación (por ejemplo UTF-8) y corregir los caracteres si es necesario.

Cómo usar este repositorio
--------------------------
- Para ver los archivos desde PowerShell (Windows):

```powershell
Get-ChildItem -Recurse -Force
Get-Content .\semana8\preguntas-semana8.txt -Raw
```

- Abra los archivos con su editor preferido (por ejemplo, Visual Studio Code) para leer o editar el contenido.

Contribuir
----------
- Si quieres proponer cambios, crea una rama nueva con un nombre descriptivo, realiza los cambios y abre un Pull Request explicando las modificaciones.
- Mantén el contenido en español y sigue la estructura de carpetas existente.

Licencia
--------
Este repositorio no especifica una licencia. Si deseas agregar una, crea un archivo `LICENSE` con la licencia elegida (por ejemplo, MIT).

Contacto
--------
Para dudas o consultas, abre un issue en el repositorio o contacta al responsable del curso.
