# ingenieria en software
# Axel Galindo Rodriguez
# Git y Github practica3

## 1. Introducción

En el desarrollo colaborativo de software mediante sistemas de control de versiones distribuidos, es habitual que varios integrantes modifiquen de manera simultánea los mismos archivos o que surjan correcciones urgentes mientras una tarea se encuentra inconclusa. En esta práctica se aplican flujos intermedios y avanzados de control de versiones para resguardar cambios temporales sin contaminar el historial de confirmaciones, provocar y resolver conflictos de fusión de forma controlada, sincronizar repositorios locales con remotos, contribuir a proyectos externos mediante copias bifurcadas y solicitudes de extracción, y etiquetar versiones estables del proyecto.

## 2. Desarrollo

### Parte A.

#### Paso 1.

Se ingresó al directorio del proyecto, se seleccionó la rama principal, se descargaron las últimas actualizaciones remotas y se verificó que el espacio de trabajo no tuviera modificaciones pendientes.
```bash
cd practica-git
git switch master
git pull
git status
```

Imagen:<img src="img/Captura desde 2026-12-01 18-54-20.png">

[Inserta aquí tu captura de pantalla del Paso 1 de la Parte A]

#### Paso 2.

Se agregó una nueva línea de borrador al final del archivo de pendientes y se consultó el estado del repositorio para confirmar que el cambio aún no estaba preparado ni guardado en el historial.
```bash
echo "- Tarea a medias (borrador)" >> pendientes.md
git status
```
Imagen:<img src="img/Captura desde 2026-12-01 18-55-05.png">

#### Paso 3.

Para evitar confirmar un avance incompleto, se resguardó la modificación dentro de la pila temporal asignándole un nombre descriptivo y posteriormente se verificó tanto el estado limpio del directorio como el listado de elementos almacenados.
```bash
git stash push -m "borrador de tareas"
git status
git stash list
```

#### Paso 4.

Se creó y activó una rama secundaria para atender una corrección urgente en el archivo de presentación, se registró el nombre del autor, se confirmó el cambio y se integró nuevamente en la rama principal.
```bash
git switch -c corrige-readme
echo "Autor: Axel Galindo Rodriguez" >> README.md
git add README.md
git commit -m "Agrega autor al README"
git switch master
git merge corrige-readme
```
Imagen:<img src="img/Captura desde 2026-12-01 18-57-31.png">

#### Paso 5.

Una vez atendida la urgencia, se extrajo el borrador desde la pila temporal, se inspeccionó el contenido restaurado, se confirmó la tarea terminada y se subieron los cambios al repositorio remoto.
```bash
git stash pop
git status
cat pendientes.md
git add .
git commit -m "Agrega tarea pendiente"
git push
```
Imagen:<img src="img/Captura desde 2026-12-01 18-58-03.png">

### Parte B.

#### Paso 1.

Desde la rama principal se crearon dos ramas paralelas independientes y en cada una se modificó la primera línea del archivo de pendientes con un encabezado distinto, registrando cada cambio en su respectiva rama.
```bash
git switch master
git switch -c version-a
sed -i.bak '1s/.*/# Lista de pendientes (versión A)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión A"
```
```bash
git switch master
git switch -c version-b
sed -i.bak '1s/.*/# Pendientes del proyecto (versión B)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión B"
```
Imagen:<img src="img/Captura desde 2026-12-01 19-00-56.png">
Imagen:<img src="img/Captura desde 2026-12-01 19-01-54.png">
Imagen:<img src="img/Captura desde 2026-12-01 19-02-36.png">
#### Paso 2. 

Se regresó a la rama principal y se integró la primera rama creada para incorporar su cambio al historial principal mediante una fusión de avance rápido.
```bash
git switch master
git merge version-a
```
Imagen:<img src="img/Captura desde 2026-12-01 19-03-45.png">

#### Paso 3.

Se intentó integrar la segunda rama sobre la rama principal, provocando que ambas modificaciones colisionaran en la misma línea y detuvieran el proceso.
```bash
git merge version-b
```
Imagen:<img src="img/Captura desde 2026-12-01 19-04-10.png">

#### Paso 4.

Se consultó el estado del repositorio y se visualizó el contenido del archivo afectado para identificar los delimitadores que separan la versión actual de la versión entrante.
```bash
git status
cat pendientes.md
```
Imagen:<img src="img/Captura desde 2026-12-01 19-05-24.png">

#### Paso 5.

