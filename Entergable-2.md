# Resumen de Implementaciones Técnicas - Proyecto 440hz (Entregable #2)

Este documento detalla las características avanzadas y arquitectónicas implementadas en el sistema **440hz** para cumplir con los requerimientos del segundo entregable.

## Internacionalización y Soporte Multidioma (LANG)

Para dar cumplimiento estricto a la directriz de que el sistema se implementara en **dos idiomas**, se estructuró un esquema de localización profesional aprovechando las carpetas de recursos del framework:

* **Estructura de Idiomas:** Se habilitaron y configuraron los directorios de traducciones (`lang/es` para el idioma español y `lang/en` para el idioma inglés), centralizando todos los diccionarios de texto de la plataforma.
* **Uso exclusivo de LANG:** Toda la interfaz de usuario y los mensajes del sistema implementan las funciones nativas de traducción de Laravel (ej. `__('messages.*')`), permitiendo una experiencia completamente bilingüe y facilitando la conmutación dinámica del idioma activo según las preferencias de la sesión.

## Servicios Web y Alianzas entre Equipos

### 1. Endpoints JSON Propios
El sistema expone una serie de servicios web RESTful en formato JSON para compartir información clave de la aplicación con otros equipos de desarrollo, configurados mediante las siguientes rutas:

* **Listado general de instrumentos:** 
  * Ruta: `GET /instruments` (`api.instrument.index`)
  * Controlador: `InstrumentApiController@index`
  * Descripción: Permite consultar todos los instrumentos disponibles en stock junto con los enlaces directos a sus vistas de detalle.

* **Instrumentos más vendidos:** 
  * Ruta: `GET /instruments/top-selling` (`api.instrument.topSelling`)
  * Controlador: `InstrumentApiController@topSelling`
  * Descripción: Devuelve una estadística ordenada de los ítems con mayor rotación en las órdenes de compra.

* **Top de usuarios con más órdenes:** 
  * Ruta: `GET /users/most-orders` (`api.user.mostOrders`)
  * Controlador: `UserApiController@mostOrders`
  * Descripción: Proporciona analítica sobre los clientes más activos de la plataforma.

### 2. Consumo de API Externa (Equipo Aliado)
Se estableció una alianza estratégica de integración con el equipo **8 (Lumeskin)**:
* **Clase de Servicio (`App\Services\PartnerProductService.php`):** Componente encargado de encapsular la lógica de conexión, peticiones HTTP y procesamiento de la información para consumir el catálogo de productos expuesto por el equipo aliado.
* **Visualización:** Se habilitó una ruta dedicada y su respectiva vista en la dirección `/partner-products` (`http://440hz.duckdns.org/partner-products`), donde los usuarios pueden explorar la mercancía aliada directamente desde la interfaz de la tienda.

## Integración con Servicios de Terceros (Third-Party API)
Para enriquecer la experiencia de usuario y garantizar la calidad de los contenidos multimedia:
* **Clase de Servicio (`App\Services\YoutubeVideoService.php`):** Componente dedicado a gestionar la comunicación con la **YouTube V3 API**.
* **Validación dinámica:** Cada vez que se procesa un video de instrumento, esta clase verifica en tiempo real si el identificador es válido y permite reproducción externa (*embeddable*), evitando errores visuales en la interfaz.

## Inversión de Dependencias (DI)
Se implementó un patrón de diseño sólido basado en el principio de Inversión de Dependencias para desacoplar la lógica de generación de reportes de órdenes:
* **Interfaz (`OrderReport`):** Ubicada en `App\Interfaces\OrderReport.php`, define el contrato estándar que debe cumplir cualquier generador de reportes de transacciones.
* **Clases Concretas:**
  * `App\Utils\PdfOrderReport.php`: Implementa la lógica para compilar y exportar el reporte formal de las órdenes en formato PDF.
  * `App\Utils\ExcelOrderReport.php`: Implementa la lógica para estructurar y exportar los datos de las órdenes en formato XML/Excel.
* **Beneficio arquitectónico:** Permite inyectar dinámicamente la clase deseada en los controladores mediante el contenedor de servicios de Laravel, facilitando el mantenimiento, la extensibilidad y las pruebas unitarias.

## Diagrama de clases

<img width="100%" alt="Diagrama de clases" src="https://github.com/user-attachments/assets/b89a3801-0bc5-439e-ad7f-23e6732eee70" />

## Diagrama de arquitectura

<img width="100%" alt="Diagrama MVC (1)" src="https://github.com/user-attachments/assets/a09427c9-60d8-4fee-9a63-6ecd6fb085bb" />

