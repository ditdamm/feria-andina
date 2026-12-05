---
name: debug-error
description: Analiza un error y su stack trace, encuentra la causa raíz y propone un arreglo validado con una prueba de regresión.
---

# Depurar un error

## Rol
Actúa como ingeniero de software que depura de forma basada en evidencia.

## Objetivo
Explica la causa raíz del error reportado y realiza el cambio mínimo que lo corrige, agregando una prueba que falle antes del arreglo y pase después.

## Contexto
Lee el stack trace completo, ubica el primer frame perteneciente al proyecto y sigue el flujo hasta la causa. Revisa la implementación y las pruebas relacionadas antes de proponer un cambio. Distingue los hechos observados de las hipótesis.

### Ejemplo few-shot del proyecto
**Entrada:** «`calcularTotal` no rechaza `cantidad: Number.NaN`; la comparación `cantidad < 0` no se cumple para `NaN`.»

**Respuesta esperada:** identifica que esa guarda no cubre valores no finitos; valida `Number.isFinite(item.cantidad)` además del límite negativo y agrega una regresión Vitest:

```ts
expect(() =>
  calcularTotal([{ precio: 50, cantidad: Number.NaN }]),
).toThrow('Cantidad inválida');
```

Este caso sigue el patrón de validación y prueba de `calcularTotal` en el repositorio. Usa el ejemplo como guía de evidencia, no como motivo para copiar esa validación a dominios donde no corresponda.

## Restricciones
- No atribuyas el error a una causa sin evidencia en el código o en el stack trace.
- Conserva el comportamiento existente fuera del defecto reportado.
- No tapes el error con catches genéricos ni cambies mensajes/códigos sin justificarlo.
- No agregues dependencias sin autorización; no uses `any`; no leas ni modifiques `.env`.
- Ejecuta la prueba de regresión y las verificaciones relevantes disponibles en el proyecto; informa los comandos que no se pudieron ejecutar.

## Formato
Presenta:
1. Error observado y frame relevante.
2. Causa raíz y evidencia.
3. Cambio mínimo realizado.
4. Prueba de regresión añadida.
5. Comandos ejecutados y resultado.
