# Informe de revisión funcional exploratoria de la demo

**Proyecto:** Aplicación Móvil de Organización Personal  
**Asignatura:** Human-Computer Interaction — FIUNI  
**Fecha de revisión original:** 15/12/2026  
**Demo revisada:** https://sebastianjhuliano.github.io/Prototipo/  
**Versión de código contrastada:** [`8ef271d` — implementación de la demo](https://github.com/sebastianJhuliano/Prototipo/blob/8ef271da495e528552c05f3f70a223f0f6a1eb4c/index.html)

## 1. Objetivo

Revisar los flujos principales del prototipo publicado para comprobar qué acciones están implementadas, cómo responde la interfaz y qué limitaciones técnicas conviene atender antes de una siguiente iteración.

## 2. Alcance y método

Se realizó una revisión funcional de las pantallas, controles, validaciones, navegación y lógica implementada en el prototipo. Se organizaron los escenarios según las tareas centrales del producto: crear, consultar, priorizar, editar, completar y eliminar tareas.

Este informe documenta la inspección técnica de la versión original evaluada, complementada con un contraste de su código fuente. La [versión mejorada de la demo](../demo/) incorpora las correcciones de calendario y edición descritas en el portafolio. La prueba con usuarios se documenta en el [anexo 8](08-prueba-usabilidad-demo.pdf).

## 3. Escenarios revisados

| Escenario | Comportamiento implementado | Evaluación |
|---|---|---|
| Crear una tarea manualmente | Permite ingresar nombre y fecha límite, seleccionar dificultad y configurar un aviso. Valida nombre y fecha y guarda la tarea en el navegador. | Implementado; validaciones básicas. |
| Consultar tareas en Hoy | Separa todas las tareas pendientes y completadas, ordena las pendientes primero por dificultad y luego por fecha límite, y destaca la primera. | Parcial; la lista y el progreso incluyen todas las fechas. El criterio de recomendación se basa en reglas fijas. |
| Consultar calendario | Permite cambiar de mes, seleccionar una fecha y consultar las tareas asociadas. | Parcial; la fecha de referencia corresponde al 26/10/2026 y el calendario se abre en octubre de 2026. |
| Buscar una tarea por nombre | Hay un ícono de lupa en el encabezado de Hoy. La navegación disponible permite localizar tareas recorriendo la lista o el calendario por fecha. | La lupa es un elemento visual sin acción de búsqueda. |
| Configurar un aviso | Ofrece opciones sin aviso, uno o dos días antes y una fecha elegida. Los avisos tienen una hora fija de 9:00. | Parcial; guarda la preferencia y representa la alerta y la acción de posponer dentro de la interfaz. |
| Crear a partir de una descripción | Interpreta palabras clave y referencias sencillas a fechas para proponer título, fecha y dificultad. | Parcial; puede fallar con expresiones complejas o varios pendientes en un mismo texto. |
| Editar una tarea | Abre el formulario con los datos existentes y actualiza la tarea al guardar. | Implementado. |
| Corregir dificultad o prioridad | Permite seleccionar Alta, Media o Baja desde el formulario o desde el detalle, y corregir la prioridad sugerida por el asistente. | Implementado. La dificultad y la prioridad utilizan el mismo valor interno, aunque se presentan con nombres distintos. |
| Marcar como completada | Cambia el estado, actualiza las vistas y el indicador de progreso y guarda el cambio. | Implementado. |
| Eliminar una tarea | Solicita confirmación antes de quitar el registro. | Implementado. |

## 4. Hallazgos y prioridades

### 4.1 Fecha de referencia fija — impacto alto

La implementación utiliza la fecha 2026-10-26 como referencia para la vista Hoy, el calendario inicial y los cálculos de fechas sugeridas. Las tareas de ejemplo también pertenecen a octubre de 2026. Al utilizar la demo en otra fecha, las referencias relativas pueden quedar desactualizadas.

**Recomendación:** obtener la fecha actual del dispositivo, ajustar el año y la fecha inicial del calendario, generar las tareas de ejemplo con fechas relativas y definir si Hoy debe mostrar el progreso del día o el progreso global.

### 4.2 Interpretación limitada de descripciones — impacto medio

La creación asistida utiliza reglas locales, palabras clave y reconocimiento sencillo de fechas. No interpreta de manera robusta cualquier expresión ni separa necesariamente varios pendientes de una descripción larga.

**Recomendación:** incorporar ejemplos, sugerir que se describa una tarea por vez y permitir revisar y corregir todos los campos antes de guardar.

### 4.3 Avisos dentro de la interfaz — impacto medio

Las opciones de aviso se guardan en la tarea y existe una pantalla para simular una alerta. Sin embargo, el prototipo no programa notificaciones nativas del dispositivo. La acción de posponer muestra retroalimentación dentro de la aplicación, pero no modifica una alarma del sistema.

**Recomendación:** aclarar el alcance de la simulación o integrar notificaciones del sistema en una versión futura.

### 4.4 Área de interacción para completar — impacto bajo

La tarjeta muestra un checkbox específico para cambiar el estado. El texto del nombre de la tarea no activa por sí mismo la acción de completado.

**Recomendación:** ampliar el área táctil del control o hacer más visible la acción de completar.

### 4.5 Almacenamiento local — impacto medio

Las tareas se guardan mediante el almacenamiento local del navegador. Esto permite conservar los datos en el mismo navegador, pero no sincroniza información entre dispositivos.

**Recomendación:** evaluar almacenamiento con copia de seguridad y sincronización si el alcance del producto lo requiere.

### 4.6 Localización de tareas y edición de dificultad — prioridad de diseño

La lupa del encabezado de Hoy carece de una acción de búsqueda. En el calendario, la consulta se realiza por fecha y la tarjeta presenta la acción Ver detalle. En la pantalla de detalle, Dificultad tiene una acción Cambiar que abre una pantalla titulada Cambiar prioridad. Estas decisiones ofrecen pistas para revisar la claridad de la navegación y de los términos usados.

**Mejoras implementadas en la versión posterior a la prueba:** búsqueda por nombre, acceso directo a la fecha de cada resultado, fecha inicial dinámica, botón Hoy, acción Editar tarea en el calendario, etiqueta Cambiar dificultad y confirmación al aplicar el cambio. Las correcciones se relacionan con los resultados de P2 y P4 del anexo 8 y se verificaron funcionalmente en el navegador. Véase la [comparación antes/después](../index.html#prueba-demo).

## 5. Evidencias visuales

Las siguientes imágenes del prototipo de alta fidelidad sirven como referencias del diseño de las pantallas:

- [Vista Hoy](../img/af-t1-hoy.jpg).
- [Formulario de nueva tarea](../img/af-t1-nueva-tarea.jpg).
- [Calendario](../img/af-t2-calendario.jpg).
- [Edición de tarea](../img/af-t4-editar.jpg).
- [Aviso de tarea](../img/af-t3-aviso-sonando.jpg).
- [Cambio de prioridad](../img/af-t6-cambiar-prioridad.jpg).

La evidencia de implementación puede consultarse en la [demo publicada](https://sebastianjhuliano.github.io/Prototipo/) y en su [código fuente de referencia](https://github.com/sebastianJhuliano/Prototipo/blob/8ef271da495e528552c05f3f70a223f0f6a1eb4c/index.html).

## 6. Alcance de las métricas

Los resultados de la prueba de usabilidad complementan la inspección: 18 de 20 intentos se completaron sin ayuda, la facilidad media fue de 6,15/7 y el SUS medio fue de 86/100. P2 requirió asistencia para localizar la exposición en el calendario y P4 para cambiar su dificultad. Ambos flujos registraron un error cada uno. P1, P4 y P5 también sugirieron mejorar la búsqueda.

Estas observaciones orientan la revisión de la navegación, búsqueda y edición. Los detalles de los veinte intentos, las respuestas SUS y las propuestas se encuentran en el [anexo de la prueba de usabilidad](08-prueba-usabilidad-demo.pdf).

## 7. Conclusión

La demo implementa los flujos principales de creación, consulta, edición, priorización, completado y eliminación de tareas. La revisión técnica y las sesiones con usuarios orientaron las correcciones de calendario, búsqueda por nombre y edición de dificultad que se implementaron en la versión mejorada. La fecha fija de referencia, los avisos simulados, la interpretación automática por reglas y el almacenamiento local describen el alcance del prototipo.
