#Añadir Css a nuestros ficheros  

**1ª forma**

NO debe usarse
```html
<!doctype html>
<html>

<head>
<title>Page Title</title>
</head>
<body style="color:#FF0000">
Hola Mundo
</body>
</html>  
```  

**2ª forma**  
Se usa en raras ocasiones, cuando nuestra web consta de una sola página.

```html
<!doctype html>
<html>

<head>
<title>Page Title</title>
<style>
body {
color: red;
}
</style>
</head>
Hola Mundo
</body>
</html>
```

**3ª forma**  
Uso correcto para incrustar CSS
```html
<!doctype html>
<html>

<head>
<title>Page Title</title>
<link rel="stylesheet" href="micss.css">
</head>
<body>
Hola Mundo
</body>
</html>
```
Para ello habría que crear una archivo nuevo en nuestro proyecto al que podríamos llamar micss.css  
En él definiríamos los estilos que queremos utilizar.  
Dentro del *head* hay que indicar la ruta que nos lleve a dicho estilo.  
Por ejemplo  
 ```html
<link rel="stylesheet" href=http://indinet.es/codiad/workspace/mariel/style.css>

```