# ingenieria en software
# Axel Galindo Rodriguez
# Git y Github practica3


## Introducción

Durante el desarrollo de la Práctica 3 se emplearon diversos conceptos, mecanismos internos de Git, funcionalidades colaborativas de GitHub y utilidades de línea de comandos para gestionar flujos de trabajo complejos. En este anexo se documenta la investigación técnica de los principales términos y herramientas utilizados.

## Conceptos y mecanismos de Git

***Almacenamiento temporal (Stash)***

Es un mecanismo interno de los sistemas de control de versiones que permite guardar de forma temporal las modificaciones realizadas en el directorio de trabajo y en el área de preparación (staging) dentro de una estructura de pila independiente del historial de ramas. Su utilidad principal radica en poder limpiar el espacio de trabajo para atender tareas urgentes en otra rama sin necesidad de registrar confirmaciones incompletas en el historial.

***Conflicto de fusión (Merge Conflict)***

Ocurre cuando dos líneas de desarrollo (ramas o copias remotas) modifican de manera distinta las mismas líneas de un mismo archivo, o cuando una rama elimina un archivo que otra modificó. Al no poder decidir automáticamente qué versión debe prevalecer, el sistema detiene la fusión e inserta delimitadores visuales (<<<<<<<, ======= y >>>>>>>) para que el desarrollador resuelva manualmente qué contenido conservar.


***Avance rápido (Fast-Forward)***: Sucede cuando la rama de destino no ha recibido nuevas confirmaciones desde el momento en que se creó la rama que se desea integrar. El puntero de la rama simplemente avanza hacia adelante hasta la última confirmación sin generar un registro de fusión adicional.

***Fusión a tres vías (Three-Way Merge)***: Sucede cuando ambas ramas han evolucionado de forma paralela con confirmaciones independientes. Git identifica el ancestro común más reciente entre ambas ramas y combina sus cambios generando una nueva confirmación de fusión con dos antecedentes.

***Etiquetas anotadas (Annotated Tags)***

Son referencias permanentes en el historial de un repositorio que marcan puntos específicos de gran relevancia, como el lanzamiento de una versión estable (v1.0 o v1.1). A diferencia de las etiquetas ligeras, las etiquetas anotadas se almacenan como objetos completos dentro de la base de datos de Git, registrando el nombre del autor, la fecha de creación y un mensaje descriptivo.

***Bifurcación (Fork)***

Es una copia completa e independiente de un repositorio ajeno alojada dentro de la cuenta personal de otro usuario en GitHub. Permite experimentar, corregir errores o desarrollar nuevas funcionalidades sin contar con permisos de escritura en el proyecto original.

***Repositorios remotos origin y upstream***

En flujos de trabajo basados en bifurcaciones se utilizan dos nombres por convención para diferenciar las conexiones remotas:

origin: Apunta a la copia personal del repositorio en GitHub (donde el usuario tiene permisos totales de lectura y escritura).

upstream: Apunta al repositorio original del cual se derivó la bifurcación (utilizado como fuente de referencia para descargar actualizaciones oficiales y enviar propuestas de cambio).

***Solicitud de extracción (Pull Request — PR)***

Es una funcionalidad colaborativa de plataformas como GitHub que permite proponer la integración de cambios realizados en una rama o bifurcación hacia una rama principal. Facilita la revisión de diferencias línea por línea, la discusión técnica entre colaboradores, la verificación automática de conflictos y la aprobación controlada antes de fusionar el código.

***Token de Acceso Personal (Personal Access Token — PAT)***

Es una credencial criptográfica de autenticación que sustituye el uso de contraseñas tradicionales al operar con repositorios remotos desde la terminal mediante el protocolo HTTPS. Permite restringir los permisos otorgados (como acceso exclusivo a repositorios) y definir fechas de caducidad para reforzar la seguridad de la cuenta.