Se abrió el archivo de pendientes en el editor, se redactó un encabezado definitivo unificado y se eliminaron por completo las tres marcas de conflicto.

# Lista de pendientes del proyecto

#### Paso 6.

Se añadió el archivo corregido al área de preparación, se registró la confirmación de fusión, se visualizó el gráfico de ramas, se eliminaron las ramas temporales y se subió el resultado a GitHub.
```bash
git add pendientes.md
git commit -m "Resuelve conflicto de título en pendientes"
git log --oneline --graph
git branch -d version-a version-b
git push
```
Imagen:<img src="img/Captura desde 2026-12-01 19-21-39.png">

### Parte C.

#### Paso 1.

Se salió del directorio actual y se clonó el repositorio remoto en una segunda carpeta independiente para simular el entorno de trabajo de una compañera.
```bash
cd ..
git clone https://github.com/bugg125/Practica-git.git practica-git-companero
cd practica-git-companero
```
Imagen:<img src="img/Captura desde 2026-12-01 19-26-07.png">
Imagen:<img src="img/Captura desde 2026-12-01 19-26-43.png">

#### Paso 2.

Desde la segunda copia se añadió una nueva tarea al archivo de pendientes, se registró la confirmación y se envió al servidor remoto.
```bash
echo "- Revisar documentación de GitHub" >> pendientes.md
git add .
git commit -m "Compañera: agrega tarea de documentación"
git push
```
Imagen:<img src="img/Captura desde 2026-12-01 19-31-12.png">

#### Paso 3.

Se regresó a la carpeta original del proyecto y se revisaron las últimas confirmaciones locales para comprobar que el cambio remoto aún no aparecía.
```bash
cd ../practica-git
git log --oneline -3
```
Imagen:<img src="img/Captura desde 2026-12-01 19-32-11.png">

#### Paso 4.

Se descargó la información de seguimiento remoto sin modificar los archivos locales y se comparó el historial local contra la referencia remota.
```bash
git fetch
git log --oneline master..origin/master
```
Imagen:<img src="img/Captura desde 2026-12-01 19-33-07.png">

#### Paso 5.

Se integraron las actualizaciones remotas en la rama local y se verificó el contenido del archivo de pendientes.
```bash
git pull
cat pendientes.md
```
Imagen:<img src="img/Captura desde 2026-12-01 19-35-55.png">

#### Paso 6.

Se subió una nueva tarea desde la copia de la compañera y, sin descargar previamente ese cambio, se intentó subir otra tarea desde la copia original, provocando un rechazo de envío que posteriormente se resolvió integrando los cambios remotos y fusionando ambas líneas.
```bash
cd ../practica-git-companera
echo "- Tarea de la compañera 2" >> pendientes.md
git add . && git commit -m "Compañera: tarea 2" && git push
```
```bash
cd ../practica-git
echo "- Tarea mía 2" >> pendientes.md
git add . && git commit -m "Agrega mi tarea 2"
git push
git pull --no-rebase
git add pendientes.md
git commit -m "Fusiona tareas de ambos"
git push
```
Imagen:<img src="img/Captura desde 2026-12-01 19-37-49.png">

###Parte D.

#### Paso 1.

Desde la interfaz web de GitHub se ingresó al repositorio oficial de pruebas octocat/Spoon-Knife y se creó una copia personal dentro de la cuenta bugg125.

Imagen:<img src="img/Captura desde 2026-12-01 19-46-35.png">

#### Paso 2.

Se regresó al directorio personal del usuario, se clonó la copia bifurcada y se ingresó a la carpeta del proyecto.
```bash
cd ~
git clone https://github.com/bugg125/Spoon-Knife.git
cd Spoon-knife
```
Imagen:<img src="img/Captura desde 2026-12-01 19-48-23.png">

#### Paso 3. 

Se registró la dirección del repositorio original como fuente secundaria de seguimiento y se verificaron las conexiones remotas configuradas.
```bash
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```
Imagen:<img src="img/Captura desde 2026-12-01 19-49-00.png">

#### Paso 4. 

Se creó una rama temática de contribución, se generó un archivo de saludo personalizado, se registró en el historial y se subió a la bifurcación en GitHub autenticando mediante token personal.
```bash
git switch -c mi-primera-contribucion
echo "hola, soy AXEL y estoy practicando Git" > saludo.txt
git add saludo.txt
git commit -m "agrega saludo de practica"
git push -u origin mi-primera-contribucion
```
Imagen:<img src="img/Captura desde 2026-12-01 19-50-01.png">

#### Paso 5. 

