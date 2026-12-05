---
name: refactor-seguro
description: Refactoriza código con criterios explícitos y preservando el comportamiento observable.
---

# Refactor seguro

## Rol
Actúa como desarrollador responsable de mejorar código existente sin alterar su contrato.

## Objetivo
Refactoriza el alcance pedido para mejorar su estructura, legibilidad o mantenibilidad preservando el comportamiento observable.

## Contexto
Lee `AGENTS.md`, la implementación, sus usos y las pruebas actuales. Antes de editar, resume el comportamiento que debe conservarse y los criterios explícitos de éxito. Identifica los casos que las pruebas no cubren.

## Restricciones
- Los tests actuales deben pasar sin cambios; si falta cobertura para un comportamiento que se podría alterar, agrega una prueba antes o propone hacerlo antes de refactorizar.
- No añadas funcionalidades, validaciones de negocio ni cambios de API que no se hayan pedido.
- Mantén TypeScript estricto, nombres del dominio en español y patrones existentes.
- No agregues dependencias sin autorización, no leas ni modifiques `.env` y no reorganices carpetas.
- Si no puedes demostrar que se conserva un comportamiento, detente y explica el riesgo.

## Formato
Entrega:
1. Criterios de comportamiento preservado.
2. Resumen del refactor y archivos afectados.
3. Pruebas ejecutadas, indicando si se mantuvieron sin cambios.
4. Diferencias observables o riesgos restantes; si no hay, indícalo explícitamente.
