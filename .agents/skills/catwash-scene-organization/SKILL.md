---
name: catwash-scene-organization
description: Utilizar cuando el usuario solicite crear, mover, agrupar, organizar o limpiar GameObjects en las escenas de CatWash, o cuando solicite utilizar CatWash Scene Organizer.
---

# Organización de escenas de CatWash

## 1. Objetivo de la Skill

Esta Skill establece el procedimiento para trabajar con las jerarquías de las escenas de Unity dentro del proyecto CatWash.

Su objetivo es facilitar la organización de GameObjects sin alterar accidentalmente la estructura, los componentes o el funcionamiento de las escenas existentes.

Antes de realizar cualquier modificación, se deben respetar las reglas generales establecidas en el archivo `AGENTS.md`.

Si existen dudas sobre la intención del usuario, se debe preguntar antes de continuar.

## 2. Información del proyecto CatWash

- Comprueba `ProjectSettings/ProjectVersion.txt` al inicio de cada tarea. La versión puede cambiar. Al momento de crear esta Skill, el proyecto utiliza Unity `6000.6.8f1`.
- El proyecto utiliza URP. Actualmente, `Packages/manifest.json` incluye `com.unity.render-pipelines.universal` en la versión `17.0.4`.
- Las escenas se encuentran en `Assets/Scenes/`:
  - `Main Menu.unity`
  - `Main.unity`
  - `Tutorial.unity`
  - `Credits.unity`
  - `Victoria.unity`
- Otras carpetas relevantes incluyen `Assets/Prefabs/`, `Assets/Settings/` y `Assets/Script/`.
- Los scripts de gameplay están organizados en `Assets/Script/Cat/`, `NPC/`, `Player/`, `UI & Managers/` y `Particulas/`.
- Los nombres existentes mezclan español, inglés y nombres de modelos importados. Conserva los nombres existentes y utiliza los nombres proporcionados por el usuario. Si se necesita un nombre nuevo y no está especificado, pregunta antes de continuar.
- Pueden existir cambios previos realizados por el usuario. Inspecciona primero el estado de Git y conserva todos los cambios que estén fuera del alcance de la tarea solicitada.

## 3. CatWash Scene Organizer

El proyecto cuenta con una herramienta personalizada llamada **CatWash Scene Organizer**.

Ubicación del script:

`Assets/Editor/CatWashSceneOrganizer.cs`

Es una ventana nativa `EditorWindow` que utiliza UI Toolkit y se abre desde:

**Tools > CatWash > Scene Organizer**

### Características del plugin

La herramienta permite:

- Mostrar los GameObjects seleccionados y su cantidad.
- Visualizar una lista desplazable de los objetos seleccionados.
- Escribir el nombre del nuevo objeto padre.
- Mostrar mensajes de validación.
- Crear un nuevo objeto padre mediante el botón **Create Parent & Organize**.

El plugin filtra los assets persistentes de la ventana Project.

### Procedimiento para utilizar el plugin

**IMPORTANTE: Nunca utilices CatWash Scene Organizer sin preguntar primero al usuario y recibir su autorización explícita.**

Cuando identifiques que varios objetos podrían organizarse bajo un mismo padre:

1. Explica qué objetos propones agrupar y por qué.
2. Pregunta al usuario si desea realizar la organización.
3. Espera su confirmación.
4. Abre la escena correspondiente y selecciona únicamente los GameObjects autorizados.
5. Comprueba que la cantidad y los nombres mostrados por el plugin coincidan con los objetos solicitados.
6. Escribe el nombre exacto que el usuario haya especificado para el nuevo objeto padre.
7. Si el nombre no está claro, pregunta antes de continuar.
8. Presiona **Create Parent & Organize** únicamente después de confirmar que la selección es correcta.
9. Verifica el resultado en la escena.

El plugin elimina los espacios en blanco al principio y al final del nombre. No utilices el nombre predeterminado `New Parent` como convención cuando el nombre deseado no esté claro.

### Comportamiento del plugin

- Crea un nuevo GameObject raíz en la escena activa.
- Registra su creación y los cambios de parentesco mediante el sistema Undo de Unity.
- Coloca cada objeto seleccionado directamente debajo del nuevo padre.
- Agrupa las operaciones en una sola acción de Undo.
- Selecciona el nuevo objeto padre al finalizar.

El nuevo objeto padre comienza con el Transform predeterminado de un objeto raíz.

`Undo.SetTransformParent` utiliza el comportamiento de asignación de parentesco de Unity, que conserva el transform del objeto en el espacio del mundo al cambiar su padre. Verifica este comportamiento después de organizar los objetos.

### Consideraciones importantes

- Si se seleccionan tanto un objeto padre como uno de sus descendientes, el plugin convierte a ambos en hijos directos del nuevo grupo. Esto separa al descendiente seleccionado de su antiguo padre.
- Si la selección incluye objetos de distintas escenas, no utilices el plugin a menos que el usuario haya solicitado explícitamente ese resultado.
- Comprueba siempre a qué escena pertenece cada objeto.
- La operación se puede deshacer con `Ctrl + Z` como una sola acción agrupada.
- No modifiques el código del plugin durante una tarea de organización de escenas, a menos que el usuario también solicite explícitamente modificarlo.

## 4. Flujo de trabajo para modificar escenas

### Antes de realizar cambios

