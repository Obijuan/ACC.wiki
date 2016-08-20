![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC1/ACC1-chip.png)

# ACC1: Apollo CPU Core 1

Ejecutando la primera instrucción

## Introducción
Partimos del [ACC0](https://github.com/Obijuan/ACC/wiki/ACC0), que almacena instrucciones en la **memoria ROM** y las muestra por los leds. Le añadimos una **unidad de control** para generar las **señales de control** necesarias para ejecutar una instrucción: **TCF**, que hace un salto incondicional. 

Además, el **ACC1** tiene dos **modos de funcionamiento**. En el **modo manual** las instrucciones se ejecutan cada vez que se aprieta el **pulsador SW1**. En el **modo automático**, se ejecutan de forma **temporizada** (cada 350ms por defecto), para poder ver en los leds lo que va ocurriendo.

Con el **pulsador SW2** se cambia de un modo a otro. El **modo actual** se indica por el **LED7**

## Objetivos

* Tener un **core mínimo** que pueda ejecutar su **primer programa** (un bucle infinito que no hace nada todavía)
* Aprender el **formato de las instrucciones** del AGC

## Teoría: Formato de instrucciones

TODO

## Resumen de instrucciones y directivas hasta el momento
TODO

## Descripción del ACC1
TODO

### Diagrama de bloques

El diagrama de bloques del ACC1 se muestra en la siguiente figura:

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC1/ACC1-diagram.png)

## ACC1 en Icestudio
El ACC1 en Icetudio se encuentra en el fichero **ACC1.ice**. Una vez abierto, tiene este aspecto:

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC1/ACC1-icestudio-main.png)

El **módulo MEM** contiene la **memoria ROM** y los **registros S y G**:

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC1/ACC1-icestudio-mem.png)

## ACC1 en Verilog

TODO

## Programas de pruebas

### test1.ags

### test2.ags

## Probando el ACC1

TODO

### Vídeo

## Sobre esta página

[[https://github.com/Obijuan/ACC/raw/master/wiki/inkscape-logo.jpg|width=50px]]  Todas las figuras están hechas con la herramienta libre [Inkscape](https://inkscape.org), en formato SVG

[[https://github.com/Obijuan/ACC/raw/master/wiki/freecad-logo.jpg|width=50px]] Las figuras 3D están hechas con la herramienta libre [FreeCAD](http://www.freecadweb.org/)

Las **fuentes** de todas las figuras están **disponibles** [en este repositorio](https://github.com/Obijuan/ACC/tree/master/hw/roadmap/11-ACC1/doc)
