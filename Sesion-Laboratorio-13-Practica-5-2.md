# Sesión Laboratorio 12: Práctica 5-1

* **Tiempo**: 2h
* **Fecha**: Jueves 9 de Mayo de 2024
* **Objetivos de la sesión**:
  * Presentar la práctica 5
  * Aprender a acceder a los píxeles de las imágenes
  * Utilizar los filtros de imágenes para simular el tráfico en la red
  * Usar los deslizadores para simular los umbrales de carga en los nodos

## Contenido

* [Introducción](#introducci%C3%B3n)
* [¡A practicar!](#a-practicar)
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Vamos a añadir algunas mejoras para visualizar mejor la red aleatoria y los datos que la configuran.

## Una conexión un peso

En esta versión de la red todos los pesos tienen el mismo valor, aún así estaría bien visualizar los pesos asociados a cada conexión.

Para conseguirlo, vamos a cambiar un poco la función que se ocupa de pintar las conexiones entre nodos **drawNet**.

Igual que hicimos para mostrar información extra en los nodos, vamos a mostrar el peso de cada conexión en el punto medio de cada una de las líneas.

Esta es la nueva función **drawNet**.

```js
// Dibujar la red en el canvas
function drawNet(nnodes) {
  // Dibujamos las conexiones entre nodos
  nnodes.forEach(nodo => {
    nodo.conexiones.forEach(({ nodo: conexion, peso }) => {
      ctx.beginPath();
      ctx.moveTo(nodo.x, nodo.y);
      ctx.lineTo(conexion.x, conexion.y);
      ctx.stroke();

      ctx.font = '12px Arial';
      ctx.fillStyle = 'black';
      ctx.textAlign = 'center';
      pw = "N" + nodo.id + " pw " + peso;
      const midX = Math.floor((nodo.x + conexion.x)/2);
      const midY = Math.floor((nodo.y + conexion.y)/2);
      ctx.fillText(pw, midX, midY);  

    });
  });

  let nodoDesc; // Descripción del nodo

  // Dibujamos los nodos
  nnodes.forEach(nodo => {
    ctx.beginPath();
    ctx.arc(nodo.x, nodo.y, nodeRadius, 0, 2 * Math.PI);
    ctx.fillStyle = 'blue';
    ctx.fill();
    ctx.stroke();
    ctx.font = '12px Arial';
    ctx.fillStyle = 'white';
    ctx.textAlign = 'center';
    nodoDesc = "N" + nodo.id + " delay " + Math.floor(nodo.delay);
    ctx.fillText(nodoDesc, nodo.x, nodo.y + 5);
  });
}
```
### Resultado

Ahora la red que deberíamos ver se parece a la de la imagen.

![](https://github.com/jesusgpa/2023-2024-CSAAI/raw/main/L13/Images/nodos-01.png)


## Un poco de espacio por favor

A veces los nodos salen apelotonados unos encima de otros. Y cuesta entender la configuración de red de manera visual.

Así que vamos a hacer algunos cambios en la función que genera la red **crearRedAleatoriaConCongestion** para que la distribución de los nodos en el canvas sea un poco más uniforme.

Como siempre, hay muchas posibles soluciones, después de probar varias cosas, me he decidido por una que no es perfecta, pero da un resultado aceptable.

Si te fijas en la imagen, verás una cuadrícula.

![](https://github.com/jesusgpa/2023-2024-CSAAI/raw/main/L13/Images/nodos-02.png)

He dividido el eje x en 5 secciones porque es el número máximo de nodos que puedo tener.

Y el eje y por la mitad, para alternar entre la parte de arriba y la de abajo.

Una vez que me sitúo en un cuadrante, elijo unas coordenadas xy de manera aleatoria.

En cada iteración me aseguro de cambiar de cuadrante, en el eje x de manera consecutiva, y en el eje y de manera aleatoria.

### javascript: Cada nodo en su cuadrante

Así queda la función **crearRedAleatoriaConCongestion**:

```js
// Función para generar una red aleatoria con nodos en diferentes estados de congestión
function crearRedAleatoriaConCongestion(numNodos, numConexiones) {
  
  const nodos = [];
  let x = 0, y = 0, delay = 0;
  let nodoActual = 0, nodoAleatorio = 0, pickNode = 0, peso = 0;
  let bSpace = false;

  const xs = Math.floor(canvas.width / numNodos);
  const ys = Math.floor(canvas.height / 2 );
  const xr = canvas.width - nodeRadius;
  const yr = canvas.height - nodeRadius;
  let xp = nodeRadius;
  let yp = nodeRadius;
  let xsa = xs;
  let ysa = ys;

  // Generamos los nodos
  for (let i = 0; i < numNodos; i++) {

    //var random_boolean = Math.random() < 0.5;
    if (Math.random() < 0.5) {
      yp = nodeRadius;
      ysa = ys;
    } 
    else {
      yp = ys;
      ysa = yr;
    }

    x = randomNumber(xp, xsa); // Generar coordenada x aleatoria
    y = randomNumber(yp, ysa); // Generar coordenada y aleatoria

    xp = xsa;
    xsa = xsa + xs;

    if ( xsa > xr && xsa <= canvas.width ) {
      xsa = xr;
    }

    if ( xsa > xr && xsa < canvas.width ) {
      xp = nodeRadius;
      xsa = xs;
    }    

    delay = generarRetardo(); // Retardo aleatorio para simular congestión
    nodos.push(new Nodo(i, x, y, delay)); // Generar un nuevo nodo y añadirlo a la lista de nodos de la red
  }
```
### Resultado

Con este cambio conseguimos que la mayoría de las veces, los nodos estén más separados y que no se solapen.

![](https://github.com/jesusgpa/2023-2024-CSAAI/raw/main/L13/Images/nodos-03.png)

## Una red más realista

Conectar los nodos de manera aleatoria ha estado bien para comenzar.

Pero no nos queda una red realista, o lógica. Lo normal es enlazar un nodo con los nodos más cercanos.

También estaría bien, que el peso de cada conexión fuese la distancia entre los nodos.

Y sería más claro si evitamos nodos doblemente enlazados. Aunque esto puede hacer que algunas rutas no sean las que esperamos, ya verás por qué lo digo.

### javascript: Nodos más sofisticados

Para poder hacer lo que nos hemos propuesto necesitamos nodos más inteligentes, necesitamos la siguiente funcionalidad:

* Saber si un nodo está conectado a otro.
* Calcular la distancia entre dos nodos.
* Encontrar el nodo más alejado.
* Encontrar el nodo más cercano.

Ok, vamos paso a paso.


### Nuevo método de la clase Nodo: **isconnected**

Recibe como parámetro el id del nodo para comprobar si el nodo está en nuestro array de conexiones.

Y devuelve true si está en la lista de conexiones, y false si no lo está.

La dificultad de este método está en recorrer una lista de objetos conexión, y que cada uno contiene un nodo y un peso.

Si tenemos clara la estructura de datos que estamos utilizando, es sencillo implementar la funcionalidad para encontrar lo que buscamos.

```js
  // Método para saber si un nodo está en la lista de conexiones de otro
  isconnected(idn) {

    let isconnected = false;

    this.conexiones.forEach(({ nodo: conexion, peso }) => {      
      if (idn == conexion.id) {
        //console.log("id nodo conectado:" + conexion.id);
        isconnected = true;
      }      
    });
    
    return isconnected;
  }
```

### Nuevo método de clase Nodo: **node_distance**

Si le pasamos las coordenadas (x,y) de otro nodo de la red, nos devuelve la distancia.

```js
  // Método para saber la distancia entre dos nodos
  node_distance(nx, ny) {

    var a = nx - this.x;
    var b = ny - this.y;
        
    return Math.floor(Math.sqrt( a*a + b*b ));

  }
```

### Nuevo método de clase Nodo: **far_node**

Si le pasamos una lista de nodos, es capaz de encontrar el nodo más alejado.

Y devuelve un objeto que contiene la posición, el identificador del nodo y la distancia.

Esto es muy útil porque nos ahorra tiempo.

```js
  // Método para encontrar el nodo más alejado
  far_node( nodos ) {

    let distn = 0;
    let cnode = this.id;
    let distaux = 0;
    let pos = 0;
    let npos = 0;

    for (let nodo of nodos) {
      distaux = this.node_distance(nodo.x, nodo.y);
  
      if (distaux != 0 && distaux > distn) {
        distn = distaux;
        cnode = nodo.id;
        npos = pos;
      }

      pos += 1;
    }
  
    return {pos: npos, id: cnode, distance: distn,};

  }
```

### Nuevo método de clase Nodo: **close_node**

Si le pasamos una lista de nodos, es capaz de encontrar el nodo más cercano.

Y devuelve un objeto que contiene la posición, el identificador del nodo y la distancia.

Fíjate que para encontrar el nodo más cercano, partimos del más alejado y vamos iterando hasta encontrar el nodo más cercano, y que no es el propio nodo.

```js
  // Método para encontrar el nodo más cercano
  close_node( nodos ) {

    let far_node = this.far_node( nodos );
    let cnode = far_node.id;
    let distn = far_node.distance;
    let distaux = 0;
    let pos = 0;
    let npos = 0;    
  
    for (let nodo of nodos) {
      distaux = this.node_distance(nodo.x, nodo.y);
  
      if (distaux != 0 && distaux <= distn) {
        distn = distaux;
        cnode = nodo.id;
        npos = pos;
      }

      pos += 1;
    }
  
    return {pos:npos, id: cnode, distance: distn,}
  
  }
```

## Resultado

Ejemplo 1

![](https://github.com/jesusgpa/2023-2024-CSAAI/raw/main/L13/Images/nodos-04.png)

Ruta mínima

![](https://github.com/jesusgpa/2023-2024-CSAAI/raw/main/L13/Images/nodos-05.png)

Ejemplo 2

![](https://github.com/jesusgpa/2023-2024-CSAAI/raw/main/L13/Images/nodos-06.png)

Ruta mínima

![](https://github.com/jesusgpa/2023-2024-CSAAI/raw/main/L13/Images/nodos-07.png)

Ejemplo 3

![](https://github.com/jesusgpa/2023-2024-CSAAI/raw/main/L13/Images/nodos-08.png)

Ruta mínima

![](https://github.com/jesusgpa/2023-2024-CSAAI/raw/main/L13/Images/nodos-09.png)







## ¡A practicar!

Si no lo has hecho ya, practica con lo que hemos visto en esta sesión.


## Resumen de tareas propuestas

- [ ] Implementa los ejemplos de esta sesión y guárdalos en la carpeta P5

## Conclusiones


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