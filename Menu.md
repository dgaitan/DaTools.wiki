Datools contiene unas pequeñas estructuras de menús que permite agilizar el desarrollo de los estilos de los mismos. Para ello es necesario escribir la siguiente estructura.

```html
<nav class="menu menu-right menu-blue">
  <div class="container">
     <div class="title-menu">  
        <a href="">My Website</a>
     </div>
     <button type="button" class="toggle-button" id="toggle-button"><i class="fa fa-bars"></i></button>
     <ul>
        <li><a href="">Item1</a></li>
        <li><a href="">Item2</a></li>
        <li><a href="">Item3</a></li>
        <li><a href="">item4</a></li>
        <li><a href="">item5</a></li>
     </ul>
  </div>
</nav>
```

Donde todo se estructura de la siguiente manera. De primero tenemos la etiqueta `nav` donde tenemos lo siguiente

1. formato: Para dar formato al menu necesitamos agregar la clase `menu`
2. alineación: Para alinear la direccion de los elementos del menú tenemos que asignar la clase `menu-right` o `menu-left` para alinear a un respectivo lado.
3. Color: Y por último asignamos el color del menú agregando la clase `menu-` y el color. Entre los colores disponibles estan: black, red, blue, orange o green.

Todo esto se tiene que escribir con el siguiente orden:

```html
<nav class="menu menu-right menu-blue">
   ...
</nav>
```
Luego tenemos que agregar dentro de la etiqueta `<nav>` toda la estructura del menu donde comenzamos con el contenedor.

```html
<nav class="menu menu-right menu-blue">
   <div class="container">
     ...
   </div>
</nav>
```

Luego dividimos las secciones, primero tenemos el título del sitio, para esto agregamos un div con la clase `title-menu`, de forma que quede así:

```html
<nav class="menu menu-right menu-blue">
   <div class="container">
     <div class="title-menu">
        My titulo
     </div>
   </div>
</nav>
```

Luego agregamos el botón que aparecerá en las pantallas mobiles:

```html
<nav class="menu menu-right menu-blue">
   <div class="container">
     <div class="title-menu">
        My titulo
     </div>
     <button type="button" class="toggle-button" id="toggle-button"><i class="fa fa-bars"></i></button>
   </div>
</nav>
```

Y por ultimo agregamos la lista del menú

```html
<nav class="menu menu-right menu-blue">
  <div class="container">
     <div class="title-menu">  
        <a href="">My Website</a>
     </div>
     <button type="button" class="toggle-button" id="toggle-button"><i class="fa fa-bars"></i></button>
     <ul>
        <li><a href="">Item1</a></li>
        <li><a href="">Item2</a></li>
        <li><a href="">Item3</a></li>
        <li><a href="">item4</a></li>
        <li><a href="">item5</a></li>
     </ul>
  </div>
</nav>
```