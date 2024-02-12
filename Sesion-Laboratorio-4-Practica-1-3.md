# Sesión Laboratorio 4: Práctica 1-3

* **Tiempo**: 2h
* **Fecha**: Jueves, 15 de Febrero de 2024
* **Objetivos de la sesión**:
  * Practicar con CSS y Visual Code
  * Manejar el editor de estilos del navegador
  * Aplicar estilos al CV

## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Hola mundo con estilo desde VSCode](#hola-mundo-con-estilo-desde-vscode)  
* [Modificando el fichero css y viendo los cambios](#modificando-el-fichero-css-y-viendo-los-cambios)  
* [Usando el editor de estilos del navegador](#usando-el-editor-de-estilos-del-navegador)
* [¡A practicar!](#a-practicar)
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Para dar estilo a nuestras páginas HTML tenemos que crear archivos CSS. 

Utilizaremos el **VScode** para crearlos y realizar las previsualizaciones. 

Al crear los archivos CSS tenemos disponible la lista de **todas las propiedades**, con **autocompletado**, lo que nos ayudará mucho.

## "Hola mundo" con estilo, desde VSCode

Empezamos escribiendo el **fichero HTML hola mundo**, que ya conocemos. 

Colocamos un **encabezado H1** y un **párrafo**. 

Crea la **carpeta S3** dentro de la **carpeta P1** de tu repositorio de prácticas. 

Llama a este archivo **test-01.html**

```html
<!DOCTYPE html>
<html>

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Test 01</title>
</head>

<body>
    <h1>Encabezado H1</h1>
    <p>Esto es un párrafo</p>
</body>

</html>
```

Como no hemos definido estilo todavía, al previsualizarlo lo veremos en los **colores por defecto**. 

En mi caso como tengo el **tema oscuro** se verá en **letras blancas** sobre **fondo negro**, pero en el **navegador** se en **letras negras** sobre **fondo blanco**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-01.png)

Vamos a crear el fichero **test-01.css** que contendrá el **estilo**. 

Creamos un **fichero nuevo** y lo guardamos como test-01.css. 

Aprovechamos para poner **comentarios**. 

En **CSS** se ponen igual que en el **lenguaje C**, comenzando por `/*` y terminando con `*\`

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-02.png)

Comenzaremos cambiando el **color del fondo** de la página. Para ello tenemos que asignar un valor a la propiedad **background-color** del **cuerpo** (body). 

Esta es la **regla**:

```css
body {
  background-color: lightblue;
}
```

Empezamos escribiendo **body**. 

Antes de terminar nos aparece las sugerencias. 

La primera es la etiqueta **body**. 

Es lo que queremos.

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-03.png)

Le damos al **TAB** y se nos autocompleta.

No añade nada más. 

Al poner la primera llave (**{**) automáticamente nos aparecerá la **llave de cierre** y el cursor se situará entre ellas:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-04.png)

**Pulsamos Enter**. 

El cursor pasa a la siguiente línea y aplica **automáticamente** un **indentado**. 

Comenzamos a escribir la **propiedad background-color**, en cuanto hemos escrito las primeras letras nos aparecen las **sugerencias**:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-05.png)

Pulsamos **TAB**. Se coloca automáticamente el carácter `:` y nos aparecen la lista de posibles valores para esta propiedad

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-06.png)

Vamos a poner el color **lightblue**. 

Empezamos a escribirlo hasta que nos aparezca el color en la **primera opción** de las opciones

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-07.png)

Pulsamos el **TAB** para que se autocomplete 

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-08.png)

Añadimos otra propiedad: **color**, para establecer el color de las letras del cuerpo a azul. 

Repetimos la operación anterior, pero con el nuevo atributo y su valor.

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-09.png)

En esta **animación** se muestra el proceso completo

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-10.gif)

El siguiente paso es **ligar** este **fichero de estilo** con el **documento HTML**. 

Nos vamos al fichero HTML y dentro de la **cabeza** escribimos **link**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-11.png)

Seleccionamos la opción que pone **link:css**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-12.png)

y el cursor se coloca en el **atributo href**. 

Escribimos el nombre del fichero de estilo: **test-01.css**, le damos al **TAB** y guardamos el fichero

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-13.png)

Ahora, con el **fichero html seleccionado** en el editor, le damos a la opción de **previsualización** y veremos cómo nos aparece la página hola mundo con el **fondo cambiado**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-14.png)

¡Hemos aplicado nuestro primer estilo! 🙂

Comprueba que también te funciona correctamente en el navegador en tu ordenador:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-15.png)

Luego **súbelo** al repositorio remoto y visualízalo como **página web**. 

Ahora lo podrás ver también desde el **teléfono móvil**.

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-16.jpg)


## Modificando el fichero css y viendo los cambios

Ahora **activamos** en el editor el fichero css. 

Vamos a cambiar la **propiedad** de **color** del **encabezado H1**, para que en vez de negro, salga en blanco.

Añadimos una **nueva regla**:

```css
h1  {
  color: white;
}
```

Guardamos el fichero (recuerda que se guarda muy fácilmente con el atajo **Control-S**). 

La previsualización todavía NO se actualiza.

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-16.png)

Vamos a la pestaña del fichero test-01.html y lo guardamos (o pulsamos **Control-S**). 

Ahora ya sí que se **actualiza**.

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-18.png)

En esta **animación** lo podemos ver:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-17.gif)

## Usando el editor de estilos del navegador

Los navegadores integran herramientas para **trabajar con ficheros HTML** y para **examinar** y **editar el estilo**. 

Vamos a comprobarlo. 

Abrimos el fichero **box-test7.html** que contiene la última versión del ejemplo del modelo de cajas que usamos en la [sesión de teoría](https://github.com/myTeachingURJC/2020-2021-CSAAI/wiki/S3:-CSS#modelo-de-caja). 

Se reproducen aquí el fichero **html** y el **css**

* Fichero **box-test7**.html:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modelo de caja del párrafo</title>
    <link rel="stylesheet" type="text/css" href="box-test7.css">
  </head>
  <body>
  <p>Estudiando el modelo de caja de un párrafo</p>
  <p>Este es otro párrafo, que se coloca debajo del anterior</p>
  </body>
</html>
```
* Fichero: **box-test7.css**:

```css
/* Propiedades de la caja del cuerpo */
body {
  padding: 5px;  /* relleno */
  margin: 10px;  /* Margen */
  border: solid;
  border-color: red;
}

/*  Propiedades de la caja del párrafo */
p {
  margin: 10px;
  padding: 10px; /* Relleno */
  border:solid;
  border-color: blue;
}
```

Al abrirlo en el **navegador** queda así:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/box-01.png)

Entramos en el menú **Web developer** y pinchamos en **Inspector**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/box-02.png)

