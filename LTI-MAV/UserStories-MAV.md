# Historias de Usuario — Gestión de Ofertas de Empleo

## HU1 — Crear una nueva oferta de empleo
**Título:**  
Como reclutador, quiero crear una nueva oferta de empleo mediante un formulario guiado, para que pueda definir correctamente los detalles esenciales del puesto.

### Criterios de Aceptación:
- El sistema muestra un formulario con los campos obligatorios.
- Validación de campos obligatorios.
- La oferta se crea en estado Draft.
- Registro de fecha y usuario.
- Confirmación visual al crear.

### Notas Adicionales:
- Puede incluir sugerencias de IA.
- Autoguardado opcional.

### Historias Relacionadas:
- HU2  
- HU4

## HU2 — Editar una oferta de empleo
**Título:**  
Como reclutador, quiero editar la oferta de empleo que he creado, para poder mejorarla antes o después de publicarla.

### Criterios de Aceptación:
- Edición de todos los campos editables.
- Generación de nueva versión.
- Consultar versiones anteriores.
- Actualización de la publicación si aplica.
- Registro de fecha y usuario.

### Notas Adicionales:
- Las ofertas cerradas no son editables.

### Historias Relacionadas:
- HU3

## HU3 — Consultar historial de versiones
**Título:**  
Como reclutador, quiero consultar el historial de versiones, para entender los cambios realizados.

### Criterios de Aceptación:
- Mostrar número de versión, fecha y snapshot.
- Navegar entre versiones.
- No se pueden eliminar versiones.
- Comparación entre versiones.

### Notas Adicionales:
- Acceso restringido por permisos.

### Historias Relacionadas:
- HU2  
- HU10

## HU4 — Publicar oferta en múltiples portales
**Título:**  
Como reclutador, quiero publicar la oferta en varios portales, para aumentar su visibilidad.

### Criterios de Aceptación:
- Selección de portales.
- Publicación con confirmación externa.
- Estado Published tras publicar.
- Manejo independiente de fallos por portal.
- Registro de fecha y portales.

### Notas Adicionales:
- Algunos portales requieren autenticación.

### Historias Relacionadas:
- HU5  
- HU8

## HU5 — Actualizar una oferta publicada
**Título:**  
Como reclutador, quiero actualizar una oferta ya publicada, para mantener su contenido actualizado.

### Criterios de Aceptación:
- Generación de nueva versión.
- Enviar actualización a los portales.
- Mostrar errores si algún portal falla.
- Mantener oferta visible durante el proceso.

### Notas Adicionales:
- Algunos portales no admiten actualizaciones parciales.

### Historias Relacionadas:
- HU3  
- HU4

## HU6 — Consultar lista de ofertas
**Título:**  
Como reclutador, quiero ver mis ofertas y su estado, para gestionarlas eficientemente.

### Criterios de Aceptación:
- Listado con título, estado, departamento, fecha y nº de candidatos.
- Filtros y ordenación.
- Actualización en tiempo real.

### Notas Adicionales:
- Debe funcionar en móvil.

### Historias Relacionadas:
- HU7

## HU7 — Ver candidatos aplicados a una oferta
**Título:**  
Como reclutador, quiero ver los candidatos que han aplicado, para gestionarlos en el pipeline.

### Criterios de Aceptación:
- Mostrar listado con nombre, fecha y score.
- Enlace al pipeline del candidato.
- Actualización en tiempo real.
- Detección de duplicados.

### Notas Adicionales:
- Paginación y búsqueda.

### Historias Relacionadas:
- HU6  
- HU11

## HU8 — Cerrar una oferta
**Título:**  
Como reclutador, quiero cerrar una oferta cuando la vacante está cubierta, para dejar de recibir aplicaciones.

### Criterios de Aceptación:
- Marcar manualmente como Closed.
- Cese de nuevas aplicaciones.
- Notificación a portales externos.
- La oferta sigue consultable.
- Parar automatizaciones relacionadas.

### Notas Adicionales:
- Puede cerrarse automáticamente mediante reglas.

### Historias Relacionadas:
- HU9

## HU9 — Archivado de ofertas cerradas
**Título:**  
Como reclutador, quiero archivar ofertas cerradas, para mantener el sistema ordenado.

