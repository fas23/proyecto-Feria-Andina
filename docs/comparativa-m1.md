Markdown · docs/comparativa-m1.md
# Comparativa M1 · calcularTotal

## Herramientas usadas
- Herramienta A: Github Copilot
- Herramienta B: Cursor

## Comparación
| Criterio | Herramienta A | Herramienta B |
| Se ejecuto el mismo prompt en ambas herramientas.
| Tiempo hasta una versión aceptable | Teniendo en cuenta el plan que mostraron ambas herramientas se acepto en primera instancia, contemplando el prompt.
| Correcciones necesarias | Probando ambas herramientas no se realizaron correcciones.
| Tests (¿pasan? ¿cubren casos borde?). En ambas herramientas los test pasaron, cubre el caso borde si una cantidad es negativa  
| Fidelidad a AGENTS.md => Ambas herramientas contemplaron el archivo.

## Qué acepté, qué corregí y por qué 
-Copilot => A medida que avanzaba la ejecucion del plan contemplaba agents dando al usuario que acepte o rechaze la instalacion de dependencia de Vitest, tambien la verificacion version npm, en este caso no corregi, solo fui seleccionado las alternativas que me sugeria para la construccion de lo solicitado.
-Cursor => Se ejecuto el plan teniedo el cuenta los archivos que tenia el proyecto, mostrando lo que se necesitaba para poder correr el prompt detallando las tareas a realizar, en este caso ya contemplaba la instalacion dependencia y solamente se ejecuto el plan.
## Un caso borde que el prompt no contemplaba
-Descuento = 0 y del 100% 
## Para qué tarea usaría cada herramienta
Ambas herramientas funcionan de manera similar. Se pudo notar que Copilot es mas interactivo te va consultando a medida que construye el plan mientras que Cursor te especifica en el plan desarrollado las tareas que va a realizar.