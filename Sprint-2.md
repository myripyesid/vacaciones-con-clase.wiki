# 1. Contexto del proyecto
Vacaciones con Clase es una agencia de viajes que comercializa planes turísticos y gestiona clientes interesados mediante asesores comerciales. 
El proyecto busca desarrollar una aplicación web independiente que permita centralizar la captación y el seguimiento de clientes potenciales interesados en los planes turísticos. 
El MVP contempla la consulta y selección de planes, el registro de solicitudes, la generación y asignación de leads y su consulta por parte de los asesores.

# 2. Objetivo del Sprint 2
Ampliar las funcionalidades del MVP para completar el flujo de captación de clientes potenciales, desde la selección de un plan turístico y el envío de una solicitud hasta la generación, asignación y consulta de los leads por los asesores.

# 3. Alcance
El Sprint 2 contempla las siguientes funcionalidades:
* Diligenciamiento y envío del formulario de solicitud.
* Identificación y creación automática de leads.
* Asociación de solicitudes con planes turísticos.
* Confirmación del envío de solicitudes.
* Consulta de información de contacto.
* Identificación y consulta de leads.
* Asignación de leads a asesores.
* Visualización de los leads asignados.

La aplicación funcionará de manera independiente del sitio web actual de la agencia.

---

# 4. Estado de las historias de usuario

Según el tablero del proyecto y la confirmación del equipo, las siguientes historias de usuario del Sprint 2 se encuentran desarrolladas.

| Historia | Funcionalidad | Estado reportado |
|---|---|---|
| HU-05 | Filtrar planes | Desarrollada |
| HU-07 | Diligenciar formulario | Desarrollada |
| HU-08 | Asociar solicitud al plan | Desarrollada |
| HU-09 | Enviar solicitud | Desarrollada |
| HU-10 | Confirmar envío de solicitud | Desarrollada |
| HU-11 | Crear lead automáticamente | Desarrollada |
| HU-12 | Asignar lead a un asesor | Desarrollada |
| HU-13 | Visualizar leads asignados | Desarrollada |
| HU-14 | Identificar nuevos leads | Desarrollada |
| HU-15 | Consultar un lead | Desarrollada |
| HU-16 | Consultar información de contacto | Desarrollada |

> **Nota:** El estado reportado corresponde a la información suministrada por el equipo. La ejecución de pruebas formales y sus evidencias deben registrarse por separado.

## 4.1. Funcionalidades de Sprint 1
Las siguientes historias aparecen en la columna *Done* del tablero:

| Historia | Funcionalidad |
|---|---|
| HU-01 | Visualizar catálogo |
| HU-02 | Seleccionar un plan |
| HU-03 | Consultar detalles del plan |
| HU-04 | Consultar información incluida en el plan |
| HU-06 | Iniciar solicitud de información |
| HE-01 | Exploración y selección de planes |

Estas funcionalidades constituyen la base sobre la que se amplía el flujo de captación durante el Sprint 2.

---

# 5. Actualización del caso de negocio

## 5.1. Propuesta de valor
La aplicación permitirá centralizar la información de los clientes potenciales interesados en los planes turísticos y facilitar su gestión por parte de los asesores comerciales.
Esto busca reducir la dispersión de información y facilitar el seguimiento de las solicitudes desde su registro hasta su asignación y consulta.

## 5.2. Beneficiarios
* **Agencia de viajes:** centralización de solicitudes y mejor organización de los clientes potenciales.
* **Asesores comerciales:** acceso a los leads asignados y a su información de contacto.
* **Clientes potenciales:** posibilidad de enviar solicitudes de información sobre los planes turísticos.

## 5.3. Sección 4 — Finanzas
Los valores monetarios se expresan en pesos colombianos (COP). Debido a que no se dispone de información financiera confirmada, los valores pendientes se mantienen como por definir.

### 5.3.1. Presupuesto de preoperación
Este presupuesto contempla los recursos necesarios para desarrollar y preparar el MVP para su utilización.

