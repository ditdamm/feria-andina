# API de pedidos · Diseño M2

Este documento es el contrato de diseño aprobado para convertir en código en la clase en vivo 2. No representa una API ya implementada.

## Decisiones de dominio

- Cada pedido pertenece a una sola cooperativa.
- El cliente debe estar autenticado. Su identidad se obtiene del contexto de autenticación, nunca del body.
- Flujo de estado: `pendiente → confirmada → preparando → lista → entregada`. Se permite pasar a `cancelada` solo desde `pendiente` o `confirmada`.
- El cliente puede cancelar en esos dos estados. Un operador autorizado de la cooperativa puede avanzar el pedido un estado por vez.
- La moneda inicial del MVP es ARS.
- El precio unitario y el total se calculan en el servidor. Se conserva el precio aplicado al crear cada pedido.
- No se define control de stock en esta versión.

## Modelo de datos

| Entidad | Campos principales | Relaciones y reglas |
|---|---|---|
| `cooperativas` | `id UUID`, `nombre`, `creado_en` | Una cooperativa tiene muchos productos y pedidos. |
| `productos` | `id UUID`, `cooperativa_id UUID`, `nombre`, `precio NUMERIC(12,2)`, `activo` | Pertenece a una cooperativa. Los productos de pedidos existentes se desactivan en vez de eliminarse. |
| `pedidos` | `id UUID`, `cliente_id UUID`, `cooperativa_id UUID`, `estado`, `moneda CHAR(3)`, `total NUMERIC(12,2)`, `creado_en`, `actualizado_en` | Pertenece a una cooperativa y al cliente autenticado. `cliente_id` referencia el sistema de identidad existente, cuya implementación no forma parte de este diseño. |
| `pedido_items` | `id UUID`, `pedido_id UUID`, `producto_id UUID`, `cantidad INTEGER`, `precio_unitario NUMERIC(12,2)`, `subtotal NUMERIC(12,2)` | Un pedido tiene uno o más ítems; cada ítem referencia un producto. `precio_unitario` conserva el precio al momento de la compra. |

### Integridad

- `cantidad` debe ser un entero mayor que cero; `precio` y los importes no pueden ser negativos.
- Un pedido debe tener al menos un ítem y no se permiten ítems con `productoId` duplicado.
- Al crear un pedido, todos sus productos deben estar activos y pertenecer a la cooperativa indicada.
- El servidor calcula `precio_unitario`, `subtotal` y `total`; no acepta esos valores del cliente.
- Pedido e ítems se guardan en una única transacción. El servicio verifica que el total sea la suma de los subtotales.
- No se elimina físicamente un producto que esté referenciado por un pedido.
- IDs de recursos se representan como UUID. Los importes se serializan como cadenas decimales con dos posiciones para evitar pérdida de precisión.

## Contrato de endpoints

Formato común de error:

```json
{
  "error": {
    "code": "CODIGO",
    "message": "Descripción segura para el cliente"
  }
}
```

### Crear un pedido

`POST /api/pedidos`

Requiere cliente autenticado. El body no incluye identidad, estado ni importes:

```json
{
  "cooperativaId": "uuid",
  "items": [
    { "productoId": "uuid", "cantidad": 2 }
  ]
}
```

Respuesta `201 Created`:

```json
{
  "id": "uuid",
  "cooperativaId": "uuid",
  "estado": "pendiente",
  "moneda": "ARS",
  "total": "2000.00",
  "items": [
    {
      "productoId": "uuid",
      "nombre": "Producto",
      "cantidad": 2,
      "precioUnitario": "1000.00",
      "subtotal": "2000.00"
    }
  ],
  "creadoEn": "2026-12-04T20:00:00.000Z"
}
```

### Consultar un pedido

`GET /api/pedidos/:pedidoId`

Requiere autenticación y solo permite consultar pedidos del cliente autenticado. Responde `200 OK` con el mismo recurso; responde `404 Not Found` tanto si no existe como si pertenece a otro cliente.

### Cambiar el estado de un pedido

`PATCH /api/pedidos/:pedidoId/estado`

Body:

```json
{ "estado": "confirmada" }
```

Responde `200 OK` con el pedido actualizado. El cliente solo puede solicitar `cancelada` desde `pendiente` o `confirmada`. Un operador autorizado de la cooperativa puede solicitar el siguiente estado de avance. Una transición fuera del flujo se rechaza.

## Estructura propuesta en Express (diseño futuro)

La carpeta `api/` no contiene actualmente implementación Express ni patrones previos reutilizables. Para la futura implementación en `api/src/`, se propone separar responsabilidades por capas sin seleccionar ni agregar librerías externas de validación (como Zod o Joi) sin autorización:

- `api/src/rutas/pedidos.rutas.ts`: registra las rutas `POST /api/pedidos`, `GET /api/pedidos/:pedidoId` y `PATCH /api/pedidos/:pedidoId/estado`, encadena el middleware de autenticación y delega al controlador.
- `api/src/validaciones/pedidos.validaciones.ts`: valida formato de UUID, campos permitidos en body, `items` no vacío, ausencia de `productoId` duplicados, cantidades enteras positivas y estados válidos.
- `api/src/controladores/pedidos.controlador.ts`: extrae la identidad/rol del contexto autenticado, coordina validaciones y servicio, y serializa las respuestas HTTP.
- `api/src/servicios/pedidos.servicio.ts`: aplica las reglas de negocio (cooperativa única, productos activos de la cooperativa, cálculo de `precioUnitario`, `subtotal` y `total` en servidor, persistencia transaccional y transiciones de estado).
- `api/src/middlewares/autenticacion.ts`: punto de integración con el middleware real de identidad y roles del sistema (dependencia externa, no implementada aquí).
- `api/src/middlewares/errores.ts`: centraliza la respuesta con el formato común de error y registra fallos inesperados devolviendo `500` genérico sin stack trace.

## Validaciones y códigos HTTP

| Caso | Código |
|---|---:|
| Body, parámetros, UUID, estado o cantidad con formato inválido; `items` vacío o con `productoId` duplicado; body con campos no permitidos | `400 Bad Request` |
| Falta autenticación | `401 Unauthorized` |
| Actor autenticado sin permiso para modificar el pedido | `403 Forbidden` |
| Pedido inexistente o ajeno al cliente en la consulta; cooperativa o producto inexistente | `404 Not Found` |
| Producto inactivo, producto de otra cooperativa, o transición de estado no permitida | `409 Conflict` |
| Error inesperado | `500 Internal Server Error` |

Los errores `500` no exponen stack traces ni detalles internos; se registran en el servidor. La identidad/roles y la integración del middleware son dependencias externas que deben alinearse con la autenticación real al implementar. La carpeta `api/` no contiene actualmente patrones Express que se puedan reutilizar.