### Criterios de Aceptación:
- Archivado manual.
- Archivado automático tras X días.
- No aparecen en listados principales.
- Vista específica de archivo.

### Notas Adicionales:
- No afecta a candidaturas.

### Historias Relacionadas:
- HU8  
- HU10

## HU10 — Auditoría de acciones sobre ofertas
**Título:**  
Como responsable de RRHH, quiero revisar todas las acciones realizadas sobre una oferta, para asegurar trazabilidad.

### Criterios de Aceptación:
- Registro de creación, edición, publicación, cierre y archivado.
- Mostrar usuario, fecha, acción y snapshot.
- Filtro por tipo de acción.
- La auditoría no puede modificarse.

### Notas Adicionales:
- Cumplimiento RGPD.

### Historias Relacionadas:
- HU3

## HU11 — Automatizaciones sobre ofertas
**Título:**  
Como reclutador, quiero configurar automatizaciones sobre ofertas, para que ciertas acciones sean automáticas.

### Criterios de Aceptación:
- Definir reglas con condiciones y acciones.
- Acciones disponibles: notificar, cerrar, archivar, republicar.
- Registro de ejecuciones.
- Validación para evitar bucles.

### Notas Adicionales:
- Las reglas deben ser visuales y no-code.

### Historias Relacionadas:
- HU8  
- HU9

# Análisis y Priorización de Historias de Usuario

## ✅ 1. Análisis por criterios de priorización  
**Puntuación:** Alta / Media / Baja

La siguiente tabla resume cómo contribuye cada historia a cada criterio: valor, urgencia, dependencias, coste, riesgos, feedback y madurez tecnológica.

> **Nota:** Basado en la funcionalidad descrita en tu documento LTI y en la lógica de un ATS moderno.

---

## 🧩 Tabla de evaluación por criterio

**Leyenda:**  
A = Alta  
M = Media  
B = Baja

### Tabla completa

| Historia | Valor Negocio | Urgencia | Dependencias | Coste Impl. | Riesgos | Feedback Usuario | Madurez Tecnológica |
|---------|----------------|----------|--------------|--------------|---------|------------------|----------------------|
| HU1 Crear oferta | A | A | A (base) | M | M | A | A |
| HU2 Editar oferta | A | A | A (requiere HU1) | M | M | A | A |
| HU3 Historial versiones | M | M | M (requiere HU2) | M | B | M | A |
| HU4 Publicación multicanal | A | A | M (requiere HU1) | A | M | A | M |
| HU5 Actualizar oferta publicada | A | M | M (requiere HU4) | M | M | A | M |
| HU6 Listado general de ofertas | A | A | M | M | B | A | A |
| HU7 Ver candidatos aplicados | A | A | M (pipeline depende de HU6) | M | M | A | A |
| HU8 Cerrar oferta | M | M | M | B | B | M | A |
| HU9 Archivado | M | B | M (requiere HU8) | B | B | M | A |
| HU10 Auditoría | M | M | B | M | A | M | A |
| HU11 Automatizaciones | A | M | M | A | A | M | M |

---

## 🧠 2. Justificación breve por historia

### **HU1 — Crear oferta**
- Base del sistema: sin ella nada más funciona.  
- Alto valor, urgencia y dependencia.  
- Riesgo moderado y tecnología madura.

### **HU2 — Editar oferta**
- Imprescindible para iterar.  
- Urgencia alta.  
- Coste razonable.

### **HU3 — Historial**
- Importante pero no imprescindible para la primera versión.  
- Valor y riesgo medios.

### **HU4 — Publicación multicanal**
- Aporta mucho valor y alcance.  
- Costes y riesgos mayores (integraciones externas).  
- Urgencia alta.

### **HU5 — Actualizar publicación**
- Aporta valor pero depende de HU4.  
- Urgencia media.

### **HU6 — Listado de ofertas**
- Crítico para la gestión diaria.  
- Necesario para MVP 1.

### **HU7 — Ver candidatos aplicados**
- Fundamental para el flujo de reclutamiento.  
- Alta urgencia.

### **HU8 — Cerrar oferta**
- Necesario pero no bloqueante.  

### **HU9 — Archivado**
- Menor urgencia.  
- Coste bajo.

