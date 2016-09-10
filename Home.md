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

## Vídeo de presentación

VideoBlog 23: ACC: Apollo CPU  Core. Vídeo en Youtube (pinchar en la imagen)

[![Click to see the youtube video](http://img.youtube.com/vi/2PzKB2mfwoU/0.jpg)](https://www.youtube.com/watch?v=2PzKB2mfwoU&index=23&list=PLmnz0JqIMEzVo7w2pv6Q04QgRaBTkqR30)

## Qué es ACC

El ACC (Apollo CPU Core) es una **implementación simplificada del AGC**, en **Verilog**, y que se pueda **sintetizar en FPGAs libres**. No es una réplica exacta, ni incluye toda su funcionalidad ni todas sus intrucciones. La idea es que se pueda programar utilizando un **subconjunto de las instrucciones originales**, y que se pueda usar para **nuestros proyectos de makers**

El ACC en realidad es un **microcontrolador**: contiene en su interior la CPU, la memoria y algunos periféricos

## Familia ACC: Aprendiendo paso a paso

Iremos implementando el ACC poco a poco, mediante versiones simplificadas que nos permitirán ir aprendiendo los detalles y poniendo a punto las herramientas

| Documentación ACC   |  Descripción
|---------------------|--------------
|  [ACC0](https://github.com/Obijuan/ACC/wiki/ACC0) | Versión "Hola Mundo". Memoria **ROM de 2K** con **registro S** para su direccionamiento y **Registro G** (15 bits) para lectura de instrucciones
|  [ACC1](https://github.com/Obijuan/ACC/wiki/ACC1)   |  **Unidad de control** que le permite ejecutar las instrucciones **TCF** (salto incondicional) y **NOOP** (no operación). Modo de ejecución automático y manual, seleccionable mediante pulsador
|  [ACC2](https://github.com/Obijuan/ACC/wiki/ACC2)  | Incorpora **registro A** (15 bits). Instrucción **CA** para cargar un dato almacenado en memoria en el acumulador A
|  ACC3  | Por definir
|  ACC4  | Por definir
|  ....  | ....

## Historia
(Más recientes primero)

* **2016/Agosto/30**: Publican el enlace a la wiki del ACC en el [resumen de links de Evil Mad Scientist](http://www.evilmadscientist.com/2016/linkdump-august-2016/)

* **2016/Agosto/23**: [VideoBlog 23: ACC: Apollo CPU Core](https://www.youtube.com/watch?v=2PzKB2mfwoU&index=23&list=PLmnz0JqIMEzVo7w2pv6Q04QgRaBTkqR30)

* **2016/Agosto/22**: Publicado el ACC1

* **2016/Agosto/16**: Publicado el ACC0

* **2016/Julio/29**: Empecé a buscar más información y preparé mi ebook para leer durante las vacaciones: [Enlace al tuit](https://twitter.com/Obijuan_cube/status/759055140586459136)

* **2016/Julio/26**: Después de terminar la migración de la Icezum Alhambra a Kicad, se me metió en la cabeza la idea de hacer el micro del apollo en Verilog: [Enlace al tuit](https://twitter.com/Obijuan_cube/status/757993078200340481)

* **2016/Julio/09**: [Noticia sobre la publicación del código fuente del apollo en Github](http://qz.com/726338/the-code-that-took-america-to-the-moon-was-just-published-to-github-and-its-like-a-1960s-time-capsule/)

* **2016/Julio/07**: [Código subido al repo de github](https://github.com/chrislgarry/Apollo-11)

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
* [Noticia sobre la publicación del código fuente del apollo en Github](http://qz.com/726338/the-code-that-took-america-to-the-moon-was-just-published-to-github-and-its-like-a-1960s-time-capsule/)
* [Repositorio del software del Apollo en github](https://github.com/chrislgarry/Apollo-11)
* [VirtualAGC: Apollo Guidance Computer Software](https://github.com/rburkey2005/virtualagc). Herramientas para trabajar con la cpu del Apollo (Toolchain)
* [Implementacion del AGC en Verilog](https://github.com/donnaware/AGC), para FPGAs privativas de Alterna
* [Ibiblio: AGC home page](http://www.ibiblio.org/apollo/). Muchísima información con todos los detalles para construir una réplica del AGC
* [Ibliblio:AGC assembly language manual](http://www.ibiblio.org/apollo/assembly_language_manual.html). Manual del lenguaje ensamblador del AGC
* [Documentación sobre la réplica del AGC de John Pultorak](http://klabs.org/history/build_agc/)
* [A Glimpse into the Apollo Guidance Computer](https://medium.com/@borja/a-glimpse-into-the-apollo-guidance-computer-8ee06e5e1a5c#.ft8z0kz6q). Entrada en el blog de un profesor de la universidad de Chicago, sobre el AGC
* [Cápcula del Apollo 11 escaneada en 3D](http://3d.si.edu/apollo11cm/index.php). Paseo virtual

## Créditos

* [Imagen Computador de navegación](https://commons.wikimedia.org/w/index.php?curid=3984038): Wikimedia Commons, Dominio público.
* [Imagen Módulo de mando](https://commons.wikimedia.org/w/index.php?curid=243484) De NASA, Dominio público.
* [Imagen módulo lunar](https://commons.wikimedia.org/w/index.php?curid=31907) De Neil Armstrong - NASA Apollo. Prepared and restored by Kipp Teague., Dominio público.