| Rubro | Unidad | Cantidad | Costo unitario (COP) | Subtotal (COP) |
|---|---|---|---|---|
| Personal de desarrollo | Proyecto | Por definir | Por definir | Por definir |
| Equipos de cómputo | Unidad | Por definir | Por definir | Por definir |
| Licencias de software | Licencia | Por definir | Por definir | Por definir |
| Activos digitales | Servicio | Por definir | Por definir | Por definir |
| Dominio de la aplicación | Año | Por definir | Por definir | Por definir |
| Alojamiento de la aplicación| Servicio | Por definir | Por definir | Por definir |
| Transporte | Gasto | Por definir | Por definir | Por definir |
| Registro de propiedad int. | Trámite | Por definir | Por definir | Por definir |
| Publicidad | Campaña | Por definir | Por definir | Por definir |
| **Total** | | | | **Por definir** |

**Consideraciones:**
* El desarrollo está a cargo de estudiantes. La existencia de costos salariales no está confirmada.
* El sitio web de la agencia ya existe, pero la aplicación del MVP será independiente.
* No se ha definido el proveedor de alojamiento ni la necesidad de adquirir un dominio adicional.
* Los rubros no aplicables deberán justificarse y ajustarse cuando se conozca el plan de operación.

### 5.3.2. Costos operacionales fijos
Son los gastos que podrían mantenerse periódicamente, independientemente de la cantidad de clientes gestionados.

| Rubro | Periodicidad | Valor mensual (COP) |
|---|---|---|
| Alojamiento de la aplicación | Mensual | Por definir |
| Dominio propio, si aplica | Anual | Por definir |
| Mantenimiento técnico | Según acuerdo | Por definir |
| Licencias o servicios digitales | Según proveedor | Por definir |

### 5.3.3. Costos variables
Son los gastos que pueden cambiar según el uso de la aplicación.

| Rubro | Unidad de cálculo | Valor (COP) |
|---|---|---|
| Almacenamiento adicional | Por consumo | Por definir |
| Servicios externos de pago | Por uso | Por definir |
| Procesamiento de solicitudes | Por cliente | Por definir |

> No se ha confirmado que la aplicación utilice servicios externos de pago ni que exista un costo marginal por cada cliente registrado. Estos rubros deberán validarse antes de establecer el presupuesto final.

---

# 6. Sección 5 — Gestión de riesgos

## 6.1. Inventario de riesgos

| Código | Riesgo | Descripción | Consecuencia |
|---|---|---|---|
| R1 | Pérdida de información | Fallos en el almacenamiento o ausencia de copias de seguridad. | Pérdida de solicitudes y datos de clientes. |
| R2 | Acceso no autorizado | Un usuario accede a información que no le corresponde. | Exposición de información de clientes potenciales. |
| R3 | Error en el registro de solicitudes | El formulario falla o registra información incompleta. | Solicitudes perdidas o incorrectas. |
| R4 | Duplicación de leads | Una solicitud genera registros duplicados. | Dificultad para hacer seguimiento comercial. |
| R5 | Asignación incorrecta | Un lead queda asignado al asesor equivocado o sin asignación. | Retrasos en la atención al cliente. |
| R6 | Fallos de integración | El frontend y el backend intercambian información incorrectamente. | Funcionalidades incompletas o errores de procesamiento. |
| R7 | Indisponibilidad de la aplicación | El alojamiento o el entorno de ejecución deja de funcionar. | Interrupción del registro y consulta de solicitudes. |
| R8 | Pruebas insuficientes | No se detectan errores antes de entregar el MVP. | Fallos durante la demostración o utilización. |
| R9 | Retrasos en el desarrollo | Dificultades técnicas o mala estimación del trabajo. | Entregables incompletos. |
| R10 | Exposición de datos personales | Los datos de contacto se divulgan o utilizan indebidamente. | Pérdida de confianza y posibles consecuencias legales. |

## 6.2. Matriz de probabilidad e impacto
Se utiliza una escala cualitativa de probabilidad e impacto. Las clasificaciones iniciales son estimaciones del equipo y deberán revisarse durante la gestión de riesgos.
* **Probabilidad:** rara, poco probable, posible, muy probable, segura.
* **Impacto:** despreciable, marginal, moderado, crítico, catastrófico.

| Código | Probabilidad estimada | Impacto estimado | Nivel inicial |
|---|---|---|---|
| R1 | Posible | Crítico | Alto |
| R2 | Poco probable | Catastrófico | Alto |
| R3 | Posible | Crítico | Alto |
| R4 | Posible | Moderado | Moderado |
| R5 | Posible | Moderado | Moderado |
| R6 | Posible | Crítico | Alto |
| R7 | Poco probable | Crítico | Alto |
| R8 | Muy probable | Moderado | Alto |
| R9 | Posible | Moderado | Moderado |
| R10 | Poco probable | Catastrófico | Alto |

