# Sprint 1

# Sección 1: Caso de Negocio (Versión 1)

## 1. Descripción del Negocio

### Descripción del Negocio

Vacaciones con Clase es una agencia de viajes que ofrece paquetes turísticos a través de un catálogo digital. Actualmente, el proceso comercial está fragmentado: el catálogo solo muestra información de los planes y redirige al cliente interesado a WhatsApp Business para que un asesor lo atienda manualmente, capturando los datos del cliente y el seguimiento de la venta en una hoja de Excel.

Este proyecto busca resolver esa fragmentación centralizando la captura de datos de clientes potenciales (Leads) directamente en la página del catálogo, almacenándolos automáticamente en una base de datos y dándole a los asesores un panel de gestión en tiempo real para dar seguimiento a cada oportunidad de venta.

### Misión y Visión

Misión: facilitar el acceso a experiencias de viaje memorables a través de un proceso de compra simple, transparente y centrado en el cliente, apoyando al mismo tiempo a los asesores comerciales con herramientas digitales que les permitan atender mejor cada oportunidad de venta.

Visión: consolidarse como una agencia de viajes de referencia en su mercado, reconocida tanto por la calidad de sus planes turísticos como por la eficiencia de su proceso comercial, dejando atrás la dependencia de canales manuales como WhatsApp y Excel.

La plataforma que se está construyendo está directamente alineada con esta misión y visión: reduce la fricción entre el interés del cliente y el contacto con un asesor, y le da al asesor visibilidad en tiempo real de sus oportunidades de venta.

Propuesta de valor por tipo de usuario:

- Para el cliente: puede cotizar y dejar sus datos sin salir de la página, sin depender de que alguien le conteste por WhatsApp.
- Para el asesor: recibe leads ya clasificados por plan de interés, sin necesidad de capturarlos manualmente en Excel.
- Para el negocio: obtiene trazabilidad completa del embudo de ventas y elimina los errores de sincronización de datos entre asesores.

## 2. Análisis del Mercado

### Investigación de mercado

El sector de agencias de viajes pequeñas y medianas suele operar todavía con procesos manuales de captura y seguimiento de clientes, apoyados en canales como WhatsApp y hojas de cálculo. Esto genera pérdida de información, tiempos de respuesta más largos y dificultad para medir el desempeño comercial del equipo de asesores. La tendencia general del sector es migrar hacia plataformas propias que centralicen la captura de datos y el seguimiento de oportunidades, en lugar de depender de aplicaciones de mensajería como único canal de contacto.

Este proyecto responde directamente a esa necesidad: pasar de un modelo basado en hipervínculos hacia WhatsApp a una plataforma propia con formulario de contacto, base de datos centralizada y panel de seguimiento para los asesores.

### Segmentación del Mercado

| Segmento | Descripción | Necesidad principal |
|---|---|---|
| Viajeros individuales y familias | Personas que buscan paquetes vacacionales de ocio para sí mismas o su núcleo familiar | Cotizar rápido, comparar planes y recibir atención personalizada |
| Grupos y viajeros corporativos | Grupos de amigos, empresas o instituciones que buscan paquetes para varias personas | Atención dedicada de un asesor y seguimiento cercano de la cotización |

### Clientes Objetivo

El cliente objetivo son personas entre los 25 y 55 años que planean viajes de ocio, con acceso a internet y el hábito de investigar y comparar opciones antes de tomar una decisión de compra. Este perfil suele preferir resolver por sí mismo la parte inicial del proceso (ver catálogo, precios y qué incluye cada plan) antes de hablar con un asesor, y tiende a abandonar el proceso de compra si el canal de contacto tarda en responder. También valoran la transparencia en los precios de referencia y en los servicios incluidos en cada plan.

## 3. Producto o Servicio

### Descripción del Producto / Servicio

La plataforma es una aplicación web compuesta por tres partes principales:

