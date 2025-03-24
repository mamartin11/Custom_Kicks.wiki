# 🖋️ Guía de Estilo de Programación

**Uso de Laravel Pint**

**Laravel Pint** es una herramienta de formateo de código basada en **PHP CS Fixer** y diseñada específicamente para aplicaciones Laravel.  
Sirve para **mantener un código limpio, uniforme y estructurado** según los estándares recomendados de Laravel y la comunidad PHP.  

### ✅ **¿Por qué usar Laravel Pint?**
- 🔹 **Automatiza la corrección de formato en el código PHP.**  
- 🔹 **Mantiene consistencia** en la estructura del código en todo el equipo.  
- 🔹 **Ahorra tiempo** al evitar correcciones manuales de estilo.  
- 🔹 **Reduce errores de sintaxis** y facilita la revisión de código.  
- 🔹 **Compatible con Laravel y otros proyectos PHP.**  

---

   - Usar [Laravel Pint](https://github.com/laravel/pint) para formatear código automáticamente.
   - Instalarlo con:
     ```sh
     composer require laravel/pint --dev
     ```
   - Ejecutarlo con:
     ```sh
     ./vendor/bin/pint
     ```
---
   - Se tiene una configuración recomendada en `.pint.json`:
     ```json
     {
         "preset": "laravel",
         "rules": {
             "array_syntax": {"syntax": "short"},
             "single_quote": true,
             "strict_comparison": true
         }
     }
     ```
