# Modelo de datos funcional: pedidos

## Alcance

Este modelo define las entidades y relaciones básicas de cooperativas, productos y pedidos. Un pedido pertenece a una única cooperativa y se compone de productos de esa misma cooperativa.

## Entidades

### Cooperativa

Representa una cooperativa que ofrece productos.

| Atributo | Descripción |
| --- | --- |
| `id` | Identificador único de la cooperativa (clave primaria). |
| `nombre` | Nombre de la cooperativa. |

### Producto

Representa un producto ofrecido por una cooperativa. `precio` es el precio vigente; no se conserva una copia histórica del precio por pedido.

| Atributo | Descripción |
| --- | --- |
| `id` | Identificador único del producto (clave primaria). |
| `cooperativa_id` | Cooperativa a la que pertenece (clave foránea). |
| `nombre` | Nombre del producto. |
| `precio` | Precio vigente del producto. |

### Pedido

Representa un pedido realizado a una cooperativa.

| Atributo | Descripción |
| --- | --- |
| `id` | Identificador único del pedido (clave primaria). |
| `cooperativa_id` | Cooperativa a la que se realiza el pedido (clave foránea). |
| `fecha_creacion` | Fecha y hora de creación del pedido. |
| `estado` | Estado del pedido: `pendiente`, `confirmado` o `cancelado`. |

### DetallePedido

Representa un producto y su cantidad dentro de un pedido. La clave primaria compuesta (`pedido_id`, `producto_id`) permite una sola línea por producto en cada pedido.

| Atributo | Descripción |
| --- | --- |
| `pedido_id` | Pedido al que pertenece la línea (clave foránea y parte de la clave primaria). |
| `producto_id` | Producto incluido (clave foránea y parte de la clave primaria). |
| `cantidad` | Cantidad solicitada; debe ser mayor que cero. |

El detalle no almacena el precio aplicado al momento del pedido. Por lo tanto, el modelo no permite reconstruir un precio histórico si cambia el precio vigente del producto.

## Relaciones

- **Cooperativa 1:N Producto:** cada producto pertenece a una cooperativa. `Producto.cooperativa_id` referencia `Cooperativa.id`.
- **Cooperativa 1:N Pedido:** cada pedido pertenece a una cooperativa. `Pedido.cooperativa_id` referencia `Cooperativa.id`.
- **Pedido 1:N DetallePedido:** cada línea pertenece a un pedido. `DetallePedido.pedido_id` referencia `Pedido.id`.
- **Producto 1:N DetallePedido:** cada línea identifica un producto. `DetallePedido.producto_id` referencia `Producto.id`.
- **Pedido N:M Producto:** esta relación se resuelve mediante `DetallePedido`, que registra la cantidad de cada producto.

Todos los productos incluidos en un pedido deben pertenecer a la misma cooperativa indicada por `Pedido.cooperativa_id`.

## Contrato API REST de pedidos

Este contrato fue aprobado como borrador para revisión. El prefijo `/api` queda fijado para los endpoints; la versión de API continúa sin definirse. Las respuestas y códigos de error se proponen como contrato inicial; las decisiones pendientes se detallan al final.

### Crear un pedido

- **Método:** `POST`
- **Ruta:** `/api/pedidos`
- **Parámetros:** ninguno en ruta o query.
- **Body de entrada:**

```json
{
  "cooperativa_id": "<id>",
  "productos": [
    { "producto_id": "<id>", "cantidad": 1 }
  ]
}
```

- **Respuesta exitosa propuesta — `201 Created`:**

```json
{
  "id": "<id>",
  "cooperativa_id": "<id>",
  "fecha_creacion": "<fecha-hora>",
  "estado": "<estado asignado>",
  "productos": [
    { "producto_id": "<id>", "cantidad": 1 }
  ]
}
```

El estado inicial y su asignación no están definidos; por eso la respuesta muestra un marcador en lugar de fijar un valor.

- **Posibles errores (códigos candidatos):**
  - `400 Bad Request`: body inválido o cantidad no positiva.
  - `404 Not Found`: cooperativa o producto referenciado inexistente.
  - `409 Conflict`: producto repetido en la lista de entrada.
  - `422 Unprocessable Content`: producto perteneciente a otra cooperativa distinta de la del pedido.
  - `400` o `422` (por definir): lista de productos vacía, si se rechaza conforme a la relación Pedido-DetallePedido.

### Consultar un pedido por ID

