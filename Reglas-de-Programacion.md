# Guía de Estilo para Proyectos Laravel

Esta guía define las reglas básicas que **todo el equipo debe seguir** al trabajar con controladores, modelos, vistas y rutas en Laravel. Está pensada para que cualquier persona, sin importar su nivel, pueda entender cómo mantener el código **ordenado, limpio y profesional**.

---

## Reglas para Controladores


1. **Un controlador, una responsabilidad**  
   Cada controlador debe encargarse de una sola cosa. Por ejemplo: `UserController` solo debe gestionar usuarios, no productos.

2. **Pasar datos a la vista con `viewData[]`**  
   No usar `compact()` o pasar variables sueltas. Siempre usar `$this->viewData['clave'] = valor;` para claridad y uniformidad.

3. **Siempre usar comillas simples**  
   Ejemplo correcto: `'Hola'`  
   Ejemplo incorrecto: `"Hola"`

4. **Nunca acceder directamente a atributos**  
   Usa métodos `get` y `set`. Por ejemplo:  
   ```php
   $user->getName(); // ✔️
   $user->name;      // ❌
   ```

5. **Prohibido usar `echo`, `print_r()`, `var_dump()` o `dd()`**  
   Esto ensucia el código y puede causar errores. Usa logs si necesitas depurar.

6. **Usar `findOrFail()`**  
   Si esperas encontrar solo un resultado en la base de datos, usa:  
   ```php
   $user = User::findOrFail($id);
   ```

7. **Siempre nombrar las rutas**  
   Así puedes referenciar fácilmente desde el código con `route('nombre.ruta')`.

---

## Reglas para Modelos


1. **Usar métodos `belongsTo`, `hasMany`, etc.**  
   Ejemplo:  
   ```php
   public function orders() {
       return $this->hasMany(Order::class);
   }
   ```

2. **Agregar comentarios descriptivos arriba de cada clase**  
   Incluye los atributos - tipado - descripcion  
   ```php
   /**
     * ATTRIBUTES
     * $this->attributes['id'] - int - contains the order primary key (id)
     * $this->attributes['subtotal'] - int - contains the price of each item
     * $this->attributes['product_id'] - int - contains the product id
     * $this->attributes['customization_id'] - int - contains the customization id
     * $this->attributes['created_at'] - timestamp - contains the item creation date
     * $this->attributes['updated_at'] - timestamp - contains the item update date
     */
   ```

3. **Siempre usar `getters` y `setters` para atributos**  
   Nunca accedas directamente a los atributos del modelo.

4. **Usar `$fillable`**  
   Para proteger contra *mass assignment*, siempre especifica qué campos se pueden llenar:  
   ```php
   protected $fillable = ['name', 'email', 'password'];
   ```

5. **Validar los datos del usuario**  
   Crear funciones validations Antes de procesar la información, usa:  
   ```php
   public static function validations($request)
    {
        $request->validate([
            'subtotal' => 'required|integer',
            'product_id' => 'required|integer',
            'customization_id' => 'required|integer',
            'order_id' => 'required|integer',
        ]);
    }
   ```

5. **Evitar `Model::all()` en tablas grandes**  
   Usa paginación o filtros para no traer demasiados datos.

---

## Reglas para Vistas


1. **Todas las vistas deben ser archivos `.blade.php`**  
   No uses `.php` puro. Ejemplo: `home.blade.php`

2. **Nunca abrir PHP puro (`<?php ?>`)**  
   Usa las directivas de Blade: `@if`, `@foreach`, etc.

3. **Evitar textos fijos o "quemados"**  
   Usa archivos de traducción con `@lang('archivo.clave')`.

4. **Crear archivo de idioma para cada vista**  
   En `resources/lang/es/vista.php`, crea claves con los textos necesarios.

5. **Todas las vistas deben extender `layouts.app`**  
   Así mantienes un diseño base consistente.

6. **Archivos CSS y JS van en `public/css` y `public/js`**  
   No deben estar escritos directamente en las vistas, a menos que sea estrictamente necesario para una función específica.

7. **Usar `@foreach`, `@if`, etc.**  
   No escribas lógica PHP directamente.  
   ```blade
   @foreach ($users as $user)
       <p>{{ $user->getName() }}</p>
   @endforeach
   ```

8. **Sanitizar siempre con `{{ }}`**  
   Esto evita inyecciones de código. Usa `{!! !!}` solo si estás 100% seguro de lo que haces.

9. **Nunca acceder directamente a modelos en la vista**  
   Pasa solo los datos necesarios usando `viewData[]` desde el controlador.

---

## Reglas para Rutas

1. **Todas las rutas deben estar en `routes/web.php`**  
   No escribir rutas en otros archivos o directamente en los controladores.

2. **Nunca definir rutas dentro del controlador**  
   Mantén el archivo `web.php` como único lugar de definición. O en su defecto si es un endpoint de API usar api.php

3. **Siempre usar comillas simples**  
   Ejemplo correcto: `Route::get('/home', 'HomeController@index');`

4. **Nombrar todas las rutas**  
   Facilita su uso desde Blade y controladores.  
   ```php
   ->name('home.index');
   ```

5. **Agrupar rutas por controlador con `function ()`**  
   Esto ordena el archivo `web.php`.  
   ```php
   // Product Routes
   Route::controller(ProductController::class)->group(function () {
      Route::get('/products', 'index')->name('product.index');
      Route::get('/products/{id}', 'show')->name('product.show');
   });
   ```

6. **Importar modelos con `use`**  
   No uses rutas completas. Correcto:  
   ```php
   use App\Models\User;
   ```

---
