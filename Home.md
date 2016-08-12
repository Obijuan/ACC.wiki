![](https://github.com/Obijuan/ACC/raw/master/wiki/Agc_view.jpg)

# ACC (Apollo CPU Core)

Una CPU sintetizable en **FPGAs libres**, descrita en **Verilog**, basada en la utilizada en el **ordenador de navegación** del **Apollo XI** en su aterrizaje en la luna

## Introducción

| [Módulo de Mando](https://es.wikipedia.org/wiki/M%C3%B3dulo_de_mando_y_servicio) | [Módulo lunar](https://es.wikipedia.org/wiki/M%C3%B3dulo_lunar)
|-----------------|----------
| [[https://github.com/Obijuan/ACC/raw/master/wiki/Apollo_CSM_lunar_orbit.jpg|width=300px]] | [[https://github.com/Obijuan/ACC/raw/master/wiki/5927_NASA.jpg|width=240px]]

El **ordenador de navegación** del [Apollo XI](https://es.wikipedia.org/wiki/Apolo_11)
(AGC) es el que controlaba la orientación y navegación del [Módulo de Mando](https://es.wikipedia.org/wiki/M%C3%B3dulo_de_mando_y_servicio) y del [Módulo lunar](https://es.wikipedia.org/wiki/M%C3%B3dulo_lunar). Había por tanto dos AGC independientes en cada misión apollo.

## Motivación
¿No sería genial hacerte un **robot** que use la **CPU del Apollo**? ¿O usarla como **controlador** para alguno de tus proyectos? ¿Quieres **aprender** cómo se programa la CPU que guió la **primera nave que aterrizó en la luna**? Esto es posible usando **FPGAs**

**Si con esta CPU lograron que el apollo navegase hasta la luna, seguro que es posible usarlo para hacer un robot siguelíneas :-D**

## Qué es ACC

El ACC (Apollo CPU Core) es una **implementación simplificada del AGC**, en **Verilog**, y que se pueda **sintetizar en FPGAs libres**. No es una réplica exacta, ni incluye toda su funcionalidad ni todas sus intrucciones del AGC. La idea es que se pueda programar utilizando un **subconjunto de las instrucciones originales**, y que se pueda usar para **nuestros proyectos de makers**

El ACC en realidad es un **microcontrolador**: contiene en su interior la CPU, la memoria y algunos periféricos

## Familia ACC: Aprendiendo paso a paso

Iremos implementando el ACC poco a poco, mediante versiones simplificadas que nos permitirán ir aprendiendo los detalles y poniendo a punto las herramientas

| Documentación ACC   |  Descripción
|---------------------|--------------
|                     |



### ACC0

* **Descripción**: Versión **Hola mundo** de toma de contacto. Es una memoria **ROM de 2K** con el **registro S** para su direccionamiento y el **registro G** (de 15 bits) para la carga de las instrucciones. Los  7 bits más significativos de cada palabra se muestran por los leds de la [tarjeta Icezum](https://github.com/FPGAwars/icezum/wiki). El botón SW1 se usa para incrementar la dirección y el SW2 para decrementarla

* **Objetivo**: Poner a punto las **herramientas software** para programar el ACC. Tener un primer contacto con el mapa de memoria. Tocar el hardware real desde el primer momento sintentizándolo en **FPGAs libres** y jugando con él.

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC0-diagram.png)

Work in progress

### ACC1

## Historia
TODO

## Autor
* Juan González-Gomez (Obijuan)

## Licencia
* **Código**: [licencia GPL](https://github.com/Obijuan/ACC/blob/master/LICENSE)
* **El resto de material**: Imágenes, textos, diagramas, vídeos... [ Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

| Código | Resto material
|------|------
| [[https://github.com/Obijuan/ACC/raw/master/wiki/gnu-gpl.png|width=150px]]  | [[https://github.com/Obijuan/ACC/raw/master/wiki/attribution-share-alike-creative-commons-license.png|width=150px]]

## Más información

Recopilación de informacion sobre la CPU del Apollo XI

* [Computador de Navegación del Apollo](https://es.wikipedia.org/wiki/Apollo_Guidance_Computer) (Wikipedia)
* [Módulo de Mando](https://es.wikipedia.org/wiki/M%C3%B3dulo_de_mando_y_servicio) (Wikipedia)
* [Módulo lunar](https://es.wikipedia.org/wiki/M%C3%B3dulo_lunar) (Wikipedia)
* [Apollo XI](https://es.wikipedia.org/wiki/Apolo_11) (Wikipedia)

## Créditos

* [Imagen Computador de navegación](https://commons.wikimedia.org/w/index.php?curid=3984038): Wikimedia Commons, Dominio público.
* [Imagen Módulo de mando](https://commons.wikimedia.org/w/index.php?curid=243484) De NASA, Dominio público.
* [Imagen módulo lunar](https://commons.wikimedia.org/w/index.php?curid=31907) De Neil Armstrong - NASA Apollo. Prepared and restored by Kipp Teague., Dominio público.