### **HU10 — Auditoría**
- Importante para legal.  
- Riesgo alto si se omite.

### **HU11 — Automatizaciones**
- Alto valor y ventaja competitiva.  
- Coste y riesgo elevados.  
- No para la primera release.

---

## 🚀 3. Prioridad final ordenada

### 🥇 **Prioridad Muy Alta (imprescindibles para MVP 1)**
- HU1 — Crear oferta  
- HU2 — Editar oferta  
- HU6 — Listado general de ofertas  
- HU7 — Ver candidatos aplicados  
- HU4 — Publicación multicanal  

### 🥈 **Prioridad Alta**
- HU5 — Actualizar oferta publicada  
- HU8 — Cerrar oferta  
- HU10 — Auditoría de acciones  

### 🥉 **Prioridad Media**
- HU3 — Historial de versiones  
- HU9 — Archivado  

### 🟦 **Prioridad Baja / Estratégica**
- HU11 — Automatizaciones relacionadas con ofertas

# 📋 Tickets de Trabajo - Gestión de Ofertas LTI

Este documento detalla los tickets de trabajo necesarios para completar las Historias de Usuario (HU) del módulo de Gestión de Ofertas, alineado con la arquitectura .NET 9 + Angular 20 + Azure.

---

## 📦 HU1 — Crear una nueva oferta de empleo

### 🎫 T-101: Backend - Endpoint de Creación (POST)
* **Tipo:** Feature
* **Descripción:** Implementar el endpoint en el Backend del Reclutador (.NET 9) para crear una oferta. Debe recibir un DTO, validar campos obligatorios y persistir la entidad `JobOffer` con estado inicial `Draft` en Postgres.
* **Criterios de Aceptación:**
    * Endpoint `POST /api/job-offers` funcional.
    * Validación de servidor: Título, Departamento y Descripción requeridos.
    * Persistencia correcta en tabla `JobOffer`.
    * Retorna `201 Created` con el ID de la oferta.
* **Prioridad:** Muy Alta
* **Estimación:** 5 Puntos
* **Asignado a:** Backend Team
* **Etiquetas:** Backend, API, Core

### 🎫 T-102: Frontend - Formulario de Nueva Oferta
* **Tipo:** Feature
* **Descripción:** Desarrollar componente en Angular 20 con el formulario de creación. Incluye integración con editor de texto enriquecido para la descripción y validaciones visuales.
* **Criterios de Aceptación:**
    * Formulario reactivo con validación de campos vacíos.
    * Integración con endpoint `POST /api/job-offers`.
    * Notificación "Toast" de éxito al guardar.
    * Redirección al detalle de la oferta tras creación exitosa.
* **Prioridad:** Muy Alta
* **Estimación:** 8 Puntos
* **Asignado a:** Frontend Team
* **Etiquetas:** Frontend, UI, Angular

---

## 📦 HU2 — Editar una oferta de empleo

### 🎫 T-201: Backend - Endpoint de Edición (PUT)
* **Tipo:** Feature
* **Descripción:** Endpoint para actualizar una oferta existente. Debe validar que la oferta no esté cerrada o archivada antes de permitir cambios.
* **Criterios de Aceptación:**
    * Endpoint `PUT /api/job-offers/{id}`.
    * Retorna error 400/409 si el estado es `Closed` o `Archived`.
    * Actualiza campos en base de datos.
* **Prioridad:** Muy Alta
* **Estimación:** 3 Puntos
* **Asignado a:** Backend Team
* **Etiquetas:** Backend, API

### 🎫 T-202: Frontend - Modo Edición y Pre-llenado
* **Tipo:** Feature
* **Descripción:** Adaptar el formulario de creación (T-102) para soportar modo edición, cargando los datos actuales de la oferta mediante `GET /api/job-offers/{id}`.
* **Criterios de Aceptación:**
    * El formulario carga correctamente los datos existentes.
    * Botón cambia de "Crear" a "Guardar Cambios".
    * Bloqueo de edición si el estado de la oferta no lo permite.
* **Prioridad:** Muy Alta
* **Estimación:** 5 Puntos
* **Asignado a:** Frontend Team
* **Etiquetas:** Frontend, UI

---