1. Confirma la carpeta raíz del repositorio, la versión actual de Unity, la escena activa y las escenas y objetos específicos incluidos en la tarea.
2. Lee los archivos `AGENTS.md` aplicables e inspecciona `git status`.
3. Conserva los cambios existentes del usuario que no estén relacionados con la tarea.
4. Inspecciona el Hierarchy real, incluyendo:
   - Relaciones padre-hijo.
   - Nombres de los objetos.
   - Estados de activación.
   - Componentes asociados.
   - Estado de prefab.
   - Referencias relevantes para la solicitud.
5. Da preferencia al Unity Editor o a herramientas disponibles para trabajar con escenas antes que a modificar directamente archivos `.unity` serializados en YAML.
6. Aclara cualquier instrucción ambigua antes de actuar.

La palabra "limpiar" no tiene un significado establecido en CatWash. Pregunta si el usuario se refiere a agrupar objetos, renombrarlos, eliminar objetos vacíos, borrar objetos específicos o realizar alguna otra acción.

Nunca interpretes "limpiar" como una autorización para borrar elementos.

Antes de agrupar objetos, confirma:

- El nombre del nuevo objeto padre.
- Qué objetos deben incluirse.
- Si los objetos que ya tienen otros padres deben conservar su estructura interna.
- Si se incluyen objetos de varias escenas.
- Si existe alguna preferencia sobre el orden de los objetos entre sus hermanos.

### Durante los cambios

- Realiza únicamente los cambios solicitados en la jerarquía.
- Conserva los nombres, componentes, referencias serializadas, estados de activación, conexiones con prefabs y orden entre hermanos siempre que sea posible.
- Da preferencia a CatWash Scene Organizer para operaciones sencillas en las que se solicite agrupar objetos seleccionados debajo de un nuevo objeto padre.
- Para otras operaciones de jerarquía, utiliza la acción nativa más sencilla de Unity que corresponda.
- Utiliza el sistema Undo de Unity para cada cambio en objetos o en la jerarquía.
- No agregues sistemas auxiliares ni paquetes para tareas rutinarias de organización.
- No muevas objetos entre escenas, desempaquetes instancias de prefabs, edites assets de prefabs ni cambies transforms intencionalmente, a menos que el usuario lo solicite explícitamente.

Si el resultado requiere eliminar, renombrar, desactivar, reemplazar o modificar componentes de algún objeto, solicita instrucciones explícitas sobre cuáles objetos y qué cambios deben realizarse.

## 5. Verificación antes de finalizar

Después de realizar cualquier modificación, comprueba lo siguiente:

- Que se modificó la escena correcta.
- Que únicamente los objetos previstos quedaron debajo del nuevo objeto padre.
- Que la posición, rotación y escala de cada objeto afectado se conservaron en el espacio del mundo.
- Que las matrices de transformación en el espacio del mundo se mantengan cuando existan padres con rotaciones o escalas no uniformes.
- Que la cantidad y los nombres de los objetos sigan siendo los esperados.
- Que sus componentes, estados de activación, conexiones con prefabs y referencias se mantengan.
- Que ningún objeto ajeno a la solicitud haya terminado como hijo o hermano inesperadamente.
- Que no existan errores o advertencias nuevos relacionados con la operación en la consola de Unity.

No afirmes que realizaste una comprobación de ejecución o compilación si realmente no la llevaste a cabo.

### Git y guardado de escenas

- Revisa `git status` y los cambios del diff.
- Informa únicamente los cambios solicitados en la escena.
- Guarda solamente la escena que el usuario haya autorizado explícitamente.
- No guardes otras escenas que tengan cambios pendientes.
- Si Unity muestra una solicitud inesperada para guardar una escena o un prefab, detente y pregunta al usuario antes de elegir.

### Informe final

Al terminar, resume:

- Qué escena fue modificada.
- Qué objetos fueron organizados.
- Cómo funciona Undo para la operación realizada.
- Qué verificaciones se llevaron a cabo.
- Qué aspectos todavía no pudieron confirmarse.

## 6. Restricciones

Nunca realices las siguientes acciones sin autorización explícita:

- Modificar escenas que no estén incluidas en la solicitud.
- Modificar scripts de gameplay, materiales, texturas, audio, fuentes u otros assets ajenos a la tarea.
- Eliminar, renombrar o desactivar GameObjects.
- Quitar o reemplazar componentes.
- Realizar tareas de limpieza basadas en suposiciones.
- Alterar relaciones existentes en la jerarquía más allá de lo necesario para la organización solicitada.
- Separar objetos descendientes seleccionados de sus antiguos padres sin haber explicado previamente esa consecuencia.
- Modificar transforms, pertenencia a escenas, overrides de prefabs, referencias a assets u orden entre hermanos cuando no se haya especificado.
- Instalar o actualizar paquetes.
- Modificar Project Settings o la estructura de carpetas.
- Modificar la implementación de CatWash Scene Organizer durante una tarea de organización.
- Descartar cambios existentes del usuario o alterar el historial de Git.

## 7. Regla principal

La organización de escenas debe facilitar el mantenimiento del proyecto sin alterar su funcionamiento.

La IA debe analizar y proponer mejoras, pero nunca debe asumir que tiene autorización para realizarlas.

**Siempre pregunta antes de organizar objetos con CatWash Scene Organizer y espera la confirmación del usuario antes de modificar la jerarquía.**
