# Reglas de Programación en Custom Kicks

Este documento establece las **reglas esenciales de programación** que deben seguirse en el desarrollo del proyecto **Custom Kicks** en Laravel.  

---

## **Reglas para Controladores**
* ✔ Los controladores deben seguir el principio de responsabilidad única (SRP). 
* ✔ Siempre usar `viewData[]` para pasar datos dinámicos a las vistas.
* ✔ Usar comillas simples.   
* ✔ Usar gets y sets para accecder a los atributos. 
* ✔ De ser necesario, validar la entrada del usuario con `$request->validate()`.  
* ✔ Nunca usar `echo`, `print_r()`, `var_dump()` o `dd()` en controladores. 
* ✔ Siempre usar `findOrFail()` cuando se espere una única entidad para evitar errores silenciosos. 
* ✔ Las rutas deben reverenciarse por su nombre -> name().  

## **Reglas para Modelos**
* ✔ Usar belongsTo, hasMany para las relaciones con otras clases.
* ✔ Definir un comentario con el nombre, descripción y tipo.
* ✔ Definir métodos gets y sets para los atributos nativos de la clase.
* ✔ Siempre definir fillable en los modelos para evitar problemas con Mass Assignment.
* ✔ Evitar all() en consultas grandes.

## **Reglas para Vistas**
* ✔ Todas las vistas deben estar en archivos Blade (.blade.php).
* ✔ Nunca abrir y cerrar PHP (<?php ?>) dentro de una vista.
* ✔ No 'Quemar' texto en las vistas, Usar lang en su lugar.
* ✔ Crear un archivo .php en lang para cada vista.
* ✔ Siempre extender de layouts.app.
* ✔ Archivos CSS y JS deben ir en publico/CSS y public/JS, No en la vista a menos de que sea necesario para alguna funcion.
* ✔ Usar @foreach, @if en lugar de PHP puro en Blade.
* ✔ Todas las variables deben ser sanitizadas con {{ }} en lugar de {!! !!} a menos que sea estrictamente necesario.
* ✔ Nunca acceder directamente a modelos en la vista, siempre pasar datos desde viewData.

## **Reglas para Rutas**
* ✔ Toda ruta debe estar en routes/web.php.
* ✔ Nunca definir rutas en archivos de controladores.
* ✔ Usar comillas simples. 
* ✔ Todas las rutas deben usar nombres (name()) para facilitar su referencia en Blade y controladores.
* ✔ Agrupar las rutas acorde a su controlador correspondiente usando función().
* ✔ Importar los modelos usando use en vez de usar la ruta completa directamente en la definición de la ruta.