- Catálogo público: listado y detalle de planes turísticos, con destino, precio de referencia y servicios incluidos.
- Formulario de solicitud: captura de los datos de contacto del cliente y su plan de interés, que genera automáticamente un Lead en el sistema.
- Panel de asesores: acceso autenticado donde cada asesor puede ver los leads que le fueron asignados y actualizar su estado a lo largo del proceso comercial (nuevo, contactado, en negociación, ganado o perdido).

Esto resuelve el problema del cliente, que ya no depende de ser redirigido a WhatsApp, y el del asesor, que deja de depender de la captura y el seguimiento manual en Excel.

### Propuesta de Valor

| Beneficio | Para quién |
|---|---|
| Cotización inmediata sin redirección a WhatsApp | Cliente |
| Datos centralizados y sin duplicidad | Negocio |
| Seguimiento de ventas en tiempo real | Asesor y negocio |
| Trazabilidad del estado de cada oportunidad | Asesor y negocio |

# Sección 2: Casos de Prueba

## Diseño de Casos de Prueba

Formato de criterios de aceptación: "Dada la situación X, cuando ocurre Y, debe pasar Z".

### HU-01: Ver catálogo de planes turísticos

Historia: como visitante, quiero ver el catálogo de planes turísticos disponibles para elegir uno de mi interés.

Criterios de aceptación:
- CA1: dado que un plan tiene el campo activo en verdadero, cuando el visitante entra al catálogo, el plan debe aparecer en el listado.
- CA2: dado que un plan tiene el campo activo en falso, cuando el visitante entra al catálogo, el plan no debe aparecer en el listado.

| CP | Tipo | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-01.1 | Camino feliz | Consultar el catálogo con al menos un plan activo en la base de datos | Se devuelve la lista de planes activos | Pendiente de ejecución | Por ejecutar |
| CP-01.2 | Alterno | Consultar el catálogo sin ningún plan activo en la base de datos | Se devuelve una lista vacía | Pendiente de ejecución | Por ejecutar |

### HU-02: Ver detalle de un plan

Historia: como visitante, quiero ver el detalle completo de un plan para decidir si me interesa.

Criterios de aceptación:
- CA1: dado un identificador de plan válido y activo, cuando se consulta el detalle, se deben devolver todos los campos del plan.
- CA2: dado un identificador de plan inexistente, cuando se consulta el detalle, se debe devolver un error controlado.

| CP | Tipo | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-02.1 | Camino feliz | Consultar el detalle de un plan existente | Se devuelven los datos completos del plan | Pendiente de ejecución | Por ejecutar |
| CP-02.2 | Alterno | Consultar el detalle de un plan con un identificador que no existe | Se devuelve un error de tipo "no encontrado" | Pendiente de ejecución | Por ejecutar |

### HU-03: Registrar solicitud de contacto (Lead)

Historia: como visitante interesado en un plan, quiero dejar mis datos de contacto para que un asesor me contacte.

Criterios de aceptación:
- CA1: dado un formulario con todos los campos obligatorios válidos, cuando se envía, se debe crear un cliente (si no existe) y un lead en estado nuevo.
- CA2: dado un correo que ya existe en la base de datos, cuando se envía otra solicitud con ese mismo correo, no se debe duplicar el cliente, solo crear un nuevo lead asociado.
- CA3: dado un plan que no existe o no está activo, cuando se envía el formulario, la solicitud debe rechazarse con un error de validación.

| CP | Tipo | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-03.1 | Camino feliz | Enviar el formulario con datos válidos y un plan activo | El lead se crea en estado nuevo | Pendiente de ejecución | Por ejecutar |
| CP-03.2 | Alterno, duplicado | Enviar dos solicitudes con el mismo correo y distinto plan | Se crea un solo registro de cliente y dos leads | Pendiente de ejecución | Por ejecutar |
| CP-03.3 | Alterno, inválido | Enviar el formulario con un plan inexistente | La solicitud se rechaza con un mensaje de validación | Pendiente de ejecución | Por ejecutar |

### HU-04: Iniciar sesión como asesor

Historia: como asesor, quiero iniciar sesión para acceder a mi panel de leads.

