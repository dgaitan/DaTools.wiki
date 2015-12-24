El sistema de grids que contiene datools está basado en dos tipos, uno es en valores de porcentajes y otro es en valores de 12 rejillas. El grid de porcentaje se manipula con valores de 5 en 5 hasta llegar hasta 100, y todo esto bajo un contenedor con la clase `.container`

Con respecto a los contenedor, tenemos varios tipos de contenedor, tenemos el contenedor que centra y alinea todos los elementos con un max-width donde dicha clase es `.container`, y también tenemos un contenedor que no tiene un max-width, de forma que ocupa todo el ancho de la pantalla pero manteniendo un padding-right y padding-left. Para llamar a este contenedor tenemos que usar el prefijo `.container-all`, pero si queremos utilizar toda la pantalla y sin paddings basta utilizar el prefijo `.container-full`.

```html
<!-- contenedor con max-width -->
<div class="container">
 ...
</div>

<!--contenedor full-width con paddings -->
<div class="container-all">
  ...
</div>

<!-- contenedor full-width sin paddings -->
<div class="container-full">
  ...
</div>
```

## Breackpoints

En DaTools existen 4 breackpoints que permiten manipular el valor de un grid en diferentes tamaños de pantallas, estos prefijos son: 

1. little
2. small
3. medium
4. large

Estos valores funcionan de la siguiente manera:

### little:

Todas las medidas de grid que vengan con el nombre little quiere decir que es un valor válido para pantallas menor a 480px (por lo general son medidas para celulares), pero si usted deja solo el valor little como uno prefijo en el div, el valor va a hacer válido para todas los tamaños de pantallas.

Un ejemplo de esto es el siguiente:

```html
<!-- div que mide 50% de la pantalla en todo tamaño de pantalla -->
<div class="container">
  <div class="little-50">
    ...
  </div>
</div>
```

### small

Todas las medidas de grid que vengan con el nombre small quiere decir que es un valor válido para pantallas mayor o igual a 768px (por lo general son medidas para tablets), pero si usted deja solo el valor small como uno prefijo en el div, el valor va a hacer válido para todas los tamaños de pantallas.
 
```html
<!-- div que mide 50% de la pantalla en todo tamaño de pantalla -->
<div class="container">
  <div class="small-50">
    ...
  </div>
</div>
```

Ahora un ejemplo de como funcionaria un cambio de tamaño de pantalla haciendo que un div mida el 100% de la pantalla en un smartphone y el 50% de la pantalla en una tablet.

```html
<!-- cambios de tamaños de divs en diferentes tamaños de pantallas -->
<div class="container">
  <div class="little-100 small-50">
    ...
  </div>
</div>
```

### medium

Todas las medidas de grid que vengan con el nombre medium quiere decir que es un valor válido para pantallas mayor o igual 998px (por lo general son medidas para laptos), pero si usted deja solo el valor medium como uno prefijo en el div, el valor va a hacer válido para todas los tamaños de pantallas.

```html
<!-- cambios de tamaños de divs en diferentes tamaños de pantallas -->
<div class="container">
  <div class="little-100 small-50 medium-40">
    ...
  </div>
</div>
```

###large

Todas las medidas de grid que vengan con el nombre large quiere decir que es un valor válido para pantallas mayor o igual a 1200px (por lo general son medidas para desktop), pero si usted deja solo el valor large como uno prefijo en el div, el valor va a hacer válido para todas los tamaños de pantallas.
## Grids basado en porcentaje

El grid basado en porcentaje tiene la funcionalidad de manipular la pantalla en su propio porcentaje, esto quiere decir que si queremos dividir la pantalla a la mitad basta con sacar la cuenta de sacer 50% en ambas partes, entonces para eso basta llamar las clases 