> Los niveles son una valoración inicial cualitativa. Deben contrastarse con la matriz de probabilidad e impacto definida por la asignatura y actualizarse si cambian las condiciones del proyecto.

## 6.3. Estrategias de mitigación

| Código | Estrategia de mitigación | Responsable principal |
|---|---|---|
| R1 | Establecer copias de seguridad y verificar la recuperación de la información. | Tech Lead |
| R2 | Implementar autenticación, autorización y control de acceso a la información. | Tech Lead |
| R3 | Validar los campos del formulario en frontend y backend, y comprobar los errores de envío. | Equipo de desarrollo |
| R4 | Revisar las reglas de creación de leads y detectar solicitudes duplicadas cuando corresponda. | Tech Lead |
| R5 | Validar la asignación de leads y verificar los permisos de los asesores. | Equipo de desarrollo |
| R6 | Probar los contratos entre frontend y backend, y validar respuestas y errores. | Tech Lead |
| R7 | Definir un entorno de alojamiento y un procedimiento básico de recuperación. | Tech Lead |
| R8 | Diseñar y ejecutar casos de prueba manuales y automáticos, conservando evidencias. | Equipo de pruebas |
| R9 | Priorizar las historias de usuario y revisar periódicamente el avance. | Scrum Master |
| R10 | Limitar el acceso a datos personales, evitar exponerlos en registros técnicos y definir su manejo. | Product Owner y Tech Lead |

## 6.4. Matriz RACI
* **R:** ejecuta la actividad.
* **A:** responde por el resultado final.
* **C:** participa como consultado.
* **I:** debe mantenerse informado.

| Actividad | Product Owner | Scrum Master | Tech Lead | Equipo de desarrollo | Cliente |
|---|---|---|---|---|---|
| Identificar riesgos | A | R | C | C | I |
| Evaluar probabilidad e impacto | A | R | C | C | C |
| Definir mitigaciones | A | C | R | C | I |
| Implementar controles técnicos | I | C | A | R | I |
| Diseñar y ejecutar pruebas | C | I | A | R | I |
| Revisar los riesgos durante el sprint | A | R | C | C | I |
| Validar necesidades del negocio | A | C | I | I | R |

> Los roles están definidos de manera funcional. Los nombres de los integrantes que asumirán cada rol están por definir.

---

# 7. Casos de prueba del Sprint 2

## 7.1. Casos de prueba funcionales
Los siguientes casos están diseñados para comprobar el comportamiento esperado de las historias. Su inclusión en esta tabla no significa que ya hayan sido ejecutados.

| Código | Historia | Escenario | Resultado esperado | Estado de ejecución |
|---|---|---|---|---|
| CP-05-01 | HU-05 | Filtrar planes con un criterio válido. | Se muestran los planes que cumplen el criterio. | Por registrar |
| CP-05-02 | HU-05 | Filtrar planes sin coincidencias. | Se informa que no hay resultados. | Por registrar |
| CP-07-01 | HU-07 | Completar el formulario con datos válidos. | El formulario acepta los datos y permite continuar. | Por registrar |
| CP-07-02 | HU-07 | Enviar el formulario con campos obligatorios vacíos. | Se indican los campos que deben corregirse. | Por registrar |
| CP-08-01 | HU-08 | Asociar una solicitud a un plan seleccionado. | La solicitud queda asociada al plan correcto. | Por registrar |
| CP-08-02 | HU-08 | Intentar enviar una solicitud sin un plan válido. | Se impide la operación o se solicita seleccionar un plan. | Por registrar |
| CP-09-01 | HU-09 | Enviar una solicitud válida. | La solicitud se procesa correctamente. | Por registrar |
| CP-09-02 | HU-09 | Ocurre un error durante el envío. | Se informa el error sin mostrar una confirmación falsa. | Por registrar |
| CP-10-01 | HU-10 | Envío exitoso de una solicitud. | Se muestra una confirmación coherente con el resultado. | Por registrar |
| CP-10-02 | HU-10 | Envío fallido de una solicitud. | No se muestra una confirmación de éxito. | Por registrar |
| CP-11-01 | HU-11 | Crear un lead a partir de una solicitud válida. | Se genera el lead con los datos correspondientes. | Por registrar |
| CP-11-02 | HU-11 | Se intenta procesar nuevamente la misma solicitud. | Se evita la duplicación cuando así lo establezcan las reglas. | Por registrar |
| CP-12-01 | HU-12 | Asignar un lead a un asesor válido. | El lead queda asociado al asesor seleccionado. | Por registrar |
| CP-12-02 | HU-12 | Intentar asignar un lead a un asesor inválido. | Se rechaza la asignación incorrecta. | Por registrar |
| CP-13-01 | HU-13 | Un asesor consulta sus leads asignados. | Se muestran los leads correspondientes a ese asesor. | Por registrar |
| CP-13-02 | HU-13 | Un asesor intenta consultar leads que no tiene asignados. | Se respeta el control de acceso definido. | Por registrar |
| CP-14-01 | HU-14 | Consultar la lista de leads nuevos. | Se identifican los leads que cumplen la condición de nuevos. | Por registrar |
| CP-14-02 | HU-14 | No existen leads nuevos. | Se muestra un estado vacío comprensible. | Por registrar |
| CP-15-01 | HU-15 | Consultar un lead existente. | Se muestra la información correspondiente al lead. | Por registrar |
| CP-15-02 | HU-15 | Consultar un lead inexistente. | Se informa que el lead no fue encontrado. | Por registrar |
| CP-16-01 | HU-16 | Consultar los datos de contacto de un lead autorizado. | Se muestran los datos disponibles y permitidos. | Por registrar |
| CP-16-02 | HU-16 | Consultar los datos de contacto sin autorización. | Se restringe el acceso según los permisos definidos. | Por registrar |

