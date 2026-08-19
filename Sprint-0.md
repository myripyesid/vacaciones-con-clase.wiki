# Sección 1: Generalidades del proyecto
## Descripción del problema
El problema que se busca resolver es la fragmentación de datos y operaciones. El actual catalogo funciona como una muestra de los planes que la empresa ofrece, más deja que los asesores se encarguen de la captura de datos y seguimiento de ventas manualmente por medio del uso de un Excel, que aunque útil, puede ocasionar que los errores humanos y la falta de sincronización causen que ventas potenciales no se concreten. Se busca reducir el trabajo del asesor en la captura de datos y seguimiento de ventas, así como evitarle la molestia al cliente interesado de ser redirigido a Whatsapp (¿Qué propósito tiene el catalogo actual entonces si la venta se concreta 100% por Whatsapp?). 

La lista de tecnologías propuestas es la siguiente: 
- Backend: Django
- API: Django REST Framework
- Tiempo real: Django Channels
- Base de datos: PostgreSQL
- Frontend: React + TypeScript
- CSS: Tailwind
- Control de versiones: Git + GitHub

En caso de que haya despliegue:
- Servidor de aplicaciones: Gunicorn
- Proxy inverso: Nginx
- Contenedores: Docker y Docker Compose (desde el inicio)

## Personas y roles del proyecto
| Miembros del equipo | Rol |
| ------------ | ------------ |
| Marbin Rivera | Scrum Master, Backend      |
| Juan Esteban Peña Rojas     | Por definir     |
| Diego Sandoval | Por Definir |
| Juan Jose Restrepo | Por definir
| Camilo Moreno | Por definir |

## Público objetivo y contexto
|Usuarios | Usos | 
| ------ | ---- |
| Cliente | Ver catalogo y llenar formulario |
| Asesor | Recibir potenciales ventas, actualizar estado de venta|

## Descripción del proceso de interacción
El sistema tiene tres tipos de usuario, cada uno con un flujo de interacción distinto:

**Cliente (visitante de la web)**
1. Ingresa a la página de Vacaciones con Clase y navega el catálogo de paquetes turísticos.
2. Consulta el detalle de un paquete de interés (destino, fechas, precio de referencia, incluidos).
3. En vez de ser redirigido a WhatsApp (flujo actual), diligencia el formulario de cotización con destino, fechas, presupuesto y datos de contacto.
4. El sistema registra automáticamente esta información como un Lead nuevo, sin que el cliente ni ningún asesor tengan que digitar nada manualmente.
5. Es contactado posteriormente por el asesor que le fue asignado, a través del canal que este defina (llamada, WhatsApp, correo).

**Asesor comercial**
1. Inicia sesión en el panel administrativo de la app de gestión (RF-07).
2. Recibe una notificación cuando el sistema le asigna automáticamente un nuevo Lead (RF-05, RF-06).
3. Consulta el detalle del Lead y del cliente, incluyendo el historial migrado desde el Excel si aplica (RF-08, RF-10).
4. Da seguimiento al Lead: actualiza su estado durante el proceso comercial (nuevo → contactado → en negociación → venta concretada / venta perdida) y agrega observaciones (RF-09, RF-11).
5. Si la negociación se cierra, registra la venta (RF-12).
6. Consulta su panel de seguimiento con el resumen de leads nuevos, en seguimiento, ventas concretadas y ventas perdidas, el cual se actualiza en tiempo real sin recargar la página (RF-13, RF-14).

**Administrador**
1. Inicia sesión en el panel administrativo con permisos elevados.
2. Crea, edita, activa o desactiva cuentas de asesores (RF-15).
3. Tiene visibilidad global sobre los leads y ventas de todos los asesores, a diferencia del asesor, que solo ve los suyos.

