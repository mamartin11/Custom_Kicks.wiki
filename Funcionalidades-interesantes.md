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

Linea 70 
order/checkout.blade.php
`<link rel='stylesheet' href='{{ asset('css/discount-wheel.css') }}'>`

`Public/js/discount-wheel.js`

```
`document.addEventListener('DOMContentLoaded', function () {
    const spinButton = document.getElementById('spinButton');
    const wheel = document.getElementById('wheel');
    const resultText = document.getElementById('discountResult');
    const discountValue = document.getElementById('discountValue');
    const totalAfterDiscount = document.getElementById('totalAfterDiscount');
    const totalBeforeDiscount = document.getElementById('total');
    const totalSection = document.getElementById('totalSection'); // Sección de "Total"
    const discountInfo = document.getElementById('discount-info');
    const confirmBtn = document.getElementById('confirmBtn');
 
    let angles = [0, 90, 180, 270];
    let discounts = [10, 20, 50, 0]; // 0 significa "No ganaste"
 
    spinButton.addEventListener('click', function () {
        let randomIndex = Math.floor(Math.random() * angles.length);
        let selectedAngle = angles[randomIndex];
        let selectedDiscount = discounts[randomIndex];
 
        wheel.style.transform = `rotate(${360 * 5 + selectedAngle}deg)`;
 
        setTimeout(() => {
            if (selectedDiscount === 0) {
                resultText.textContent = "No discount this time 😢";
            } else {
                resultText.textContent = `You won ${selectedDiscount}% off! 🎉`;
            }
 
            discountValue.textContent = selectedDiscount;
 
            let totalBefore = parseFloat(totalBeforeDiscount.textContent.replace(',', ''));
            let newTotal = totalBefore - (totalBefore * selectedDiscount / 100);
            totalAfterDiscount.textContent = newTotal.toFixed(2);
 
            // Ocultar "Total" y mostrar información de descuento
            totalSection.classList.add('d-none');
            discountInfo.classList.remove('d-none');
 
            // Ocultar el botón "Spin the Wheel" y mostrar "Confirm Order"
            document.getElementById('spinWheelBtn').classList.add('d-none');
            confirmBtn.classList.remove('d-none');
        }, 3000);
    });
});`
```

**Generación de factura**
- Después de confirmar su orden, los cliente podrán descargar una factura con el resumen de su orden. 

![image](https://github.com/user-attachments/assets/bc6f2005-b838-402c-8d4a-5e354c71c3ad)

`Public/js/checkout.js`
Linea 32
```
`document.addEventListener('DOMContentLoaded', function () {
    const confirmYesBtn = document.getElementById('confirmYesBtn');
    const confirmBtn = document.getElementById('confirmBtn');
    const message = document.getElementById('confirmationMessage');

    confirmYesBtn.addEventListener('click', function () {
        const modalEl = document.getElementById('confirmModal');
        const modalInstance = bootstrap.Modal.getInstance(modalEl);
        modalInstance.hide();

        message.classList.remove('d-none');

        confirmBtn.classList.remove('btn-primary');
        confirmBtn.classList.add('btn-dark');
        confirmBtn.textContent = 'Imprimir PDF';
        confirmBtn.removeAttribute('data-bs-toggle');
        confirmBtn.removeAttribute('data-bs-target');
        confirmBtn.setAttribute('onclick', "window.print()");
    });
});`
```

Linea 74
order/checkout.blade.php
`<script src='{{ asset('js/checkout.js') }}'></script>`
