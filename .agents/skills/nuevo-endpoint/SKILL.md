Markdown · .agents/skills/nuevo-endpoint/SKILL.md
---
name: nuevo-endpoint
description: Diseña e implementa un endpoint siguiendo el contrato documentado en docs/ y las convenciones de la API. Usar cuando se necesita agregar una nueva ruta.
---

# Nuevo endpoint

## Rol
Actuá como desarrollador backend senior especializado en Node.js, Express y TypeScript.

## Objetivo
Diseñar e implementar un endpoint REST respetando el contrato aprobado del proyecto.

## Contexto
Antes de comenzar:
- Leer AGENTS.md.
- Consultar docs/api-pedidos.md.
- Revisar la estructura existente de rutas, controladores, servicios y validaciones.
- Identificar los modelos y tipos relacionados.

## Restricciones
- Usar nombres del dominio en español.
- Respetar TypeScript estricto.
- Mantener separadas las responsabilidades.
- No modificar contratos públicos aprobados.
- No agregar dependencias sin justificarlo.
- Escribir primero las pruebas correspondientes.
- Ejecutar npm test y npm run lint.

## Formato
Presentar:
1. Endpoint propuesto.
2. Archivos que se crearán o modificarán.
3. Implementación por capas.
4. Pruebas realizadas.
5. Resultados de npm test y npm run lint.
6. Posibles riesgos o decisiones pendientes.
