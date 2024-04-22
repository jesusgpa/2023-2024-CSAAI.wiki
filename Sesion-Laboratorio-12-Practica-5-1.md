# Sesión Laboratorio 12: Práctica 5-1

* **Tiempo**: 2h
* **Fecha**: Jueves 25 de Abril de 2024
* **Objetivos de la sesión**:
  * Presentar la práctica 5
  * Aprender a acceder a los píxeles de las imágenes
  * Utilizar los filtros de imágenes para simular el tráfico en la red
  * Usar los deslizadores para simular los umbrales de carga en los nodos

## Contenido

* [Introducción](#introducci%C3%B3n)
* [Enunciado de la práctica 5 (ESPECIFICACIONES)](#enunciado-de-la-pr%C3%A1ctica-4-especificaciones)
* [¡A practicar!](#a-practicar)
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción


## Enunciado de la Práctica 5 (ESPECIFICACIONES)

Diseñar una aplicación en javascript que simula el envío de paquetes a través de internet.

Vamos a implementar una simulación muy básica.

## Diseñando la red

Para poder enviar paquetes de datos a través de la red, una de las cosas que necesitamos es conocer la red.

Vamos a empezar por generar una red de nodos conectados de manera aleatoria.


![](https://github.com/jesusgpa/2023-2024-CSAAI/raw/main/L12/Images/nodos-01.png)

### HTML: Controles y canvas

Vamos a necesitar un botón para generar la red de manera aleatoria tantas veces como queramos.

Además de un canvas para dibujar la red.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulación de envío de paquetes de datos</title>

    <link rel="stylesheet" href="net.css">

    <script src="net-06.js" defer></script>

</head>
<body>
    <div class="controls">
        <button id="btnCNet">Generar Red</button>
    </div>
    <canvas id="networkCanvas" width="800" height="400"></canvas>
</body>
</html>
```

### CSS: Algo de estilo

Vamos a añadir algunas reglas para visualizar el canvas y los controles, de momento un botón.

```css
canvas {
  border: 1px solid black;
}

.controls {
  display: flex;
  gap: 20px;
  margin-bottom: 20px;
}

button {
  background: #282A3A;
  color: #FFF;
  border-radius: 2px;
  padding: 10px 20px;
  border: 0;
  cursor: pointer;
  font-family: Fredoka;
  font-size: 18pt;
}
```

### JS: Vamos con la funcionalidad

Para empezar vamos a necesitar algunas variables para trabajar.

```js
// Variables de trabajo
const canvas = document.getElementById('networkCanvas');
const ctx = canvas.getContext('2d');

let redAleatoria;

const nodeRadius = 20;
const numNodos = 5;
const nodeConnect = 2

// Localizando elementos en el DOM
const btnCNet = document.getElementById("btnCNet");
```

Además de una clase de tipo nodo, donde almacenaremos la información de cada nodo de la red.

```js
// Clase para representar un nodo en el grafo
class Nodo {

  constructor(id, x, y, delay) {
    this.id = id; // Identificador del nodo
    this.x = x; // Coordenada X del nodo
    this.y = y; // Coordenada Y del nodo
    this.delay = delay; // Retardo del nodo en milisegundos
    this.conexiones = []; // Array de conexiones a otros nodos
  }
  
  // Método para agregar una conexión desde este nodo a otro nodo con un peso dado
  conectar(nodo, peso) {
    this.conexiones.push({ nodo, peso });
  }

}
```

Ahora viene la parte en la que generamos los nodos de la red, y a cada uno le asignamos una congestión (retardo) aleatorio.

```js
// Función para generar una red aleatoria con nodos en diferentes estados de congestión
function crearRedAleatoriaConCongestion(numNodos, numConexiones) {
  
  const nodos = [];
  let x = 0, y = 0, delay = 0;
  let nodoActual = 0, nodoAleatorio = 0, pickNode = 0, peso = 0;

  // Generamos los nodos
  for (let i = 0; i < numNodos; i++) {
    x = Math.random() * canvas.width; // Obtenemos un valor aleatorio para la coordenada x del nodo
    y = Math.random() * canvas.height; // Obtenemos un valor aleatorio para la coordenada y del nodo
    delay = generarRetardo(); // Retardo aleatorio para simular congestión
    nodos.push(new Nodo(i, x, y, delay)); // Generar un nuevo nodo y añadirlo a la lista de nodos de la red
  }

  // Conectamos los nodos
  for (let i = 0; i < numNodos; i++) {
    nodoActual = nodos[i];
    for (let j = 0; j < numConexiones; j++) {
      pickNode = Math.floor(Math.random() * numNodos);
      nodoAleatorio = nodos[pickNode];
      peso = Math.random() * 100; // Peso aleatorio para simular la distancia entre nodos
      nodoActual.conectar(nodoAleatorio, peso);
    }
  }

  return nodos;
}
```
La función para obtener un valor aleatorio de retardo es la siguiente:

```js
// Función para generar un retardo aleatorio entre 0 y 1000 ms
function generarRetardo() {
  return Math.random() * 1000;
}
```

Además tendremos otra función para dibujar la red.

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
    });
  });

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
    ctx.fillText(nodo.id, nodo.x, nodo.y + 5);
  });
}
```
Y por último, necesitamos una función de callback para el botón de generar la red.

```js
// Función de calback para generar la red de manera aleatoria
btnCNet.onclick = () => {

  // Generar red de nodos con congestión creada de manera aleatoria redAleatoria
  // Cada nodo tendrá un delay aleatorio para simular el envío de paquetes de datos
  redAleatoria = crearRedAleatoriaConCongestion(numNodos, nodeConnect);

  // Limpiamos el canvas
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  // Dibujar la red que hemos generado
  drawNet(redAleatoria);

}
```


### El resultado

Si todo ha salido bien, debes ver algo como lo que se ve en la imagen a continuación.

Cada vez que pulsamos en generar red se genera y dibuja una nueva red de nodos.

![](https://github.com/jesusgpa/2023-2024-CSAAI/raw/main/L12/Images/nodos-02.png)


## Con más información 

Si te fijas, estamos asignado un retardo aleatorio a cada nodo de la red, pero no lo estamos mostrando.

Eso nos impide ver por dónde enviaríamos los paquetes de datos conociendo el retardo en cada nodo.

Por eso estaría bien mostrar el retardo de cada nodo cuando lo pintamos.

Además, de vez en cuando uno o varios nodos quedan situados en los bordes del canvas y no los podemos visualizar bien.

Vamos a ver como se puede solucionar.

### JS: Todo pasa en javascript

Para conseguir el efecto que buscamos no hay que tocar el html ni el css, todo pasa en javascript.

Como voy a mostrar más información, voy a pasar el valor de la constante **nodeRadius** de 20 a 40.

Además voy a añadir una nueva constante **nodeRandomDelay** que voy a utilizar en la generación del retardo aleatorio, porque así podré cambiar el valor máximo de retardo con facilidad.

```js
const nodeRadius = 40;
const nodeRandomDelay = 1000;
```

En lugar de utilizar un máximo para generar la coordenadas x, y de cada nodo, voy a elegir las coordenadas dentro de un rango de valores.

De esta manera conseguiré que los valores x e y de cada nodo estén alejados de los bordes del canvas.

Para conseguirlo tengo que modificar la función **crearRedAleatoriaConCongestion** de la siguiente manera:

```js
  // Generamos los nodos
  for (let i = 0; i < numNodos; i++) {
    x = randomNumber(nodeRadius, (canvas.width - nodeRadius)); // Generar coordenada x aleatoria
    y = randomNumber(nodeRadius, (canvas.height - nodeRadius)); // Generar coordenada y aleatoria
    delay = generarRetardo(); // Retardo aleatorio para simular congestión
    nodos.push(new Nodo(i, x, y, delay)); // Generar un nuevo nodo y añadirlo a la lista de nodos de la red
  }
```

Además de añadir una nueva función para calcular un valor aleatorio dentro un rango de valores (mínimo, máximo):

```js
// Generar un número aleatorio dentro de un rango
function randomNumber(min, max) {
  return Math.floor(Math.random() * (max - min) + min);
}
```
Y por último, hay que cambiar un poco la función **drawNet** para que muestre algo más de información, en concreto, el número de nodo y el delay.

Eso lo conseguiremos con la siguiente modificación:

```js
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
```

No te olvides de utilizar la nueva constante **nodeRandomDelay** en la función **generarRetardo**:

```js
// Función para generar un retardo aleatorio entre 0 y 1000 ms
function generarRetardo() {
  return Math.random() * nodeRandomDelay;
}
```

Ahora sí, ya está todo.

### El resultado final.

Si todo ha salido bien, ahora debes visualizar así tu red.

![](https://github.com/jesusgpa/2023-2024-CSAAI/raw/main/L12/Images/nodos-03.png)


Este el código javascript con todos los cambios aplicados:

```js
// Variables de trabajo
const canvas = document.getElementById('networkCanvas');
const ctx = canvas.getContext('2d');

let redAleatoria;

const nodeRadius = 40;
const numNodos = 5;
const nodeConnect = 2;
const nodeRandomDelay = 1000;

// Localizando elementos en el DOM
const btnCNet = document.getElementById("btnCNet");


// Clase para representar un nodo en el grafo
class Nodo {

  constructor(id, x, y, delay) {
    this.id = id; // Identificador del nodo
    this.x = x; // Coordenada X del nodo
    this.y = y; // Coordenada Y del nodo
    this.delay = delay; // Retardo del nodo en milisegundos
    this.conexiones = []; // Array de conexiones a otros nodos
  }
  
  // Método para agregar una conexión desde este nodo a otro nodo con un peso dado
  conectar(nodo, peso) {
    this.conexiones.push({ nodo, peso });
  }

}
  
// Función para generar una red aleatoria con nodos en diferentes estados de congestión
function crearRedAleatoriaConCongestion(numNodos, numConexiones) {
  
  const nodos = [];
  let x = 0, y = 0, delay = 0;
  let nodoActual = 0, nodoAleatorio = 0, pickNode = 0, peso = 0;

  // Generamos los nodos
  for (let i = 0; i < numNodos; i++) {
    x = randomNumber(nodeRadius, (canvas.width - nodeRadius)); // Generar coordenada x aleatoria
    y = randomNumber(nodeRadius, (canvas.height - nodeRadius)); // Generar coordenada y aleatoria
    delay = generarRetardo(); // Retardo aleatorio para simular congestión
    nodos.push(new Nodo(i, x, y, delay)); // Generar un nuevo nodo y añadirlo a la lista de nodos de la red
  }

  // Conectamos los nodos
  for (let i = 0; i < numNodos; i++) {
    nodoActual = nodos[i];
    for (let j = 0; j < numConexiones; j++) {
      pickNode = Math.floor(Math.random() * numNodos);
      nodoAleatorio = nodos[pickNode];
      peso = Math.random() * 100; // Peso aleatorio para simular la distancia entre nodos
      nodoActual.conectar(nodoAleatorio, peso);
    }
  }

  return nodos;
}

// Función para generar un retardo aleatorio entre 0 y 1000 ms
function generarRetardo() {
  return Math.random() * nodeRandomDelay;
}

// Generar un número aleatorio dentro de un rango
function randomNumber(min, max) {
  return Math.floor(Math.random() * (max - min) + min);
}

// Dibujar la red en el canvas
function drawNet(nnodes) {
  // Dibujamos las conexiones entre nodos
  nnodes.forEach(nodo => {
    nodo.conexiones.forEach(({ nodo: conexion, peso }) => {
      ctx.beginPath();
      ctx.moveTo(nodo.x, nodo.y);
      ctx.lineTo(conexion.x, conexion.y);
      ctx.stroke();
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

// Función de calback para generar la red de manera aleatoria
btnCNet.onclick = () => {

  // Generar red de nodos con congestión creada de manera aleatoria redAleatoria
  // Cada nodo tendrá un delay aleatorio para simular el envío de paquetes de datos
  redAleatoria = crearRedAleatoriaConCongestion(numNodos, nodeConnect);

  // Limpiamos el canvas
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  // Dibujar la red que hemos generado
  drawNet(redAleatoria);

}
```

## El camino más corto: Dijkstra

[Algoritmo de Dijkstra](https://es.wikipedia.org/wiki/Algoritmo_de_Dijkstra)

<!--

La idea es simular el envío de una imagen a través de internet de un emisor a un receptor.

Para eso tendrá que atravesar la red y por eso sufrirá un determinado retardo.

Asumiremos que el retardo es constante durante toda la transmisión.

Que el retardo va a depender de el número de nodos a atravesar que será un número comprendido entre 3 y 8.

Y el retardo en cada nodo que podrá ser un número comprendido entre 1ms y 5ms.

Con estos dos valores obtendremos un valor de retardo medio que nos servirá para actualizar nuestra simulación.

![](https://github.com/jesusgpa/2022-2023-CSAAI/raw/main/L12/Images/sim-net-01.png)
-->




## ¡A practicar!

Si no lo has hecho ya, practica con los ejercicios propuestos en esta sesión.


Da los últimos retoques añadiendo estilo y dejando la interfaz un poco más bonita.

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