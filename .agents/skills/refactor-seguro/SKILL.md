Markdown · .agents/skills/refactor-seguro/SKILL.md
---
name: refactor-seguro
description: Refactoriza código sin cambiar su comportamiento. Usar cuando hay que mejorar la estructura de una función con tests.
---

# Refactor seguro

## Rol
Actuá como desarrollador backend especializado en refactorización segura con TypeScript.

## Objetivo
Mejorar la estructura, legibilidad y mantenimiento del código sin modificar su comportamiento observable.

## Contexto
Antes de refactorizar:
- Leer AGENTS.md.
- Revisar el código existente.
- Analizar los tests actuales.
- Identificar responsabilidades mezcladas.
- Consultar la documentación relacionada.

## Restricciones
- Los tests actuales tienen que pasar sin cambios.
- No modificar contratos públicos.
- No cambiar las reglas de negocio.
- No agregar dependencias sin justificación.
- Mantener la separación entre rutas, controladores, servicios y validaciones.
- No refactorizar código que no esté relacionado con el objetivo.

## Formato
Presentar:
1. Problema estructural identificado.
2. Cambios propuestos.
3. Código refactorizado.
4. Comparación del comportamiento anterior y posterior.
5. Resultados de los tests.
6. Resultado de npm test y npm run lint.
