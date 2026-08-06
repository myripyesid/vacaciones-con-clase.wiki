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
 Placholder de texto

## Glosario de terminos
 Placeholder de texto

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
Placeholder de texto

---

# Sección 3: User Story Mapping y Backlog del producto
placeholder de texto

---

# Diseño de la arquitectura
placeholder de texto

---

# Diseño de Interfaces
Placeholder de texto