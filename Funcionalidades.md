# Funcionalidades interesantes

## 1. Buscar por nombre o categoría

Esta función permite al usuario buscar un instrumento por nombre o por categoría, además de mostrar todos los instrumentos disponibles en una tarjeta con nombre, categoría, precio y un botón para ver más detalles, incluidos los comentarios

**Implementación:**

- `app/Http/Controllers/InstrumentController.php`: línea 14
- `resources/views/instrument/index.blade.php`: Todo el archivo

## 2. Top 3 instrumentos más vendidos

Esta función calcula, a partir de las órdenes registradas, cuáles son los 3 instrumentos con mayor cantidad de ventas, sumando las cantidades de la tabla `instrument_items` agrupadas por instrumento

**Implementación:**

- `app/Http/Controllers/InstrumentController.php`: línea 44
- `resources/views/instrument/top_selling.blade.php`: Todo el archivo

## 3. Top 4 instrumentos más comentados

Esta función calcula cuáles son los 4 instrumentos con mayor número de reseñas registradas

**Implementación:**

- `app/Http/Controllers/InstrumentController.php`: línea 57
- `resources/views/instrument/most_reviewed.blade.php`: Todo el archivo

## 4. Generación de factura en PDF

Esta función permite al usuario descargar, desde la vista de un pedido ya realizado, una factura en formato PDF con los datos del comprador (nombre, dirección, teléfono), la fecha del pedido, el listado de instrumentos comprados con cantidad y subtotal, y el total

**Implementación:**

- `app/Http/Controllers/OrderController.php`: método `downloadPdf()`, línea 25.
- `resources/views/order/invoice.blade.php`: Todo el archivo

Todas las funcionalidades tienen sus respectivas rutas en el archivo web.php
