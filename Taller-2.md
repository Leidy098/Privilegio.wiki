# Migración Híbrida con Strangler Pattern

## Módulo Estrangulado: Carrito de Compras

## Contexto

El proyecto inició como un monolito en Django donde el catálogo, el detalle de productos y la creación de carritos convivían dentro de la misma aplicación. Para evolucionar la arquitectura sin reescribir todo el sistema, se aplicó el **Strangler Pattern**, manteniendo el comportamiento legacy en Django y extrayendo gradualmente una funcionalidad crítica hacia un microservicio independiente en Flask.

La funcionalidad seleccionada para estrangular fue la **creación de carritos**, exponiéndola como una nueva API en `/api/v2/carts/`, mientras la versión legacy permanece disponible en `/api/v1/carts/`.

---

## Matriz de Decisión

| Módulo | Frecuencia de Cambio | Consumo de Recursos | Acoplamiento | Decisión |
|---|---|---|---|---|
| Catálogo de productos | Media | Baja | Media | Mantener en Django |
| Detalle de producto | Baja | Baja | Baja | Mantener en Django |
| Carrito / creación de compra | Alta | Media | Media-Alta | Estrangular hacia Flask |

### Justificación de la elección

### 1. Catálogo de productos
El catálogo realiza principalmente consultas de lectura sobre productos activos. Aunque puede crecer en volumen, actualmente su lógica es simple y estable. No representa un cuello de botella claro ni requiere cambios tan frecuentes como para justificar una extracción temprana.

### 2. Detalle de producto
El detalle de producto tiene bajo consumo de recursos y bajo acoplamiento funcional. Es un flujo sencillo, centrado en mostrar información de un solo producto. Extraerlo en esta etapa agregaría complejidad operativa sin un beneficio real.

### 3. Carrito / creación de compra
La creación de carritos concentra validaciones, persistencia transaccional, cálculo de subtotal, impuesto y total. Es el módulo con mayor probabilidad de crecimiento funcional, ya que en el futuro puede incorporar cupones, promociones, stock, reglas tributarias, auditoría o integración con pagos. Por eso fue elegido como el mejor candidato para aplicar el Strangler Pattern.

---

## Justificación Técnica

La funcionalidad de carrito ya tenía una frontera de negocio relativamente clara dentro del monolito:

- Recibe una solicitud JSON para crear un carrito.
- Valida correo, productos y cantidades.
- Consulta productos activos.
- Crea el carrito y sus ítems.
- Calcula subtotal, impuesto y total.
- Devuelve una respuesta JSON estructurada.

Esto permitió extraerla sin reestructurar todo el resto del sistema.

Además, esta separación reduce el riesgo porque:

- El sistema legacy sigue disponible en Django.
- La nueva funcionalidad puede evolucionar sin afectar el resto del monolito.
- El cambio se hace de manera progresiva y controlada.
- Nginx permite enrutar tráfico diferente según la versión de la API.

---

## Cómo se logró la separación técnica

La separación se implementó de la siguiente manera:

### 1. Conservación del flujo legacy en Django
Se mantuvo la versión original del endpoint de carrito en Django bajo la ruta:

- `/api/v1/carts/`

Esto garantiza compatibilidad con el sistema existente y evita una migración brusca.

### 2. Extracción de la funcionalidad a Flask
Se creó un microservicio independiente en Flask que implementa la nueva versión del flujo de carrito en la ruta:

- `/api/v2/carts/`

Este microservicio:

- recibe peticiones JSON,
- valida datos de entrada,
- maneja errores estructurados (`400`, `404`, `405`, `500`),
- consulta y persiste información en la base de datos,
- calcula subtotal, impuesto y total.

### 3. Orquestación del tráfico con Nginx
Nginx actúa como puerta de entrada del sistema y decide a qué backend enviar cada petición:

- `/api/v1/` se enruta hacia Django
- `/api/v2/carts/` se enruta hacia Flask
- `/` y el resto de vistas web continúan en Django

Esto permite que ambos mundos coexistan al mismo tiempo.

### 4. Contenedorización con Docker
La nueva topología se desplegó con Docker Compose, separando cada responsabilidad en un contenedor:

- `django_web`: monolito legacy
- `flask_cart_service`: microservicio estrangulado
- `privilegio_db`: base de datos PostgreSQL compartida
- `nginx_gateway`: proxy inverso y punto de entrada

### 5. Persistencia compartida
Para esta etapa de migración híbrida, Django y Flask comparten la misma base de datos PostgreSQL. Esto simplifica la convivencia temporal entre ambos servicios mientras se completa la transición.

---

## Impacto Esperado en el Sistema

La extracción del carrito hacia Flask genera los siguientes beneficios:

- Aísla una funcionalidad crítica del monolito.
- Permite evolucionar el flujo de compra sin tocar toda la aplicación Django.
- Reduce el riesgo de que cambios futuros en carrito afecten el catálogo o las vistas web.
- Facilita escalar el microservicio de carrito de forma independiente.
- Prepara la arquitectura para futuras extracciones de dominio.

Como contrapartida, se introduce mayor complejidad operativa:

- más contenedores,
- más configuración de red,
- enrutamiento por Nginx,
- coordinación entre servicios.

Sin embargo, esta complejidad está justificada porque permite una migración gradual y segura.

---

## Nueva Arquitectura

```mermaid
flowchart LR
    Client[Cliente / Navegador] --> Nginx[Nginx Gateway]

    Nginx -->|/| Django[Django Monolito]
    Nginx -->|/api/v1/carts/| Django
    Nginx -->|/api/v2/carts/| Flask[Flask Cart Service]

    Django --> DB[(PostgreSQL)]
    Flask --> DB
```

## Evidencia de Estrangulamiento

La coexistencia entre la versión legacy y la nueva versión se valida con las siguientes rutas:

- `/api/v1/carts/` responde desde Django
- `/api/v2/carts/` responde desde Flask

Esto demuestra que el **Strangler Pattern** fue aplicado correctamente: el sistema legacy continúa disponible mientras la nueva implementación ya opera en paralelo.

## Conclusión

La funcionalidad seleccionada para migrar fue el **carrito de compras**, debido a su mayor frecuencia de cambio, su lógica transaccional y su potencial de convertirse en un cuello de botella dentro del monolito.

La separación técnica se logró mediante:

- un microservicio en Flask,
- contenedorización con Docker,
- proxy inverso con Nginx,
- convivencia controlada con el sistema legacy en Django.

Esta solución permite una evolución arquitectónica progresiva, minimizando riesgos y preparando el sistema para futuras extracciones.
