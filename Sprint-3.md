<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Vacaciones con Clase — Wiki Sprint 3 (Producto Final)</h1>
<blockquote>
<p><strong>Proyecto Integrador 2 · Entrega Sprint 3</strong>
Plataforma web para que una agencia de viajes publique su catálogo de planes turísticos, capture solicitudes de clientes (leads) y permita a sus asesores gestionarlas en un CRM interno.</p>
</blockquote>
<blockquote>
<p>📌 <strong>Cómo usar este documento:</strong> todo lo que está entre <code>[CORCHETES EN MAYÚSCULAS]</code> es un <em>placeholder</em> que el equipo debe reemplazar (nombres, fechas, enlaces, videos, capturas, datos reales de las pruebas). El resto está redactado a partir del código del repositorio y de la información entregada por el equipo.</p>
</blockquote>
<hr>
<h2>Tabla de contenido</h2>
<ol>
<li><a href="https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#1-informaci%C3%B3n-general-y-enlaces">Información general y enlaces</a></li>
<li><a href="https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#2-resumen-del-sprint-3">Resumen del Sprint 3</a></li>
<li><a href="https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#3-producto-de-software-mvp">Producto de software (MVP)</a></li>
<li><a href="https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#4-backlog-y-cierre-del-sprint">Backlog y cierre del Sprint</a></li>
<li><a href="https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#5-evidencias-de-las-ceremonias">Evidencias de las ceremonias</a></li>
<li><a href="https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#6-caso-de-negocio--versi%C3%B3n-final">Caso de Negocio — versión final</a></li>
<li><a href="https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#7-casos-de-prueba-dise%C3%B1ados-y-ejecutados">Casos de prueba diseñados y ejecutados</a></li>
<li><a href="https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#8-pruebas-autom%C3%A1ticas-de-software">Pruebas automáticas de software</a></li>
<li><a href="https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#9-resultados-de-las-pruebas-de-usabilidad">Resultados de las pruebas de usabilidad</a></li>
<li><a href="https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#10-manual-de-usuario">Manual de Usuario</a></li>
<li><a href="https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#11-despliegue-de-la-aplicaci%C3%B3n">Despliegue de la aplicación</a></li>
<li><a href="https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#12-sustentaci%C3%B3n">Sustentación</a></li>
<li><a href="https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#13-deuda-t%C3%A9cnica-y-plan-para-un-hipot%C3%A9tico-sprint-4">Deuda técnica y plan para un hipotético Sprint 4</a></li>
<li><a href="https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#14-checklist-de-entrega">Checklist de entrega</a></li>
</ol>
<hr>
<h2>1. Información general y enlaces</h2>

Ítem | Detalle
-- | --
Proyecto | Vacaciones con Clase
Curso | Proyecto Integrador 2
Sprint | 3 — Producto final
Cliente | Vacaciones con Clase
Fechas del sprint | 1 de noviembre → 11 de noviembre (2026)
Sprint Goal | Despliegue, pruebas unitarias y de usabilidad

</body></html><!--EndFragment-->
</body>
</html># Vacaciones con Clase — Wiki Sprint 3 (Producto Final)

> **Proyecto Integrador 2 · Entrega Sprint 3**
> Plataforma web para que una agencia de viajes publique su catálogo de planes turísticos, capture solicitudes de clientes (leads) y permita a sus asesores gestionarlas en un CRM interno.

> 📌 **Cómo usar este documento:** todo lo que está entre `[CORCHETES EN MAYÚSCULAS]` es un *placeholder* que el equipo debe reemplazar (nombres, fechas, enlaces, videos, capturas, datos reales de las pruebas). El resto está redactado a partir del código del repositorio y de la información entregada por el equipo.

---

## Tabla de contenido