Criterios de aceptación:
- CA1: dadas credenciales válidas de un asesor registrado, cuando se envía el login, se debe devolver un token de sesión válido.
- CA2: dadas credenciales inválidas, cuando se envía el login, se debe devolver un error de autenticación, no un error de recurso no encontrado.

| CP | Tipo | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-04.1 | Camino feliz | Iniciar sesión con usuario y contraseña válidos | Se recibe un token de sesión | pendiente | pendiente |
| CP-04.2 | Alterno | Iniciar sesión con credenciales inválidas | Se recibe un error de autenticación | pendiente | pendiente |

### HU-05: Consultar leads asignados

Historia: como asesor autenticado, quiero ver solo los leads que me fueron asignados.

Criterios de aceptación:
- CA1: dado un asesor autenticado, cuando consulta sus leads, debe ver únicamente los leads donde él es el asesor asignado.
- CA2: dado un usuario no autenticado, cuando intenta consultar el endpoint, debe recibir un error de autorización.

| CP | Tipo | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-05.1 | Camino feliz | Consultar los leads asignados estando autenticado como asesor | Se devuelven únicamente los leads de ese asesor | No se puede ejecutar de punta a punta porque el inicio de sesión no funciona todavía | pendiente |
| CP-05.2 | Alterno | Consultar el endpoint sin estar autenticado | Se devuelve un error de autorización | Pendiente de ejecución | pendiente |

### HU-06: Actualizar estado de un Lead

Historia: como asesor, quiero actualizar el estado de un lead para reflejar el avance de la negociación.

Criterios de aceptación:
- CA1: dado un lead existente y un asesor autenticado, cuando actualiza el estado a uno válido, el cambio debe guardarse.
- CA2: dado un estado no válido, cuando se intenta actualizar, la solicitud debe rechazarse con un error de validación.

| CP | Tipo | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-06.1 | Camino feliz | Actualizar el estado de un lead existente a un valor válido | El estado del lead queda actualizado | pendiente | pendiente |
| CP-06.2 | Alterno | Actualizar el estado de un lead con un valor no válido | Se devuelve un error de validación | pendiente | pendiente |


# Sección 3: Calidad del Software

## Estándares de nombramiento

Backend (Python y Django): se sigue la guía de estilo oficial PEP 8, usando snake_case para variables, funciones y módulos, y PascalCase para clases como modelos, serializadores y vistas. Es el estándar oficial del lenguaje y el recomendado por la documentación de Django, lo que facilita la colaboración entre integrantes del equipo.

Frontend (React): los componentes se nombran en PascalCase, mientras que funciones, variables y hooks se nombran en camelCase. Esta es la convención estándar del ecosistema de React, reforzada además por las reglas por defecto de ESLint en proyectos con Vite y React.

## Análisis estático de código

En el frontend se usa ESLint, configurado con los complementos de reglas para hooks de React y para React Refresh, sobre el conjunto de reglas recomendadas del propio ESLint. Se ejecuta con el comando de lint definido en el proyecto. Es la herramienta estándar del ecosistema de React y Vite, y permite detectar errores comunes relacionados con el uso de hooks y variables no utilizadas.

En el backend todavía no hay ninguna herramienta de análisis estático configurada. Se va a incorporar Ruff o Flake8 junto con Black como formateador automático antes del siguiente sprint, para mantener un estilo consistente en el código de Django.


# Sustentación

## Para el cliente

Durante este sprint se avanzó en la primera versión funcional de la plataforma: los visitantes ya pueden consultar el catálogo de planes turísticos, ver el detalle de cada uno y dejar sus datos de contacto a través de un formulario propio, sin depender de WhatsApp. Queda pendiente para el siguiente sprint completar el panel de asesores, donde ellos podrán ver y gestionar los leads que se generen desde el formulario.

## evidencia de reuniones 
<img width="1600" height="899" alt="WhatsApp Image 2026-09-22 at 12 59 13 PM" src="https://github.com/user-attachments/assets/88cbb527-6bd6-4ea6-80b0-903245079383" />
