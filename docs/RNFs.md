# Requerimientos No Funcionales (RNF) - BookingSoft

Este documento describe las cualidades de calidad, restricciones técnicas y estándares de rendimiento del sistema **BookingSoft**.

---

## Tabla Resumen de Requerimientos No Funcionales

| Código | Categoría | Criterio de Aceptación / Métrico |
|---|---|---|
| **RNF-01** | Rendimiento | Tiempo de respuesta API $\le 200\text{ ms}$ (Percentil 95). |
| **RNF-02** | Escalabilidad | Arquitectura stateless preparada para escalado horizontal en Docker. |
| **RNF-03** | Disponibilidad | $99.9\%$ de tiempo de actividad mensual. |
| **RNF-04** | Seguridad HTTP | Encabezados de seguridad reforzados con `Helmet` y CORS configurado. |
| **RNF-05** | Validación de Entradas | Validación estricta con `Zod` evitando inyecciones o payload malformados. |
| **RNF-06** | Contenedorización | Despliegue reproducible $100\%$ mediante `Docker` y `docker-compose`. |
| **RNF-07** | Mantenibilidad | Código escrito en TypeScript con tipado estricto (`strict: true`). |
| **RNF-08** | Auditoría y Logs | Registro estructurado de solicitudes HTTP usando `Morgan`. |
| **RNF-09** | Gestión de Dependencias | $0$ versiones con comodines (`^`, `~`). Dependencias **pinned** exactas. |
| **RNF-10** | Trazabilidad y Control | Flujo Git con ramas dedicadas y commits convencionales estrictos. |

---

## Detalle de Especificaciones

### RNF-01: Rendimiento y Latencia
- El tiempo de respuesta de los endpoints principales (`POST /bookings`, `GET /availability`) no debe superar los 200 milisegundos bajo una carga simulada de 50 peticiones simultáneas.

### RNF-02: Escalabilidad y Arquitectura Stateless
- La API no debe almacenar estado de sesión en memoria persistente de hilo; las solicitudes deben ser autocontenidas para permitir la ejecución de múltiples réplicas detrás de un proxy/load balancer.

### RNF-03: Disponibilidad y Recuperabilidad
- El contenedor Docker debe incluir comprobaciones de salud (`HEALTHCHECK`) automáticas con reinicio automatizado en caso de fallo crítico.

### RNF-04: Seguridad Básica y Cabeceras
- Implementación de cabeceras HTTP de protección: `X-Content-Type-Options`, `X-Frame-Options`, `Strict-Transport-Security` mediante el middleware `helmet`.
- Restricción de CORS mediante lista blanca de orígenes permitidos.

### RNF-05: Validación Estricta de Payloads
- Todos los datos entrantes en el cuerpo de la solicitud (`req.body`) o parámetros de consulta (`req.query`) deben ser parseados y validados sintáctica y semánticamente antes de ser procesados por la capa de servicio.

### RNF-06: Estándar de Despliegue en Docker
- La aplicación debe compilarse e instalarse utilizando una imagen ligera basada en `node:20-alpine`, garantizando una imagen Docker final de tamaño reducido (< 200 MB).

### RNF-07: Calidad de Código y Tipado
- Compilación con TypeScript sin advertencias ni uso permitido de `any` explícito no justificado.

### RNF-08: Gestión Estricta de Dependencias (Audit Clean)
- Queda expresamente prohibido el uso de versiones dinámicas en `package.json`. Todas las librerías deben estar fijadas a su versión exacta (`X.Y.Z`).
- El comando `npm audit` no debe presentar vulnerabilidades de severidad alta o crítica.
