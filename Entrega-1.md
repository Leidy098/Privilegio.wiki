# Documentación del Proyecto: Privilegio Store

Bienvenido a la documentación técnica del e-commerce **Privilegio**. Este documento detalla la arquitectura, el modelo de datos y el estado actual del desarrollo basado en el backlog oficial.

---

## 1. Arquitectura del Sistema
El proyecto está construido bajo el framework **Django**, siguiendo una arquitectura de **Capa de Servicios (Service Layer)** para desacoplar la lógica de negocio de las vistas y modelos.

* **Frontend:** Django Templates (HTML5, CSS3, JavaScript).
* **Backend:** Python 3.x / Django.
* **Patrones utilizados:** Service Pattern, Factory Pattern, Builder Pattern.

---

## 2. Modelo de Datos (ERD)
La estructura de base de datos actual soporta el flujo de catálogo y la gestión de pedidos persistentes.

### Entidades Principales:
* **`Product`**: Almacena los artículos de ropa. Incluye validaciones de precio positivo y SKU único.
* **`ShoppingCart`**: Cabecera del carrito. Gestiona los totales (`subtotal`, `tax`, `total`) y el estado de la compra.
* **`CartItem`**: Detalle del carrito. Relaciona productos con cantidades y calcula el `line_total`.

---

## 3. API y Enrutamiento
Endpoints actualmente operativos en el sistema:

| Ruta | Nombre | Método | Descripción |
| :--- | :--- | :--- | :--- |
| `/` | `home` | GET | Renderizado del catálogo de productos. |
| `/cart/` | `cart` | GET | Vista principal del carrito de compras. |
| `/admin/` | `admin` | N/A | Panel de gestión de inventario y stock. |
| `/api/carts/` | `cart-create` | POST | Endpoint para la creación/procesamiento de carritos mediante JSON. |

---

## 4. Requisitos Implementados (Backlog)
De acuerdo al plan de desarrollo, se han completado los siguientes hitos:

### Gestión de Catálogo e Inventario
* **RF04, RF05, RF06:** Visualización de catálogo, detalles de producto y control de disponibilidad mediante el modelo `Product`.
* **RF18, RF19:** Gestión administrativa de stock a través del sitio de administración de Django.

### Carrito de Compras
* **RF07 - RF11:** Lógica completa de carrito (Agregar, Modificar, Eliminar, Calcular Total y Vaciar). Implementado en `ShoppingCartService` y modelos relacionados.

### Seguridad
* **RNF01, RNF03:** Restricción de acceso administrativo y protección de rutas mediante el sistema de autenticación nativo.

---

## 5. Lógica de Negocio (Servicios)
Los archivos clave que contienen la inteligencia del negocio son:

1. **`ProductCatalogService`**: Encargado de la persistencia de productos de muestra y filtrado del catálogo.
2. **`ShoppingCartService`**: Centraliza la creación de carritos desde cuerpos de petición (raw JSON), validando tipos de datos y consistencia financiera.

---

## 6. Próximos Pasos
* [-] **RF01-RF03:** Implementación del Registro y Perfil de Usuarios (Auth).
* [-] **RF12-RF14:** Integración de Pasarela de Pagos y Generación de Facturas.
* [-] **RF15-RF17:** Módulo de Logística y Seguimiento de Envíos.

---

> **Nota para desarrolladores:** Para contribuir al desarrollo, ejecutar las migraciones iniciales con `python manage.py migrate`.