## 📦 HU3 — Consultar historial de versiones

### 🎫 T-301: Backend - Lógica de Versionado Automático
* **Tipo:** Feature
* **Descripción:** Modificar el flujo de actualización (T-201) para que, antes de sobrescribir una oferta, se genere una copia en la tabla `JobOfferVersion`.
* **Criterios de Aceptación:**
    * Al hacer PUT, se inserta registro en `JobOfferVersion`.
    * `VersionNumber` incrementa automáticamente.
    * Se guarda un snapshot del contenido (JSON o campos planos).
* **Prioridad:** Media
* **Estimación:** 5 Puntos
* **Asignado a:** Backend Team
* **Etiquetas:** Backend, Logic

### 🎫 T-302: Frontend - Visualizador de Historial
* **Tipo:** Feature
* **Descripción:** Componente UI para ver la lista de versiones pasadas de una oferta y sus detalles.
* **Criterios de Aceptación:**
    * Lista lateral con fechas y números de versión.
    * Vista de solo lectura del contenido de una versión antigua.
* **Prioridad:** Media
* **Estimación:** 5 Puntos
* **Asignado a:** Frontend Team
* **Etiquetas:** Frontend, UI

---

## 📦 HU4 — Publicación oferta en múltiples portales

### 🎫 T-401: Investigación (Spike) - APIs Externas
* **Tipo:** Investigación
* **Descripción:** Investigar documentación de LinkedIn/Indeed APIs para definir payloads y autenticación necesaria.
* **Criterios de Aceptación:**
    * Documento técnico con JSONs de ejemplo.
    * Definición de credenciales necesarias.
* **Prioridad:** Muy Alta
* **Estimación:** 3 Puntos
* **Asignado a:** Tech Lead
* **Etiquetas:** Spike, R&D

### 🎫 T-402: Backend - Publicación y Evento de Dominio
* **Tipo:** Feature
* **Descripción:** Endpoint de publicación que cambia el estado y emite un evento a Azure Queue Storage para procesar la integración asíncronamente.
* **Criterios de Aceptación:**
    * Endpoint `POST /api/job-offers/{id}/publish`.
    * Cambia estado a `Published`.
    * Publica mensaje `JobOfferPublished` en la cola de Azure.
* **Prioridad:** Muy Alta
* **Estimación:** 5 Puntos
* **Asignado a:** Backend Team
* **Etiquetas:** Backend, Azure Queue, Eventos

---

## 📦 HU5 — Actualizar una oferta publicada

### 🎫 T-501: Backend - Trigger de Actualización Externa
* **Tipo:** Feature
* **Descripción:** Asegurar que al editar una oferta `Published` (HU2), se dispare un evento de actualización para sincronizar portales externos.
* **Criterios de Aceptación:**
    * Si se edita una oferta `Published`, se emite evento `JobOfferUpdated`.
* **Prioridad:** Alta
* **Estimación:** 3 Puntos
* **Asignado a:** Backend Team
* **Etiquetas:** Backend, Eventos

---

## 📦 HU6 — Consultar lista de ofertas

### 🎫 T-601: Backend - API de Listado con Filtros
* **Tipo:** Feature
* **Descripción:** Endpoint GET optimizado con paginación, filtros (Estado, Departamento) y ordenación.
* **Criterios de Aceptación:**
    * Soporta query params: `page`, `pageSize`, `status`, `department`.
    * Devuelve conteo total de items para paginación UI.
    * Performance < 200ms.
* **Prioridad:** Muy Alta
* **Estimación:** 5 Puntos
* **Asignado a:** Backend Team
* **Etiquetas:** Backend, API, Performance

### 🎫 T-602: Frontend - Dashboard Grid
* **Tipo:** Feature
* **Descripción:** Grid principal de ofertas en Angular con capacidades de filtrado y ordenación.
* **Criterios de Aceptación:**
    * Tabla con columnas: Título, Estado, Departamento, Fecha, Candidatos.
    * Badges de color según estado (Draft=Gris, Published=Verde, etc.).
    * Filtros funcionales conectados a la API.
* **Prioridad:** Muy Alta
* **Estimación:** 8 Puntos
* **Asignado a:** Frontend Team
* **Etiquetas:** Frontend, Dashboard