> **Nota:** Los casos CP-11-02, CP-12-02 y CP-13-02 deberán ajustarse a las reglas de negocio y permisos definitivos. No se deben considerar criterios de aceptación aprobados hasta contrastarlos con las historias de usuario.

## 7.2. Registro de ejecución
Para cada caso de prueba se deberá registrar:
* Fecha de ejecución.
* Persona responsable.
* Resultado obtenido.
* Resultado esperado.
* Estado: aprobado o fallido.
* Evidencia del resultado.
* Incidencia asociada, si corresponde.

La evidencia podrá consistir en capturas, registros de ejecución o enlaces a resultados de pruebas automatizadas.

---

# 8. Estrategia de pruebas automáticas de software

## 8.1. Objetivo
Establecer una estrategia de pruebas automáticas que permita detectar errores en las funcionalidades del MVP, comprobar sus reglas de negocio y reducir el riesgo de regresiones durante el desarrollo. Las pruebas automáticas complementan las pruebas manuales y no sustituyen la evaluación de usabilidad.

## 8.2. Estrategia por funcionalidad

| Funcionalidad | Tipo de prueba propuesto | Justificación |
|---|---|---|
| HU-05 — Filtrar planes | Unitarias y escenarios | Validar los criterios de filtrado y los resultados sin coincidencias. |
| HU-07 — Diligenciar formulario | Unitarias y escenarios | Comprobar validaciones y manejo de datos incorrectos. |
| HU-08 — Asociar solicitud al plan | Unitarias e integración | Verificar la asociación correcta entre solicitud y plan. |
| HU-09 — Enviar solicitud | Integración y E2E | Comprobar el envío desde la interfaz hasta el backend. |
| HU-10 — Confirmar envío | E2E y escenarios | Verificar que la confirmación corresponda al resultado real. |
| HU-11 — Crear lead automáticamente | Unitarias e integración | Comprobar la creación del lead y el manejo de solicitudes repetidas. |
| HU-12 — Asignar lead a un asesor | Unitarias e integración | Validar la asignación y el rechazo de asesores inválidos. |
| HU-13 — Visualizar leads asignados | Integración y E2E | Comprobar la consulta y el filtrado según el asesor. |
| HU-14 — Identificar nuevos leads | Unitarias y escenarios | Verificar la identificación correcta de los leads nuevos. |
| HU-15 — Consultar un lead | Integración y escenarios | Validar la consulta de leads existentes e inexistentes. |
| HU-16 — Consultar información de contacto | Integración y escenarios | Comprobar la disponibilidad de datos y las restricciones de acceso. |

## 8.3. Cobertura mínima
Cada funcionalidad entregada deberá contar con al menos dos pruebas automáticas:
1. **Happy path:** comprueba que la funcionalidad opere correctamente con datos válidos.
2. **Flujo alternativo:** comprueba un caso de error, una entrada inválida, una ausencia de datos o una restricción aplicable.

