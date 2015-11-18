Vamos a distribuir los distintos elementos de la web haciendo una distribución ordenada de los mismos.  
El contenedor que va a incluir todos los elementos se llama **wrapper**  

Pondremos (div#id) en una estructura básica html y definimos la id del contenedor principal  
```html
<div id="wrapper"></div>
```

El primer paso sería crear el código básico de los contenidos:  

```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Layout</title>
</head>
<body>
<!--contenedor principal:start-->
<div id="wrapper">

		<!--header:start-->
		<div id="header">
		header	
		</div>	
		<!--header:end-->	
		
		
		<!--navigation:start-->	
		<div id="navigation">
		navigation	
		</div>	
		<!--navigation:end-->	
		
		<!--menu:start-->	
		<div id="menu">
		menu	
		</div>	
		<!--menu:end-->	
		
		<!--content:start-->	
		<div id="content">
		content	
		</div>	
		<!--content:end-->	
		
		<!--footer:start-->	
		<div id="footer">
		footer	
		</div>	
		<!--footer:end-->	

</div>
<!--contenedor principal:end-->	
</body>
</html>
```

A continuación vamos a definir los estilos del **body**  

```html
<head>
	<meta charset="UTF-8">
	<title>Layout</title>
		<style>
			body{
				background-color:#FFF2D2;
				color:#000000;
				font-family: "Trebuchet MS",Arial,"Times New Roman";
				font-size:1.5em;
			}
		</style>
</head>
```

Ahora vamos a definir el tamaño de los distintos contenedores  

El **wrapper**  

```html
			#wrapper{
				background-color:#FFFFFF;
				margin:60px auto;
				width:900px;  
                                }		
```  

Ponemos *auto* al definir los valores del margin para que nos adapte automáticamente los márgenes de la derecha y de la izquierda  

Lo mismo haremos con **navigation**, **menu**, **content**, **footer**  

```html
			
			#header{
				background-color:#CA7FCC;
				width:900px;
				height:50px;
			}			
			#navigation{
				background-color:#a2a2a2;
				width:900px;
				height:50px;
			}			
			#menu{
				background-color:#333333;
				width:200px;
				height:624px;
				float:left;
			}			
			#content{
				background-color:#d2d0d2;
				width:900px;
				height:624px;
			}			
			#footer{
				background-color:#CA7FCC;
				width:900px;
				height:50px;
			}
			
```

Queda algo parecido a esto:  

![](http://grabilla.com/05b12-67f2951d-b488-40d0-9c41-66996dc51aa7.png)  

Para que **menú** y **content** queden al mismo nivel, hemos usado (float:left;)  