Flujo general resumido:
Cliente navega catálogo → diligencia formulario → sistema crea Lead → sistema asigna Lead a un asesor → asesor da seguimiento y actualiza estado → venta concretada / perdida → panel y dashboard se actualizan en tiempo real
## Glosario de terminos
| Término | Definición |
| ------ | ------ |
| Lead | Cliente potencial que ha manifestado interés en un paquete turístico al diligenciar el formulario de cotización, y que aún no se ha convertido en una venta. |
| Asesor | Colaborador de Vacaciones con Clase encargado de dar seguimiento comercial a los leads asignados hasta cerrar la venta o descartarlos. |
| Asignación automática | Proceso mediante el cual el sistema distribuye cada nuevo lead entre los asesores disponibles de forma automática (por ejemplo, por rotación), sin intervención manual. |
| Estado del lead | Etapa del proceso comercial en la que se encuentra un lead (p. ej. nuevo, contactado, en negociación, venta concretada, venta perdida). |
| Panel de seguimiento / Dashboard | Vista dentro de la app de gestión que resume, para un asesor o para el administrador, la cantidad de leads nuevos, en seguimiento, ventas concretadas y ventas perdidas. |
| Formulario de cotización | Formulario embebido en la página web real de VCC que reemplaza el botón "Contáctanos" (que hoy solo abre WhatsApp) y captura destino, fechas, presupuesto y datos de contacto del cliente. |
| Migración de datos | Proceso de traspaso, por una única vez, del historial de clientes que hoy existe en el Excel de la empresa hacia la base de datos propia del sistema, como punto de partida. |
| Actualización en tiempo real | Capacidad del sistema de reflejar cambios (nuevo lead, cambio de estado) en el panel de los asesores sin que estos deban recargar la página, implementada mediante Django Channels. |
| Panel administrativo | Módulo de la app de gestión al que acceden asesores y administrador, distinto del catálogo público que ve el cliente. |
| Isla de datos | Término usado en el diagnóstico para describir una herramienta que almacena información pero no está conectada con el resto del flujo de la empresa (p. ej. el motor externo de vuelos/hoteles actual). |

---

# Sección 2: Determinación de necesidades
## Requisitos funcionales 
| Requisitos funcionales | Descripción |
| :--- | :--- |
| **RF-01** Visualización del catálogo | El sistema deberá permitir a los visitantes consultar el catálogo de paquetes turísticos disponibles, mostrando la información básica de cada plan. |
| **RF-02** Consulta del detalle de un paquete | El sistema deberá permitir al usuario visualizar la información detallada de un paquete turístico seleccionado. |
| **RF-03** Registro de solicitudes de información | El sistema deberá permitir que un visitante diligencie un formulario de contacto asociado a un paquete turístico para solicitar información o una cotización. |
| **RF-04** Almacenamiento de clientes potenciales | El sistema deberá registrar automáticamente la información suministrada por el usuario como un nuevo cliente potencial (Lead).|
| **RF-05** Asignación automática de leads | El sistema deberá asignar automáticamente cada nuevo Lead a un asesor disponible según la estrategia de asignación definida por la empresa (por ejemplo, rotación o distribución equitativa). |
| **RF-06** Notificación de nuevos leads | El sistema deberá notificar al asesor correspondiente cuando se le haya asignado un nuevo Lead. |
| **RF-07** Autenticación de usuarios | El sistema deberá permitir que los asesores inicien sesión mediante credenciales para acceder al panel administrativo. |
| **RF-08** Consulta de leads asignados | El sistema deberá permitir que cada asesor consulte únicamente los Leads que le han sido asignados. |
| **RF-09** Actualización del estado de un Lead | El sistema deberá permitir que el asesor actualice el estado de un Lead durante el proceso comercial. |
| **RF-10** Consulta de información del cliente | El sistema deberá permitir que el asesor consulte la información registrada del cliente potencial. |
| **RF-11** Registro de observaciones | El sistema deberá permitir que el asesor agregue observaciones o comentarios sobre cada Lead. |
| **RF-12** Registro de ventas | El sistema deberá permitir marcar un Lead como venta concretada y registrar la información básica de la venta. |
| **RF-13** Panel de seguimiento | El sistema deberá mostrar a cada asesor un panel con un resumen de: Leads nuevos, Leads en seguimiento, Ventas concretadas, Ventas perdidas |
| **RF-14** Actualización en tiempo real | l sistema deberá actualizar automáticamente el panel de los asesores cuando se registre un nuevo Lead o cambie el estado de uno existente, sin necesidad de recargar la página. |
| **RF-15** Gestión de usuarios (Administrador) | El sistema deberá permitir a un administrador crear, editar, activar o desactivar cuentas de asesores. |

## Análisis de la competencia
Se identificaron tres aplicaciones que ofrecen funcionalidades similares a la solución planteada (captura de leads vía formulario + gestión/seguimiento comercial):