Las pruebas deberán corresponder con los criterios de aceptación de cada historia de usuario.

## 8.4. Herramientas y ejecución
La aplicación utiliza Django en el backend y React con TypeScript en el frontend.

| Área | Estrategia propuesta |
|---|---|
| Backend Django | Pruebas unitarias y de integración de reglas de negocio y endpoints. |
| Frontend React | Pruebas de componentes, validaciones y estados de interfaz. |
| Flujo completo | Pruebas E2E para los recorridos críticos de captación y gestión de leads. |
| Integración continua | Ejecutar pruebas automáticas en cada pull request, si se configura el flujo. |
| Cobertura | Registrar el porcentaje de código cubierto por pruebas y revisar mejoras. |
| Análisis estático | Revisar y corregir los problemas detectados por las herramientas disponibles. |

> Las herramientas específicas, el estado actual de implementación, los resultados de ejecución y el porcentaje de cobertura están por confirmar. No se afirma que exista una integración continua configurada hasta disponer de evidencia.

## 8.5. Gestión de fallos
Cuando una prueba falle, el equipo deberá:
1. Registrar el fallo y los pasos para reproducirlo.
2. Identificar si corresponde a un defecto del sistema o a un problema de la prueba.
3. Corregir la causa identificada.
4. Ejecutar nuevamente la prueba.
5. Conservar la evidencia del resultado.
6. Incorporar una prueba de regresión cuando sea pertinente.

---

# 9. Protocolo de pruebas de usabilidad
* **Estado:** planeación.
* **Ejecución prevista:** Sprint 3.

## 9.1. Objetivo
Evaluar si los usuarios pueden consultar planes turísticos, enviar solicitudes de información y, desde el rol de asesor, consultar los leads asignados de manera comprensible y eficiente.

## 9.2. Participantes
Se propone incluir personas que representen los perfiles de uso:
* Personas interesadas en solicitar información sobre planes turísticos.
* Asesores comerciales que utilizarán la aplicación para gestionar leads.

El número de participantes y su selección están por definir.

## 9.3. Preparación
Antes de ejecutar las pruebas se deberá:
1. Preparar un entorno funcional del MVP.
2. Verificar que existan planes y datos de prueba.
3. Preparar cuentas de prueba para el perfil de asesor, si aplica.
4. Explicar a los participantes el objetivo de la sesión.
5. Solicitar autorización para registrar observaciones.
6. Evitar utilizar datos personales reales innecesarios.

## 9.4. Tareas para los participantes

| Código | Perfil | Tarea | Criterio de éxito |
|---|---|---|---|
| U-01 | Cliente potencial | Encontrar un plan turístico de interés. | Encuentra un plan que cumple la consigna. |
| U-02 | Cliente potencial | Consultar la información de un plan. | Identifica la información necesaria para decidir. |
| U-03 | Cliente potencial | Completar y enviar una solicitud de información. | Envía la solicitud con los datos requeridos. |
| U-04 | Cliente potencial | Reconocer la confirmación del envío. | Identifica si la solicitud se envió correctamente. |
| U-05 | Asesor | Consultar los leads que tiene asignados. | Encuentra la lista de leads correspondiente. |
| U-06 | Asesor | Consultar un lead e identificar sus datos de contacto. | Encuentra la información disponible y autorizada. |

## 9.5. Hipótesis de usabilidad
* **H1:** los usuarios pueden encontrar un plan turístico sin ayuda del evaluador.
* **H2:** los usuarios pueden completar una solicitud sin errores que impidan su envío.
* **H3:** los usuarios comprenden el mensaje que confirma el resultado de una solicitud.
* **H4:** los asesores pueden localizar sus leads asignados y consultar su información de contacto.

## 9.6. Preguntas de investigación
* ¿Los usuarios comprenden cómo encontrar y seleccionar un plan?
* ¿Qué dificultades aparecen al completar el formulario?
* ¿Los mensajes de confirmación y error son comprensibles?
* ¿Los asesores encuentran fácilmente sus leads asignados?
* ¿Qué elementos de la interfaz generan dudas o errores?

## 9.7. Criterios de evaluación

| Métrica | Forma de medición |
|---|---|
| Tasa de éxito | Porcentaje de tareas completadas correctamente. |
| Tiempo de ejecución | Tiempo empleado en completar cada tarea. |
| Número de errores | Errores o intentos fallidos observados durante la tarea. |
| Solicitudes de ayuda | Número de veces que el participante necesita orientación. |
| Satisfacción | Valoración del participante mediante una escala a definir. |

