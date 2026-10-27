# Reglas de Programación del Proyecto

## Modelos

En este proyecto, los modelos de Eloquent siguen un estándar de **Encapsulamiento Estricto (POO)** y una **Estructura Modular Obligatoria**.

---

### 1. Encapsulamiento y Acceso a Datos (Getters y Setters)

* **Prohibido el acceso mágico/dinámico:** No se debe acceder a los atributos ni a las relaciones directamente como propiedades mágicas (ej. `$review->user` o `$order->total`).
* **Uso obligatorio de Getters/Setters:** Todos los atributos de la base de datos y las relaciones deben consumirse y asignarse mediante sus respectivos métodos `get` y `set`.
* **Acceso interno por `$this->attributes`:** Los getters y setters de atributos deben interactuar directamente con la matriz `$this->attributes[...]`.

```php
//Correcto: Uso de getter explícito
$userId = $order->getUserId();

//Incorrecto: Acceso directo por propiedad mágica
$userId = $order->user_id;
```

---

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

*(Pendiente por definir)*

---

## Controladores

*(Pendiente por definir)*

---

## General

### 3. Tipado Estricto (Type Hinting)

Aunque PHP y Laravel permiten que el código no esté fuertemente tipado, en este proyecto **es obligatorio declarar los tipos de datos**. 

Todas las funciones y métodos deben especificar explícitamente el tipo de datos de sus parámetros de entrada y su valor de retorno.

```php
//Correcto: Se especifica que retorna una instancia de 'View'
public function detail(): View 
{
    // ... lógica
}

//Incorrecto: Falta el tipo de retorno
public function detail() 
{
    // ...
}
```

### 4. Paso de Datos del Controlador a la Vista (El patrón `$viewData`)

Para enviar información desde un controlador a una vista de Blade, estandarizamos el uso de un único arreglo llamado `$viewData`. 

Este arreglo funciona como un contenedor organized. Cada **llave** (key) que definas dentro del arreglo en el controlador, se convertirá automáticamente en el **nombre de la variable** que usarás en la vista HTML.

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