| Aplicación | Empresa | Costo aproximado | Diferenciador de nuestra solución |
| ------ | ------ | ------ | ------ |
| Bitrix24 | Bitrix Inc. | Plan gratuito disponible (usuarios ilimitados, funciones básicas); planes pagos desde ~US$40-69/mes para 5 usuarios | Bitrix24 es una suite genérica todo-en-uno (CRM + proyectos + RRHH + videollamadas) que VCC ya usa parcialmente y que, según el propio diagnóstico, no está integrada con el catálogo web real ni con el formulario de contacto. Nuestra solución nace conectada directamente al sitio web de VCC (reemplaza el botón "Contáctanos") y a un dashboard hecho a la medida del flujo comercial de la empresa, sin la complejidad ni curva de aprendizaje de una suite genérica. |
| HubSpot CRM | HubSpot Inc. | CRM básico gratuito (funciones limitadas: 1 pipeline, notificaciones limitadas); planes pagos desde ~US$15-50/usuario/mes | HubSpot es una plataforma robusta pero pensada para marketing y ventas B2B a gran escala, con costos que escalan rápido por usuario y por contactos. Nuestra solución no tiene costo de licenciamiento recurrente por usuario, se ajusta 1:1 a los campos y estados del proceso de venta de paquetes turísticos, y no requiere pagar por funcionalidades que VCC no necesita (marketing automation, CMS, etc.). |
| Zoho CRM | Zoho Corporation | Plan gratuito limitado a 3 usuarios; planes pagos desde ~US$14/usuario/mes | Zoho también es un CRM genérico de propósito general, con el plan gratuito limitado en número de usuarios (insuficiente para el equipo de asesores de VCC) y sin integración nativa con la web actual de la empresa. Nuestra solución no tiene tope de usuarios, se integra directamente con el catálogo existente y automatiza la asignación de leads sin necesidad de configurar workflows genéricos. |

Ventaja competitiva general: a diferencia de estas tres herramientas, que son productos genéricos de mercado que VCC tendría que adaptar y pagar por usuario, la solución propuesta ataca puntualmente el hallazgo del diagnóstico (fragmentación entre el catálogo web, WhatsApp, Excel y el motor de reservas externo), integrándose directamente con el sitio real de la empresa y migrando el histórico existente, sin licenciamiento recurrente ni funcionalidades sobrantes.


---