> Los valores objetivo se definirán antes de ejecutar las pruebas. No se presentan resultados de usabilidad porque la ejecución está prevista para el Sprint 3.

## 9.8. Registro de resultados
Durante el Sprint 3 se registrarán los participantes, tareas realizadas, métricas obtenidas, observaciones, dificultades encontradas y propuestas de mejora.

---

# 10. Ceremonias y evidencias del sprint
El documento maestro exige conservar evidencias de las ceremonias realizadas por el equipo.

| Ceremonia o actividad | Evidencia requerida | Estado |
|---|---|---|
| Sprint Planning | Acta, acuerdos y objetivo del sprint. | Por registrar |
| Daily Scrum | Registro de reuniones realizadas. | Por registrar |
| Sprint Review | Evidencia de demostración y comentarios recibidos. | Por registrar |
| Sprint Retrospective | Acta con aspectos positivos, problemas y acciones de mejora. | Por registrar |

Los enlaces a actas, grabaciones, capturas o documentos se agregarán cuando estén disponibles.

---

# 11. Backlog y cierre del sprint
Las historias identificadas en la sección 4 se reportan como desarrolladas por el equipo.
Antes de cerrar formalmente el Sprint 2, se debe:
* Confirmar los criterios de aceptación de cada historia.
* Registrar los resultados de las pruebas ejecutadas.
* Vincular las incidencias detectadas con las historias correspondientes.
* Verificar el estado final de cada elemento en el tablero.
* Trasladar al backlog los elementos que no cumplan los criterios de aceptación.
* Registrar el objetivo alcanzado y las tareas pendientes.

El cierre formal del sprint y la validación de los criterios de aceptación están pendientes de evidencia.

---

# 12. Sustentación

## 12.1. Presentación para el cliente
La presentación deberá seguir un enfoque breve y centrado en el valor del producto:
1. Presentación del objetivo del Sprint 2.
2. Demostración del flujo de selección de planes y envío de solicitudes.
3. Demostración de la creación y consulta de leads.
4. Explicación de la asignación de leads a asesores.
5. Resumen de avances y elementos pendientes.
6. Recopilación de observaciones del cliente.

## 12.2. Presentación para el profesor
La sustentación deberá incluir:
* Demostración funcional del MVP.
* Resumen de la actualización del caso de negocio.
* Explicación del inventario de riesgos y las estrategias de mitigación.
* Presentación de la estrategia de pruebas automáticas y de los resultados disponibles.
* Presentación del protocolo de usabilidad planeado para el Sprint 3.
* Evidencias del desarrollo, pruebas y ceremonias.

La demostración técnica deberá diferenciar las funcionalidades desarrolladas de aquellas cuya validación formal aún esté pendiente.

---

# 13. Pendientes para completar la entrega

| Pendiente | Resultado esperado |
|---|---|
| Completar costos reales o estimaciones | Presupuesto financiero definitivo. |
| Confirmar las reglas de aceptación | Trazabilidad entre historias y pruebas. |
| Ejecutar y registrar los casos de prueba | Evidencias y resultados reales. |
| Implementar o verificar pruebas automáticas | Pruebas ejecutables y registro de resultados. |
| Confirmar herramientas y cobertura | Estrategia técnica documentada con evidencia. |
| Completar las evidencias de ceremonias | Actas, capturas o grabaciones. |
| Ejecutar las pruebas de usabilidad | Resultados y propuestas de mejora (Sprint 3). |
| Actualizar y cerrar el backlog | Estado final coherente con el avance real. |

---

# 14. Conclusión
Durante el Sprint 2 se amplía el MVP de Vacaciones con Clase con funcionalidades orientadas a la captación y gestión de clientes potenciales. El flujo contempla el filtrado de planes, el diligenciamiento y envío de solicitudes, la creación de leads, su asignación a asesores y la consulta de información.

La entrega se complementa con la actualización del caso de negocio, la identificación de riesgos, el diseño de casos de prueba, una estrategia de pruebas automáticas y un protocolo de usabilidad cuya ejecución se realizará en el Sprint 3.

La finalización documental requiere incorporar las evidencias de pruebas, ceremonias, costos y cierre del backlog que todavía no se encuentran confirmadas.