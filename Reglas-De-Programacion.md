# Reglas de Programación del Proyecto

## Modelos

En este proyecto, los modelos de Eloquent siguen un estándar de **Encapsulamiento Estricto (POO)** y una **Estructura Modular Obligatoria**.

### 1. Encapsulamiento y Acceso a Datos (Getters y Setters)

* **Prohibido el acceso mágico/dinámico:** No se debe acceder a los atributos ni a las relaciones directamente como propiedades mágicas (ej. `$review->user` o `$order->total`).
* **Uso obligatorio de Getters/Setters:** Todos los atributos de la base de datos y las relaciones deben consumirse y asignarse mediante sus respectivos métodos `get` y `set`.
* **Acceso interno por `$this->attributes`:** Los getters y setters de atributos deben interactuar directamente con la matriz `$this->attributes[...]`.

```php
// ✅ Correcto: Uso de getter explícito
$userId = $order->getUserId();

// ❌ Incorrecto: Acceso directo por propiedad mágica
$userId = $order->user_id;
```

### 2. Definición y Manejo de Relaciones

Para cada relación de Eloquent definida en el modelo, se deben implementar sus getters y setters correspondientes en su sección respectiva:

* **Relaciones uno a muchos / muchos a muchos (`HasMany`, `BelongsToMany`):**
  * El getter de la relación debe retornar una instancia de `Illuminate\Database\Eloquent\Collection`.
* **Relaciones uno a uno / pertenece a (`BelongsTo`, `HasOne`):**
  * El getter debe retornar la instancia del modelo relacionado (o `?Modelo` si admite nulos).

```php
// Método propio de Eloquent (sección ELOQUENT RELATIONS)
public function user(): BelongsTo
{
    return $this->belongsTo(User::class);
}

// Getter de la relación (sección RELATION GETTERS & SETTERS)
public function getUser(): User
{
    return $this->user;
}

// Setter de la relación
public function setUser(User $user): void
{
    $this->user = $user;
}
```
---

## Vistas

### 1. Extensión de Plantilla Base (`@extends` y `@section`)

Todas las vistas de la aplicación deben heredar del layout principal estandarizado utilizando `@extends('layouts.app')` y definir su contenido únicamente dentro del bloque `@section('content')`.

```html
@extends('layouts.app')

@section('content')
<div class="container">
    <!-- Contenido de la vista -->
</div>
@endsection
```

### 2. Consumo Estricto de Datos mediante Getters

En las vistas Blade **no se debe acceder a las propiedades directas ni a atributos mágicos** de los objetos/modelos (ej. `$instrument->name` o `$instrument->price`). Se deben invocar siempre los **métodos getter explícitos** definidos en el modelo correspondiente.

```html
<!-- ✅ Correcto: Invocación de getters explícitos del modelo -->
<h5 class="card-title">{{ $instrument->getName() }}</h5>
<p class="card-text">${{ number_format($instrument->getPrice(), 2) }}</p>

<!-- ❌ Incorrecto: Acceso directo a propiedades del objeto -->
<h5 class="card-title">{{ $instrument->name }}</h5>
<p class="card-text">${{ $instrument->price }}</p>
```

### 3. Iteración Segura con Control de Colecciones Vacías (`@forelse`)

Para iterar sobre colecciones enviadas desde los controladores, se debe utilizar la directiva **`@forelse`** en lugar de `@foreach`. Es obligatorio incluir la directiva **`@empty`** para renderizar un mensaje adecuado (usando el helper de localización) en caso de que la colección no contenga elementos.

```html
<!-- ✅ Correcto: Control del caso sin registros -->
@forelse ($instruments as $instrument)
    <div class="col-md-4 mb-4">
        <!-- Renderizado del elemento -->
    </div>
@empty
    <p>{{ __('messages.no_results') }}</p>
@endforelse
```

### 4. Generación Estándar de Enlaces y Recursos Estáticos

* **Rutas dinámicas:** La navegación e hipervínculos deben usar la función `route()`, pasando nombres de ruta definidos en `routes/web.php` y extrayendo los IDs con los getters correspondientes (ej. `$instrument->getId()`).
* **Archivos y Assets:** El acceso a imágenes almacenadas o recursos estáticos se debe realizar obligatoriamente envolviendo la ruta con el helper `asset()`.

