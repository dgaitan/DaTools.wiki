Para manipular el grid con sass y de esta forma sacar nuestras propias versiones de grid, nos encontraremos en la estructura de proyecto un folder llamado **framework** en donde encontraremos el archivo **_variables.scss**, en ese archivos encontramos todas las variables utilizadas en el framework. En este caso nos importa ver la parte que dice:

```sass
/*
*	Datos del grid
*/

//grid container size
$max-width: 1100px;

//padding entre las columnas
$padding: 1%;

	/*
		Breackpoints
		- Si quieres cambiar los valores de los prefijos, solo cambia el primero valor de array
		Por ejemplo:
			$breackpoints:(little : 480px);
			Por:
			$breackpoints:(chiquito : 480px);

		- Si quieres agregar una medida custom (una medida más agregada por tí) solamente tienes que añadir los valores dentro de la variable $custom-breackpoint;
		Por ejemplo:
			$custom-breackpoint:(
				mivalor : 1000px;
			);
	*/
		$breackpoints: (
			little : 480px,
			small  : 768px,
			medium : 998px,
			large  : 1200px
		);
		//custom breackpoints
		$custom-breackpoint: (

		);


```
Acá vemos que tenemos una variable `$max-width` que por defecto tiene **1100px** , pero tu puedes cambiar este valor a tu antojo. Lo que hace este valor, es centrar todo el grid al centro con un max-width de 1100px, en resumen, el css final que ejecuta esto es lo siguiente:

```css
.container{
  max-width: 1100px;
  display: block;
  margin: 0 auto;
}
```

Luego vemos que en las configuraciones del grid nos encontramos con la variable `$padding` que contiene el valor del padding-left y padding-right de las columnas. Por defecto vemos que está declarado con 1%, tu puedes cambiar este valor a tu gusto, el resultado del css final es:

```css
.little-100{
  width: 100%;
  float: left;
  padding-left: 1%;
  padding-right: 1%;
}
```

Tambien encontramos en las mismas variables, la declaración de los breackpoints, acá tu puedes cambiar los valores ya predefinidos, dentro de la variable `$breackpoints` pero de igual forma puedes crear tus custom breackpoints guardando los valores en la variable `$custom-breackpoint`. Recuerda usar siempre el orden de llave -> valor, por ejemplo:

```sass
$custom-breackpoint: (
   mi-medida  : 1000px
);
```