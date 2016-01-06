Para dar estilos a un formulario, debemos de tener esta estructura básica:

```html
<form action="" class="form">
    <input type="text" class="input">
    <input type="email" class="input">
    <textarea name="" cols="30" rows="10" class="input"></textarea>
</form>
```

Para darle formato solo basta con agregar la clase `form` al formulario para comenzar a dar formato.

```html
<form action="" class="form">
  ...
</form>
```

Dentro, a cada input le asignamos la clase input, para dar el formato al input:

```html
<form action="" class="form">
  <input type="text" class="input" />
</form>
```

## Tipos de inputs

En DaTools tenemos disponibles tipos de inputs que ayudan a cambiar estilos, los cuales son los siguientes:

1. Input normal:

```html
<input type="text" class="input" />
```

2. Input con bordes redondos:

```html
<input type="text" class="input-radius" />
```

3. Input sin borde:

```html
<input type="text" class="input-cube" />
```

4. Input con borde grueso:

```html
<input type="text" class="input-bold" />
```

5. Input con solamente linea en el bottom:

```html
<input type="text" class="input-line" />
```

## Grid en forms

Para crear columnas en los formularios, debemos de tener la siguiente estructura (tomando en cuenta de que el forms va tener inputs en 2 columnas):

```html
<form action="" class="form">
  <div class="form-column-2">
     <input type="text" class="input">
  </div>
  <div class="form-column-2">
     <input type="text" class="input">
  </div>
  <div class="form-column-1">
     <textarea name="" id="" cols="30" rows="10" class="input"></textarea>
     <button type="button" class="button red-full small-button">Enviar</button>
  </div>
</form>
```

Ahora un form con 3 columnas:

```html
<form action="" class="form">
  <div class="form-column-3">
     <input type="text" class="input">
  </div>
  <div class="form-column-3">
     <input type="text" class="input">
  </div>
  <div class="form-column-3">
     <input type="text" class="input">
  </div>
  <div class="form-column-1">
     <textarea name="" id="" cols="30" rows="10" class="input"></textarea>
     <button type="button" class="button red-full small-button">Enviar</button>
  </div>
</form>
```