Nos aparece un **panel** en la parte inferior (En realidad este panel se puede poner en cualquier posición. 

Se puede configurar pinchando en el menú de los tres puntos)

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/box-03.png)

En la parte **izquierda** está el **documento HTML**. 

Por defecto estará señalado el cuerpo (body). 

En el **centro** está la **regla** que se está aplicando para el estilo del cuerpo y en la parte **derecha** vemos el **modelo de caja** del cuerpo. 

Aquí están los tamaños de las diferentes partes: el cuerpo tiene un margen de 10px, un borde de 3px y un relleno de 5px

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/box-04.png)

Si pasamos el ratón por las zonas del modelo de caja, las veremos **resaltadas** en la página web

En el **panel central** vemos la **regla de estilo** que se está aplicando al **cuerpo**. 

Al entrar con el ratón aparecen unas casillas de verificación que nos permite **activar/desactivar** una determinada **propiedad**. 

También podemos **cambiar** sus **valores**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/box-05.png)

**Desactivamos** el **borde del cuerpo**, pinchando en la **casilla de verificación** correspondiente

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/box-06.png)

También podemos **editar** el **código css** desde el navegador. 

Para ello pinchamos en la pestaña **Style Editor**. 

Se nos abre un editor donde vemos el css. 

La **línea 6** está **comentada**: es porque hemos **deshabilitado** el borde del cuerpo anteriormente

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/box-07.png)

**Modificamos** el **color** del borde los párrafos. 

Lo ponemos por ejemplo en **verde**, cambiando la propiedad **border-color** directamente en el css. 

Vemos cómo cambia en el navegador

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/box-08.png)

Ahora lo grabamos, pinchando en **Save**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/box-09.png)

Comprobamos que también se nos actualiza en el **VSCode**. Pulsamos **Control-S** en el html para actualizar la previsualización

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/box-10.png)

De esta forma podemos trabajar en **paralelo** con el **VSCode** y el **navegador**

## ¡A practicar!

Para practicar con **CSS** haz desde cero los ejemplos mostrados en la [sesión 3 de teoría](https://github.com/myTeachingURJC/2020-2021-CSAAI/wiki/S3:-CSS). Guárdalos en **ficheros independientes** y súbelos al **directorio P1/S3** de tus prácticas. 

Comprueba su funcionamiento con la **previsualización** de VSCode y **súbelos** al repositorio

Comprueba cómo se ven tanto desde el **ordenador** como desde el **móvil**

Continúa con la creación de tu CV. 

Ya tienes todos los ingredientes.


## Práctica recomendada

- [ ] Haz los ejemplos de la [sesión 3 de teoría](https://github.com/jesusgpa/2022-2023-CSAAI/wiki/Sesion-3-CSS) en P1/S3
- [ ] Súbelos al repo y compruébalos desde el ordenador y el teléfono móvil
- [ ] Continua trabajando en tu práctica del CV

## Conclusiones

Ya sabemos dar propiedades a los diferentes elementos usando CSS. 

Hay muchísimas propiedades. 

Para aprenderlas deberás practicar. 

**NOTA**: Al principio CSS puede ser muy frustrante porque quieres poner los elementos de una determinada manera en la página y no lo consigues. 

O se te rompe todo. 

Paciencia. 

Si no se pone como tú quieres, no pasa nada. 

Ponlo de otra forma. 

Y poco a poco irás aprendiendo. 

Saber manejar bien el estilo da para una asignatura completa, y en CSAAI tenemos que seguir viendo otras cosas.

# Autor

 [Jesús Parrado Alameda](https://github.com/jesusgpa) (jesusgpa)

![](https://github.com/jesusgpa/2021-2022-CSAAI/blob/23bff53c666de0459fbda1577471627c595e996c/Portada/logos-urjc-gsyc-peloto-jderobot.png)
# Creditos
* Creado a partir del contenido generado por el profesor [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)
* Creado a partir del contenido generado por el profesor [Juan Gonzalez-Gomez](https://github.com/Obijuan)
# Licencia
![](https://github.com/jesusgpa/2021-2022-CSAAI/blob/23bff53c666de0459fbda1577471627c595e996c/Portada/attribution-share-alike-creative-commons-license.png)
# Enlaces
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)