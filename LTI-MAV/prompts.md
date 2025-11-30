Modelo ChatGPT
--------------------

Primero le he solicitado a ChatGpt que me genere el prompt específico para generar HU y es el siguiente:

Prompt 1
========

Quiero que generes historias de usuarios completas basándote en la funcionalidad detallada que te proporcionaré más adelante.
Debes seguir estrictamente la siguiente plantilla y mantener el estilo claro, conciso y orientado al valor:

Plantilla obligatoria

Título de la Historia de Usuario:
Como [rol del usuario],
quiero [acción que desea realizar el usuario],
para que [beneficio que espera obtener el usuario].

Criterios de Aceptación:

[Detalle específico de funcionalidad]

[Detalle específico de funcionalidad]

[Detalle específico de funcionalidad]
(Puedes añadir más si la funcionalidad lo requiere, pero mantén el nivel correcto de granularidad.)

Notas Adicionales:

[Cualquier consideración adicional que se derive del análisis de la funcionalidad]

[Suposiciones, dependencias, restricciones técnicas, decisiones de UX, etc.]

Historias de Usuario Relacionadas:

[Relaciones con otras historias de usuario si el contenido lo sugiere]

Instrucciones adicionales para la IA

Analiza profundamente la funcionalidad proporcionada y extrae el rol, la acción y el beneficio, incluso aunque no estén explícitos.

Los criterios de aceptación deben redactarse como comportamientos verificables y orientados a resultados.

Evita tecnicismos innecesarios, pero incluye detalles funcionales precisos cuando sean relevantes.

Si la funcionalidad describe varios flujos, incluye criterios de aceptación adicionales o notas aclaratorias.

Si detectas que podrían existir historias relacionadas, añádelas, aunque sea con títulos tentativos.

No omitas ninguna sección de la plantilla, aunque quede vacía; rellénala de forma razonada.

Prompt 2:
=========
Quiero que me generes las historias de usuario necesarias para implementar el caso de uso Gestión de Ofertas de Empleo que aparece en la documentación adjunta. (Documento LTI-MAV.md)

Prompt 3
========
Quiero que me priorices las historias de usuario generadas sobre la gestión de ofertas de empleo en base a una serie de criterios de priorización claros que te indico al final de este prompt. En primer lugar quiero que hagas un análisis de cada uno de estos criterios para cada una de las historias de usuario generadas. El objetivo tras el análisis será que me indiques en una tabla para cada historia de usuario y por cada uno de los criterios de prioridad una puntuación alta, media y baja que permita evaluar la priorización de la historia de usuario. Finalmente tienes que devolverme listadas las historias de usuario por orden de prioridad. Los factores para la priorización de las historias de usuario son los siguientes:

- Valor del Negocio: Identificar las user stories y mejoras que aportan el mayor valor al negocio o a los usuarios finales. Esto incluye impacto en la retención de usuarios, atractivo para nuevos usuarios y potencial de ingresos. 
- Urgencia: Determinar qué características son más urgentes en términos de necesidades del mercado o compromisos con los stakeholders. 
- Dependencias: Reconocer y priorizar tareas que otras tareas dependen para su implementación. Esto asegura un flujo de trabajo lógico y eficiente. 
- Coste de implementación: Considerar el esfuerzo, los recursos y el tiempo necesarios para cada tarea. Priorizar aquellas con la mejor relación costo-beneficio. 
- Riesgos y obstáculos potenciales: Evaluar los riesgos asociados con cada user story o mejora y su impacto potencial en el proyecto. 
- Feedback del usuario: Integrar las opiniones y preferencias de los usuarios, especialmente en áreas críticas de la interfaz de usuario y la experiencia del usuario. 
- Madurez tecnológica: Considerar la madurez y la viabilidad de las soluciones tecnológicas propuestas para cada tarea.

Conclusiones Prompt 3: Al final solo he lanzado este prompt porque me han parecido muy razonables las justificaciones para la priorización establecidas. Igual escojí una funcionalidad muy básica y por eso no tengo discrepancias en la priorización propuesta.

Modelo Gemini
================
(He tenido que cambiarme de modelo al acabarse los tokens gratuitos de chatgpt)

Prompt 4
========

Te voy a dar contexto para continuar después con un ejercicio de generación de historias de usuario y priorización de las mismas   que ya he realziado y por último voy a necesitar que me ayudes en la generación de los tickets de trabajo para esas historias de usuario en un prompt posterior. Te paso dos documentos, LTI-MAV.md que te dará un contexto más general del producto que estoy diseñando y UserStories-MAV que es el documento en el que trabajo ahora donde estoy definiendo las historias de usuario relacionadas con el caso de uso de Gestión de Ofertas de Empleo.

Prmompt 5 (Le pido la generación de los tickets para cada historia y le paso la especificación indicada en la documentación con el ejemplo)
=========

