# Informe de revisión funcional exploratoria de la demo

**Proyecto:** Aplicación Móvil de Organización Personal  
**Asignatura:** Human-Computer Interaction — FIUNI  
**Fecha de revisión:** 15/12/2026  
**Demo revisada:** https://sebastianjhuliano.github.io/Prototipo/

## 1. Objetivo

Revisar los flujos principales del prototipo publicado para comprobar qué acciones están implementadas, cómo responde la interfaz y qué limitaciones técnicas conviene atender antes de una siguiente iteración.

## 2. Alcance y método

Se realizó una revisión funcional de las pantallas, controles, validaciones, navegación y lógica implementada en el prototipo. Se organizaron los escenarios según las tareas centrales del producto: crear, consultar, priorizar, editar, completar y eliminar tareas.

Esta revisión es una inspección de la implementación. No equivale a una prueba moderada con participantes. No se dispone de registros verificables de sesiones con usuarios para esta versión; por eso no se informan tasas de éxito de participantes, tiempos de ejecución, errores observados, SEQ ni SUS.

## 3. Escenarios revisados

| Escenario | Comportamiento implementado | Evaluación |
|---|---|---|
| Crear una tarea manualmente | Permite ingresar nombre y fecha límite, seleccionar dificultad y configurar un aviso. Valida nombre y fecha y guarda la tarea en el navegador. | Implementado; validaciones básicas. |
| Consultar tareas del día | Separa pendientes y completadas, ordena las pendientes por dificultad y fecha y destaca la primera. | Parcial; el orden se basa en reglas fijas y no explica el criterio de recomendación. |
| Consultar calendario | Permite cambiar de mes, seleccionar una fecha y consultar las tareas asociadas. | Parcial; la fecha de referencia está fijada en 26/10/2026. |
| Configurar un aviso | Ofrece opciones sin aviso, uno o dos días antes y una fecha elegida. | Parcial; guarda la preferencia, pero no programa notificaciones nativas. La alerta y la acción de posponer son simuladas dentro de la interfaz. |
| Crear a partir de una descripción | Interpreta palabras clave y referencias sencillas a fechas para proponer título, fecha y dificultad. | Parcial; puede fallar con expresiones complejas o varios pendientes en un mismo texto. |
| Editar una tarea | Abre el formulario con los datos existentes y actualiza la tarea al guardar. | Implementado. |
| Corregir dificultad o prioridad | Permite seleccionar Alta, Media o Baja y aplicar el cambio. | Implementado. |
| Marcar como completada | Cambia el estado, actualiza las vistas y el indicador de progreso y guarda el cambio. | Implementado. |
| Eliminar una tarea | Solicita confirmación antes de quitar el registro. | Implementado. |

## 4. Hallazgos y prioridades

### 4.1 Fecha de referencia fija — impacto alto

La implementación utiliza la fecha 2026-10-26 como referencia para la vista Hoy, el calendario inicial y los cálculos de fechas sugeridas. Las tareas de ejemplo también pertenecen a octubre de 2026. Al utilizar la demo en otra fecha, las referencias relativas pueden quedar desactualizadas.

**Recomendación:** obtener la fecha actual del dispositivo y generar las tareas de ejemplo en relación con esa fecha.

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

## 5. Evidencias visuales

Las capturas del repositorio documentan las pantallas revisadas:

- Vista Hoy: img/af-t1-hoy.jpg.
- Formulario de nueva tarea: img/af-t1-nueva-tarea.jpg.
- Calendario: img/af-t2-calendario.jpg.
- Edición de tarea: img/af-t4-editar.jpg.
- Aviso simulado: img/af-t3-aviso-sonando.jpg.
- Cambio de prioridad: img/af-t6-cambiar-prioridad.jpg.

Estas imágenes documentan la interfaz implementada; no son registros de sesiones con usuarios ni capturas de correcciones posteriores a una prueba.

## 6. Alcance de las métricas

La revisión funcional permite identificar acciones implementadas, validaciones y limitaciones de la lógica. No permite calcular tasas de éxito con usuarios, tiempos, errores de uso, SEQ o SUS. Para obtener esas métricas sería necesario realizar sesiones con participantes, registrar cada intento y conservar las respuestas de los cuestionarios.

## 7. Conclusión

La demo implementa los flujos principales de creación, consulta, edición, priorización, completado y eliminación de tareas. Las limitaciones más importantes se relacionan con la fecha fija de referencia, el alcance de la interpretación automática, los avisos simulados y la ausencia de sincronización. Estos hallazgos ofrecen una base concreta para priorizar una siguiente iteración del prototipo.