- **Método:** `GET`
- **Ruta:** `/api/pedidos/:id`
- **Parámetros:** `id` en la ruta. Su formato está pendiente. No requiere body.
- **Respuesta exitosa propuesta — `200 OK`:**

```json
{
  "id": "<id>",
  "cooperativa_id": "<id>",
  "fecha_creacion": "<fecha-hora>",
  "estado": "pendiente",
  "productos": [
    { "producto_id": "<id>", "cantidad": 1 }
  ]
}
```

El valor de `estado` en este ejemplo es ilustrativo; los valores admitidos son `pendiente`, `confirmado` y `cancelado`.

- **Posibles errores (códigos candidatos):**
  - `400 Bad Request`: formato de ID inválido.
  - `404 Not Found`: pedido inexistente.

### Cambiar el estado de un pedido

- **Método:** `PATCH`
- **Ruta:** `/api/pedidos/:id/estado`
- **Parámetros:** `id` en la ruta. Su formato está pendiente.
- **Body de entrada:**

```json
{ "estado": "confirmado" }
```

El valor debe ser uno de los estados aprobados: `pendiente`, `confirmado` o `cancelado`.

- **Respuesta exitosa propuesta — `200 OK`:**

```json
{ "id": "<id>", "estado": "confirmado" }
```

- **Posibles errores (códigos candidatos):**
  - `400 Bad Request`: body inválido o valor de estado no admitido.
  - `404 Not Found`: pedido inexistente.
  - `409 Conflict`: transición no permitida, si se definen restricciones de transición.

### Decisiones pendientes

- Versionado de las rutas.
- Formato de los IDs.
- Estado inicial del pedido y si el cliente puede especificar el estado al crearlo.
- Transiciones permitidas entre estados.
- Política ante una lista de productos vacía o productos repetidos en la solicitud.
- Forma común del body de error y asignación definitiva de códigos HTTP a validaciones y referencias inexistentes.
- Confirmar las formas JSON propuestas, incluido el nombre `productos` para la lista de detalles.

## Estructura propuesta para la API

La siguiente estructura conceptual fue aprobada para organizar una implementación futura. No se crearon carpetas ni archivos de código como parte de esta definición.

```text
api/
  src/
    app.ts
    servidor.ts
    rutas/
      pedidos.rutas.ts
    controladores/
      pedidos.controlador.ts
    servicios/
      pedidos.servicio.ts
    repositorios/
      pedidos.repositorio.ts
    validaciones/
      pedidos.validacion.ts
    tipos/
      pedidos.tipo.ts
  tests/
    pedidos.rutas.test.ts
    pedidos.servicio.test.ts
```

### Responsabilidades

- `src/app.ts`: configura Express y monta las rutas.
- `src/servidor.ts`: inicia el servidor HTTP.
- `src/rutas/pedidos.rutas.ts`: registra `POST /api/pedidos`, `GET /api/pedidos/:id` y `PATCH /api/pedidos/:id/estado`.
- `src/controladores/pedidos.controlador.ts`: recibe las solicitudes HTTP, delega en los servicios y construye las respuestas.
- `src/servicios/pedidos.servicio.ts`: coordina los casos de uso y aplica las reglas de negocio aprobadas.
- `src/repositorios/pedidos.repositorio.ts`: encapsula las consultas y la persistencia PostgreSQL.
- `src/validaciones/pedidos.validacion.ts`: valida parámetros y cuerpos de solicitud según el contrato, sin resolver las decisiones pendientes.
- `src/tipos/pedidos.tipo.ts`: reúne los tipos de dominio, entrada y salida. El formato de los identificadores continúa pendiente.
- `tests/pedidos.rutas.test.ts`: pruebas HTTP del contrato con Vitest y Supertest.
- `tests/pedidos.servicio.test.ts`: pruebas de los casos de uso con Vitest.

### Restricciones y pendientes de estructura

- La carpeta `api/` está vacía y no cuenta con configuración backend o de base de datos existente para reutilizar.
- `AGENTS.md` indica no cambiar la estructura de carpetas. Por eso esta estructura es solo una definición documental; crear estos directorios en una etapa futura requiere resolver esa restricción.
- No se definen aquí manifiestos, configuración PostgreSQL ni dependencias. Esta propuesta no autoriza agregarlos.

## Validaciones de los endpoints

Las capas indicadas corresponden a la estructura conceptual aprobada: validación de requests en `src/validaciones/pedidos.validacion.ts`, reglas de negocio en `src/servicios/pedidos.servicio.ts` y consultas/integridad persistente en `src/repositorios/pedidos.repositorio.ts`. Los códigos señalados como candidatos todavía requieren definición del contrato de errores.

