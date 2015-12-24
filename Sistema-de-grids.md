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

Todas las medidas de grid que vengan con el nombre medium quiere decir que es un valor válido para pantallas mayor o igual 998px (por lo general son medidas para laptops), pero si usted deja solo el valor medium como uno prefijo en el div, el valor va a hacer válido para todas los tamaños de pantallas.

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

En el siguiente ejemplo veremos que un div va a tener diferentes tamaños de ancho con respecto al tamaño del viewport (tamaño de pantalla).

```html
<!-- cambios de tamaños de divs en diferentes tamaños de pantallas -->
<div class="container">
  <div class="little-100 small-50 medium-40 large-20">
    ...
  </div>
</div>
```

**Nota:** Todo estos prefijos tienen que ser ordenados de menor a mayor; si queremos que nuestros divs cambien de ancho en cada breackpoint, debemos de cuidar el orden, que en este caso sería el siguiente:

little -> small -> medium -> large

En caso de que queremos mantener un mismo valor para todas las pantallas basta con escribir solo un prefijo, por ejemplo:

```html
<!-- este div con la clase .little-100 va a medir el 100% de la pantalla en todos los tamaños de la pantallas-->
<div class="container">
  <div class="little-100">
    ...
  </div>
</div>
```

Pero si queremos cambiar ese valor en una pantalla mayor o igual a 768px, entonces tenemos que agregar el otro breackpoint, que en este caso sería small.

```html
<!-- cambios de tamaños de divs en diferentes tamaños de pantallas -->
<div class="container">
  <div class="little-100 small-50">
    ...
  </div>
</div>
```

## Grids basado en porcentaje

El grid basado en porcentaje tiene la funcionalidad de manipular la pantalla en su propio porcentaje, esto quiere decir que si queremos dividir la pantalla a la mitad basta con sacar la cuenta de sacar 50% en ambas partes, entonces para eso basta llamar las clases `.{breackpoint}-50` , el breackpoint puede ser sustituido por: little, small, medium o large, y 50 es el valor de la pantalla, que en este caso el 50%.

Todos estos valores aumentan de 5 en 5, quiere decir que la primer medida es 5 y luego 10, seguido de 15 y así sucesivamente. Cada valor indica lo mismo en porcentaje, entonces si yo escribo 5, el valor de ancho del div va a ser del 5%, si escribo 20, entonces este va a ser igual a 20%.

**Ejemplo** digamos que queremos dividir la pantalla en tres partes, con dos columnas del 25% a ambos lados y con una columna del 50% al centro; para esto vasta escribir los siguiente:

```html
<div class="container">
  <div class="little-25">
    ...
  </div>
  <div class="little-50">
    ...
  </div>
  <div class="little-25">
   ...
  </div>
</div>
``` 

Ahora, que pasa si queremos que las tres columnas puedan ser vistas de esa manera solo en pantallas tablets o pantallas mayores, pero que en un celular se vean todas al 100%, para esto solo agregaremos el prefijo small para realizar el cambios de valor:

```html
<div class="container">
  <div class="little-100 small-25">
    ...
  </div>
  <div class="little-100 small-50">
    ...
  </div>
  <div class="little-100 small-25">
   ...
  </div>
</div>
``` 

Acá hemos cambiado los valores en variación del tamaño de pantallas. Las tres columnas medirán el 100% de la pantallas en smartphone, pero de pantallas como tablets en adelante, se dividirán en dos columnas de 25% y una de 50%.

## Grid basado en 12 rejillas

Este es el mas común, todo se basa sacar el porcentaje de 100% en 12, por tanto acá si queremos dividir la pantalla en dos, ya no será escribiendo `.little-50` o `.small-50`, si no que ahora será `little-6` o `small-6` tomando en cuenta que 6 es la mitad 12 y 12 equivale al 100% de la pantalla.

Para poder utilizar el sistema de grids basado en 12 rejillas necesitamos activarlo en el contenedor, y esto lo hacemos agregando el prefijo `.grid-12` en el contenedor padre, es decir, a la par del prefijo `.container`. Ejemplo:

```html
<div class="contianer grid-12">
  ...
</div>
```

Ahora, ejecutando el ejemplo anterior de dividir la pantalla en dos, podemos acceder a escribir lo siguiente:

```html
<div class="contianer grid-12">
  <div class="little-6">
     ...
  </div>
  <div class="little-6">
    ...
  </div>
</div>
```

Si queremos dividir la pantalla en tres, podemos hacer lo siguiente

```html
<div class="contianer grid-12">
  <div class="little-4">
     ...
  </div>
  <div class="little-4">
    ...
  </div>
  <div class="little-4">
    ...
  </div>
</div>
```

## Alineando cajas

Si queremos centrar una caja o alinearla hacia un lado, todo esto lo podemos ejecutar declarando valores como:

```html
<div class="contianer">
  <div class="little-center-50">
     ...
  </div>
</div>
```

Lo que hará esta clase es que va a centrar el div con un ancho de 50%, dejando los margenes automáticos. Ahora bien, si queremos mover solo esa caja a la izquierda los podemos hacer así:

```html
<div class="contianer grid-12">
  <div class="little-right-50">
     ...
  </div>
  <div class="little-left-50">
    ...
  </div>
</div>
```

Todos estos valores son válidos para todas las medidas y para los dos sistemas de grids