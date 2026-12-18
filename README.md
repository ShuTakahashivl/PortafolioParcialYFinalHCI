# Aplicación Móvil de Organización Personal

Portafolio final del proyecto de **Human-Computer Interaction** (FIUNI, 2026): proceso de diseño centrado en el usuario de una aplicación móvil que ayuda a estudiantes universitarios sobrecargados a organizar y priorizar sus tareas sin depender de su memoria.

## Integrantes

- Gabriel Bolla
- Tobías Huber
- Sebastián Setrini
- Shu Takahashi

## Enlaces de la entrega final

- **Portafolio publicado:** https://shutakahashivl.github.io/PortafolioParcialYFinalHCI/
- **Prototipo de alta fidelidad (Figma):** https://www.figma.com/proto/eI4b4ECr7FSKkF1MZ0H7qq/HCI?node-id=8-1007&p=f&t=YPm93HIUNypR2kUf-1&scaling=min-zoom&content-scaling=fixed&page-id=3%3A2&starting-point-node-id=8%3A1007&show-proto-sidebar=1
- **Demo funcional mejorada:** https://shutakahashivl.github.io/PortafolioParcialYFinalHCI/demo/
- **Demo original sometida a prueba:** https://sebastianjhuliano.github.io/Prototipo/
- **Video de demostración:** https://youtu.be/faEXpZ55lS8

## Contenido del portafolio

1. Portada y problema.
2. Investigación y empatía.
3. Definición del problema, perfil y requisitos.
4. Ideación y selección de la propuesta.
5. Evolución de wireframes a alta fidelidad.
6. Evaluaciones realizadas y plan de prueba con la demo.
7. Demo funcional y video.
8. Prueba de usabilidad con cinco participantes: autonomía, tiempo, errores, facilidad, SUS y cambios implementados con capturas de antes y después.
9. Reflexión final, límites del producto y próximos pasos.

**Evaluación de usuarios:** la prueba con wireframes reunió a tres participantes y la prueba con la demo reunió a otros cinco. En la demo se completaron 20 intentos, 18 sin ayuda (90%), con facilidad media de 6,15/7 y puntuación media SUS de 86/100. Los [registros anonimizados](anexos/08-prueba-usabilidad-demo.pdf) detallan las actividades y los cuestionarios. La [revisión funcional](anexos/07-revision-funcional-demo.md) complementa los hallazgos de uso con observaciones técnicas.

## Organización del repositorio

- `index.html`: portafolio web.
- `css/estilos.css`: estilos y adaptación responsive.
- `demo/`: versión funcional mejorada a partir del [prototipo original de Sebastián Setrini](https://github.com/sebastianJhuliano/Prototipo).
- `img/`: capturas, fotos y diagramas.
- `anexos/`: documentos de trabajo y evidencias de las etapas del proceso, incluidos los registros de la prueba de usabilidad con la demo y el informe de revisión funcional.

La demo funcional mejorada se publica en la carpeta `demo/` de este repositorio. Incorpora búsqueda por nombre, orden por prioridad, fecha o nombre, navegación a la fecha de la tarea y edición de dificultad con una confirmación explícita. El prototipo original del equipo y el video de demostración sirven como referencia de la versión evaluada.

## Alcance de la demo

La demo es un prototipo interactivo de navegador. Guarda las tareas en el almacenamiento local del dispositivo; la función de asistente inteligente y los avisos se simulan mediante reglas e interacciones de la interfaz, sin conexión a un servicio externo de IA ni notificaciones nativas.
