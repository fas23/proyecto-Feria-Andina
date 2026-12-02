## Instrucciones para GitHub Copilot Feria Andina
## 1. Stack tecnológico

El proyecto utiliza la siguiente arquitectura:

Frontend (/web): React + TypeScript + Redux Toolkit.
Backend (/api): Node.js + Express + PostgreSQL.

Respetar las tecnologías y herramientas existentes. No introducir cambios de arquitectura sin autorización.

## 2. Comandos del proyecto

Utilizar los siguientes comandos para trabajar con el proyecto:

Instalar dependencias: npm install
Ejecutar tests: npm test
Revisar estilo y convenciones: npm run lint

Antes de dar por terminada una tarea, ejecutar los tests y las verificaciones de estilo cuando sea posible.

## 3. Convenciones de código
TypeScript
Utilizar TypeScript en modo estricto.
No utilizar any. Preferir tipos explícitos, interfaces y tipos genéricos adecuados.
Mantener el tipado consistente entre frontend y backend.
Evitar duplicaciones y priorizar soluciones simples y mantenibles.
Lenguaje del dominio

Utilizar nombres en español para las entidades, variables y conceptos propios del negocio.

Ejemplos:

producto
pedido
cooperativa

Mantener la terminología del dominio consistente en todo el código.

Commits

Seguir la convención Conventional Commits:

feat: nuevas funcionalidades.
fix: correcciones de errores.
docs: cambios en documentación.
test: incorporación o modificación de pruebas.
## 4. Restricciones importantes
No agregar dependencias nuevas sin informar previamente y solicitar autorización.
No leer, modificar, sobrescribir ni eliminar archivos .env.
No cambiar la estructura de carpetas existente.
No realizar modificaciones fuera del alcance de la tarea solicitada.
No eliminar funcionalidades existentes sin autorización.

## 5. Criterios de trabajo para Copilot

Al implementar cambios:

Revisar el código existente antes de proponer modificaciones.
Respetar la arquitectura y las convenciones establecidas.
Priorizar cambios pequeños, claros y compatibles con el código existente.
Evitar introducir dependencias o tecnologías adicionales.
Mantener la separación de responsabilidades entre frontend y backend.
Considerar los tests existentes y agregar pruebas cuando corresponda.
Informar cualquier limitación, incompatibilidad o decisión que requiera autorización.

Prioridad general: preservar la arquitectura existente de Feria Andina, mantener la consistencia del dominio y producir código tipado, mantenible y verificable.