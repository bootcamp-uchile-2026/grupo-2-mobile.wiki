# Estilo Arquitectónico (MVVM)

La aplicación está organizada siguiendo una arquitectura cercana a **MVVM** (Model-View-ViewModel) con Jetpack Compose:

- **View (UI):** Pantallas y componentes escritos en Jetpack Compose (`ui/screen` y `ui/component`).
- **ViewModel:** Manejan el estado de la UI y la lógica de presentación (`viewmodel/`). Exponen estados que las pantallas observan.
- **Model / Data:** Capa de datos que incluye modelos, repositorios y la base de datos local (`data/` y `model/`).

La comunicación principal es:
Pantalla (Compose) → ViewModel → Repository → Room / Fuente de datos.

Esta separación permite que las pantallas no accedan directamente a la base de datos y facilita el cambio futuro de la fuente de datos (de local a API).

# Mapa de Navegación

Se utiliza un único `NavHost` definido en `EcoTiendaApp`. La navegación principal se realiza mediante una **bottom navigation bar** y un stack de pantallas.

Rutas principales (definidas en `ScreenRoutes`):

- **HOME** → Pantalla de inicio
- **CATALOG** → Catálogo de productos
- **PRODUCTPAGE** → Detalle de producto
- **ABOUT** → Sección de emprendedores
- **PRODUCERPAGE** → Detalle de emprendedor
- **CART** → Carrito
- **SEARCH** → Búsqueda
- **LOGIN** → Acceso / Login

Ejemplo de flujo:
Inicio → Catálogo → Detalle de producto → Agregar al carrito → Carrito

Algunas pantallas (Login, Búsqueda) ocultan la bottom bar y la top bar según la configuración de cada ruta.

# Interoperabilidad

Actualmente la aplicación opera principalmente de forma **local**. La arquitectura está preparada para integrarse con servicios externos, pero en esta etapa:

- No existe conexión real con el backend.
- Se utilizan datos locales / mocks (sembrados mediante `DatabaseSeeder`).
- Para imágenes se utiliza **Coil** (carga de imágenes desde recursos o URLs cuando estén disponibles).
- Está preparada la capa de Repository para agregar una fuente remota (API) sin modificar las pantallas ni los ViewModels.

Cuando la API de Backend esté disponible, el punto de cambio será principalmente el Repository (reemplazar o combinar la fuente local con la remota).

# Servicios de Datos

Estrategia de almacenamiento utilizada:

- **Room + SQLite** como base de datos local principal.
  - Entities: Product, Producer, User, CartItem.
  - DAOs para operaciones de lectura/escritura.
  - `BuenOrigenDatabase` como base de datos Room.
  - Repository que abstrae el acceso a los datos.
- **DatabaseSeeder** para cargar datos iniciales de demostración.
- Persistencia del carrito (los productos se mantienen al cerrar y reabrir la app).
- Dependencia de **DataStore** agregada para configuraciones locales (uso aún limitado).
- Anteriormente se usaban datos en memoria (`DefaultData`); actualmente se migró a Room.

La capa de datos está diseñada para que, cuando exista la API, se pueda agregar un Remote Data Source sin romper el contrato que usan los ViewModels.

---

**IDEA: FOTO DE LA APLICACIÓN (TÉCNICO)**
1. Diagrama o captura de la estructura de paquetes (`data/`, `ui/`, `viewmodel/`).
<img width="312" height="585" alt="Captura de pantalla 2026-11-08 a la(s) 4 09 09 p m" src="https://github.com/user-attachments/assets/54ea73cd-55a6-42db-b433-138590ba3458" />

2. Captura del `NavHost`.
<img width="521" height="542" alt="Captura de pantalla 2026-11-08 a la(s) 4 11 19 p m" src="https://github.com/user-attachments/assets/80c24838-fa4e-490e-b291-907e5ae37da9" />

3. Capturas de las pantallas principales (Home, Catálogo, Detalle, Carrito).

