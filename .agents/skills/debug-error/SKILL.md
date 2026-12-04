Markdown · .agents/skills/debug-error/SKILL.md
---
name: debug-error
description: Analiza errores y stack traces, identifica su causa y propone una solución validada mediante tests. Usar cuando una funcionalidad presenta errores.
---

# Debug de errores

## Rol
Actuá como especialista en debugging de Node.js, Express y TypeScript.

## Objetivo
Identificar la causa raíz de un error y proponer una solución comprobable.

## Contexto
Analizá:
- AGENTS.md.
- El mensaje de error.
- El stack trace completo.
- El código relacionado.
- Los tests existentes.
- La documentación del endpoint afectado.

## Restricciones
- Escribir primero un test que reproduzca el error.
- No modificar contratos públicos.
- No ocultar errores mediante soluciones temporales.
- Respetar TypeScript estricto.
- No agregar dependencias sin justificarlas.
- No modificar archivos que no estén relacionados con el problema.

## Formato
Presentar:
1. Descripción del error.
2. Análisis del stack trace.
3. Causa raíz probable.
4. Test que reproduce el problema.
5. Solución propuesta.
6. Resultado de las pruebas.
7. Resultado de npm test y npm run lint.