### `POST /api/pedidos`

| Comprobación | Dónde | Si falla | HTTP |
| --- | --- | --- | --- |
| Sintaxis JSON del body | Parser de Express configurado desde `app.ts` | Rechazar el body mal formado | `400 Bad Request` (candidato) |
| Campos requeridos y forma de `cooperativa_id` y `productos` | Validaciones de request | Rechazar sin persistir | `400 Bad Request` (candidato) |
| Sintaxis de `cooperativa_id` y `producto_id` | Validación de request, una vez acordado el formato de ID | Rechazar un identificador mal formado | `400 Bad Request` (candidato; formato pendiente) |
| `cantidad` numérica y mayor que cero | Validación de request | Rechazar sin persistir | `400 Bad Request` (candidato) |
| Existencia de cooperativa y productos referenciados | Servicio mediante consultas al repositorio | Rechazar referencias inexistentes | `404 Not Found` (candidato) |
| Cada producto pertenece a la cooperativa del pedido | Servicio, con datos del repositorio; las FKs verifican referencias, mientras esta regla de coincidencia se valida en la aplicación | Rechazar el pedido inconsistente | `422 Unprocessable Content` (candidato) |
| Productos repetidos o lista vacía | Validación/servicio | No se define aún si se rechazan o cómo se responden | Repetido: `409` candidato; lista vacía: `400` o `422` por definir |
| Disponibilidad del stock | No se puede comprobar con el modelo actual: `Producto` no contiene stock y no se define una fuente de inventario | No se puede garantizar disponibilidad ni decidir si se crea el pedido o se descuenta stock | Pendiente; no se asigna código HTTP |

### `GET /api/pedidos/:id`

| Comprobación | Dónde | Si falla | HTTP |
| --- | --- | --- | --- |
| Sintaxis del ID | Validación de parámetros, una vez acordado el formato | Rechazar el identificador mal formado | `400 Bad Request` (candidato; formato pendiente) |
| Existencia del pedido | Servicio mediante consulta al repositorio | Informar que el pedido no existe | `404 Not Found` (candidato) |
| Integridad de las relaciones persistidas | Claves foráneas en base de datos; inconsistencias inesperadas se tratan como fallo interno | No devolver datos inconsistentes; informar error genérico | `500 Internal Server Error` si es un fallo inesperado |

### `PATCH /api/pedidos/:id/estado`

| Comprobación | Dónde | Si falla | HTTP |
| --- | --- | --- | --- |
| Sintaxis del ID | Validación de parámetros, una vez acordado el formato | Rechazar el identificador mal formado | `400 Bad Request` (candidato; formato pendiente) |
| Body válido y `estado` dentro del enum aprobado (`pendiente`, `confirmado`, `cancelado`) | Validación de request | Rechazar un body inválido o un estado desconocido | `400 Bad Request` (candidato) |
| Existencia del pedido | Servicio mediante consulta al repositorio | Informar que el pedido no existe | `404 Not Found` (candidato) |
| Transición desde el estado actual | Servicio, una vez aprobadas las transiciones válidas | No se puede rechazar una transición usando reglas aún no definidas | Si se aprueban transiciones restringidas: `409 Conflict` (candidato) |

### Integridad y errores inesperados

- El repositorio/base de datos debe aplicar las claves primarias y foráneas del modelo. El servicio verifica que los productos pertenezcan a la cooperativa del pedido.
- Se recomienda que la creación del pedido y sus detalles sea atómica para evitar persistencia parcial. La atomicidad aún requiere aprobación; si se adopta, ante un fallo se revierte la operación. El código HTTP definitivo dependerá de si se trata de un conflicto conocido o de un error inesperado.
- Los fallos no previstos de infraestructura o ejecución se responden con `500 Internal Server Error`, sin exponer detalles internos. El cuerpo de error y el mecanismo de registro están pendientes.
- El manejo centralizado de errores puede registrarse desde `app.ts`; la estructura aprobada no incluye un archivo middleware dedicado, por lo que agregarlo requiere aprobación.

### Decisiones pendientes de validación

- Formato y tipo de los identificadores.
- Fuente de inventario, definición de disponibilidad y comportamiento ante stock insuficiente.
- Tratamiento de listas vacías y productos repetidos.
- Transiciones de estado permitidas.
- Aprobación de atomicidad para crear pedido y detalles.
- Cuerpo común de error, mapeo HTTP definitivo y estrategia de registro de errores inesperados.