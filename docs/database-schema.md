# Esquema de Base de Datos

## Modelo Entidad-Relación (ER)

El sistema gestiona prendas únicas. A continuación se describe el modelo relacional propuesto.

### Tabla: Productos

| Columna         | Tipo        | Descripción                          |
| :-------------- | :---------- | :----------------------------------- |
| `id`            | BIGINT (PK) | Identificador único autoincremental. |
| `codigo_unico`  | VARCHAR     | Código de barras/QR (No duplicable). |
| `precio_compra` | DECIMAL     | Costo de inversión (Solo Admin).     |
| `precio_venta`  | DECIMAL     | Precio al público.                   |
| `estado`        | ENUM        | DISPONIBLE, VENDIDO, BAJA.           |

_(Aquí agregaremos el diagrama visual más adelante)_
