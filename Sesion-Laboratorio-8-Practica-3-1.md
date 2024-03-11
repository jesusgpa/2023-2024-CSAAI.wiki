# Sesión Laboratorio 8: Práctica 3-1

* **Tiempo**: 2h
* **Fecha**: Martes, 21 de Marzo de 2023
* **Objetivos de la sesión**:
  * Enunciado de la práctica 3 tiro parabólico
  * Practicar con las animaciones: bola rebotando

## Contenido

* [Introducción](#introducci%C3%B3n)
* [Enunciado de la práctica 3 ](#enunciado-de-la-pr%C3%A1ctica-3-especificaciones)  
  * [Mejoras](#mejoras)
* [¡A practicar!](#a-practicar)
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Para practicar con la **generación de animaciones** vamos a implementar un tiro parabólico.

Intentaremos alcanzar un objetivo lanzando un proyectil que seguirá un [movimiento parabólico](https://es.wikipedia.org/wiki/Movimiento_parab%C3%B3lico).

## Enunciado de la Práctica 3 (ESPECIFICACIONES)

Programar en **javascript**, en el navegador, un tiro parabólico siguiente los requisitos de la entrega que encontrarás en el aula virtual. 

Deberás incluir en el fichero **README.md** de la práctica 3 un **manual de usuario básico** indicando el funcionamiento de tu juego e **indicando explícitamente** las **mejoras** que has introducido

El juego deberá está accesible desde la URL: **https://TU-USUARIO-GITHUB.github.io/2022-2023-CSAAI-Practicas/P3/** 

### Mejoras

Puedes introducir las mejoras adicionales que consideres necesarias. 

Algunas propuestas de mejora son:

* Lanzar el proyectil al apretar la **tecla espacio**.
* Limitar el número de intentos a 3 y actualizar el número de intentos cada vez que fallamos. 
* Llevar un marcador de puntuación que suma puntos en función del intento y resta cuando fallamos.
* Añadir sonidos para el impacto, el lanzamiento o el fallo.
* Limitar el número de intentos también en el tiempo con un cronómetro.
* Imágenes para el fondo y cada uno de los elementos.

No hay límite para la imaginación, solo asegurate de cumplir con los requisitos básicos.

Aunque por desgracia vivimos una situación de conflicto, y si quieres darle un aire más bélico está ok, también puedes ser reivindicativo, o utilizar el humor.

También nos podemos expresar con la tecnología.

<!-- 
## Introducción

Para practicar la **generación de animaciones** vamos a implementar un videojuego retro sencillo: una versión del [Breakout](https://en.wikipedia.org/wiki/Breakout_(video_game)), creado por Atari en 1976.

En [este vídeo de youtube](https://www.youtube.com/watch?v=hW7Sg5pXAok) puedes ver en funcionamiento el juego original. 

Está influenciado por el [Pong](https://es.wikipedia.org/wiki/Pong), uno de los primeros videojuegos.

[![Click to see the youtube video](http://img.youtube.com/vi/hW7Sg5pXAok/0.jpg)](https://www.youtube.com/watch?v=hW7Sg5pXAok)

El jugador mueve una **raqueta** horizontalmente, que golpea una **pelota** que rebota en las paredes y rompe unos **ladrillos** situados en la parte superior.

## Enunciado de la Práctica 3 (ESPECIFICACIONES)

Programar en **javascript**, en el navegador, una versión del juego retro **Breakout**. 

La raqueta se debe mover con las **flechas** del teclado. 

Al apretar la **tecla espacio** aparecerá la pelota y comenzará la partida. 

En esta **versión básica** el ángulo de rebote de la pelota sobre la raqueta se puede dejar constante (por ejemplo a 45 grados).

Deberá haber al menos **9 columnas** de ladrillos, de al menos **5 filas** cada una (un mínimo de 45 ladrillos). 

La puntuación de cada ladrillo será de 1 (en este versión básica). 

Se dispondrá en total de 3 vidas. 

Cada vez que no se consiga golpear la bola el jugador perderá una vida. 

En la parte superior debe figurar la puntuación y el número de vidas que quedan.

En esta versión básica, no hace falta que tenga sonido.

Deberás incluir en el fichero **README.md** de la práctica 3 un **manual de usuario básico** indicando el funcionamiento de tu juego e **indicando explícitamente** las **mejoras** que has introducido

El juego deberá está accesible desde la URL: **https://TU-USUARIO-GITHUB.github.io/2020-2021-CSAAI-Practicas/P3/** 

### Mejoras

Puedes introducir las mejoras adicionales que consideres necesarias. 

Algunas propuestas de mejora son:

* Añade los sonidos para la destrucción de los ladrillos.
* Puntuación variable de los ladrillos: Los situados más arriba tendrán puntuaciones mayores que los de las primeras filas.
* Cambio del ángulo de rebote: posibilidad de que la pelota salga de la raqueta con un ángulo diferente al de entrada, dependiendo de la parte de la raqueta en la que choque o de la velocidad vertical de la raqueta.
* Velocidad y ángulo aleatorios de la bola en el saque: Al sacar, tanto el ángulo como la velocidad de la bola serán aleatorios (dentro de un rango), haciendo el saque más impredecible.
* Añadir un cronómetro de la duración del juego: Al sacar se pone en marcha. Con cada vida perdida se para.
* ¿Se te ocurren otras mejoras? ¡Adelante! ¡Usa tu creatividad para añadir nuevas funcionalidades a tu juego retro!

## ¡A practicar!

-->

Para **orientarte** en el diseño de la práctica 3 se proponen las siguientes actividades:

Si no los has hecho ya en clase.

Haz desde cero todos los **ejemplos** mostrados en la [Sesión 6 de Teoría: Animaciones 2D](https://github.com/jesusgpa/2022-2023-CSAAI/wiki/Sesion-6-Animaciones). 

Asegúrate de probarlos y entenderlos. 

Guárdalos en el **directorio P3/S6** de tus prácticas. 

Si los subes al repositorio serán la prueba objetiva de que has estado trabajando.

<!--
* Haz los siguientes ejercicios para practicar y pensar sobre la práctica. Guárdalos en el **directorio P3/L8**. Dale los nombres que consideres.

### Ejercicio 1: Escenario

Implementa funciones para dibujar el escenario: Los puntos, las vidas, los ladrillos, la raqueta, la bola... Así te harás una idea de cómo va quedando y practicarás con el canvas.

### Ejercicio 2: Bola rebotando

En este escenario inicial, implementa la animación de una bola que rebote en las paredes. De momento haz que sólo rebote en las paredes límites del juego (ni en los ladrillos ni en la raqueta).

### Ejercicio 3: Saque con un botón de start

Añade un botón de saque que inicie el movimiento de la bola y elimina el rebote en la parte inferior. Puedes hacer que inicialmente la bola arranque hacia arriba. Cuando la bola alcance la parte inferior se vuelve al punto inicial: hasta que no se pulse el botón no se lanza la siguiente bola. Piensa en cómo programar este comportamiento.

### Ejercicio 4: Botones de movimiento de la raqueta

Añade un par de botones que te permitan mover la raqueta con ellos (más adelante lo moveremos con las teclas, pero de momento hazlo con los botones que ya sabes manejar). ¿Eres capaz de implementar el rebote de la bola en la raqueta? ¡Inténtalo! ¡Piénsalo!

### Ejercicio 5: Contador de vidas

Modifica el ejemplo anterior para que cada vez que la bola rebase la parte inferior se decremente el contador de vidas en 1, y se dibuje en la pantalla 

## Resumen de tareas a realizar

- [ ] Haz los ejemplos de la [Sesión 6 de Teoría: Animaciones 2D](https://github.com/jesusgpa/2022-2023-CSAAI/wiki/Sesion-6-Animaciones) en P3/S6
- [ ] Súbelos al repo y compruébalos desde el ordenador y el teléfono móvil
<!-- - [ ] Haz los ejercicios del 1 al 5 propuestos en esta sesión (L8). Súbelos con los nombres que quieras al directorio P3/L8 -->
- [ ] Con lo que llevas hecho, piensa cómo podrías implementar cada uno de los elementos del juego.


## Conclusiones

Ya sabemos **hacer animaciones** en javascript, y tenemos una ligera idea de cómo usarlas para crear un juego sencillo. 

Pintar en el canvas ya no tiene secretos...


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