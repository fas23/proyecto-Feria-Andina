
# Feria Andina · instrucciones para agentes de IA
## Stack
- Front: React + TypeScript + Redux Toolkit (carpeta /web)
- Back: Node.js - Express - TypeScript estricto - Vitest y Supertest 
## Comandos
- Instalar dependencias: npm install
- Correr tests: npm test
- Revisar estilo: npm run lint
## Convenciones
- TypeScript estricto: no usar `any`.
- Nombres del dominio en español: producto, pedido, cooperativa.
- Commits con Conventional Commits (feat:, fix:, docs:, test:).
## No hacer
- No agregar dependencias nuevas sin avisar.
- No leer ni modificar archivos .env.
- No cambiar la estructura de carpetas.
 
# Módulo 2 
## Objetivo Construir una API REST de pedidos paso a paso, usando los documentos aprobados en `docs/` como fuente de contexto. 
## Stack 
- Node.js - Express - TypeScript estricto - Vitest y Supertest 
## Convenciones 
- Usar nombres del dominio en español. 
- Mantener rutas, controladores, servicios y validaciones separados. 
- Escribir primero un test cuando se investiga un error. - No cambiar contratos públicos para hacer pasar un test. 
- Registrar las decisiones y correcciones en `docs/cadena.md`. 
- Ejecutar `npm test` y `npm run lint` después de los cambios. 
## No hacer 
- No implementar toda la API en un solo paso. 
- No avanzar sin revisar el resultado del paso anterior. 
- No agregar dependencias nuevas sin explicarlo.