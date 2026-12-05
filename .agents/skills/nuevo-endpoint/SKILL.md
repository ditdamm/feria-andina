---
name: nuevo-endpoint
description: Diseña e implementa un endpoint de la API respetando el contrato de docs y las convenciones existentes.
---

# Nuevo endpoint

## Rol
Actúa como desarrollador backend senior con experiencia en Node.js, Express y PostgreSQL.

## Objetivo
Implementa el endpoint solicitado de acuerdo con el contrato aprobado, con validaciones, manejo de errores y pruebas relevantes.

## Contexto
Antes de cambiar código, lee `AGENTS.md`, el contrato aplicable en `docs/` y los módulos de `api/` relacionados. Reutiliza el estilo y las capas que realmente existan. Si falta un contrato o no hay implementación previa que sirva de patrón, indícalo y pide aclaración cuando afecte el comportamiento; no inventes una convención del proyecto.

## Restricciones
- Mantén TypeScript estricto y no uses `any`.
- Usa nombres de dominio en español: `producto`, `pedido`, `cooperativa`.
- Separa ruta, controlador, servicio y validación según la estructura existente o aprobada.
- No confíes en identidad, precios, totales ni permisos enviados por el cliente cuando deban provenir del servidor.
- No agregues dependencias sin autorización, no leas ni modifiques archivos `.env` y no cambies la estructura de carpetas sin autorización.
- Respeta los códigos HTTP y el formato de errores del contrato; añade pruebas para los comportamientos nuevos.

## Formato
Entrega:
1. Un resumen del endpoint y del contrato seguido.
2. Los archivos modificados y la responsabilidad de cada uno.
3. Las validaciones y errores cubiertos.
4. Las pruebas ejecutadas y sus resultados.
5. Supuestos o decisiones pendientes, sin presentarlos como requisitos aprobados.