1. [[Información general y enlaces](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#1-informaci%C3%B3n-general-y-enlaces)](#1-información-general-y-enlaces)
2. [[Resumen del Sprint 3](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#2-resumen-del-sprint-3)](#2-resumen-del-sprint-3)
3. [[Producto de software (MVP)](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#3-producto-de-software-mvp)](#3-producto-de-software-mvp)
4. [[Backlog y cierre del Sprint](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#4-backlog-y-cierre-del-sprint)](#4-backlog-y-cierre-del-sprint)
5. [[Evidencias de las ceremonias](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#5-evidencias-de-las-ceremonias)](#5-evidencias-de-las-ceremonias)
6. [[Caso de Negocio — versión final](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#6-caso-de-negocio--versi%C3%B3n-final)](#6-caso-de-negocio--versión-final)
7. [[Casos de prueba diseñados y ejecutados](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#7-casos-de-prueba-dise%C3%B1ados-y-ejecutados)](#7-casos-de-prueba-diseñados-y-ejecutados)
8. [[Pruebas automáticas de software](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#8-pruebas-autom%C3%A1ticas-de-software)](#8-pruebas-automáticas-de-software)
9. [[Resultados de las pruebas de usabilidad](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#9-resultados-de-las-pruebas-de-usabilidad)](#9-resultados-de-las-pruebas-de-usabilidad)
10. [[Manual de Usuario](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#10-manual-de-usuario)](#10-manual-de-usuario)
11. [[Despliegue de la aplicación](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#11-despliegue-de-la-aplicaci%C3%B3n)](#11-despliegue-de-la-aplicación)
12. [[Sustentación](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#12-sustentaci%C3%B3n)](#12-sustentación)
13. [[Deuda técnica y plan para un hipotético Sprint 4](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#13-deuda-t%C3%A9cnica-y-plan-para-un-hipot%C3%A9tico-sprint-4)](#13-deuda-técnica-y-plan-para-un-hipotético-sprint-4)
14. [[Checklist de entrega](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#14-checklist-de-entrega)](#14-checklist-de-entrega)

---

## 1. Información general y enlaces

| Ítem | Detalle |
|---|---|
| **Proyecto** | Vacaciones con Clase |
| **Curso** | Proyecto Integrador 2 |
| **Sprint** | 3 — Producto final |
| **Cliente** | Vacaciones con Clase |
| **Fechas del sprint** | 1 de noviembre → 11 de noviembre (2026) |
| **Sprint Goal** | Despliegue, pruebas unitarias y de usabilidad |

### Equipo

| Integrante | Rol |
|---|---|
| Marbin Rivera | Scrum Master, Backend |
| Juan Esteban Peña Rojas | Frontend |
| Diego Sandoval | Product Owner |
| Juan José Restrepo | Backend |
| Camilo Moreno | Frontend |

### Enlaces clave

| Recurso | Enlace |
|---|---|
| 🌐 **Aplicación desplegada** | http://3.145.64.78:3000/ |
| 🔌 **API** | Sin URL independiente: el backend corre contenerizado junto al frontend (ver [[sección 11](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#11-despliegue-de-la-aplicaci%C3%B3n)](#11-despliegue-de-la-aplicación)) |
| 🛠️ **Panel de administración** | `[URL_PANEL_ADMIN — CONFIRMAR]` |
| 💻 **Repositorio** | https://github.com/myripyesid/vacaciones-con-clase (rama `despliegue`) |
| 📋 **Tablero / Backlog** | [[Vacaciones con clase — Backlog (GitHub Projects)](https://github.com/users/myripyesid/projects/1)](https://github.com/users/myripyesid/projects/1) |
| 🗂️ **Repositorio de ceremonias y evidencias** | `[ENLACE]` |
| 🎥 **Videos de pruebas de usabilidad** | [[S1](https://drive.google.com/file/d/1pYqs5oi3OnTToBRg5jKnB1sfrIHV2kng/view)](https://drive.google.com/file/d/1pYqs5oi3OnTToBRg5jKnB1sfrIHV2kng/view) · [[S2](https://drive.google.com/file/d/1KiT-euuSD-jMrdBrifLRcqe8kvohr7zJ/view)](https://drive.google.com/file/d/1KiT-euuSD-jMrdBrifLRcqe8kvohr7zJ/view) · [[S3](https://drive.google.com/file/d/1tM-XUTg3TKhUnfTFBgOSyWNi5S6g9SDi/view)](https://drive.google.com/file/d/1tM-XUTg3TKhUnfTFBgOSyWNi5S6g9SDi/view) |
| 🎥 **Video del manual de usuario** | `[ENLACE_VIDEO_MANUAL]` |

### Credenciales de demostración (solo para evaluación)

| Rol | Usuario | Contraseña |
|---|---|---|
| Asesor de prueba | `lola.lozano` | `password123` |
| Administrador | `[USUARIO_ADMIN_DEMO]` | `[CONTRASEÑA_DEMO]` |

> ⚠️ Cuenta creada solo para la evaluación. Si la wiki es pública, cambien o eliminen esta contraseña después de la sustentación (y no usen una contraseña que usen en otros sitios).

---

## 2. Resumen del Sprint 3

**Sprint Goal:** Despliegue, pruebas unitarias y de usabilidad.

### Qué se logró

- ✅ Catálogo público de planes turísticos con búsqueda, detalle de plan y formulario de solicitud (cotización).
- ✅ Inicio de sesión de asesores mediante token y CRM interno.
- ✅ Dashboard del asesor con métricas por estado y pipeline de leads.
- ✅ Listado de leads con búsqueda en vivo (con *debounce*), resaltado de leads nuevos y contador en el menú lateral.
- ✅ Vista de detalle de un lead (cliente, plan de interés y datos de la solicitud).
- ✅ Aplicación dockerizada (PostgreSQL + Django + React/Nginx) con un solo comando.
- ✅ 13 pruebas automáticas del backend, todas en verde.
- ✅ Despliegue en nube pública (AWS EC2): http://3.145.64.78:3000/
- ✅ Pruebas de usabilidad: 3 sesiones grabadas con 2 personas, con 17 problemas de interfaz identificados y priorizados (ver [[sección 9](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#9-resultados-de-las-pruebas-de-usabilidad)](#9-resultados-de-las-pruebas-de-usabilidad)).

### Qué quedó pendiente (deuda hacia el cliente)

Ver el detalle en la [[sección 13](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#13-deuda-t%C3%A9cnica-y-plan-para-un-hipot%C3%A9tico-sprint-4)](#13-deuda-técnica-y-plan-para-un-hipotético-sprint-4).

---

## 3. Producto de software (MVP)

### 3.1 Arquitectura

```
┌────────────────────┐   HTTP/JSON    ┌──────────────────────┐    SQL    ┌────────────────┐
│  Frontend          │ ─────────────▶ │  Backend             │ ────────▶ │  PostgreSQL 16 │
│  React 19 + Vite   │ ◀───────────── │  Django 6 + DRF      │ ◀──────── │                │
│  Tailwind CSS 4    │                │  Gunicorn + WhiteNoise│          └────────────────┘
│  (servido con Nginx)│               └──────────────────────┘
└────────────────────┘
```

| Capa | Tecnología | Detalle |
|---|---|---|
| Frontend | React 19, Vite, Tailwind CSS 4 | SPA con dos experiencias: sitio público (cliente) y portal de asesores (CRM). Se compila y se sirve con Nginx. |
| Backend | Django 6.1, Django REST Framework 3.18 | API REST, autenticación por token, CORS con `django-cors-headers`, archivos estáticos con WhiteNoise. |
| Base de datos | PostgreSQL 16 (Alpine) | Volumen persistente `postgres_data`. |
| Contenedores | Docker + Docker Compose | Tres servicios: `db`, `backend` (puerto 8000), `frontend` (puerto 3000 → 80). |
| Calidad | Django `TestCase` + DRF `APIClient`, ESLint | 13 pruebas automáticas. |

### 3.2 Estructura del repositorio

```
vacaciones-con-clase/
├── backend/
│   ├── config/            # settings, urls, wsgi/asgi
│   ├── core/
│   │   ├── models.py      # Plan, Cliente, Asesor, Lead, Venta
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   ├── tests.py       # pruebas automáticas
│   │   └── management/commands/seed_db.py   # datos de prueba
│   ├── postman/           # colección de Postman
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── pages/         # Home, Dashboard, LeadsBoard
│   │   ├── components/
│   │   │   ├── client/    # Navbar, Hero, PlanCard, PlanDetail, Form, Footer...
│   │   │   ├── advisor/   # Sidebar, MetricsGrid, PipelineSection, LeadsTable, LeadDetail...
│   │   │   └── common/    # Login, BrandLogo
│   │   ├── api/           # leads.js, planes.js
│   │   └── hooks/useDebounce.js
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

### 3.3 Modelo de datos

| Entidad | Campos principales | Relaciones |
|---|---|---|
| **Plan** | título, descripción, destino, precio de referencia, incluye, activo, fecha de creación | 1 Plan → N Leads |
| **Cliente** | nombre completo, email, teléfono, fecha de registro | 1 Cliente → N Leads |
| **Asesor** | disponible | 1:1 con `User` de Django; 1 Asesor → N Leads |
| **Lead** | presupuesto, fechas tentativas, estado, observaciones, fecha de creación | Cliente, Plan, Asesor (opcional) |
| **Venta** | monto final, fecha de venta | 1:1 con Lead |

**Estados de un lead:** `NUEVO` → `CONTACTADO` → `NEGOCIACION` → `GANADO` (venta concretada) / `PERDIDO` (venta perdida).

### 3.4 Endpoints de la API

Base: `/api/` (el backend corre contenerizado junto al frontend; no tiene URL pública independiente)

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| `GET` | `/planes/` | Público | Lista los planes activos. |
| `GET` | `/planes/{id}/` | Público | Detalle de un plan activo. |
| `POST` | `/leads/` | Público | Registra la solicitud del cliente. Crea o reutiliza el cliente (por email), crea el lead en estado `NUEVO` y asigna asesor, todo dentro de una transacción atómica. |
| `POST` | `/solicitudes/` | Público | Variante del registro de solicitud (asigna al primer asesor disponible). |
| `POST` | `/login/` | Público | Devuelve el token de autenticación (`username`, `password`). |
| `GET` | `/asesor/leads/` | Token | Leads del asesor autenticado, del más reciente al más antiguo. Filtro opcional `?estado=NUEVO`. |
| `GET` | `/asesor/leads/{id}/` | Token | Detalle de un lead; devuelve `404` si no pertenece al asesor autenticado. |

**Ejemplo — crear una solicitud**

```http
POST /api/leads/
Content-Type: application/json

{
  "nombre_completo": "María Fernanda Ospina",
  "email": "maria@example.com",
  "telefono": "3001234567",
  "plan_id": 1,
  "fechas_tentativas": "2026-12-15",
  "observaciones": "Viajamos 3 personas"
}
```

Respuesta `201 Created`:

```json
{
  "status": "success",
  "mensaje": "Solicitud registrada correctamente.",
  "data": { "lead_id": 31, "cliente": "María Fernanda Ospina", "plan": "Cartagena Mágica", "asesor_asignado": "carlos.mendoza" }
}
```

**Autenticación:** enviar el header `Authorization: Token <token>` en los endpoints de asesor.

### 3.5 Funcionalidades entregadas

#### Sitio público (cliente)

| Funcionalidad | Descripción |
|---|---|
| Página de inicio | Hero, planes destacados y sección «¿Por qué nosotros?». |
| Catálogo de planes | Tarjetas de planes y buscador por nombre de plan. |
| Detalle del plan | Descripción, galería, listado de lo que incluye y botón para solicitar. |
| Formulario de solicitud | Nombre, correo, teléfono, número de viajeros, fechas tentativas y observaciones. Mensaje de confirmación al enviar. |

#### Portal de asesores (CRM)

| Funcionalidad | Descripción |
|---|---|
| Login | Acceso con usuario y contraseña; el token se guarda en el navegador. |
| Dashboard | Seis métricas (nuevos, en contacto, cotizaciones, ventas, oportunidades perdidas, ingresos totales), pipeline por etapa y actividad reciente. |
| Leads | Tabla de leads con búsqueda en vivo por nombre, correo, teléfono o plan; los leads `NUEVO` se resaltan y se cuentan en el menú lateral. |
| Detalle de lead | Datos del cliente (con enlaces `mailto:` y `tel:`), plan de interés y datos de la solicitud. |
| Cierre de sesión | Elimina el token y regresa al sitio público. |

### 3.6 Trazabilidad con las historias de usuario

> Completar con la numeración y criterios de aceptación del backlog oficial del equipo. La columna «Evidencia» se llena con el enlace al PR/commit.

| HU | Historia (resumen) | Estado | Dónde está implementada | Evidencia |
|---|---|---|---|---|
| HU-01 / HU-02 | Consultar el catálogo de planes | `[Hecha/Pendiente]` | `GET /planes/`, `CatalogSection`, `FeaturedPlans` | `[ENLACE PR]` |
| HU-03 / HU-04 | Ver el detalle de un plan | `[Hecha/Pendiente]` | `GET /planes/{id}/`, `PlanDetail` | `[ENLACE PR]` |
| HU-06 | Enviar una solicitud de cotización | `[Hecha/Pendiente]` | `POST /leads/`, `Form` | `[ENLACE PR]` |
| HU-13 | Ver mis leads asignados | `[Hecha/Pendiente]` | `GET /asesor/leads/`, `LeadsBoard`, `LeadsTable` | `[ENLACE PR]` |
| HU-14 | Identificar nuevos leads | `[Hecha/Pendiente]` | `?estado=NUEVO`, resaltado y contador en `Sidebar` | `[ENLACE PR]` |
| HU-15 | Consultar el detalle de un lead | `[Hecha/Pendiente]` | `GET /asesor/leads/{id}/`, `LeadDetail` | `[ENLACE PR]` |
| `[OTRAS HU DEL SPRINT 3]` | `[...]` | `[...]` | `[...]` | `[...]` |

### 3.7 Gestión técnica (Git)

| Aspecto | Detalle |
|---|---|
| Repositorio | https://github.com/myripyesid/vacaciones-con-clase |
| Estrategia de ramas | `[DESCRIBIR: p. ej. main / despliegue / feature/HU-XX]` |
| Convención de commits | `[DESCRIBIR]` |
| Pull requests y revisiones | `[ENLACE A PRs CERRADOS]` |
| Contribución por integrante | `[CAPTURA DE GitHub → Insights → Contributors]` |

> 🖼️ `![Historial de commits y contribuidores](URL_CAPTURA_GITHUB_INSIGHTS)`

### 3.8 Cómo ejecutar el proyecto en local

```bash
git clone https://github.com/myripyesid/vacaciones-con-clase.git
cd vacaciones-con-clase
git checkout despliegue

docker compose up -d --build
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py createsuperuser
docker compose exec backend python manage.py seed_db --total 30
```

- Frontend: `http://localhost:3000`
- Admin de Django: `http://localhost:8000/admin/`
- El comando `seed_db` crea 4 asesores de prueba, planes, clientes y leads con datos en español.

---

## 4. Backlog y cierre del Sprint

> Requisito del documento maestro: **backlog al día y sprints cerrados**.

| Elemento | Estado | Evidencia |
|---|---|---|
| Sprint 1 cerrado | `[SÍ/NO]` | `[ENLACE]` |
| Sprint 2 cerrado | `[SÍ/NO]` | `[ENLACE]` |
| Sprint 3 cerrado | `[SÍ/NO]` | `[ENLACE]` |
| Historias no terminadas movidas al backlog / Sprint 4 | `[SÍ/NO]` | `[ENLACE]` |

Tablero: [[Vacaciones con clase — Backlog](https://github.com/users/myripyesid/projects/1)](https://github.com/users/myripyesid/projects/1)

> 🖼️ `![Tablero del Sprint 3 al cierre](URL_CAPTURA_TABLERO)`
> 🖼️ `![Burndown / velocidad del sprint](URL_CAPTURA_BURNDOWN)`

### Sprint Backlog

| ID | Historia / tarea | Responsable | Puntos | Estado final |
|---|---|---|---|---|
| `[HU-XX]` | `[...]` | `[...]` | `[...]` | `[Hecha/Pendiente]` |

### Actualización de documentos de entregas anteriores

| Documento | ¿Se actualizó? | Qué cambió |
|---|---|---|
| `[Visión / Épicas / HU]` | `[SÍ/NO]` | `[...]` |
| `[Arquitectura]` | `[SÍ/NO]` | `[...]` |
| `[Protocolo de usabilidad]` | `[SÍ/NO]` | `[...]` |

---

## 5. Evidencias de las ceremonias

> Estas evidencias tienen peso en la rúbrica. Adjunten grabación, fotos o acta de cada ceremonia.

| Ceremonia | Fecha | Asistentes | Acta | Grabación / fotos |
|---|---|---|---|---|
| Sprint Planning | `[FECHA]` | `[NOMBRES]` | `[ENLACE ACTA]` | `[ENLACE]` |
| Daily Scrum #1 | `[FECHA]` | `[NOMBRES]` | `[ENLACE ACTA]` | `[ENLACE]` |
| Daily Scrum #2 | `[FECHA]` | `[NOMBRES]` | `[ENLACE ACTA]` | `[ENLACE]` |
| Daily Scrum #… | `[FECHA]` | `[NOMBRES]` | `[ENLACE ACTA]` | `[ENLACE]` |
| Sprint Review (con el cliente) | `[FECHA]` | `[NOMBRES]` | `[ENLACE ACTA]` | `[ENLACE]` |
| Sprint Retrospective | `[FECHA]` | `[NOMBRES]` | `[ENLACE ACTA]` | `[ENLACE]` |

### Retrospectiva del Sprint 3

| ¿Qué salió bien? | ¿Qué podemos mejorar? | Acciones de mejora |
|---|---|---|
| `[...]` | `[...]` | `[...]` |

---

## 6. Caso de Negocio — versión final

> Versión final del Caso de Negocio. Las secciones previas se conservan como resumen (pegar aquí el texto completo de la versión del Sprint 2 si se requiere); se incorpora la **actualización del Sprint 3** (propuesta de valor, beneficiarios, finanzas) y se cierra la **Sección 6 — Viabilidad del proyecto**.

### 6.0 Actualización del Sprint 3

#### Propuesta de valor

La aplicación permitirá centralizar la información de los clientes potenciales interesados en los planes turísticos y facilitar su gestión por parte de los asesores comerciales. Esto busca reducir la dispersión de información y facilitar el seguimiento de las solicitudes desde su registro hasta su asignación y consulta.

#### Beneficiarios

| Beneficiario | Beneficio |
|---|---|
| **Agencia de viajes** | Centralización de solicitudes y mejor organización de los clientes potenciales. |
| **Asesores comerciales** | Acceso a los leads asignados y a su información de contacto. |
| **Clientes potenciales** | Posibilidad de enviar solicitudes de información sobre los planes turísticos. |

### Sección 4 — Finanzas

Los valores monetarios se expresan en pesos colombianos (COP). Debido a que no se dispone de información financiera confirmada, los valores pendientes se mantienen como *por definir*.

#### Presupuesto de preoperación

Este presupuesto contempla los recursos necesarios para desarrollar y preparar el MVP para su utilización.

| Rubro | Unidad | Cantidad | Costo unitario (COP) | Subtotal (COP) |
|---|---|---|---|---|
| Personal de desarrollo | Proyecto | Por definir | Por definir | Por definir |
| Equipos de cómputo | Unidad | Por definir | Por definir | Por definir |
| Licencias de software | Licencia | Por definir | Por definir | Por definir |
| Activos digitales | Servicio | Por definir | Por definir | Por definir |
| Dominio de la aplicación | Año | Por definir | Por definir | Por definir |
| Alojamiento de la aplicación | Servicio | Por definir | Por definir | Por definir |
| Transporte | Gasto | Por definir | Por definir | Por definir |
| Registro de propiedad int. | Trámite | Por definir | Por definir | Por definir |
| Publicidad | Campaña | Por definir | Por definir | Por definir |
| **Total** | | | | **Por definir** |

**Consideraciones:**

- El desarrollo está a cargo de estudiantes. La existencia de costos salariales no está confirmada.
- El sitio web de la agencia ya existe, pero la aplicación del MVP será independiente.
- No se ha definido el proveedor de alojamiento ni la necesidad de adquirir un dominio adicional.
- Los rubros no aplicables deberán justificarse y ajustarse cuando se conozca el plan de operación.

> 📝 *Nota de actualización:* para las pruebas del Sprint 3 el MVP se alojó en una instancia de **AWS EC2** (ver [[sección 11](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#11-despliegue-de-la-aplicaci%C3%B3n)](#11-despliegue-de-la-aplicación)). El costo de ese servicio **aún no se ha incorporado** a la tabla, porque el proveedor definitivo para la operación no está acordado con el cliente.

#### Costos operacionales fijos

Gastos que podrían mantenerse periódicamente, independientemente de la cantidad de clientes gestionados.

| Rubro | Periodicidad | Valor mensual (COP) |
|---|---|---|
| Alojamiento de la aplicación | Mensual | Por definir |
| Dominio propio, si aplica | Anual | Por definir |
| Mantenimiento técnico | Según acuerdo | Por definir |
| Licencias o servicios digitales | Según proveedor | Por definir |

#### Costos variables

Gastos que pueden cambiar según el uso de la aplicación.

| Rubro | Unidad de cálculo | Valor (COP) |
|---|---|---|
| Almacenamiento adicional | Por consumo | Por definir |
| Servicios externos de pago | Por uso | Por definir |
| Procesamiento de solicitudes | Por cliente | Por definir |

No se ha confirmado que la aplicación utilice servicios externos de pago ni que exista un costo marginal por cada cliente registrado. Estos rubros deberán validarse antes de establecer el presupuesto final.

---

### Sección 6 — Viabilidad del proyecto

#### 6.1 Análisis de viabilidad técnica

| Criterio | Evaluación | Sustento |
|---|---|---|
| Madurez de la tecnología | ✅ Alta | Django, React y PostgreSQL son tecnologías estables, con amplia documentación y comunidad. |
| Capacidad del equipo | ✅ Adecuada | El equipo cuenta con perfiles de backend y frontend que construyeron y desplegaron el MVP. |
| Arquitectura | ✅ Adecuada | API REST desacoplada del frontend; el modelo de datos cubre el flujo cliente → lead → venta. |
| Portabilidad | ✅ Alta | Todo corre con Docker Compose; el mismo conjunto de contenedores funcionó en local y en una instancia EC2 de AWS. |
| Despliegue | ✅ Demostrado | El MVP está accesible desde internet en `http://3.145.64.78:3000/`. |
| Seguridad | ⚠️ Aceptable para MVP | Autenticación por token y aislamiento de datos por asesor (un asesor no puede ver leads de otro, verificado con pruebas automáticas). Para operar con datos reales se requiere HTTPS, un dominio propio y endurecer la configuración (ver [[sección 13](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#13-deuda-t%C3%A9cnica-y-plan-para-un-hipot%C3%A9tico-sprint-4)](#13-deuda-técnica-y-plan-para-un-hipotético-sprint-4)). |
| Rendimiento y escalabilidad | ✅ Suficiente | El volumen esperado de una agencia es bajo; el backend no guarda estado y puede escalarse horizontalmente. |
| Mantenibilidad | ✅ Buena | Código separado por capas y componentes; 13 pruebas automáticas en el backend. |

**Conclusión técnica:** el proyecto **es técnicamente viable**; el MVP está implementado, probado y desplegado.

#### 6.2 Análisis de viabilidad operativa

| Criterio | Evaluación | Sustento |
|---|---|---|
| Aceptación por los usuarios | ⚠️ Positiva con reservas | Un asesor comercial real de la agencia probó la aplicación como cliente y como asesor, y una persona externa dio comentarios generales (ver [[sección 9](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#9-resultados-de-las-pruebas-de-usabilidad)](#9-resultados-de-las-pruebas-de-usabilidad)). Se identificaron mejoras de interfaz que no impiden el uso del flujo principal. |
| Encaje con el proceso del cliente | ✅ Adecuado | El flujo cliente → solicitud → asesor → consulta replica el proceso comercial descrito en la propuesta de valor. |
| Funcionalidad que falta para la operación completa | ⚠️ Parcial | Aún no se puede cambiar el estado de un lead ni registrar la venta desde la interfaz (ver sección 13); hoy la aplicación sirve para **captar y consultar** leads, no para gestionar todo el ciclo de venta. |
| Capacitación necesaria | ✅ Baja | La interfaz es sencilla y existe un [[manual de usuario](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#10-manual-de-usuario)](#10-manual-de-usuario). |
| Soporte y operación | ⚠️ Por definir | Falta acordar con la agencia quién administra usuarios, respaldos y el catálogo. |

#### 6.3 Análisis económico (costo-beneficio)

Con la información disponible **no es posible calcular costo-beneficio de forma confiable**: los rubros de la Sección 4 están *por definir* porque (a) el desarrollo lo realizan estudiantes y no hay costos salariales confirmados, (b) no se ha definido el proveedor de alojamiento ni la necesidad de un dominio adicional, y (c) no se han validado costos marginales por cliente.

Lo que sí se puede afirmar:

- **Los costos de operación identificables son pocos y de naturaleza baja:** alojamiento de una instancia (la usada para pruebas fue AWS EC2), dominio y certificado si se desea un sitio propio, y mantenimiento técnico.
- **No hay costos variables confirmados** por uso, ya que la aplicación no emplea servicios externos de pago.
- **Los beneficios son principalmente operativos** (centralización de información, menor dispersión, seguimiento de solicitudes). Su valor en pesos requiere que la agencia aporte datos de su situación actual (leads por mes, tiempo de respuesta, tasa de conversión).

Para completar este análisis antes de la decisión de operación se necesita: `[COTIZAR ALOJAMIENTO Y DOMINIO]`, `[ACORDAR MANTENIMIENTO]` y `[OBTENER DATOS ACTUALES DE LA AGENCIA]`.

#### 6.4 Riesgos y mitigación

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Baja adopción por parte de los asesores | Media | Alto | Capacitación con el manual; aplicar los ajustes de usabilidad priorizados. |
| El MVP no cubre todo el ciclo de venta | Alta | Medio | Implementar en el Sprint 4 el cambio de estado y el registro de ventas. |
| Pérdida de datos | Baja | Alto | Respaldos periódicos de PostgreSQL y volumen persistente. |
| Exposición de credenciales o datos de clientes | Media | Alto | Variables de entorno, HTTPS, contraseñas robustas, rotar claves. |
| Cambio de IP al reiniciar la instancia | Media | Medio | Asociar una IP elástica o un dominio. |
| Costos de operación no definidos | Media | Medio | Cerrar los rubros de la Sección 4 con la agencia antes de operar. |

### 6.5 Conclusión del Caso de Negocio

Con base en el análisis, **el proyecto Vacaciones con Clase es viable técnica y operativamente, y su viabilidad económica queda condicionada a definir los costos de operación**:

- **Técnicamente**, la solución usa tecnologías maduras, está contenerizada, supera las pruebas automáticas y ya funciona desplegada en AWS.
- **Operativamente**, responde a la necesidad de centralizar solicitudes y facilitar el trabajo de los asesores; las pruebas de usabilidad mostraron que el flujo principal se puede usar y dejaron una lista de mejoras de interfaz.
- **Económicamente**, los costos son bajos y principalmente de alojamiento y mantenimiento, pero no pueden cuantificarse hasta que la agencia confirme el proveedor, el dominio y el acuerdo de mantenimiento.

**Recomendación:** operar el MVP en la modalidad de captación y consulta de leads, ejecutar un Sprint 4 centrado en completar el ciclo de venta (cambio de estado y registro de ventas) y en las mejoras de usabilidad, y cerrar con el cliente la Sección 4 de finanzas.

---

## 7. Casos de prueba diseñados y ejecutados

> Ejecutados para el Sprint 3. La columna **Resultado** de los casos manuales debe llenarla el equipo después de ejecutarlos en el entorno desplegado.

### 7.1 Casos de prueba funcionales (manuales)

| ID | HU | Caso | Precondiciones | Pasos | Resultado esperado | Resultado obtenido | Estado | Evidencia |
|---|---|---|---|---|---|---|---|---|
| CP-01 | HU-01 | Ver catálogo | Existen planes activos | Abrir la app → «Planes» | Se muestran las tarjetas de todos los planes activos | `[...]` | `[OK/FALLA]` | `[CAPTURA]` |
| CP-02 | HU-02 | Buscar un plan | Catálogo abierto | Escribir «Cartagena» en el buscador | Solo se muestran planes cuyo título coincide | `[...]` | `[OK/FALLA]` | `[CAPTURA]` |
| CP-03 | HU-03 | Ver detalle de plan | Catálogo abierto | Clic en un plan | Se muestran descripción, galería y lo que incluye | `[...]` | `[OK/FALLA]` | `[CAPTURA]` |
| CP-04 | HU-06 | Enviar solicitud válida | Detalle de plan abierto | «Solicitar» → completar datos → enviar | Mensaje de éxito; el lead aparece en el CRM del asesor asignado | `[...]` | `[OK/FALLA]` | `[CAPTURA]` |
| CP-05 | HU-06 | Enviar solicitud con correo inválido | Formulario abierto | Escribir un correo sin formato válido | El sistema no registra la solicitud y avisa del error | `[...]` | `[OK/FALLA]` | `[CAPTURA]` |
| CP-06 | HU-06 | Cliente que solicita dos veces | Cliente ya registrado | Enviar una segunda solicitud con el mismo correo | No se duplica el cliente; se crea un nuevo lead | `[...]` | `[OK/FALLA]` | `[CAPTURA]` |
| CP-07 | — | Login correcto | Asesor creado | Ingresar usuario y contraseña válidos | Acceso al dashboard | `[...]` | `[OK/FALLA]` | `[CAPTURA]` |
| CP-08 | — | Login incorrecto | — | Ingresar contraseña errónea | Mensaje «Credenciales inválidas»; sin acceso | `[...]` | `[OK/FALLA]` | `[CAPTURA]` |
| CP-09 | HU-13 | Ver mis leads | Asesor con leads | Menú «Leads» | Solo se listan los leads del asesor, más recientes primero | `[...]` | `[OK/FALLA]` | `[CAPTURA]` |
| CP-10 | HU-14 | Identificar leads nuevos | Hay leads `NUEVO` | Revisar la tabla y el menú lateral | Los leads nuevos aparecen resaltados y el contador coincide | `[...]` | `[OK/FALLA]` | `[CAPTURA]` |
| CP-11 | HU-13 | Buscar un lead | Leads cargados | Escribir nombre, correo, teléfono o plan | La tabla se filtra en vivo | `[...]` | `[OK/FALLA]` | `[CAPTURA]` |
| CP-12 | HU-15 | Ver detalle de lead | Leads cargados | Clic en un lead | Se muestran cliente, plan y solicitud | `[...]` | `[OK/FALLA]` | `[CAPTURA]` |
| CP-13 | — | Dashboard | Leads en varios estados | Abrir «Dashboard» | Métricas y pipeline coinciden con los leads | `[...]` | `[OK/FALLA]` | `[CAPTURA]` |
| CP-14 | — | Cerrar sesión | Sesión iniciada | «Cerrar sesión» | Regresa al sitio público y no se puede volver al CRM sin iniciar sesión | `[...]` | `[OK/FALLA]` | `[CAPTURA]` |

### 7.2 Casos de prueba no funcionales

| ID | Tipo | Caso | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-15 | Responsivo | Abrir la app en celular (≈ 390 px) | Las dos experiencias se adaptan sin desbordes | `[...]` | `[OK/FALLA]` |
| CP-16 | Seguridad | Acceder a `/api/asesor/leads/` sin token | Respuesta `401` | `[...]` | `[OK/FALLA]` |
| CP-17 | Seguridad | Pedir un lead de otro asesor | Respuesta `404` | `[...]` | `[OK/FALLA]` |
| CP-18 | Disponibilidad | Abrir la URL pública desde otra red | La app carga | `[...]` | `[OK/FALLA]` |

**Resumen de ejecución:** `[N]` casos ejecutados · `[N]` exitosos · `[N]` fallidos · `[N]` defectos registrados (`[ENLACE A ISSUES]`).

---

## 8. Pruebas automáticas de software

### 8.1 Alcance

Las pruebas viven en `backend/core/tests.py` y usan `django.test.TestCase` con `rest_framework.test.APIClient`. Cubren la autenticación, el aislamiento de datos entre asesores, el filtro de leads nuevos, el detalle de leads y la captura pública de solicitudes.

### 8.2 Inventario (13 pruebas)

| Suite | Prueba | Qué verifica |
|---|---|---|
| `AsesorLeadsAPITests` (HU-13) | `test_lista_solo_leads_del_asesor_autenticado` | Un asesor solo ve sus leads. |
| | `test_solicitud_sin_autenticacion_es_rechazada` | Sin token → `401`. |
| | `test_leads_sin_asesor_no_aparecen_en_listas` | Los leads sin asesor no se muestran a nadie. |
| | `test_usuario_autenticado_sin_perfil_recibe_lista_vacia` | Un usuario sin perfil de asesor recibe lista vacía. |
| `AsesorLeadsNuevosAPITests` (HU-14) | `test_filtra_solo_nuevos_propios` | `?estado=NUEVO` devuelve solo los nuevos propios. |
| | `test_filtro_tolera_minusculas_legacy` | El filtro tolera datos antiguos en minúscula. |
| | `test_estado_invalido_400` | Un estado inválido responde `400`. |
| | `test_orden_mas_reciente_primero_e_incluye_destino` | Orden descendente por fecha y campo `plan_destino`. |
| | `test_formulario_publico_crea_lead_NUEVO_en_mayusculas` | `POST /api/leads/` crea el lead con estado `NUEVO`. |
| `AsesorLeadDetailAPITests` (HU-15) | `test_detalle_propio` | Devuelve cliente, plan, estado y observaciones. |
| | `test_detalle_de_otro_asesor_404` | No se puede ver el lead de otro asesor. |
| | `test_detalle_inexistente_404` | Lead inexistente → `404`. |
| | `test_detalle_sin_auth_401` | Sin token → `401`. |

### 8.3 Cómo ejecutarlas

Con Docker Compose levantado:

```bash
docker compose exec backend python manage.py test core.tests
```

Sin Docker (requiere PostgreSQL accesible con la configuración de `settings.py`):

```bash
cd backend
pip install -r requirements.txt
python manage.py test core.tests
```

### 8.4 Resultado de la ejecución

```
Ran 13 tests

OK
```

> Esta salida se verificó ejecutando las pruebas sobre una base de datos SQLite en memoria. `[PEGAR AQUÍ LA SALIDA REAL DE SU EJECUCIÓN EN DOCKER/CI Y ADJUNTAR CAPTURA]`

> 🖼️ `![Ejecución de pruebas automáticas](URL_CAPTURA_TESTS)`

### 8.5 Mejoras previstas

- Pruebas para `GET /planes/`, `GET /planes/{id}/` (plan inactivo → `404`) y validaciones de `POST /leads/` (correo inválido, plan inexistente).
- Pruebas de los componentes del frontend con Vitest y React Testing Library.
- Integración continua con GitHub Actions que ejecute pruebas y `npm run lint` en cada *pull request*.

---

## 9. Resultados de las pruebas de usabilidad

> Ejecutadas con usuarios finales siguiendo el **«Protocolo de Pruebas de Usabilidad»** del Sprint 2. Enlace al protocolo: `[ENLACE_PROTOCOLO_SPRINT_2]`.
> Las tareas de la sección 9.4 se definieron a partir de las funciones reales de la aplicación; si el protocolo del Sprint 2 usa otras, **prevalece el protocolo** y deben ajustarse.

### 9.1 Objetivo

Evaluar qué tan fácil, rápido y satisfactorio es para los usuarios: (a) explorar los planes y enviar una solicitud desde el sitio público y (b) consultar y revisar leads desde el portal de asesores; e identificar mejoras de interfaz.

### 9.2 Participantes y sesiones

Se realizaron **3 sesiones grabadas con 2 personas**:

| Sesión | Participante | Perfil | Rol en la prueba | Dispositivo | Alcance de la sesión |
|---|---|---|---|---|---|
| S1 | Persona externa al equipo (familiar de un integrante) | Usuario general, `[EDAD]` | Visitante del sitio | Computador | Comentarios generales sobre la página |
| S2 | Leonardo | Asesor comercial, `[EDAD / AÑOS DE EXPERIENCIA]` | **Cliente** | Celular | Uso del sitio público como cliente |
| S3 | Leonardo | Asesor comercial | **Asesor** | Computador | Uso del portal de asesores |

**Representatividad:** Leonardo es asesor comercial y por tanto representa directamente al usuario del portal de asesores. Para el rol de cliente, S1 y S2 aportan la mirada de personas que no conocen el desarrollo.

**Limitaciones (declaradas):** la muestra es pequeña (2 personas) y una de ellas participó en dos roles, por lo que los resultados son **indicativos y no estadísticamente representativos**. Para un Sprint 4 se recomienda ampliar a `[N]` clientes potenciales adicionales.

### 9.3 Entorno y herramientas

| Elemento | Detalle |
|---|---|
| Versión probada | Aplicación desplegada: `http://3.145.64.78:3000/` · commit `[HASH]` |
| Herramienta de grabación | `[PANTALLA DEL CELULAR / OBS / MEET]` |
| Consentimiento informado | `[SÍ — ENLACE O MENCIÓN]` |
| Facilitador / observador | `[NOMBRES]` |
| Fechas de las sesiones | `[FECHAS]` |

### 9.4 Tareas aplicadas

| Tarea | Sesión | Descripción (lo que se le pide al usuario) | Criterio de éxito | Tiempo objetivo |
|---|---|---|---|---|
| T1 | S2 | «Encuentra un plan al destino que más te guste.» | Abre el detalle de un plan. | `[30 s]` |
| T2 | S2 | «Averigua qué incluye ese plan.» | Identifica la lista de inclusiones. | `[20 s]` |
| T3 | S2 | «Pide que te contacten para ese plan.» | Envía el formulario y ve la confirmación. | `[90 s]` |
| T4 | S3 | «Inicia sesión en el portal.» | Llega al dashboard. | `[30 s]` |
| T5 | S3 | «¿Cuántos leads nuevos tienes?» | Responde con la cifra correcta. | `[15 s]` |
| T6 | S3 | «Encuentra a un cliente específico y mira qué plan pidió.» | Abre el detalle del lead correcto. | `[45 s]` |
| T7 | S3 | «Revisa el presupuesto y las observaciones de ese lead.» | Ubica ambos datos. | `[20 s]` |
| — | S1 | Exploración libre con comentarios en voz alta. | No aplica. | — |

> Los **tiempos objetivo** son metas propuestas por el equipo; ajústenlas si el protocolo del Sprint 2 define otras.

### 9.5 Videos de las sesiones

| Sesión | Participante / rol | Video | Duración |
|---|---|---|---|
| S1 | Persona externa · PC · comentarios generales | 🎥 [**[Feedback_VCC.mp4](https://drive.google.com/file/d/1pYqs5oi3OnTToBRg5jKnB1sfrIHV2kng/view)**](https://drive.google.com/file/d/1pYqs5oi3OnTToBRg5jKnB1sfrIHV2kng/view) | `[mm:ss]` |
| S2 | Leonardo como **cliente** · celular | 🎥 [**[142522.mp4](https://drive.google.com/file/d/1KiT-euuSD-jMrdBrifLRcqe8kvohr7zJ/view)**](https://drive.google.com/file/d/1KiT-euuSD-jMrdBrifLRcqe8kvohr7zJ/view) | `[mm:ss]` |
| S3 | Leonardo como **asesor** · PC | 🎥 [**[142534.mp4](https://drive.google.com/file/d/1tM-XUTg3TKhUnfTFBgOSyWNi5S6g9SDi/view)**](https://drive.google.com/file/d/1tM-XUTg3TKhUnfTFBgOSyWNi5S6g9SDi/view) | `[mm:ss]` |
| Resumen | Edición con los momentos clave | 🎥 **`[VIDEO_RESUMEN_USABILIDAD]`** → `[URL_VIDEO_RESUMEN]` | `[mm:ss]` |

> ⚠️ Verifiquen que los tres enlaces de Drive tengan acceso para «Cualquier persona con el enlace» (o para el correo del profesor), o no podrán abrirse.

### 9.6 Datos recopilados

> Los datos de esta sección deben tomarse **de lo observado en los videos** (cronómetro en mano). Llenen cada `[ ]`.

**Tiempo por tarea (mm:ss)**

| Tarea | Sesión | Tiempo obtenido | Tiempo objetivo | ¿Cumplió? |
|---|---|---|---|---|
| T1 | S2 | `[ ]` | `[ ]` | `[Sí/No]` |
| T2 | S2 | `[ ]` | `[ ]` | `[Sí/No]` |
| T3 | S2 | `[ ]` | `[ ]` | `[Sí/No]` |
| T4 | S3 | `[ ]` | `[ ]` | `[Sí/No]` |
| T5 | S3 | `[ ]` | `[ ]` | `[Sí/No]` |
| T6 | S3 | `[ ]` | `[ ]` | `[Sí/No]` |
| T7 | S3 | `[ ]` | `[ ]` | `[Sí/No]` |

**Éxito y errores** (✅ completó solo · ⚠️ con ayuda o dudas · ❌ no completó)

| Tarea | Sesión | Resultado | N.º de errores o desvíos | Qué ocurrió | Minuto del video |
|---|---|---|---|---|---|
| T1 | S2 | `[ ]` | `[ ]` | `[ ]` | `[mm:ss]` |
| T2 | S2 | `[ ]` | `[ ]` | `[ ]` | `[mm:ss]` |
| T3 | S2 | `[ ]` | `[ ]` | `[ ]` | `[mm:ss]` |
| T4 | S3 | `[ ]` | `[ ]` | `[ ]` | `[mm:ss]` |
| T5 | S3 | `[ ]` | `[ ]` | `[ ]` | `[mm:ss]` |
| T6 | S3 | `[ ]` | `[ ]` | `[ ]` | `[mm:ss]` |
| T7 | S3 | `[ ]` | `[ ]` | `[ ]` | `[mm:ss]` |

**Satisfacción (escala 1 a 5)**

| Pregunta | S1 | S2 | S3 |
|---|---|---|---|
| Fue fácil completar las tareas | `[ ]` | `[ ]` | `[ ]` |
| La información era clara | `[ ]` | `[ ]` | `[ ]` |
| El diseño me resultó agradable | `[ ]` | `[ ]` | `[ ]` |
| Usaría esta aplicación | `[ ]` | `[ ]` | `[ ]` |

**Entrevista posterior (según el protocolo)**

| Pregunta | S1 | S2 | S3 |
|---|---|---|---|
| ¿Qué fue lo que más le gustó? | `[ ]` | `[ ]` | `[ ]` |
| ¿Qué fue lo más confuso o difícil? | `[ ]` | `[ ]` | `[ ]` |
| ¿Qué cambiaría o agregaría? | `[ ]` | `[ ]` | `[ ]` |

### 9.7 Problemas de usabilidad identificados

Estos hallazgos provienen de la **revisión de la interfaz** (botones, vistas y textos) y deben **confirmarse con los videos**: en la columna «Visto en video» anoten la sesión y el minuto en que el participante lo encontró, lo mencionó o se confundió; si no apareció en ninguna sesión, indíquenlo.

#### Sitio público (cliente)

| # | Hallazgo | Impacto para el usuario | Severidad | Visto en video |
|---|---|---|---|---|
| H1 | El botón **«Ver planes»** de la portada no lleva al catálogo. | El usuario cree que no funciona y debe usar el menú superior. | Alta | `[S# · mm:ss]` |
| H2 | El botón **«Conocer destinos»** de la portada no lleva a ninguna sección. | Botón sin efecto visible. | Media | `[S# · mm:ss]` |
| H3 | El cuadro de búsqueda dice «Buscar destino o plan…», pero solo encuentra por **nombre del plan**, no por destino. | Búsquedas por ciudad pueden dar «sin resultados» aunque existan planes. | Media | `[S# · mm:ss]` |
| H4 | El catálogo **no permite filtrar** por destino ni por precio. | Difícil comparar planes cuando hay muchos. | Media | `[S# · mm:ss]` |
| H5 | En el detalle, datos como **duración, tiquetes, alojamiento, «vuelos directos» y «hoteles 4-5★»** aparecen iguales en todos los planes. | Puede generar desconfianza o expectativas erróneas. | Alta | `[S# · mm:ss]` |
| H6 | Las cifras de la portada («+500 viajeros felices», etc.) son fijas. | Posible pérdida de credibilidad si no son reales. | Baja | `[S# · mm:ss]` |
| H7 | En el formulario, un error muestra solo «Error al enviar la solicitud», **sin indicar qué campo corregir**. | El usuario no sabe cómo solucionarlo. | Media | `[S# · mm:ss]` |
| H8 | Tras enviar la solicitud, la confirmación desaparece en unos 2 segundos y la pantalla vuelve sola. | El usuario puede no alcanzar a leerla ni quedar seguro de que se envió. | Media | `[S# · mm:ss]` |
| H9 | El formulario no muestra **qué asesor** lo atenderá ni un **número de referencia**. | Menos certeza sobre el seguimiento. | Baja | `[S# · mm:ss]` |
| H10 | Los enlaces del **pie de página** (redes sociales y destinos) no llevan a ninguna parte. | Enlaces que parecen rotos. | Baja | `[S# · mm:ss]` |

#### Portal de asesores

| # | Hallazgo | Impacto para el usuario | Severidad | Visto en video |
|---|---|---|---|---|
| H11 | El ítem **«Mis ventas»** del menú lateral no abre ninguna pantalla. | El asesor espera ver sus ventas y no ocurre nada. | Alta | `[S# · mm:ss]` |
| H12 | En el detalle de un lead **no se puede cambiar el estado** ni registrar que ya se contactó al cliente. | El asesor debe llevar ese seguimiento fuera de la aplicación. | Alta | `[S# · mm:ss]` |
| H13 | El enlace **«Ver todos →»** de «Actividad reciente» no cambia de pantalla. | Enlace que parece no funcionar. | Media | `[S# · mm:ss]` |
| H14 | La pantalla de acceso promete **«WhatsApp integrado»**, pero esa función no existe. | Expectativa que la app no cumple. | Media | `[S# · mm:ss]` |
| H15 | El campo de acceso dice «Correo electrónico / Usuario», pero solo funciona con el **nombre de usuario**. | Posible error al iniciar sesión con el correo. | Media | `[S# · mm:ss]` |
| H16 | El **número de viajeros** que indica el cliente no aparece en el detalle del lead. | El asesor pierde un dato útil para cotizar. | Media | `[S# · mm:ss]` |
| H17 | La métrica **«Ingresos totales»** suma el presupuesto del cliente, no el valor real de la venta. | Cifra que puede malinterpretarse. | Media | `[S# · mm:ss]` |

### 9.8 Análisis de resultados

`[REDACTAR TRAS LLENAR LA SECCIÓN 9.6. Orientación: qué tareas fueron más fáciles y cuáles más difíciles; en cuáles hubo más errores o desvíos; cómo se comparan los tiempos con los objetivos; qué diferencias hubo entre el uso en celular (S2) y en computador (S1, S3); qué comentaron los participantes; y cuáles de los hallazgos H1–H17 se confirmaron en los videos.]`

**Conclusiones preliminares (a validar con los datos):**

- El flujo principal del cliente (explorar → ver plan → solicitar) y el del asesor (ingresar → ver leads → ver detalle) **existe y puede completarse**.
- Los problemas más importantes son **botones o vistas que parecen no funcionar** (H1, H2, H11, H13) y **funciones que el asesor esperaría tener** (H12).
- La muestra es pequeña (ver limitaciones en 9.2), por lo que las conclusiones son indicativas.

### 9.9 Decisiones de ajuste

Según el documento maestro: los ajustes **sencillos** se aplican antes de la entrega final; los **complejos** se planean como historias de usuario para un hipotético Sprint 4.

| Hallazgo | Ajuste propuesto | Complejidad | Decisión | Estado / enlace |
|---|---|---|---|---|
| H1, H2 | Hacer que «Ver planes» abra el catálogo; eliminar o enlazar correctamente «Conocer destinos». | Baja | Aplicar en Sprint 3 | `[ENLACE COMMIT/PR]` |
| H3 | Buscar también por destino. | Baja | Aplicar en Sprint 3 | `[ENLACE]` |
| H7, H8 | Mensajes de error por campo y confirmación que permanezca hasta que el usuario la cierre. | Baja | Aplicar en Sprint 3 | `[ENLACE]` |
| H10, H13 | Corregir o retirar enlaces sin destino. | Baja | Aplicar en Sprint 3 | `[ENLACE]` |
| H14, H15 | Corregir los textos de la pantalla de acceso. | Baja | Aplicar en Sprint 3 | `[ENLACE]` |
| H11 | Implementar «Mis ventas» (o retirar el ítem hasta que exista). | Alta | Sprint 4: `[HU-XX]` | `[ENLACE ISSUE]` |
| H12 | Permitir cambiar el estado del lead. | Alta | Sprint 4: `[HU-XX]` | `[ENLACE ISSUE]` |
| H4 | Filtros de destino y precio en el catálogo. | Media | Sprint 4: `[HU-XX]` | `[ENLACE ISSUE]` |
| H5 | Mostrar datos reales por plan (duración, hoteles, vuelos). | Alta | Sprint 4: `[HU-XX]` | `[ENLACE ISSUE]` |
| H16, H17 | Guardar y mostrar el número de viajeros; calcular ingresos con el monto final. | Media | Sprint 4: `[HU-XX]` | `[ENLACE ISSUE]` |
| H6, H9 | Reemplazar cifras fijas por datos reales; mostrar referencia de la solicitud. | Baja/Media | Sprint 4: `[HU-XX]` | `[ENLACE ISSUE]` |

> Ajusten la columna «Decisión» a lo que realmente alcancen a aplicar antes de la entrega.

**Conclusión general:** `[¿La interfaz cumple su propósito? ¿Qué tan listo está el producto para el cliente? Sugerencia: el flujo principal funciona y es utilizable, pero requiere los ajustes priorizados para evitar confusiones.]`

---

## 10. Manual de Usuario

> **Manual de usuario de Vacaciones con Clase** — dirigido a los clientes de la agencia, a sus asesores comerciales y a su administrador.
> Cada paso tiene un espacio de captura de pantalla (`URL_CAPTURA_…`): reemplácenlo por la imagen real. En la wiki de GitHub basta con arrastrar la imagen al editor y copiar el enlace que genera.
> 🎥 **Video guía del manual:** **`[VIDEO_MANUAL_DE_USUARIO]`** → `[URL_VIDEO_MANUAL]`

### 10.1 Introducción

**Vacaciones con Clase** es una aplicación web con dos partes:

| Parte | Para quién | Para qué sirve |
|---|---|---|
| **Sitio público** | Clientes potenciales | Conocer los planes turísticos y pedir que un asesor los contacte. |
| **Portal de asesores** | Asesores comerciales | Ver las solicitudes (leads) que les llegan y consultar sus datos. |
| **Panel de administración** | Administrador de la agencia | Crear usuarios asesores y gestionar los planes. |

### 10.2 Requisitos y cómo ingresar

| Requisito | Detalle |
|---|---|
| Dispositivo | Computador, celular o tableta. |
| Navegador | Chrome, Edge, Firefox o Safari actualizados. |
| Internet | Conexión activa. |
| Dirección de la aplicación | **http://3.145.64.78:3000/** |

> 🖼️ `![Pantalla de inicio de la aplicación](URL_CAPTURA_INICIO)`

---

### 10.3 Manual del cliente (sitio público)

#### Paso 1. Entrar al sitio

Escribe la dirección de la aplicación en tu navegador. Verás la **página de inicio** con una portada, los planes destacados y una sección «¿Por qué nosotros?».

> 🖼️ `![Página de inicio](URL_CAPTURA_INICIO_CLIENTE)`

#### Paso 2. Ir al catálogo de planes

En el menú superior pulsa **Planes** o **Destinos**. También puedes usar el enlace **Ver todos los planes →** de la sección de planes destacados. Se abrirá el **Catálogo de planes** con una tarjeta por cada plan.

> 🖼️ `![Menú superior](URL_CAPTURA_MENU)`
> 🖼️ `![Catálogo de planes](URL_CAPTURA_CATALOGO)`

#### Paso 3. Buscar un plan

Escribe en el cuadro **«Buscar destino o plan…»**. La lista se actualiza mientras escribes. Para ver todos los planes de nuevo, borra el texto.

> 💡 Escribe una parte del **nombre del plan**; la búsqueda se hace sobre el nombre.

> 🖼️ `![Búsqueda en el catálogo](URL_CAPTURA_BUSQUEDA)`

#### Paso 4. Ver el detalle de un plan

Pulsa **Ver plan →** en la tarjeta que te interese. Verás:

- Las **fotos** del plan (toca una miniatura para verla más grande).
- La **descripción** y las **experiencias incluidas**.
- Lo que **no** incluye el plan.
- El **precio por persona**.

Para volver al catálogo pulsa **← Volver a los planes**.

> 🖼️ `![Detalle de un plan](URL_CAPTURA_DETALLE_PLAN)`

#### Paso 5. Pedir información o cotización

1. En el detalle del plan pulsa **«Me interesa este plan»**.
2. Se abrirá el formulario **«¿Nos cuentas más?»**. Completa:

| Campo | Qué escribir |
|---|---|
| **Nombre completo** (obligatorio) | Tu nombre y apellido. |
| **Correo electrónico** (obligatorio) | Un correo válido, por ejemplo `nombre@correo.com`. |
| **Teléfono / WhatsApp** (obligatorio) | Tu número de contacto. |
| **Número de viajeros** | Elige entre 1, 2, 3-5 o 6+. |
| **Fechas tentativas** | Cuándo te gustaría viajar. |
| **Observaciones** | Necesidades especiales, presupuesto disponible o cualquier detalle. |

3. Pulsa **«✈ Enviar solicitud»**.
4. Verás el mensaje **«¡Solicitud enviada con éxito! Hemos recibido tu información.»**
5. **Un asesor se pondrá en contacto contigo** usando el correo o el teléfono que dejaste.

> 🖼️ `![Formulario de solicitud](URL_CAPTURA_FORMULARIO)`
> 🖼️ `![Mensaje de solicitud enviada](URL_CAPTURA_CONFIRMACION)`

> 💡 Tu información es confidencial y no se comparte con terceros. No necesitas crear una cuenta.

#### Si algo sale mal (cliente)

| Situación | Qué hacer |
|---|---|
| Aparece «Error al enviar la solicitud» | Revisa que el correo tenga el formato correcto y que los campos obligatorios estén completos; vuelve a intentarlo. |
| La lista de planes aparece vacía o dice «Cargando destinos…» por mucho tiempo | Recarga la página. Si continúa, intenta más tarde o contacta a la agencia. |
| La búsqueda no encuentra un destino | Prueba con el nombre del plan o borra el texto para ver todos los planes. |
| Un botón de la portada no te lleva a ninguna parte | Usa el menú superior (**Planes** o **Destinos**). |

---

### 10.4 Manual del asesor (portal de asesores)

#### Paso 1. Iniciar sesión

1. En el menú superior del sitio pulsa **Iniciar sesión**.
2. En **«Correo electrónico / Usuario»** escribe tu **nombre de usuario** (el que te entregó el administrador).
3. Escribe tu **contraseña**.
4. Pulsa **«Ingresar al CRM →»**.
5. Si los datos no son correctos verás el mensaje *«Credenciales inválidas»*; revísalos e inténtalo de nuevo.

Para volver al sitio sin entrar, pulsa **‹ Volver al sitio**.

> 🖼️ `![Pantalla de inicio de sesión](URL_CAPTURA_LOGIN)`

> Cuenta de demostración: usuario `lola.lozano`, contraseña `password123`. *(Solo para pruebas: cámbiala o elimínala antes de usar datos reales.)*

#### Paso 2. Conocer el menú lateral

A la izquierda verás el **Portal de asesores** con estas opciones:

| Opción | Qué hace |
|---|---|
| **Dashboard** | Resumen de tu actividad. |
| **Leads** | Lista de tus solicitudes. El número al lado indica cuántos son **nuevos**. |
| **Mis ventas** | *Próximamente: esta sección aún no está disponible.* |
| **Cerrar sesión** | Sale del portal (parte inferior). |

En el celular el menú aparece como una barra en la parte superior.

> 🖼️ `![Menú lateral del asesor](URL_CAPTURA_SIDEBAR)`

#### Paso 3. Leer el Dashboard

Al entrar verás el **Dashboard** con la fecha de hoy y tres zonas:

| Zona | Qué muestra |
|---|---|
| **Tarjetas de métricas** | Nuevos leads, en contacto, cotizaciones, ventas, oportunidades perdidas e ingresos totales. |
| **Pipeline de leads** | Una barra por cada etapa, con la cantidad de leads. |
| **Actividad reciente** | Tus leads más recientes con su estado. |

> 🖼️ `![Dashboard del asesor](URL_CAPTURA_DASHBOARD)`

#### Paso 4. Ver tus leads

1. Pulsa **Leads** en el menú lateral.
2. Arriba verás cuántos leads tienes en total y **cuántos nuevos sin atender**.
3. La tabla tiene las columnas **Cliente**, **Plan**, **Fecha** y **Estado**.
4. Los **leads nuevos** aparecen **resaltados** (borde azul, nombre en negrita y un punto azul).

> 🖼️ `![Lista de leads](URL_CAPTURA_LEADS)`

**Significado de los estados**

| Estado | Significado |
|---|---|
| **Nuevo** | Acaba de llegar; todavía no se ha contactado al cliente. |
| **Contactado** | Ya hablaste con el cliente. |
| **En negociación** | Se está cotizando o negociando. |
| **Venta realizada** | El cliente compró. |
| **Oportunidad perdida** | El cliente no compró. |

#### Paso 5. Buscar y filtrar leads

- **Buscar:** escribe en la barra de búsqueda el **nombre, correo, teléfono o plan**. La tabla se filtra mientras escribes.
- **Filtrar por estado:** usa el desplegable **«Todos los estados»** y elige, por ejemplo, *Nuevo*.

> 🖼️ `![Búsqueda de leads](URL_CAPTURA_BUSQUEDA_LEADS)`
> 🖼️ `![Filtro por estado](URL_CAPTURA_FILTRO_ESTADO)`

#### Paso 6. Ver el detalle de un lead

Pulsa sobre cualquier fila. Verás el nombre del cliente, su estado y la fecha de recepción, y tres tarjetas:

| Tarjeta | Contenido |
|---|---|
| **Cliente** | Nombre, correo y teléfono (pulsa el correo para escribirle o el teléfono para llamarlo), y desde cuándo es cliente. |
| **Plan de interés** | Plan, destino, precio de referencia y qué incluye. |
| **Solicitud** | Presupuesto del cliente, fechas tentativas y observaciones. |

Para regresar a la lista pulsa **← Volver a leads**.

> 🖼️ `![Detalle de un lead](URL_CAPTURA_DETALLE_LEAD)`

> ℹ️ En esta versión el estado del lead **no se cambia desde la aplicación**; es una función prevista para la próxima versión.

#### Paso 7. Cerrar sesión

Pulsa **Cerrar sesión** al final del menú lateral. Hazlo siempre que uses un computador compartido.

> 🖼️ `![Cerrar sesión](URL_CAPTURA_LOGOUT)`

#### Si algo sale mal (asesor)

| Situación | Qué hacer |
|---|---|
| «Credenciales inválidas» | Verifica usuario y contraseña (usa el nombre de usuario, no el correo). Si los olvidaste, pide al administrador que los restablezca. |
| Aparece «No se encontró sesión activa» | Cierra sesión y vuelve a ingresar. |
| No ves leads | Puede que aún no tengas leads asignados. Pide al administrador que confirme que tu perfil de asesor existe y está disponible. |
| «Este lead no existe o no está asignado a ti» | Solo puedes ver los leads asignados a tu cuenta. |
| «Mis ventas» no abre nada | Esa sección aún no está disponible. |

---

### 10.5 Manual del administrador

El administrador gestiona usuarios y contenido desde el panel de administración, con una cuenta de superusuario.

#### Entrar al panel

Abre `[URL_PANEL_ADMIN]` e ingresa con la cuenta de administrador.

> 🖼️ `![Inicio de sesión del panel de administración](URL_CAPTURA_ADMIN_LOGIN)`

#### Tareas frecuentes

| Tarea | Cómo hacerla |
|---|---|
| **Crear un asesor** | 1) **Users → Add user**: crea el usuario con nombre de usuario y contraseña. 2) **Asesors → Add asesor**: elige ese usuario y deja marcado *Disponible*. |
| **Poner a un asesor como no disponible** | **Asesors →** abre el asesor y desmarca *Disponible*. |
| **Crear un plan** | **Plans → Add plan**: título, descripción, destino, precio de referencia y qué incluye. |
| **Ocultar un plan del catálogo** | Abre el plan y desmarca *Activo*. |
| **Revisar clientes, leads y ventas** | Secciones **Clientes**, **Leads** y **Ventas**. |

> 🖼️ `![Panel de administración](URL_CAPTURA_ADMIN)`
> 🖼️ `![Crear un asesor](URL_CAPTURA_ADMIN_ASESOR)`
> 🖼️ `![Crear un plan](URL_CAPTURA_ADMIN_PLAN)`

> `[CONFIRMAR: URL EXACTA DEL PANEL. Como la API no tiene URL propia, verifiquen si el panel se alcanza desde la IP pública (puerto 8000) o solo desde la instancia.]`

---

### 10.6 Glosario

| Término | Significado |
|---|---|
| **Lead** | Solicitud de un cliente interesado en un plan; es una oportunidad de venta. |
| **Plan** | Paquete turístico que ofrece la agencia. |
| **Pipeline** | Las etapas por las que pasa un lead hasta cerrarse. |
| **Asesor** | Persona de la agencia a quien se le asigna el lead. |
| **Dashboard** | Pantalla con el resumen de tu actividad. |

### 10.7 Preguntas frecuentes

| Pregunta | Respuesta |
|---|---|
| ¿Necesito registrarme para pedir información? | No. Solo completas el formulario del plan. |
| ¿Quién me contacta? | Un asesor de la agencia, con los datos que dejaste. |
| ¿Se puede usar desde el celular? | Sí, el sitio y el portal se adaptan a pantallas pequeñas. |
| ¿Puedo pedir información de varios planes? | Sí, envía una solicitud por cada plan. |
| ¿Mis datos están seguros? | La información de contacto solo la ven la agencia y el asesor asignado. |

### 10.8 Contacto y soporte

| Canal | Dato |
|---|---|
| Correo de la agencia | info@vacacionesconclase.com |
| Soporte técnico del sistema | `[CORREO O TELÉFONO DEL EQUIPO]` |

---

## 11. Despliegue de la aplicación

### 11.1 Resumen

| Ítem | Detalle |
|---|---|
| Proveedor de nube | **AWS** (instancia EC2) |
| Tipo de despliegue | **Manual**, con contenedores Docker y Docker Compose |
| URL de la aplicación | **http://3.145.64.78:3000/** |
| URL de la API | Sin URL independiente: el backend corre contenerizado junto al frontend en la misma instancia y la aplicación se consume a través del frontend |
| Base de datos | PostgreSQL 16 en contenedor, con volumen persistente `postgres_data` |
| Rama desplegada | `despliegue` |
| HTTPS / dominio | No (acceso por IP y puerto) — `[CONFIRMAR]` |
| Tipo de instancia / región | `[EJ. t3.small · us-east-2]` |
| Fecha de despliegue | `[FECHA]` |
| Responsables | `[NOMBRES]` |

> 🖼️ `![Aplicación desplegada](URL_CAPTURA_APP_DESPLEGADA)`
> 🖼️ `![Instancia EC2 en la consola de AWS](URL_CAPTURA_EC2)`
> 🖼️ `![Grupo de seguridad con los puertos abiertos](URL_CAPTURA_SECURITY_GROUP)`

### 11.2 Arquitectura de despliegue

```
 Internet ──HTTP :3000──▶ ┌────────────────────────── Instancia AWS EC2 ──────────────────────────┐
                          │  [frontend: Nginx + build de React]                                    │
                          │            │                                                           │
                          │            ▼                                                           │
                          │  [backend: Gunicorn + Django]  ──▶  [db: PostgreSQL + volumen]         │
                          └────────────────────────────────────────────────────────────────────────┘
                                         Docker Compose
```

| Servicio | Imagen base | Qué hace |
|---|---|---|
| `frontend` | `node:20-alpine` (compilación) → `nginx:alpine` | Compila con `npm run build` y sirve los estáticos en el puerto 80 (publicado como 3000). |
| `backend` | `python:3.12-slim` | Instala dependencias, ejecuta `collectstatic` y sirve con **Gunicorn** en el puerto 8000. |
| `db` | `postgres:16-alpine` | Base de datos con volumen persistente. |

### 11.3 Procedimiento de despliegue paso a paso

**Resumen del proceso seguido:** contenerizar con Docker → crear el archivo `docker-compose.yml` → levantar una instancia EC2 → desplegar desde la rama `despliegue` en una máquina virtual recién iniciada.

**Paso 1 — Contenerizar la aplicación**

Se crearon un `Dockerfile` para el backend (Python 3.12 + Gunicorn) y otro para el frontend (compilación con Node y servidor Nginx), y un `docker-compose.yml` que define los tres servicios (`db`, `backend`, `frontend`).

**Paso 2 — Crear y preparar la instancia EC2**

1. Crear una instancia EC2 (`[TIPO / SISTEMA OPERATIVO / REGIÓN]`).
2. Configurar el grupo de seguridad para permitir el acceso entrante por el puerto **3000** (aplicación) y **22** (SSH) `[Y 8000 SI SE EXPONE LA API]`.
3. Conectarse por SSH e instalar Git, Docker y Docker Compose.

**Paso 3 — Obtener el código desde la rama `despliegue`**

```bash
git clone https://github.com/myripyesid/vacaciones-con-clase.git
cd vacaciones-con-clase
git checkout despliegue
```

**Paso 4 — Construir y levantar los contenedores**

```bash
docker compose up -d --build
```

**Paso 5 — Inicializar la base de datos**

```bash
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py createsuperuser
docker compose exec backend python manage.py seed_db --total 30   # datos de demostración
```

**Paso 6 — Crear el usuario asesor de demostración**

`[DESCRIBIR CÓMO SE CREÓ lola.lozano: desde seed_db o desde el panel de administración]`

**Paso 7 — Verificar**

| Verificación | Cómo | Resultado |
|---|---|---|
| El frontend carga | Abrir `http://3.145.64.78:3000/` | `[OK]` |
| Los planes se muestran | Entrar al catálogo | `[OK]` |
| El login funciona | Iniciar sesión con la cuenta de demo | `[OK]` |
| Una solicitud llega al CRM | Enviar una solicitud y verla en «Leads» | `[OK]` |
| Acceso desde otra red | Abrir la URL desde un celular con datos móviles | `[OK]` |

### 11.4 Seguridad y resiliencia del despliegue manual

| Aspecto | Estado |
|---|---|
| Acceso a la instancia | Por SSH con llave `[CONFIRMAR]`. |
| Puertos abiertos | Solo los necesarios en el grupo de seguridad `[CONFIRMAR]`. |
| Datos persistentes | La base de datos usa un volumen de Docker que sobrevive a reinicios de contenedores. |
| Reinicio ante fallos | `[CONFIRMAR si se añadió «restart: unless-stopped» en docker-compose.yml]` |
| Secretos | `[CONFIRMAR: ¿se movieron SECRET_KEY y contraseña de la base de datos a variables de entorno?]` |
| HTTPS | **Pendiente** (hoy el acceso es HTTP por IP). |
| IP pública | Puede cambiar si la instancia se detiene y se vuelve a iniciar; la mitigación es asociar una **IP elástica**. |

> ⚠️ **Puntos de configuración a revisar en el código** (en la copia del repositorio revisada, `settings.py` tenía `DEBUG = True`, `ALLOWED_HOSTS = []`, la `SECRET_KEY` y la contraseña de la base de datos escritas en el código, y CORS solo para `localhost`). Marquen cuáles ya se corrigieron y cómo:

| # | Punto | Estado |
|---|---|---|
| 1 | `DEBUG = False` en producción | `[Hecho/Pendiente]` |
| 2 | `ALLOWED_HOSTS` con la IP o el dominio | `[Hecho/Pendiente]` |
| 3 | `SECRET_KEY` y credenciales de la base fuera del repositorio (y rotadas) | `[Hecho/Pendiente]` |
| 4 | CORS y `CSRF_TRUSTED_ORIGINS` con la URL pública | `[Hecho/Pendiente]` |
| 5 | URL de la API en el frontend configurable (`VITE_API_URL`) en lugar de `localhost` | `[Hecho/Pendiente]` |
| 6 | HTTPS y dominio propio | `[Hecho/Pendiente]` |

### 11.5 Operación, actualizaciones y recuperación

| Tema | Procedimiento |
|---|---|
| Actualizar la app | `git pull` → `docker compose up -d --build` → `docker compose exec backend python manage.py migrate` |
| Ver logs | `docker compose logs -f` |
| Reiniciar | `docker compose restart` |
| Detener | `docker compose down` (conserva datos) · `docker compose down -v` (**borra** la base de datos) |
| Respaldo de la base de datos | `docker compose exec db pg_dump -U admin mi_db > respaldo.sql` |
| Restaurar | `cat respaldo.sql \| docker compose exec -T db psql -U admin mi_db` |
| Revertir un despliegue fallido | `git checkout <commit-anterior>` y volver a construir |

### 11.6 Mejora prevista: despliegue automático

Para el Sprint 4 se propone un *pipeline* con GitHub Actions que, al integrar a la rama `despliegue`, ejecute las pruebas y el lint, y actualice la instancia por SSH. Eso reduciría los errores manuales y haría el proceso repetible.

### 11.7 Enlace en el README

El documento maestro exige el enlace de la aplicación **también en el README**. Agreguen al inicio de `README.md`:

```markdown
## 🌐 Aplicación desplegada

- **App:** [http://3.145.64.78:3000/](http://3.145.64.78:3000/)
- **Wiki:** [ENLACE_WIKI](ENLACE_WIKI)
```

---

## 12. Sustentación

> ⚠️ **Asistencia obligatoria:** si un integrante no asiste a la sustentación, obtiene 0.0 en la nota completa del sprint.

### 12.1 Para el cliente (review tipo pitch)

| Bloque | Contenido | Tiempo | Responsable |
|---|---|---|---|
| 1. Contexto | Problema del cliente y *sprint goal* | `[2 min]` | `[...]` |
| 2. Avances | Demo del flujo completo: el cliente cotiza → el asesor lo ve y revisa su detalle | `[5 min]` | `[...]` |
| 3. Validación | Qué aprendimos con las pruebas de usabilidad | `[2 min]` | `[...]` |
| 4. Entrega | Aplicación desplegada en AWS y manual de usuario | `[2 min]` | `[...]` |
| 5. Deudas | Lo prometido que quedó pendiente ([[sección 13](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#13-deuda-t%C3%A9cnica-y-plan-para-un-hipot%C3%A9tico-sprint-4)](#13-deuda-técnica-y-plan-para-un-hipotético-sprint-4)) y próximos pasos | `[2 min]` | `[...]` |

Diapositivas: `[ENLACE]` · Grabación de la review: `[ENLACE]`

### 12.2 Para el profesor

| Área | Qué se muestra | Guion |
|---|---|---|
| **Desarrollo de código** | Demo de las funcionalidades del MVP del Sprint 3 | Flujo cliente (catálogo → detalle → solicitud) y flujo asesor (login → dashboard → leads → búsqueda → detalle). |
| **Despliegue** | Acceso a la aplicación desplegada | Abrir http://3.145.64.78:3000/ y mostrar la instancia en la consola de AWS. |
| **Caso de Negocio** | Resumen de la actualización | Viabilidad técnica, operativa y económica; conclusión ([[sección 6](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#6-caso-de-negocio--versi%C3%B3n-final)](#6-caso-de-negocio--versión-final)). |
| **Pruebas de usabilidad** | Resumen de resultados | Participantes, métricas, hallazgos y ajustes ([[sección 9](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#9-resultados-de-las-pruebas-de-usabilidad)](#9-resultados-de-las-pruebas-de-usabilidad)). |
| **Manual de usuario** | Demostración interactiva | Recorrer el manual con la aplicación abierta ([[sección 10](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#10-manual-de-usuario)](#10-manual-de-usuario)). |

---

## 13. Deuda técnica y plan para un hipotético Sprint 4

### 13.1 Funcionalidad pendiente o incompleta

> Los hallazgos de usabilidad H1–H17 de la [[sección 9.7](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#97-problemas-de-usabilidad-identificados)](#97-problemas-de-usabilidad-identificados) también alimentan esta lista; las decisiones por hallazgo están en la [[sección 9.9](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#99-decisiones-de-ajuste)](#99-decisiones-de-ajuste).

| Elemento | Situación actual | Propuesta |
|---|---|---|
| **Cambiar el estado de un lead** | El modelo y el CRM manejan los cinco estados, pero **no existe el endpoint** (el README lo menciona como `PATCH /api/leads/{id}/`) ni el control en la interfaz. | Endpoint `PATCH` restringido al asesor dueño del lead + selector de estado en el detalle. |
| **Registro de la venta** | Existe el modelo `Venta`, pero no se crea al pasar un lead a `GANADO` desde la interfaz. | Crear la venta con el monto final al cerrar el lead. |
| **«Mis ventas»** | El ítem existe en el menú lateral, pero aún no tiene vista. | Implementar la vista o retirar el ítem. |
| **Asignación de asesores** | Los endpoints asignan al **primer** asesor (`/solicitudes/` lo hace sobre los disponibles; `/leads/` ni siquiera filtra por disponibilidad). No hay reparto equitativo. | Asignación rotativa o por menor carga entre asesores disponibles, unificada en un solo servicio. |
| **Campos del formulario** | «Número de viajeros» se envía al servidor, pero la API no lo guarda. | Agregarlo al modelo `Lead` o incluirlo en las observaciones. |
| **Filtros de precio/destino** | El componente `PlanFilters` existe pero no está conectado al catálogo (hoy solo hay búsqueda por título). | Conectarlo o eliminarlo. |
| **Notificaciones** | El asesor no recibe aviso cuando llega un lead. | Correo o mensaje al asesor asignado. |

### 13.2 Calidad y seguridad

| Elemento | Propuesta |
|---|---|
| Configuración de producción (secretos, `DEBUG`, hosts, CORS) | Ver [[sección 11.4](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#114-seguridad-y-resiliencia-del-despliegue-manual)](#114-seguridad-y-resiliencia-del-despliegue-manual). |
| URL de la API duplicada en varios archivos | Una sola constante basada en `VITE_API_URL`. |
| Endpoints duplicados (`/solicitudes/` y `/leads/`) | Dejar uno solo. |
| Cobertura de pruebas | Planes y creación de solicitudes en el backend; pruebas de componentes en el frontend. |
| Integración continua | GitHub Actions con pruebas y lint. |
| Inconsistencias en el README | Corregir la sección que menciona `db.sqlite3` (el proyecto usa PostgreSQL), el endpoint `PATCH /api/leads/{id}/` (aún no existe) y el comentario «Round Robin» del código (hoy no lo es). |

### 13.3 Historias propuestas para el Sprint 4

| ID | Historia | Prioridad |
|---|---|---|
| `[HU-XX]` | Como asesor, quiero cambiar el estado de un lead para reflejar el avance de la negociación. | Alta |
| `[HU-XX]` | Como asesor, quiero registrar la venta al ganar un lead para medir mis ingresos. | Alta |
| `[HU-XX]` | Como agencia, quiero que los leads se repartan equitativamente entre asesores. | Media |
| `[HU-XX]` | Como asesor, quiero recibir un aviso cuando me asignen un lead. | Media |
| `[HU-XX]` | `[HISTORIAS QUE SALGAN DE LAS PRUEBAS DE USABILIDAD — sección 9.8]` | `[...]` |

---

## 14. Checklist de entrega

| Entregable | Peso | Dónde está | ¿Listo? |
|---|---|---|---|
| Caso de Negocio (versión final) | 10 % | [[Sección 6](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#6-caso-de-negocio--versi%C3%B3n-final)](#6-caso-de-negocio--versión-final) | `[ ]` |
| Resultados de pruebas de usabilidad (con videos) | 20 % | [[Sección 9](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#9-resultados-de-las-pruebas-de-usabilidad)](#9-resultados-de-las-pruebas-de-usabilidad) | `[ ]` |
| Manual de usuario (con capturas) | 20 % | [[Sección 10](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#10-manual-de-usuario)](#10-manual-de-usuario) | `[ ]` |
| Despliegue en nube pública (enlace en wiki **y** README) | 10 % | [[Sección 11](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#11-despliegue-de-la-aplicaci%C3%B3n)](#11-despliegue-de-la-aplicación) | `[ ]` |
| Desarrollo del producto final | 20 % | [[Sección 3](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#3-producto-de-software-mvp)](#3-producto-de-software-mvp) | `[ ]` |
| Presentación / sustentación | 20 % | [[Sección 12](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#12-sustentaci%C3%B3n)](#12-sustentación) | `[ ]` |
| Casos de prueba diseñados y ejecutados | — | [[Sección 7](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#7-casos-de-prueba-dise%C3%B1ados-y-ejecutados)](#7-casos-de-prueba-diseñados-y-ejecutados) | `[ ]` |
| Pruebas automáticas | — | [[Sección 8](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#8-pruebas-autom%C3%A1ticas-de-software)](#8-pruebas-automáticas-de-software) | `[ ]` |
| Backlog al día y sprints cerrados | — | [[Sección 4](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#4-backlog-y-cierre-del-sprint)](#4-backlog-y-cierre-del-sprint) | `[ ]` |
| Evidencias de ceremonias | — | [[Sección 5](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#5-evidencias-de-las-ceremonias)](#5-evidencias-de-las-ceremonias) | `[ ]` |
| Documentos anteriores actualizados (si aplica) | — | [[Sección 4](https://claude.ai/chat/e043a2e9-8e20-467d-bf35-6ab2d1ab5543#4-backlog-y-cierre-del-sprint)](#4-backlog-y-cierre-del-sprint) | `[ ]` |
| Todos los integrantes confirmados para la sustentación | — | — | `[ ]` |