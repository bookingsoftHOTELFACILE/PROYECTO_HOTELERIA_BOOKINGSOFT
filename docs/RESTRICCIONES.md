# Restricciones Técnicas y Operativas - BookingSoft

Este documento especifica las **Restricciones** obligatorias definidas para el desarrollo, entrega y mantenimiento del proyecto **BookingSoft**.

---

## 1. Restricción de Dependencias (Pinned Versions)
- **Prohibición de Comodines**: Queda **estrictamente prohibido** utilizar comodines o rangos como `^` (caret), `~` (tilde), `*` o `latest` en el archivo `package.json`.
- **Fijado Exacto**: Todas las librerías principales y de desarrollo deben declarar su versión **pinada exacta** (ej. `"express": "4.19.2"`).
- **Auditoría**: Se deben ejecutar revisiones de auditoría (`npm audit`) para garantizar que ninguna dependencia contenga vulnerabilidades conocidas.

---

## 2. Restricción de Entrega y Despliegue (GitHub + Docker)
- **Vía Única de Entrega**: La entrega del proyecto debe ser exclusivamente a través de un repositorio en **GitHub** acompañado de la solución contenedorizada mediante **Docker** (`Dockerfile` y `docker-compose.yml`).
- **Reproducibilidad**: El comando `docker-compose up --build` debe ser suficiente para construir y poner en marcha la aplicación funcional en cualquier entorno compatible con Docker (Windows, Linux, macOS).

---

## 3. Restricción del Modelo de Ramificación en Git
- **Rama `main`**: Reservada **exclusivamente** para código listo para producción (100% funcional y probado). No se realizan commits directos a `main` salvo merge de releases autorizadas desde `develop`.
- **Rama `develop`**: Rama base sobre la cual se integran todos los desarrollos funcionales.
- **Ramas `feature/*`**: Ramas de características específicas con la nomenclatura `feature/<nombre-feature>` (ej. `feature/booking-validation`).
- **Ramas `docs/*`**: Ramas de documentación con la nomenclatura `docs/<nombre-docs>` (ej. `docs/formatos-markdown`).

---

## 4. Restricción de Commits Convencionales
- Todo mensaje de commit en el repositorio debe seguir la convención **Conventional Commits**:
  - `feat:` Nuevas funcionalidades en código (ej. `feat: implement booking conflict calculation`).
  - `fix:` Correcciones de errores o bugs (ej. `fix: correct status code on overlap error`).
  - `docs:` Cambios o adiciones a la documentación Markdown (ej. `docs: add user stories and functional requirements`).

---

## 5. Restricción de Desarrollo Mínimo (80% Código Funcional)
- El código entregado en el repositorio debe cubrir **al menos el 80%** del alcance funcional planificado, incluyendo la capa de enrutamiento, lógica de negocio de reservas, controladores, middlewares de error y conjunto de pruebas automáticas.
