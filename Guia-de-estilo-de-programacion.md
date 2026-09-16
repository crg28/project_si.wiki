# Manual de Estilo de Codificación y Reglas del Proyecto

Este documento define las reglas de codificación, convenciones de nomenclatura y patrones de arquitectura que deben seguirse obligatoriamente en el desarrollo del proyecto.

## 1. Nomenclatura y Convenciones (Naming Conventions)

Para mantener la consistencia en todo el código fuente, es obligatorio respetar las siguientes reglas de escritura. **Además, todas las variables y nombres de funciones deben estar estrictamente en inglés.**

*   **Clases y Modelos:** Se escriben en `PascalCase` (cada palabra inicia con mayúscula) y en singular.
    *   ✅ Correcto: `UserController`, `InstrumentController`, `Payment`
*   **Variables y Métodos:** Se escriben en `camelCase` (la primera palabra en minúscula).
    *   ✅ Correcto: `$viewData`, `$topSelling`, `mostReviewed()`
*   **Bases de Datos y Archivos de Idioma (Lang):** Los nombres de tablas, columnas de la base de datos y las llaves de los mensajes de traducción deben ir en `snake_case` (minúsculas separadas por guion bajo).
    *   ✅ Correcto: `user_id`, `order_id`, `messages.instrument_created`

## 2. Estructura, Llaves y Espaciado (Braces & Spacing)

El formato visual del código debe ser limpio y uniforme. Se deben respetar las siguientes reglas de espaciado y estructura:

*   **Clases y Métodos (Llaves):** La llave de apertura (`{`) debe ir en la **siguiente línea** después de la declaración.
*   **Espacio antes del Return:** **Siempre** debe existir una línea en blanco (un salto de línea) justo antes de la instrucción `return` al final de cualquier función o método. Esto separa visualmente la lógica del resultado que se devuelve.

```php
class UserController extends Controller
{
    public function detail(): View
    {
        $user = auth()->user();
        $payments = Payment::where('user_id', $user->getId())->get();
        
        $viewData = [];
        $viewData['user'] = $user;
        $viewData['payments'] = $payments;

        // ✅ Correcto: Siempre hay un espacio (línea en blanco) antes del return
        return view('user.detail', $viewData);
    }
}
```

## 3. Tipado Estricto (Type Hinting)

Aunque PHP y Laravel permiten que el código no esté fuertemente tipado, en este proyecto **es obligatorio declarar los tipos de datos**. 

Todas las funciones y métodos deben especificar explícitamente el tipo de datos de sus parámetros de entrada y su valor de retorno.

```php
// ✅ Correcto: Se especifica que retorna una instancia de 'View'
public function detail(): View 
{
    // ... lógica
    
    // ✅ Correcto: Siempre hay un espacio (línea en blanco) antes del return
    return view('user.detail', $viewData);
}

// ❌ Incorrecto: Falta el tipo de retorno
public function detail() 
{
    // ...
}
```

## 4. Paso de Datos del Controlador a la Vista (El patrón `$viewData`)

Para enviar información desde un controlador a una vista de Blade, estandarizamos el uso de un único arreglo llamado `$viewData`. 

Este arreglo funciona como un contenedor organizado. Cada **llave** (key) que definas dentro del arreglo en el controlador, se convertirá automáticamente en el **nombre de la variable** que usarás en la vista HTML.

**Ejemplo en el Controlador:**
```php
public function detail(): View
{
    $user = auth()->user();

    // 1. Inicializamos el arreglo
    $viewData = []; 
    
    // 2. Asignamos los datos
    $viewData['user'] = $user;

    // 3. Pasamos el arreglo a la vista respetando la línea en blanco previa
    return view('user.detail', $viewData);
}
```

**Uso en la Vista (Blade):**
Al llegar a `user/detail.blade.php`, Laravel desempaqueta el arreglo. Ahora puedes acceder a los datos usando directamente la variable `$user`:

```html
<!-- La llave 'user' de $viewData se convierte en la variable $user -->
<h1>Bienvenido, {{ $user->getName() }}</h1>
```

## 5. Enlace de Rutas y Nomenclatura de Alias

Para conectar una URL con un controlador, utilizamos el sistema de enrutamiento de Laravel. Es obligatorio usar alias (`->name()`) para todas las rutas y seguir una convención estricta para nombrarlos.

**Regla del Alias:** El alias de la ruta debe estar compuesto por el **nombre de la entidad/clase** asociada al controlador (en singular y minúscula), seguido de un punto y el **nombre exacto del método** que ejecuta.

```php
// ✅ Correcto: Entidad "instrument" . método "topSelling"
Route::get('/instruments/top-selling', [InstrumentController::class, 'topSelling'])->name('instrument.topSelling');

// ✅ Correcto: Entidad "instrument" . método "show"
Route::get('/instruments/{id}', [InstrumentController::class, 'show'])->name('instrument.show');

// ❌ Incorrecto: No respeta la convención entidad.metodo
Route::get('/instruments/{id}', [InstrumentController::class, 'show'])->name('mostrar_instrumento');
```
# Laravel Pint

Este proyecto utiliza **Laravel Pint** como herramienta de formateo automático de código.

## Cómo se usa

Antes de hacer un commit o un Pull Request, cada integrante debe ejecutar Pint desde la raíz del proyecto:

```bash
./vendor/bin/pint
```

Esto revisa todos los archivos PHP del proyecto y corrige automáticamente cualquier desviación del estilo definido por el preset.

Si se quiere formatear un único archivo o carpeta en lugar de todo el proyecto:

```bash
./vendor/bin/pint ruta/del/archivo
```

## Qué corrige automáticamente

- Indentación y espaciado consistente (4 espacios).
- Orden alfabético de las declaraciones `use`.
- Uso de comillas simples donde corresponde.
- Saltos de línea entre métodos y bloques lógicos.
- Eliminación de espacios en blanco innecesarios al final de línea.
- Llaves y paréntesis en la posición estándar de Pint.
