**Listado de productos nuevos**

- En la home page, lo clientes podrán ver lo último en llegar a Custom Kicks. Esto permite que los clientes estén al tanto de las últimas novedades en la tienda.

- Archivo de implementación: 

![image](https://github.com/user-attachments/assets/7f969786-a139-4070-9854-f4c2ca5e62aa)

Linea 83

**index.blade.php**
```
<div class="row mt-4">
        @foreach($viewData['newest'] as $product)
<div class="col-md-4">
<div class="card shadow-lg border-0 rounded-3 overflow-hidden product-card">
<div class="image-container">
<img src="{{ asset('storage/' . $product->getImage()) }}" class="card-img-top" style="max-width: 60%;>
</div>
<div class="card-body text-center">
<h5 class="card-title fw-bold">{{ $product->getName() }}</h5>
<p class="card-text text-success fw-bold fs-5">${{ number_format($product->getPrice(), 2) }}</p>
<a href="{{ route('item.show', $product->getId()) }}" class="btn btn-dark w-100">{{__('home/index.newest_button')}}</a>
</div>
</div>
</div>
        @endforeach
</div>
```
Linea 15 

**HomeController**
```
$viewData['newest'] = Product::latest()->take(3)->get();
```

**Filtros de búsqueda**
- En el listado de productos, se agregaron filtros de búsqueda por precio mínino, precio máximo, talla y marca. Esto permite a los clientes 

- Archivo de implementación: 

![image](https://github.com/user-attachments/assets/deb13c74-52b7-42be-87a1-58f11a8180ff)

Linea 13

**ProductController**
```
$query = Product::query();
 
        if ($request->filled('brand')) {
            $query->where('brand', $request->input('brand'));
        }
 
        if ($request->filled('min_price')) {
            $query->where('price', '>=', $request->input('min_price'));
        }
 
        if ($request->filled('max_price')) {
            $query->where('price', '<=', $request->input('max_price'));
        }
 
        if ($request->filled('size')) {
            $query->where('size', $request->input('size'));
        }
```
Linea 14

**Product/index.blade.php**
```
<div class="col-md-2">
<input type="number" name="min_price" class="form-control" placeholder={{ __('product/index.placeholder_minprice') }} 
                value="{{ request()->input('min_price') }}">
</div>
 
        <!-- Max Price -->
<div class="col-md-2">
<input type="number" name="max_price" class="form-control" placeholder={{ __('product/index.placeholder_maxprice') }} 
                value="{{ request()->input('max_price') }}">
</div>
 
        <!-- Size -->
<div class="col-md-2">
<input type="float" name="size" class="form-control" placeholder={{ __('product/index.placeholder_size') }} 
                value="{{ request()->input('size') }}">
</div>
 
        <!-- Brand -->
<div class="col-md-2">
<select name="brand" class="form-control">
<option value="">{{ __('product/index.placeholder_brand') }}</option>
                @foreach ($viewData["brands"] as $brand)
<option value="{{ $brand }}" {{ request()->input('brand') == $brand ? 'selected' : '' }}>
                        {{ $brand }}
</option>
                @endforeach
</select>
</div>
 
        <!-- Filter button -->
<div class="col-md-1">
<button type="submit" class="btn btn-primary">{{ __('product/index.filter_button') }}</button>
</div>
```

**Ruleta de descuentos**
- Antes de confirmar la orden, los clientes tienen la oportunidad de girar una ruleta en la cual si están de suerte, podrán obtener descuentos de hasta el 50% en la totalidad de su orden. 

- Archivo de implementación: 

![image](https://github.com/user-attachments/assets/5371645d-24e6-4c8c-97de-d86a6feac28c)



**Generación de factura**
- Después de confirmar su orden, los cliente podrán descargar una factura con el resumen de su orden. 

- Archivo de implementación: 

![image](https://github.com/user-attachments/assets/bc6f2005-b838-402c-8d4a-5e354c71c3ad)