# Sección 3: User Story Mapping y Backlog del producto
## Story Mapping
![Story Mapping Image](https://github.com/myripyesid/vacaciones-con-clase/issues/2#issuecomment-5234068955)

---

# Diseño de la arquitectura


# 1. Alcance del MVP 

 

El **MVP de Vacaciones con Clase** tiene como objetivo digitalizar y centralizar el proceso de captación y seguimiento de clientes interesados en los planes turísticos de la agencia. 

 

## Funcionalidades incluidas 

 

- **Catálogo de planes turísticos:** visualización de los planes disponibles. 

- **Registro de clientes:** formulario para capturar los datos del cliente interesado. 

- **Asociación con el plan:** registro del plan turístico en el que está interesado el cliente. 

- **Centralización de información:** almacenamiento de los datos en una base de datos. 

- **Gestión de oportunidades:** consulta de los clientes interesados por parte de los asesores. 

- **Seguimiento:** actualización del estado de las oportunidades de venta. 

 

## Fuera del alcance del MVP 

 

Las funcionalidades adicionales que no sean necesarias para validar este flujo principal se desarrollarán en futuras versiones. 

 

# 2. Dimensiones del sistema y requisitos no funcionales 

 

## Dimensiones del sistema 

 

| Dimensión | Valor esperado | 

|---|---| 

| Usuarios del catálogo | Hasta 100 usuarios consultando simultáneamente los planes turísticos. | 

| Clientes potenciales | Sin límite fijo de registros. La capacidad estará condicionada por los recursos disponibles del servidor y la infraestructura utilizada para PostgreSQL. | 

| Usuarios administrativos | Hasta 10 asesores gestionando clientes potenciales. | 

| Tiempo de respuesta | Máximo de 2 segundos para las operaciones principales bajo condiciones normales. | 

| Peticiones por segundo | Hasta 10 peticiones por segundo en condiciones normales de operación. | 

| Crecimiento de datos | El sistema deberá permitir el crecimiento progresivo de clientes potenciales, planes y oportunidades de venta. | 

 

# 3. Modelado del dominio 

 

El dominio del sistema está compuesto por las entidades principales que participan en el proceso de captación y gestión de clientes interesados en los planes turísticos. 

 

## Entidades principales 

 

### Plan 

 

Representa los planes turísticos ofrecidos por la agencia. Contiene la información necesaria para que los clientes puedan conocer las opciones disponibles. 

 

### Cliente 

 

Representa a la persona que proporciona sus datos mediante el formulario de interés y que puede convertirse en un cliente de la agencia. 

 

### Solicitud / Lead 

 

Representa el interés de un cliente en un plan turístico. Permite registrar la solicitud y realizar el seguimiento correspondiente durante el proceso de venta. 

 

### Asesor 

 

Representa al usuario encargado de gestionar las solicitudes o leads, realizar el seguimiento de los clientes y actualizar la información relacionada con las oportunidades de venta. 

 

## Relaciones entre las entidades 

 

- Un **Cliente** puede realizar una o varias **Solicitudes / Leads**. 

- Una **Solicitud / Lead** corresponde a un **Plan** de interés. 

- Un **Asesor** gestiona las **Solicitudes / Leads** asignadas. 

- Un **Plan** puede estar asociado a múltiples **Solicitudes / Leads**. 

<img width="1600" height="1552" alt="DiagramaArquitectura" src="https://github.com/user-attachments/assets/4537219a-11d2-4fdc-bc8a-080bd9f68434" />


---

# 4. Descripción de los Componentes
| Componente | Tecnología | Función | Se comunica con |
|---|---|---|---|
| *1. Formulario Web (Frontend público)* | React (Vite) + Tailwind CSS | Punto de entrada para clientes. Permite explorar el catálogo de planes turísticos, ver detalles/filtrar destinos y diligenciar el formulario de solicitud de información (épicas HE-01 y HE-02). Es responsive, sin necesidad de autenticación. Al enviarse el formulario, además de registrar la solicitud, construye dinámicamente un mensaje de WhatsApp prellenado con la información diligenciada (destino, fechas, número de viajeros, presupuesto, nombre del cliente) y redirige automáticamente al cliente hacia WhatsApp para iniciar la conversación con el asesor. | API REST vía peticiones HTTPS (JSON), para registrar el Lead antes de redirigir; y con WhatsApp, mediante el enlace generado. |
| *2. App de Gestión (Frontend interno)* | React (Vite) + Tailwind CSS, con rutas protegidas por rol (Asesor / Administrador) | Interfaz interna donde los asesores gestionan leads, hacen seguimiento de oportunidades y registran ventas (épicas HE-03 y HE-04). Requiere autenticación. | API REST (HTTPS) para operaciones CRUD, y con el Servicio de Tiempo Real (WebSocket) para recibir notificaciones instantáneas de nuevos leads y cambios de estado. |
| *3. API REST (Backend)* | Django + Django REST Framework (DRF) | Núcleo de la lógica de negocio. Expone endpoints para gestionar Planes, Solicitudes, Leads, Asesores y Ventas. Valida datos, aplica reglas de negocio (ej. asignación de leads) y gestiona autenticación mediante JWT. El ORM de Django facilita el mapeo de las entidades del dominio a la base de datos. | Base de datos (mediante el ORM de Django) y con el Servicio de Tiempo Real (Channel Layer) para emitir eventos. |
| *4. Servicio de Tiempo Real* | Django Channels, con Redis como channel layer | Emite eventos en vivo hacia la App de Gestión cuando ocurre un cambio relevante: creación de un lead nuevo (HU-26) o actualización de estado de una oportunidad (HU-27), sin que el asesor tenga que refrescar la página. Se implementa mediante consumers de Channels, equivalentes a las vistas de DRF pero para conexiones WebSocket. *Detalle de implementación (según AC de HU-26):* las notificaciones son privadas por asesor, no un broadcast general. Al conectarse, el cliente WebSocket se autentica con el JWT del asesor y el servidor lo une a un group de Channels identificado por su asesor_id. | API REST (Django) y Redis, que actúa como intermediario para distribuir los eventos. |
| *5. Base de Datos* | PostgreSQL | Almacenamiento centralizado y relacional de las entidades del dominio: Cliente, Plan, Solicitud, Lead, Asesor, Venta. Garantiza integridad referencial (ej. un Lead siempre pertenece a un Cliente y puede estar asignado a un Asesor). | API REST, mediante queries SQL. |
| *6. Integración con WhatsApp* | Enlace wa.me con mensaje prellenado (deep link) | Punto de contacto inicial entre cliente y asesor. Se dispara automáticamente desde el Formulario Web al momento en que el cliente envía su solicitud, sin requerir que el asesor lo inicie manualmente. El mensaje prellenado incluye toda la información diligenciada en el formulario, de modo que el asesor tiene el contexto completo desde el primer mensaje recibido. La opción de contacto manual desde la App de Gestión (HU-17) se conserva como canal secundario para reabrir la conversación en seguimientos posteriores. | Formulario Web (generación y redirección automática) y, de forma secundaria, App de Gestión (contacto manual de seguimiento). |

# 5. Diagrama de Componentes del Sistema

<img width="1143" height="760" alt="Diagrama de componentes" src="https://github.com/user-attachments/assets/6efcbdbb-4907-427d-8e0a-2414f6c17367" />



# Diseño de Interfaces

## Objetivo

El diseño de interfaces busca representar de manera visual e interactiva la solución propuesta para Vacaciones con Clase, permitiendo validar inicialmente la experiencia de los usuarios antes de la implementación definitiva.


- Cliente: consulta de planes, visualización del detalle de un paquete y envío de una solicitud de información mediante un formulario.
- Asesor: inicio de sesión, consulta de Leads asignados, seguimiento de oportunidades y actualización del estado de las ventas.

## Herramientas utilizadas

El diseño y prototipo interactivo fueron realizados utilizando **Figma y Figma Make**.

## Prototipo

El prototipo permite navegar entre las principales interfaces diseñadas para el cliente y el asesor.



## Prueba inicial del prototipo

Se realizó una prueba inicial de aceptación del prototipo con dos usuarios.

Los usuarios fueron familiares de uno de los integrantes del proyecto y no tenían conocimiento previo sobre el funcionamiento de la aplicación. Se les solicitó realizar las tareas principales del flujo como si fueran usuarios reales del sistema.

### Casos de prueba

| Caso | Acción del usuario | Resultado esperado | Resultado |

 CP-01:  Entrar al catálogo y buscar un plan | El usuario puede visualizar los planes disponibles |  Aprobado |

 CP-02:  Seleccionar un plan | Se muestra la información del plan |  Aprobado |

 CP-03:  Seleccionar la opción para solicitar información | Se abre el formulario de solicitud |  Aprobado |

 CP-04:  Completar y enviar el formulario | Se muestra una confirmación de solicitud |  Aprobado |

 CP-05:  Entrar como asesor y consultar un Lead | El asesor puede visualizar la información del Lead y su estado |  Aprobado |

### Resultado de la prueba

Los dos usuarios lograron completar los casos de prueba planteados 


**Enlace al prototipo:**  
https://read-silk-90095017.figma.site/

### Evidencias de reuniones
- ![evidencia 1: weekly con el cliente](https://private-user-images.githubusercontent.com/139806350/638451435-0fe02f8e-d9ff-4494-bbd9-82e906040dbc.jpeg?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3ODcxNzEwNTAsIm5iZiI6MTc4NzE3MDc1MCwicGF0aCI6Ii8xMzk4MDYzNTAvNjM4NDUxNDM1LTBmZTAyZjhlLWQ5ZmYtNDQ5NC1iYmQ5LTgyZTkwNjA0MGRiYy5qcGVnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI2MDgxOSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNjA4MTlUMjAxOTEwWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9NTkxZWYxNjZiZmViYmMyYzc2ODY4OWU3ZDFkYWRmMGU3ZGZkMDg4ODZkYWViMjBkODk5Y2U4NzNkNGFkMDg1ZiZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmcmVzcG9uc2UtY29udGVudC10eXBlPWltYWdlJTJGanBlZyJ9.qMPkxNJYy9vZEJcQ6uQ9cdsyVOFDjpqSaUkphaQQIpY)
- ![evidencia 2: daily](https://private-user-images.githubusercontent.com/139806350/638451654-e8887b22-2b87-4f5d-a753-32800e5c1449.jpeg?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3ODcxNzEwMTUsIm5iZiI6MTc4NzE3MDcxNSwicGF0aCI6Ii8xMzk4MDYzNTAvNjM4NDUxNjU0LWU4ODg3YjIyLTJiODctNGY1ZC1hNzUzLTMyODAwZTVjMTQ0OS5qcGVnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI2MDgxOSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNjA4MTlUMjAxODM1WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZjMwNzJkYWVlNDg4ZWQzYmE4MWE1ZDkxYzc5YTE0YTY3NzY2YjU5ZjNmMDJkNGM5MjZjZjBiZThhYjg0MzE3OSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmcmVzcG9uc2UtY29udGVudC10eXBlPWltYWdlJTJGanBlZyJ9.cTJLGNbEKWhEivUG05S5t3xAkPaV1HtANudOlwwFJZ4)
