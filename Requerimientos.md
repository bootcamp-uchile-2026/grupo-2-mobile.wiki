# Hito 1
## Entrega: 4 de septiembre 2026 (v1.0)
Foco: Aplicación navegable con estructura base y datos en memoria.

### 1. Historias implementadas
- HU-MO-001 — Crear estructura base navegable de la aplicación móvil
Pantallas principales (Home, Catálogo, Detalle de producto, Emprendedores/About, Detalle de emprendedor, Carrito, Login, Búsqueda).
Navegación con bottom bar + stack (NavHost en EcoTiendaApp).
- HU-MO-005 — Aplicar Material Design (colores, tipografías y formas)
Tema Material 3 básico en Jetpack Compose (ui/theme).
- HU-MO-006 (parcial) — Iterar diseño UX/UI
Ajustes de pantallas, login, snackbar, sección About y refinamientos visuales.
- HU-MO-007 (parcial) — Documentar
README inicial del Hito 1 y descripción de la estructura del proyecto.
### Estado técnico: Datos en memoria (DefaultData), ViewModels, carrito no persistente, login simulado, sin conexión a API.

# Hito 2
## Entrega: 17 de octubre 2026
Foco: Persistencia local + refinamiento de UI y documentación.

### 1. Historias implementadas
- HU-MO-003 — Crear capa de datos local para el catálogo (Repository, Entities, DAO)
Room + SQLite: BuenOrigenDatabase, Entities (Product, Producer, User, CartItem), DAOs, Repository, DatabaseSeeder y mappers.
Carrito persistente.
- HU-MO-004 (preparación) — Preparar integración con API (estructura + mocks)
Arquitectura lista para reemplazar la fuente de datos. Datos siguen locales/mocks.
- HU-MO-006 — Iterar diseño UX/UI (colores, navegación, assets)
Feature de wireframes mobile, ajustes de pantallas y carrito persistente visible.
- HU-MO-007 — Documentar
README actualizado para Hito 2 (persistencia Room, alcance y limitaciones).
- HU-MO-002 (parcial) — Configuraciones locales
Dependencia de DataStore agregada (uso aún limitado).
### Estado técnico: Persistencia local completa (productos, productores, usuarios y carrito). App navegable con datos que sobreviven al cierre de la aplicación. Sin API real.

# Hito 3
## Foco: Implementación de la API Backend.

### 1. Historias
- HU-MO-004 — Integración real con la API de Backend
(En el repositorio mobile aún no aparece la conexión; la arquitectura quedó preparada en el Hito 2).