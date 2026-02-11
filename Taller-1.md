# Módulo: Carrito de Compras Privilegio

## Problema
La creación del carrito mezclaba en la capa web responsabilidades de:
- Parseo de request
- Validaciones de negocio
- Cálculo de impuestos
- Construcción y persistencia de entidades


## Solución Arquitectónica
Se desacopló el flujo en capas y patrones creacionales:

### Service Layer
Se creó `ShoppingCartService` para orquestar el caso de uso:
- Recibe datos crudos del request
- Normaliza líneas de carrito
- Invoca Builder para crear el agregado
- Invoca Factory para resolver el cálculo de impuesto
- Calcula subtotal, tax y total
- Devuelve DTO serializado para la vista

Archivo: `Privilegio_App/services.py`

### Factory (infra)
Se movió la Factory a infraestructura:
- `TaxCalculatorFactory` en `Privilegio_App/infra/tax_factory.py`
- Cambia comportamiento por variable de entorno:
- `TAX_PROVIDER=REAL` -> IVA Colombia 19%
- `TAX_PROVIDER=MOCK` -> impuesto 0 (útil para desarrollo/pruebas)

### Builder (dominio)
Se implementó `ShoppingCartBuilder` para crear el carrito validando consistencia antes de persistir:
- Email requerido
- Al menos una línea
- Cantidad > 0
- Producto existente y activo
- Cálculo de `line_total` por ítem

Archivo actual: `Privilegio_App/builders.py`

## Snippet Clave

```python
# services.py
def create_cart(self, payload):
    normalized_lines = [
        CartLineInput(product_id=int(line["product_id"]), quantity=int(line["quantity"]))
        for line in payload.lines
    ]

    cart = ShoppingCartBuilder(
        customer_email=payload.customer_email,
        lines=normalized_lines,
    ).build()

    subtotal = self._calculate_subtotal(cart)
    tax = TaxCalculatorFactory.create().calculate(subtotal)
    total = (subtotal + tax).quantize(Decimal("0.01"))