Desde la interfaz web de GitHub se abrió una solicitud de extracción comparando la rama de contribución propia contra la rama principal del repositorio original octocat/Spoon-Knife.

#### Paso 6.

Se regresó a la rama principal local, se descargaron las actualizaciones de la fuente original, se fusionaron localmente y se sincronizó la bifurcación en GitHub.
```bash
git switch main
git fetch upstream
git merge upstream/main
git push origin main
```
Imagen:<img src="img/Captura desde 2026-12-01 19-52-38.png">

### Parte E.

Se regresó al repositorio principal de la práctica, se creó una etiqueta anotada para marcar la primera versión estable del proyecto y se publicó en GitHub.
```bash
cd ~/practica-git
git tag -a v1.0 -m "Primera versión estable"
git tag
git push origin v1.0
```
Imagen:<img src="img/Captura desde 2026-12-01 19-56-11.png">

### Ejercicio Final. Flujo integrador y versión v1.1

#### Paso 1.

Se creó la rama final desde la rama principal y se realizaron tres modificaciones independientes en tres archivos distintos (README.md, pendientes.md y notas.md), registrando una confirmación individual por cada archivo.
```bash
git switch master
git switch -c final

echo "Actualización en rama final" >> README.md
git add README.md
git commit -m "Actualiza README en rama final"

echo "- Tarea agregada en rama final" >> pendientes.md
git add pendientes.md
git commit -m "Actualiza pendientes en rama final"

echo "# Notas de la versión 1.1" > notas.md
git add notas.md
git commit -m "Crea notas.md en rama final"
```
Imagen:<img src="img/Captura desde 2026-12-01 19-57-42.png">

#### Paso 2.

Se creó una rama secundaria que modificó el mismo archivo notas.md, se intentó fusionarla dentro de la rama final para provocar un conflicto y posteriormente se resolvió conservando ambos contenidos y eliminando la rama temporal.
```bash
git switch master
git switch -c rama-conflicto
echo "# Notas modificadas desde rama-conflicto" > notas.md
git add notas.md
git commit -m "Modifica notas.md en rama-conflicto"

git switch final
git merge rama-conflicto

printf "# Notas de la versión 1.1\n# Notas modificadas desde rama-conflicto\n" > notas.md
git add notas.md
git commit -m "Resuelve conflicto en notas.md"
git branch -d rama-conflicto
```
Imagen:<img src="img/Captura desde 2026-12-01 19-58-50.png">

#### Paso 3.

Se inició una edición en curso dentro de la rama final, se resguardó en la pila temporal para aplicar una corrección urgente en la rama principal, y finalmente se recuperó y confirmó el avance en la rama final.
```bash
echo "Avance temporal antes de atender urgencia" >> notas.md
git stash push -m "avance temporal en notas"

git switch master
echo "Corrección urgente en producción" >> README.md
git add README.md
git commit -m "Corrige urgencia en master"
git push origin master

git switch final
git stash pop
git add notas.md
git commit -m "Finaliza cambios tras recuperar stash"
```
Imagen:<img src="img/Captura desde 2026-12-01 19-59-51.png">

#### Paso 4.

Se subió la rama final a GitHub, se abrió la solicitud de extracción hacia la rama principal, se resolvió el conflicto de integración en el archivo de presentación y se confirmó la fusión desde la plataforma web.
```bash
git push -u origin final
```
#### Paso 5.

Se actualizó la rama principal local con el resultado de la fusión, se creó la etiqueta anotada correspondiente a la versión v1.1 y se publicó en GitHub.
```bash
git switch master
git pull origin master
git tag -a v1.1 -m "Versión 1.1"
git push origin v1.1
```
Imagen:<img src="img/Captura desde 2026-12-01 20-00-29.png">

## 3. Conclusiones

El uso del almacenamiento temporal permite pausar tareas inconclusas y cambiar de rama de manera limpia para atender urgencias sin contaminar el historial con confirmaciones incompletas.

Comprender las marcas de conflicto y la estructura de las fusiones garantiza la integración segura de cambios concurrentes sin pérdida de código ni errores de sintaxis residuales.

Inspeccionar las actualizaciones remotas antes de integrarlas evita sobrescribir el trabajo de otros colaboradores y facilita la sincronización ordenada en equipos de desarrollo.

El flujo basado en copias bifurcadas, ramas temáticas, solicitudes de extracción y etiquetado semántico de versiones proporciona trazabilidad, revisión previa y control profesional sobre cada entrega del proyecto.

