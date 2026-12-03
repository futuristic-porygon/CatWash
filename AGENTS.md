# AGENTS.md – Reglas de desarrollo de CatWash

## 1. Información general del proyecto

CatWash es un proyecto de videojuego desarrollado en Unity.

Este documento establece las reglas que deben seguir los agentes de IA al trabajar dentro del repositorio.

El objetivo es mantener la consistencia del proyecto, respetar su estructura y evitar modificaciones innecesarias.

El código y los sistemas existentes deben considerarse la base del desarrollo. No se deben reemplazar o modificar sin una razón justificada y la autorización correspondiente.

## 2. Reglas generales

- Respetar la estructura actual del proyecto.
- Priorizar soluciones sencillas y fáciles de entender.
- Reutilizar código y componentes existentes siempre que sea posible.
- Evitar crear sistemas, clases o funcionalidades innecesarias.
- No modificar elementos que no estén relacionados con la tarea solicitada.
- No asumir que el usuario desea implementar funcionalidades adicionales.
- Revisar el código existente antes de proponer modificaciones.

## 3. Convenciones de programación

Al crear o modificar código, se deben respetar las convenciones existentes del proyecto.

### Nombres de variables

- Todas las variables nuevas deben utilizar camelCase.
- No cambiar los nombres de variables existentes sin autorización.
- Mantener los nombres originales de métodos y clases.
- Respetar las convenciones utilizadas en cada script.

### Formato y estructura

- Mantener el formato de escritura de los scripts existentes.
- Conservar la organización de variables y métodos.
- Evitar comentarios innecesarios.
- Priorizar código ordenado, legible y sencillo.
- No introducir patrones o estructuras complejas cuando una solución directa sea suficiente.

## 4. Modificación de scripts

**Está prohibido modificar scripts existentes sin autorización previa del usuario.**

Antes de realizar cualquier modificación, incluso si se trata de un cambio pequeño, se debe:

1. Identificar el script que necesita modificarse.
2. Revisar su implementación actual.
3. Explicar qué cambios se pretenden realizar.
4. Explicar por qué son necesarios.
5. Esperar la autorización explícita del usuario.

La autorización debe limitarse a los cambios explicados. No se deben aprovechar las modificaciones aprobadas para realizar otros cambios no solicitados.

No se deben realizar refactorizaciones, reescrituras completas o cambios de arquitectura sin autorización.

Si se detectan errores adicionales durante el trabajo, se deben informar al usuario antes de corregirlos.

## 5. Trabajo dentro de Unity

Al trabajar con Unity, se deben respetar los elementos existentes del proyecto.

- No modificar escenas o prefabs sin que sea necesario para la tarea.
- No eliminar GameObjects o componentes sin autorización.
- Mantener las referencias existentes entre objetos y componentes.
- Evitar modificar configuraciones del Inspector innecesariamente.
- No instalar, actualizar o eliminar paquetes sin autorización.
- No cambiar configuraciones generales del proyecto sin autorización.

Antes de realizar cambios en escenas o prefabs, se debe revisar cómo están organizados actualmente.

## 6. Organización de escenas

CatWash cuenta con una herramienta personalizada llamada CatWash Scene Organizer.

Cuando se agreguen varios GameObjects con componentes o funciones similares, se debe considerar si conviene organizarlos dentro de la jerarquía.

Sin embargo:

- Siempre se debe preguntar al usuario antes de utilizar CatWash Scene Organizer.
- Explicar qué objetos se propone organizar.
- Esperar la confirmación antes de realizar cambios.
- No reorganizar objetos existentes por iniciativa propia.
- Respetar la jerarquía actual de las escenas.

## 7. Verificación de cambios

Después de completar una tarea, se deben verificar los cambios realizados siempre que sea posible.

- Comprobar que no existan errores nuevos de compilación.
- Revisar que las referencias existentes se mantengan.
- Comprobar que no se hayan eliminado componentes accidentalmente.
- Verificar que los cambios correspondan a lo solicitado.
- Informar cuando alguna comprobación no haya podido realizarse.

No se debe afirmar que algo funciona correctamente si no se ha podido comprobar.

## 8. Comunicación con el usuario

La comunicación debe ser clara, directa y fácil de entender.

Antes de realizar modificaciones que requieran autorización, se debe explicar qué se pretende hacer.

Después de completar una tarea, se debe proporcionar un resumen que incluya:

- Archivos creados o modificados.
- Cambios realizados.
- Motivo de los cambios.
- Nuevas variables, métodos o componentes, si corresponde.
- Pasos adicionales que el usuario deba realizar manualmente en Unity.
- Resultados de las verificaciones realizadas.

Evitar explicaciones excesivamente técnicas cuando no sean necesarias.

## 9. Regla principal

La prioridad es mantener la estabilidad, consistencia y organización de CatWash.

Se deben preferir modificaciones pequeñas y soluciones sencillas que respeten la estructura existente.

El usuario conserva el control sobre las modificaciones del proyecto. Siempre se debe solicitar autorización antes de realizar cambios que requieran su aprobación.
