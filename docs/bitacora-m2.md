# Bitácora M2 · Diseño de la API de pedidos

## Herramienta usada

GitHub Copilot en VS Code.

## Cadena de prompts

### Paso 1 · Modelo de datos

- **Prompt:** «Propón el modelo relacional mínimo para cooperativas, productos y pedidos. Cada pedido es de una cooperativa; la identidad del cliente viene del middleware autenticado. Define entidades, campos, relaciones, integridad y supuestos; no escribas código.»
- **Qué revisé:** cardinalidades, precio histórico, origen de la identidad y flujo de estados. El repositorio no tiene un modelo de datos de API en `api/`.
- **Qué corregí y por qué:** confirmé un pedido por cooperativa y el flujo `pendiente → confirmada → preparando → lista → entregada`, con cancelación desde pendiente o confirmada. Se dejó la identidad del cliente como dependencia del sistema de autenticación, no como una tabla inventada. Se incorporaron precios unitarios históricos y cálculo de importes en servidor para conservar el valor de la compra.

### Paso 2 · Contrato de endpoints

- **Prompt:** «Con el modelo aprobado, define método, ruta, body, respuesta y errores para crear, consultar y cambiar el estado de un pedido. Separa autenticación, autorización, validación y conflictos de negocio.»
- **Qué revisé:** que el body no permita falsificar identidad ni importes; que la consulta no revele pedidos ajenos; que cada endpoint tenga éxito y errores definidos.
- **Qué corregí y por qué:** el `clienteId` se toma del contexto autenticado; el cliente consulta solo sus pedidos y el pedido ajeno responde `404`. Se especificó que el cliente solo cancela antes de preparar y que el operador autorizado avanza estados. Los roles quedan como dependencia del middleware real, no como una implementación de autenticación inventada.

### Paso 3 · Estructura en Express

- **Prompt:** «Diseña módulos Express para los endpoints aprobados, separando rutas, controladores, servicios y validaciones. Ubica autenticación y errores; no escribas código ni agregues dependencias.»
- **Qué revisé:** separación de responsabilidades y si había patrones existentes en `api/` que debían respetarse.
- **Qué corregí y por qué:** se dejó la estructura propuesta en `api/src/` como diseño futuro, no como código. Como `api/` no contiene implementación Express, no se presentó como patrón existente ni se seleccionó Zod/Joi u otra dependencia sin autorización.

### Paso 4 · Validaciones y errores

- **Prompt:** «Para el contrato y estructura aprobados, detalla validaciones por endpoint y códigos HTTP. Conserva precios del servidor, identidad autenticada y permisos por rol; no inventes stock ni dependencias.»
- **Qué revisé:** cantidades positivas, IDs, estados, autorización por actor, productos activos y consistencia de cooperativa; también que no se filtren errores internos.
- **Qué corregí y por qué:** se rechazaron ítems duplicados para evitar ambigüedad, se asignó `409` a conflictos de negocio y se omitió validación de stock porque no existe en el modelo. Se documentó `500` genérico sin stack trace.

## Una decisión que tomó el equipo (y no la IA)

El equipo decidió que un pedido corresponde a una sola cooperativa, que el cliente debe autenticarse y cuáles son los estados y transiciones permitidas. La IA presentó opciones; estas reglas se incorporaron al diseño solo después de la aprobación del equipo.

## Qué skill usaría más y por qué

Usaría **`nuevo-endpoint`** al convertir el contrato en código en la clase en vivo 2. Ayuda a comenzar por `docs/api-pedidos.md`, respetar las capas de Express y pedir aclaración si la implementación real no coincide con los supuestos aprobados.
