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

El ACC1 está dividido en la **ruta de datos** y la **unidad de control**

### Diagrama de bloques

El diagrama de bloques del ACC1 se muestra en la siguiente figura:

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC1/ACC1-diagram.png)

### Ruta de datos

Se divide en dos partes. Una es la que permite **acceder a memoria y leer las instrucciones**. La otra es la que **implementa los modos de funcionamiento**

#### Acceso a memoria y lectura de instrucciones

Es similar a la del ACC0 salvo que la señal de **load** del **registro G** se controla con **la señal WG** proveniente de la unidad de control, y el **registro S** tiene una señal de **load** conectada a la **señal de control WS**.

Es la señal WS la que permite cargar S con un valor nuevo, y empezar a leer instrucciones desde otra dirección de memoria. Es decir, la señal de control WS es la que permite implementar la instrucción de salto TCF.

La **salida del registro G **está conectada a los **leds** (los 7 bits más significativos, igual que en el ACC0) para poder ver la instrucción que se está ejecutando o el dato al macenado. Además, los 12 bits de menor peso, correspondientes al **campo dirección** de la instrucción se llevan hasta el registro S, para cargar la nueva dirección si la instrucción es TCF. Los 3 bits de mayor peso (**campo opcode**) se introducen en la **unidad de control** para que ésta sepa **qué instrucción se tiene que ejecutar**. Si es TCF, se emite la señal WS para cargar la dirección del salto en el registro S. Si es otra intrucción, **se ignorará y se pasará a la siguiente**

#### Implementación de los modos de funcionamiento

Se usa un **flip-flop tipo T** para almacenar el **modo de funcionamiento**: 0-Automático y 1-Manual. Este flip-flop se cambia de estado al apretar el **pulsador SW2**

La unidad de control tiene una **entrada** (_next_) **para indicar cuándo pasar a la siguiente instrucción**. Por ella se introduce bien la **señal manual** proveniente del **pulsador SW1** o la **señal de un temporizador** que emite un pulso cada 350ms (por defecto). Un **multiplexor 2 a 1** selecciona una u otra señal según el **modo actual**

### Unidad de control

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC1/ACC1-control-unit-1.png)

La unidad de control tiene **2 entradas**:

* **opcode**: Los 3 bits que indican de qué instrucción se trata
* **next**: Indica cuándo se puede pasar a ejecutar la siguiente instrucción. Según el modo de funcionamiento, esta señal proviene bien del pulsador SW1 o bien de un temporizador

A partir de estas entradas, y del estado del controlador, genera las **3 señales de control**:

* **WG**: Escritura en el registro G (para almacenar la instrucción leída de memoria)
* **WS**: Escritura en el registro S (Para leer la instrucción de la dirección indicada)
* **INCS**: Incrementar el registro S para leer la instrucción de la siguiente dirección

La unidad de control se implementa mediante una **máquina de estados**

### Diagrama de estados

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC1/ACC1-control-unit-fsm.png)

La unidad de control tiene 4 estados. Por defecto, todas las señales de control están a 0. Inicialmente, en el estado de **Fetch**, el registro S está direccionando la memoria. En el siguiente cíclo de reloj se pasa al estado **READ_OP**, donde los datos ya están listos y se activa **la señal WG** para capturarlos en el **registro G**. En paralelo, se genera **la señal INCS** para incrementar la dirección actual y apuntar a la siguiente instrucción

En el siguiente ciclo se pasa al estado de **EXEC0** para ejecutar la intrucción. Si se trata de la **instrucción TCF**, se emite la **señal WS** para almacenar la nueva dirección desde donde leer la siguiente instrucción. Para el resto de instrucciones no se emite ninguna señal de control y se pasa al siguiente estado.

El último estado es **WAIT**. El controlador se queda esperando a que se active la **señal next** que indica cuándo pasar a la siguiente instrucción (e iniciar un ciclo nuevo). Esta señal viene o bien del pulador SW1 o bien del temporizador de 350ms. Cuando se activa next, se comienza un **ciclo nuevo** pasando a **FETCH** para leer la nueva instrucción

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
