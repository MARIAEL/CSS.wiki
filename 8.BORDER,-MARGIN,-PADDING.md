
![](http://grabilla.com/05b11-8b0b8d39-46de-40d2-bb74-e6f17c6ab38b.png)

**Padding** es el espacio que hay entre el contenido y el **border**.  

##Border    

Establece algunas o todas las propiedades de todos los bordes de los elementos

```html

<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
<style>
	p{
		border: 2px dashed green;
		
	}
	
	img{
		border: 1px groove red;
	
		
	}	
	
</style>
</head>
<body>
	<p>Esto es un párrafo</p>
	<img src="http://paraisolinux.com/wp-content/uploads/2013/03/Sublime_Text_Logo.png" alt="">
	<img src="http://paraisolinux.com/wp-content/uploads/2013/03/Sublime_Text_Logo.png" alt="">
		
</body>
</html>

```

Y en el navegador veríamos:  

![](http://grabilla.com/05b11-eef9ee31-e77b-400f-85df-bc508753de0d.png)

Esta es la forma más sencilla de definir un borde:  
```html
border: 2px dashed green;
```
Hay que definir siempre primero el tamaño, después el tipo de borde y por último el color.  
Es importante el orden cuando se usa la forma abreviada.  

Sería lo mismo que poner  
```html
   		border-width:1px;
		border-style: groove;
		border-color:red;
```

![](http://grabilla.com/05b11-9e6cf009-bcb1-402f-8881-ae6089389df8.png)


[MAS INFO](http://librosweb.es/referencia/css/border-style.html)