Quiero que me generes los tickets de trabajo para todas las historias de usuario. Te paso una especificación claro de como necesito que me definas los tickets para cada historia. 

Tipos de Tickets de trabajo
- Características (Features): Descripciones de funcionalidades que el producto debe tener. Vinculados directamente a historias de usuario
- Tareas Técnicas: Mejoras de infraestructura, refactoring de código, etc.
- Bugs/Errores: Problemas detectados o conocidos que necesitan resolverse.
- Mejoras: Sugerencias y mejoras basadas en el feedback del usuario.
- Investigación (spike): es un elemento del Product Backlog orientado a la investigación o experimentación, cuya finalidad es obtener el aprendizaje necesario para implementar la funcionalidad solicitada por el Product Owner o cliente. En estos casos, se suele dividir la user story en 2, una relativa a la investigación, y otra posterior relativa a la característica a implementar.

Componentes de un Ticket de trabajo
Un ticket de trabajo efectivo debe contener toda la información necesaria para que cualquier miembro del equipo comprenda y ejecute la tarea adecuadamente. Aquí se enumeran los elementos más importantes que debería incluir un ticket de trabajo para maximizar su claridad y eficacia:
1. Título Claro y Conciso
Un resumen breve que refleje la esencia de la tarea. Debe ser lo suficientemente descriptivo para que cualquier miembro del equipo entienda rápidamente de qué se trata el ticket.
2. Descripción Detallada
Propósito: Explicación de por qué es necesaria la tarea y qué problema resuelve.
Detalles Específicos: Información adicional sobre requerimientos específicos, restricciones, o condiciones necesarias para la realización de la tarea.
3. Criterios de Aceptación
Expectativas Claras: Lista detallada de condiciones que deben cumplirse para que el trabajo en el ticket se considere completado.
Pruebas de Validación: Pasos o pruebas específicas que se deben realizar para verificar que la tarea se ha completado correctamente.
4. Prioridad
Nivel de Urgencia: Una clasificación de la importancia y la urgencia de la tarea, lo cual ayuda a determinar el orden en que deben ser abordadas las tareas dentro del backlog.
5. Estimación de Esfuerzo
Puntos de Historia o Tiempo Estimado: Una evaluación del tiempo o esfuerzo que se espera que tome completar el ticket. Esto es esencial para la planificación y gestión del tiempo del equipo.
6. Asignación
Responsable: Quién o qué equipo será responsable de completar la tarea. Esto asegura que todos los involucrados entiendan quién está a cargo de cada parte del proyecto.
7. Etiquetas o Tags
Categorización: Etiquetas que ayudan a clasificar el ticket por tipo (bug, mejora, tarea, etc.), por características del producto (UI, backend, etc.), o por sprint/versión.
8. Comentarios y Notas
Colaboración: Espacio para que los miembros del equipo agreguen información relevante, hagan preguntas, o proporcionen actualizaciones sobre el progreso de la tarea.
9. Enlaces o Referencias
Documentación Relacionada: Enlaces a documentos, diseños, especificaciones o tickets relacionados que proporcionen contexto adicional o información necesaria para la ejecución de la tarea.
10. Historial de Cambios
Rastreo de Modificaciones: Un registro de todos los cambios realizados en el ticket, incluyendo actualizaciones de estado, reasignaciones y modificaciones en los detalles o prioridades.

Ejemplo de un Ticket de trabajo bien formulado
Un ticket de trabajo bien estructurado es crucial para la gestión eficiente de proyectos Agile. Debe proporcionar toda la información necesaria de manera clara y accesible para facilitar la ejecución de las tareas y la colaboración entre los miembros del equipo. Aquí te mostramos un ejemplo que puedes usar como referencia, e incluso usar como plantilla en tu asistente IA para estructurar la información de una manera estándar para tus proyectos:

Título: Implementación de Autenticación de Dos Factores (2FA)
Descripción: Añadir autenticación de dos factores para mejorar la seguridad del login de usuarios. Debe soportar aplicaciones de autenticación como Authenticator y mensajes SMS.
Criterios de Aceptación:
Los usuarios pueden seleccionar 2FA desde su perfil.
Soporte para Google Authenticator y SMS.
Los usuarios deben confirmar el dispositivo 2FA durante la configuración.
Prioridad: Alta
Estimación: 8 puntos de historia
Asignado a: Equipo de Backend
Etiquetas: Seguridad, Backend, Sprint 10
Comentarios: Verificar la compatibilidad con la base de usuarios internacionales para el envío de SMS.
Enlaces: Documento de Especificación de Requerimientos de Seguridad
Historial de Cambios:
01/10/2023: Creado por [nombre]
05/10/2023: Prioridad actualizada a Alta por [nombre]