# Bitácora M2 · Diseño de la API de pedidos

## Herramienta usada
GitHub Copilot (asistente de IA).

## Cadena de prompts

Se reproducen completos los cuatro prompts técnicos y se resume el resultado/aprobación de cada etapa.

### Paso 1 · Modelo de datos

#### Prompt completo

```text
ROL: Actuá como arquitecto de software especializado en diseño de modelos de datos.

Leé AGENTS.md.

OBJETIVO: Diseñar el modelo de datos para api de pedidos de Feria Andina debe contemplar cooperativas, productos, pedidos y sus relaciones.

CONTEXTO: El proyecto utiliza:
- Node.js.
- Express.
- TypeScript estricto.
- Vitest y Supertest.

El archivo docs/api-pedidos.md está vacío porque este modelo de datos será la primera definición funcional que se elaborará y aprobará.

Una vez aprobado, el modelo deberá documentarse en docs/api-pedidos.md para convertirse en la referencia funcional de las siguientes etapas del desarrollo.

RESTRICCIONES:
- Utilizar nombres del dominio en español.
- Evitar atributos, entidades y funcionalidades innecesarias.
- Mantener un modelo relacional sencillo y consistente.
- No escribir código ni modificar archivos sin aprobación previa.
- No avanzar automáticamente a la siguiente etapa.

FORMATO DE SALIDA:
Entidades: descripción y atributos esenciales.
Relaciones: cardinalidades y claves foráneas.
Decisiones pendientes: únicamente aquellas que requieran mi aprobación.

Una vez aprobado el modelo, genera el contenido de docs/api-pedidos.md con la definición funcional acordada.
```

#### Resultado y aprobación

Se aprobó un modelo relacional con Cooperativa, Producto, Pedido y DetallePedido. Cada pedido pertenece a una cooperativa; sus productos deben pertenecer a esa misma cooperativa. Se aprobaron los estados `pendiente`, `confirmado` y `cancelado`; no se guarda precio histórico por detalle. El modelo quedó documentado en `docs/api-pedidos.md`.

### Paso 2 · Contrato de endpoints

#### Prompt completo

```text
ROL: Actuá como diseñador de APIs REST.

Utilizá el modelo de datos aprobado en el paso anterior. #docs/api-pedidos.md

OBJETIVO: Diseñá el contrato de los siguientes endpoints:
- Crear un pedido.
- Consultar un pedido por ID.
- Cambiar el estado de un pedido.

Para cada endpoint especificá:
- Método HTTP.
- Ruta.
- Parámetros.
- Body de entrada.
- Respuesta exitosa.
- Posibles errores.
- Código HTTP correspondiente.

CONTEXTO: Utilizá el modelo de datos aprobado en el paso anterior. #docs/api-pedidos.md

RESTRICCIONES:
- Respetá AGENTS.md.
- No escribas código.
- No inventes reglas de negocio que no estén aprobadas.
- Si falta alguna definición, señalala como pendiente.

FORMATO DE SALIDA: Presentá el contrato para revisión del equipo. Una vez aprobado genera el contenido docs/api-pedidos.md.
```

#### Resultado y aprobación

Se aprobó un borrador para crear, consultar y cambiar el estado de pedidos. En la etapa de validaciones se fijó el prefijo `/api`. Permanecen pendientes el formato de IDs, el estado inicial, las transiciones y el formato/mapeo definitivo de errores. El contrato quedó en `docs/api-pedidos.md`.

### Paso 3 · Estructura backend

#### Prompt completo

```text
ROL: Actuá como arquitecto backend especializado en Express y TypeScript.

CONTEXTO: Utilizá:
- AGENTS.md.
- El modelo de datos aprobado.
- El contrato de endpoints aprobado.

OBJETIVO: Diseñá la estructura de carpetas y archivos para implementar la API de pedidos.

Separá:
- Rutas.
- Controladores.
- Servicios.
- Validaciones.
- Tipos.

RESTRICCIONES: No implementes código todavía. No agregues dependencias nuevas.

FORMATO DE SALIDA: Presentá la estructura para revisión.

UNA VEZ APROBADO REGISTRA docs/api-pedidos.md
```

#### Resultado y aprobación

Se aprobó una estructura conceptual para rutas, controladores, servicios, repositorio, validaciones, tipos, aplicación, servidor y pruebas. No se crearon carpetas ni código. `AGENTS.md` prohíbe cambiar la estructura de carpetas; resolver esa restricción queda pendiente para la implementación futura.

### Paso 4 · Validaciones

#### Prompt completo

```text
ROL: Actuá como especialista en validaciones y diseño de APIs REST.

CONTEXTO: Utilizá los resultados aprobados de los pasos anteriores #docs/api-pedidos.md

OBJETIVO: Definí las validaciones necesarias para:
1. POST /api/pedidos
2. GET /api/pedidos/:id
3. PATCH /api/pedidos/:id/estado

Considerá:
- Identificadores válidos.
- Existencia de productos.
- Cantidades mayores que cero.
- Disponibilidad de stock.
- Estados permitidos.
- Existencia del pedido.
- Integridad de los datos.
- Errores inesperados.

Para cada validación indicá:
- Qué se comprueba.
- Dónde se comprueba.
- Qué sucede si falla.
- Qué código HTTP corresponde.

RESTRICCIONES: No escribas código todavía. Señalá cualquier decisión de negocio pendiente.

FORMATO DE SALIDA: Presentá el resultado para revisión. Una vez aprobado registra en docs/api-pedidos.md.
```

#### Resultado y aprobación

Se aprobaron las validaciones por endpoint y sus capas, con códigos HTTP candidatos. No se puede validar disponibilidad de stock porque el modelo no incluye stock ni define una fuente de inventario. También siguen pendientes el formato de IDs, las transiciones de estado, el tratamiento de listas vacías o productos repetidos, la atomicidad y el manejo/cuerpo definitivo de errores. La definición quedó en `docs/api-pedidos.md`.

## Una decisión que tomó el equipo (y no la IA)

El equipo aprobó que cada pedido pertenezca a una sola cooperativa, que no se guarde el precio histórico por detalle y que los estados admitidos sean `pendiente`, `confirmado` y `cancelado`. La disponibilidad de stock quedó pendiente porque el modelo aprobado no contiene datos de inventario.

## Qué skill usaría más y por qué

No se utilizó una skill específica para estas etapas de diseño y documentación; se trabajó a partir de `AGENTS.md` y de las decisiones aprobadas en `docs/api-pedidos.md`.