```html
<!-- ✅ Correcto: Uso de asset() y route() con getters -->
<img src="{{ asset('storage/' . $instrument->getImagePath()) }}" alt="{{ $instrument->getName() }}">
<a href="{{ route('instrument.show', $instrument->getId()) }}">
    {{ __('messages.view_details') }}
</a>

<!-- ❌ Incorrecto: Rutas estáticas o concatenación manual sin helpers -->
<img src="/storage/{{ $instrument->imagePath }}">
<a href="/instruments/{{ $instrument->id }}">Ver</a>
```
---

## Controladores

### 1. Tipado Estricto en Parámetros y Retornos

Todos los métodos de los controladores deben declarar el tipo de dato de sus parámetros de entrada (`Request $request`, `int $id`, etc.) y su **tipo de retorno explícito** (`View`, `RedirectResponse`, `JsonResponse`).

```php
// ✅ Correcto: Tipado de parámetro e indicación explícita del tipo de retorno
public function show(int $id): View

// ❌ Incorrecto: Métodos sin especificar tipo de retorno o parámetros sin tipo
public function show($id)
```

### 2. Uso del Contenedor `$viewData` y Getters de Relaciones

* **Agrupación de datos:** Toda la información enviada desde el controlador hacia las vistas debe estructurarse obligatoriamente dentro de un único arreglo asociativo llamado `$viewData`. Queda prohibido el uso de `compact()` o pasar arreglos anónimos directamente en la función `view()`.
* **Uso obligatorio de Getters para Relaciones:** Al consultar o cargar relaciones desde el controlador, **no** se debe invocar la relación directamente (ej. `$instrument->reviews()`), sino utilizar el *getter* correspondiente (ej. `$instrument->getReviews()`).
* **Línea en blanco previa al `return`:** Debe dejarse siempre una línea en blanco inmediatamente antes de retornar la vista.

```php
// ✅ Correcto: Uso del contenedor $viewData, getter de relación y línea en blanco previa al return
public function show(int $id): View
{
    $instrument = Instrument::findOrFail($id);

    $viewData['instrument'] = $instrument;
    // Se utiliza el getter getReviews() definido en el modelo Instrument
    $viewData['reviews'] = $instrument->getReviews()->load('user');

    return view('instrument.show', $viewData);
}

// ❌ Incorrecto: Pasar variables directamente con compact(), invocación directa sin getter y sin espacio previo al return
public function show(int $id): View
{
    $instrument = Instrument::findOrFail($id);
    $reviews = $instrument->reviews()->with('user')->get(); // Error: sin getter de relación

    return view('instrument.show', compact('instrument', 'reviews')); // Error: no utiliza $viewData
}
```

### 3. Nombres de Variables Descriptivos (`camelCase`)

Se deben utilizar nombres de variables en formato `camelCase` que indiquen claramente su contenido o propósito dentro del dominio de la aplicación.

```php
// ✅ Correcto: Nombre descriptivo y autoexplicativo
$topSellingInstruments = Instrument::withSum('instrumentItems', 'quantity')->get();

// ❌ Incorrecto: Variables ambiguas o mal nombradas
$topSellings = Instrument::all();
```
---

## General

### 1. Convenciones de Nombres (Naming Conventions)

Es obligatorio seguir los siguientes formatos de capitalización según el elemento de código:

* **Variables:** Deben escribirse siempre en **`camelCase`**.
  * Ejemplos: `$topSellingInstruments`, `$viewData`, `$userId`.
* **Clases:** Deben escribirse siempre en **`PascalCase`**.
  * Ejemplos: `InstrumentController`, `InstrumentItem`, `User`.
* **Mensajes de localización / Claves de Lang:** Deben escribirse siempre en **`snake_case`**.
  * Ejemplos: `messages.most_reviewed`, `messages.view_details`, `messages.no_results`.

### 2. Tipado Estricto (Type Hinting)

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

### 3. Internacionalización Obligatoria (Sin Textos Quemados / Hardcoding)

Está **estrictamente prohibido incluir textos planos o quemados** directamente en los archivos HTML/Blade, Controladores o Modelos. 

Todos los títulos, etiquetas de botones, mensajes de confirmación o textos estáticos deben definirse en los archivos de localización dentro del directorio `lang/` (o `resources/lang/`) y consumirse mediante el helper de traducción `__('archivo.clave_snake_case')`.

```html
<!-- ✅ Correcto: Uso del helper de localización con claves en snake_case -->
<h1>{{ __('messages.most_reviewed') }}</h1>
<a href="#">{{ __('messages.view_details') }}</a>

<!-- ❌ Incorrecto: Texto quemado directamente en el HTML -->
<h1>Instrumentos Más Reseñados</h1>
<a href="#">Ver Detalles</a>
```