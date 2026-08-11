# Historias de Usuario (HU) - BookingSoft

Este documento recopila las **Historias de Usuario (HU)** del sistema **BookingSoft**, detallando el rol, la necesidad, el beneficio esperado y los **Criterios de Aceptación** bajo el formato BDD (Dado / Cuando / Entonces).

---

## Mapeo de Historias de Usuario

| ID | Título | Rol | Prioridad |
|---|---|---|---|
| **HU-01** | Registro de Servicio en el Catálogo | Administrador | Alta |
| **HU-02** | Consulta de Franjas Horarias Disponibles | Cliente | Alta |
| **HU-03** | Creación de Reserva de Servicio | Cliente | Alta |
| **HU-04** | Prevención de Reservas Traslapadas | Sistema / Cliente | Crítica |
| **HU-05** | Confirmación y Cambio de Estado de Reserva | Administrador | Alta |
| **HU-06** | Cancelación de Reserva | Cliente / Admin | Media |
| **HU-07** | Listado de Reservas por Usuario | Cliente | Media |
| **HU-08** | Verificación de Estado del Sistema | DevOps / Admin | Alta |

---

## Especificación Detallada de Historias de Usuario

### HU-01: Registro de Servicio en el Catálogo
**Como** Administrador del sistema  
**Quiero** registrar nuevos servicios especificando su nombre, costo y duración  
**Para** ofrecerlos a los clientes en el catálogo disponible.

#### Criterios de Aceptación:
- **Dado** que soy un administrador autenticado en la API,
- **Cuando** envío una solicitud `POST /api/v1/services` con un cuerpo válido (nombre, descripción, duración en minutos, precio),
- **Entonces** el sistema guarda el servicio, asigna un ID único y retorna un código HTTP 201 Created con el objeto del servicio creado.

---

### HU-02: Consulta de Franjas Horarias Disponibles
**Como** Cliente  
**Quiero** seleccionar un servicio y una fecha específica  
**Para** visualizar qué horarios están libres para agendar mi cita.

#### Criterios de Aceptación:
- **Dado** que selecciono el servicio con ID `srv-101` y la fecha `2026-08-15`,
- **Cuando** consulto `GET /api/v1/bookings/availability?serviceId=srv-101&date=2026-08-15`,
- **Entonces** el sistema calcula los bloques de tiempo operativos del día y devuelve cada franja indicando si está `available: true` o `available: false`.

---

### HU-03: Creación de Reserva de Servicio
**Como** Cliente  
**Quiero** realizar una reserva para un servicio en una fecha y hora determinada  
**Para** asegurar mi atención sin tiempos de espera prolongados.

#### Criterios de Aceptación:
- **Dado** que existe una franja horaria disponible a las `10:00 AM` para el servicio `srv-101`,
- **Cuando** envío una solicitud `POST /api/v1/bookings` con mis datos y la hora deseada,
- **Entonces** el sistema genera la reserva en estado `PENDING` o `CONFIRMED`, emite un código de reserva único y retorna HTTP 201 Created.

---

### HU-04: Prevención de Reservas Traslapadas (Regla Crítica)
**Como** Sistema de Reservas  
**Quiero** validar que no existan traslapes de horario para un mismo servicio  
**Para** evitar la sobreventa de citas o conflictos de agenda.

#### Criterios de Aceptación:
- **Dado** que ya existe una reserva activa para el servicio `srv-101` de `10:00` a `11:00`,
- **Cuando** otro usuario intenta crear una reserva para el mismo servicio de `10:30` a `11:30`,
- **Entonces** el sistema rechaza la solicitud, responde con un código HTTP 409 Conflict y devuelve el mensaje `"La franja horaria solicitada ya se encuentra reservada"`.

---

### HU-05: Confirmación y Cambio de Estado de Reserva
**Como** Administrador  
**Quiero** cambiar el estado de una reserva a `CONFIRMED` o `COMPLETED`  
**Para** llevar el control del ciclo de vida del servicio prestado.

#### Criterios de Aceptación:
- **Dado** que existe una reserva en estado `PENDING` con ID `bk-505`,
- **Cuando** realizo una petición `PATCH /api/v1/bookings/bk-505/status` con `{ "status": "CONFIRMED" }`,
- **Entonces** la reserva actualiza su estado y la API responde HTTP 200 OK con los datos actualizados.

---

### HU-06: Cancelación de Reserva
**Como** Cliente o Administrador  
**Quiero** cancelar una reserva previamente agendada  
**Para** liberar la franja horaria para otros clientes.

#### Criterios de Aceptación:
- **Dado** que tengo una reserva en estado `PENDING` o `CONFIRMED`,
- **Cuando** envío la solicitud `POST /api/v1/bookings/bk-505/cancel` con el motivo de cancelación,
- **Entonces** el estado cambia a `CANCELLED` y el horario queda inmediatamente disponible para nuevas consultas.

---

### HU-07: Listado de Reservas por Usuario
**Como** Cliente  
**Quiero** consultar la lista de mis reservas  
**Para** verificar mis citas programadas y mi historial.

#### Criterios de Aceptación:
- **Dado** que he realizado 3 reservas previamente,
- **Cuando** solicito `GET /api/v1/bookings?customerEmail=cliente@ejemplo.com`,
- **Entonces** la API retorna un array con las 3 reservas ordenadas cronológicamente.

---

### HU-08: Verificación de Estado del Sistema (Healthcheck)
**Como** Administrador / Orquestador de Contenedores  
**Quiero** consultar un endpoint de estado liviano  
**Para** validar que la API está operativa en producción.

#### Criterios de Aceptación:
- **Dado** que la aplicación Node.js está corriendo dentro del contenedor Docker,
- **Cuando** ejecuto una petición `GET /api/v1/health`,
- **Entonces** responde HTTP 200 OK con `{ "status": "UP", "timestamp": "...", "version": "1.0.0" }`.