---

## 📦 HU7 — Ver candidatos aplicados a una oferta

### 🎫 T-701: Backend - Query Candidatos por Oferta
* **Tipo:** Feature
* **Descripción:** Endpoint para obtener lista ligera de candidatos filtrada por `JobOfferId`, incluyendo Score y Estado.
* **Criterios de Aceptación:**
    * `GET /api/job-offers/{id}/candidates`.
    * Optimizado para no traer campos pesados (como CV binario).
* **Prioridad:** Muy Alta
* **Estimación:** 3 Puntos
* **Asignado a:** Backend Team
* **Etiquetas:** Backend, API

### 🎫 T-702: Frontend - Pestaña Candidatos
* **Tipo:** Feature
* **Descripción:** Vista dentro del detalle de oferta que lista los aplicantes.
* **Criterios de Aceptación:**
    * Lista clicable que lleva al perfil del candidato.
    * Visualización del Score de IA.
* **Prioridad:** Muy Alta
* **Estimación:** 5 Puntos
* **Asignado a:** Frontend Team
* **Etiquetas:** Frontend, UI

---

## 📦 HU8 — Cerrar una oferta

### 🎫 T-801: Backend - Lógica de Cierre
* **Tipo:** Feature
* **Descripción:** Endpoint para transicionar a estado `Closed` y detener recepción de candidaturas.
* **Criterios de Aceptación:**
    * Cambia estado a `Closed`.
    * Impide nuevas `Applications` para este ID.
    * Emite evento `JobOfferClosed`.
* **Prioridad:** Alta
* **Estimación:** 3 Puntos
* **Asignado a:** Backend Team
* **Etiquetas:** Backend, Logic

---

## 📦 HU9 — Archivado de ofertas cerradas

### 🎫 T-901: Backend - Soft Delete / Archive
* **Tipo:** Feature
* **Descripción:** Implementar funcionalidad de archivado. Las ofertas archivadas no deben salir en el listado por defecto (T-601).
* **Criterios de Aceptación:**
    * Acción de archivar disponible solo para ofertas cerradas.
    * El endpoint de listado general filtra archivadas por defecto.
* **Prioridad:** Media
* **Estimación:** 3 Puntos
* **Asignado a:** Backend Team
* **Etiquetas:** Backend, Data

---

## 📦 HU10 — Auditoría de acciones sobre ofertas

### 🎫 T-1001: Backend - Interceptor de Auditoría
* **Tipo:** Tarea Técnica
* **Descripción:** Implementar un servicio transversal o Interceptor que registre automáticamente cambios en `JobOffer` hacia la tabla `AuditLog`.
* **Criterios de Aceptación:**
    * Intercepta `Create`, `Update`, `Delete`, `Publish`, `Close`.
    * Guarda: Quién, Cuándo, Qué (Snapshot JSON).
    * Transaccional o asíncrono (Azure Queue) para no bloquear.
* **Prioridad:** Alta
* **Estimación:** 8 Puntos
* **Asignado a:** Backend Team
* **Etiquetas:** Backend, Security, Compliance

### 🎫 T-1002: Frontend - Vista de Auditoría
* **Tipo:** Feature
* **Descripción:** UI para que administradores vean el log de cambios de una oferta.
* **Criterios de Aceptación:**
    * Tabla cronológica de acciones.
    * Solo visible para roles con permisos (Admin/HR Manager).
* **Prioridad:** Alta
* **Estimación:** 5 Puntos
* **Asignado a:** Frontend Team
* **Etiquetas:** Frontend, UI, Admin

---

## 📦 HU11 — Automatizaciones sobre ofertas

### 🎫 T-1101: Investigación (Spike) - Motor de Reglas
* **Tipo:** Investigación
* **Descripción:** Investigar herramientas o patrones para implementar el "Automation Builder" (No-code rules engine). Evaluar complejidad de construir uno propio vs integrar uno existente.
* **Criterios de Aceptación:**
    * POC simple de una regla "Si X entonces Y".
    * Propuesta técnica de implementación.
* **Prioridad:** Baja
* **Estimación:** 5 Puntos
* **Asignado a:** Arquitecto / Tech Lead
* **Etiquetas:** Spike, R&D