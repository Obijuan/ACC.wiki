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

## Formato de instrucciones

Las **instrucciones del AGC tiene 15 bits**. El formato principal  de las instrucciones está formado por dos campos. Los 3 bits más significativos contienen el **código de operación** (_opcode_) que determina qué instrucción es. Los 12 siguientes almacenan la **dirección de memoria** sobre la que actúa la instrucción

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC1/ACC1-instruction-format.png)

## Resumen de instrucciones y directivas del ACC1

En las siguientes tablas se resumen las **instrucciones** y **directivas** del ensamblador que podemos usar con el **ACC1**. Según vayamos avanzando en los siguientes cpus (ACC2, ACC3, etc) la iremos ampliando

### Directivas del ensamblador

| Nombre       |  Descripción   |  Ejemplo 
|--------------|----------------|--------------
| **SETLOC**  k12 | Establecer la dirección de la siguiente instrucción. k12 es una dirección de 12 bits en **octal** | _SETLOC_ 4000 
| **OCT** k15   | Definir un dato de 15 bits, en octal. Para que se almacene en memoria  | _OCT_ 67705 

La directiva **SETLOC** la usamos para indicar la dirección de comienzo del programa, que siempre es la 4000 en octal (0x800). La directiva **OCT** nos permite definir datos que se quedan almacenados en la memoria ROM

### Instrucciones

| Nombre  | Opcode | Descripción | Ejemplo | Código máquina ej. (octal)
|---------|--------|-------------|---------|-------------------
| **TCF** k12 | 1      | Salto incondicional a la dirección k12 | _TCF_ loop | 10000 + loop
| **NOOP** | 1         | No hacer nada. Sólo se consumen ciclos de reloj | NOOP | 10000 + dir_act + 1

La instrucción **TCF** (_Transfer Control Fixed_) realiza un **salto** a la dirección indicada, y continúa ejecutando las instrucciones que hay a partir de esa dirección. 

La instrucción **NOOP** no hace nada, salvo **consumir ciclos de cpu**. Luego se continúa con la ejecución de la siguiente instrucción. La instrucción NOOP es en realidad la misma que TCF. Lo que se hace es un salto a la siguiente dirección. Si noop se encuentra en la 4000 (en octal), sería equivalente a la instrucción TCF 4001.

Es el ensamblador es que realiza esta sustitución, por lo que la CPU sólo tiene implementada TCF

## Descripción del ACC1

**ACC1 = ACC0 + Unidad de control + Modo automático**

El ACC1 es un ACC0 al que se le ha añadido una **unidad de control** que genera 3 señales de control:
* s

### Diagrama de bloques

El diagrama de bloques del ACC1 se muestra en la siguiente figura:

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC1/ACC1-diagram.png)

### Ruta de datos

TODO

### Unidad de control

TODO

### Modos de funcionamiento

TODO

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
