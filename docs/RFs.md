# Requerimientos Funcionales (RF) - BookingSoft

Este documento especifica los Requerimientos Funcionales (RF) del sistema **BookingSoft**, los cuales describen los comportamientos y servicios que el sistema debe ofrecer a sus usuarios (Clientes, Administradores y Proveedores de Servicios).

---

## Índice de Requerimientos Funcionales

| Código | Requerimiento | Prioridad |
|---|---|---|
| **RF-01** | Registro y Autenticación de Usuarios | Alta |
| **RF-02** | Gestión de Catálogo de Servicios | Alta |
| **RF-03** | Configuración de Horarios de Atención y Capacidad | Alta |
| **RF-04** | Consulta de Disponibilidad en Tiempo Real | Alta |
| **RF-05** | Creación y Modificación de Reservas | Alta |
| **RF-06** | Validación de Traslape y Conflictos de Horario | Crítica |
| **RF-07** | Control de Estados de Reserva | Alta |
| **RF-08** | Cancelación de Reservas con Políticas | Media |
| **RF-09** | Filtros y Búsqueda de Reservas | Media |
| **RF-10** | Historial de Reservas por Usuario | Media |
| **RF-11** | Panel de Métricas e Informes para Administradores | Baja |
| **RF-12** | Endpoint de Salud del Sistema (Healthcheck) | Alta |

---

## Descripción Detallada de Requerimientos

### RF-01: Registro y Autenticación de Usuarios
- **Descripción**: El sistema debe permitir el registro de usuarios con roles `CLIENT`, `ADMIN` y `PROVIDER`.
- **Entradas**: Nombre completo, correo electrónico, contraseña, teléfono y rol.
- **Salida**: Objeto de usuario creado y token de autenticación (JWT o sesión).
- **Regla de Negocio**: El correo electrónico debe ser único en el sistema.

### RF-02: Gestión de Catálogo de Servicios
- **Descripción**: Permite a los administradores crear, consultar, actualizar y deshabilitar servicios disponibles para reserva.
- **Entradas**: Nombre del servicio, descripción, duración en minutos, precio, capacidad máxima por turno y estado (activo/inactivo).
- **Salida**: Registro del servicio con ID único.

### RF-03: Configuración de Horarios y Capacidad
- **Descripción**: Definición de franjas horarias configurables (ej. 08:00 a 18:00) y duraciones fijas por servicio.
- **Entradas**: ID de servicio, hora de inicio, hora de fin, días habilitados (Lunes a Domingo).

### RF-04: Consulta de Disponibilidad en Tiempo Real
- **Descripción**: El cliente o administrador puede consultar los bloques de tiempo libres para un servicio en una fecha específica.
- **Entradas**: `serviceId`, `date` (formato YYYY-MM-DD).
- **Salida**: Lista de franjas horarias con bandera de disponibilidad (`available: true/false`).

### RF-05: Creación de Reservas
- **Descripción**: El usuario puede reservar una cita especificando servicio, fecha y hora de inicio.
- **Entradas**: `serviceId`, `customerName`, `customerEmail`, `customerPhone`, `date`, `startTime`.
- **Salida**: Reserva registrada en estado `PENDING` o `CONFIRMED` con código único de reserva.

### RF-06: Validación de Traslape y Conflictos (Regla Crítica)
- **Descripción**: El sistema debe impedir matemáticamente que dos reservas se traslapen en el mismo horario para un mismo servicio o recurso cuando se alcance la capacidad máxima.
- **Validación**:
  $$\text{Traslape} \iff (\text{Inicio}_A < \text{Fin}_B) \land (\text{Fin}_A > \text{Inicio}_B)$$
- **Resultado**: Si existe traslape, el sistema retorna código HTTP 409 Conflict con mensaje descriptivo.

### RF-07: Control de Estados de Reserva
- **Flujo de Estados**:
  ```mermaid
  stateDiagram-v2
      [*] --> PENDING
      PENDING --> CONFIRMED: Aprobar
      PENDING --> CANCELLED: Cancelar / Rechazar
      CONFIRMED --> COMPLETED: Finalizar Servicio
      CONFIRMED --> CANCELLED: Cancelar Cliente/Admin
      COMPLETED --> [*]
      CANCELLED --> [*]
  ```

### RF-08: Cancelación de Reservas
- **Descripción**: Tanto el cliente como el administrador pueden cancelar una reserva indicando el motivo.
- **Regla**: Las reservas en estado `COMPLETED` no pueden ser canceladas.

### RF-09: Filtros y Búsqueda de Reservas
- **Descripción**: La API debe permitir listar reservas filtrando por rango de fechas, ID de usuario, ID de servicio o estado (`status`).

### RF-10: Historial de Reservas por Usuario
- **Descripción**: Cada cliente puede consultar el listado histórico de sus reservas activas y pasadas.

### RF-11: Panel de Métricas e Informes
- **Descripción**: Endpoint resumen que expone total de reservas, tasa de cancelación, ingresos generados y servicios más solicitados.

### RF-12: Endpoint de Salud del Sistema (Healthcheck)
- **Descripción**: Ruta `/api/v1/health` accesible públicamente para monitorización de contenedores Docker y balanceadores de carga.
- **Salida**: `{ "status": "UP", "timestamp": "...", "uptime": 123.45 }`
