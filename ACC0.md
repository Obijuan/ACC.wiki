# ACC0: Apollo CPU Core 0

Toma de contacto

## Introducción

Versión **Hola mundo** de toma de contacto. Es una memoria **ROM de 2K** con el **registro S** para su direccionamiento y el **registro G** (de 15 bits) para la carga de las instrucciones. Los  7 bits más significativos de cada palabra se muestran por los leds de la [tarjeta Icezum](https://github.com/FPGAwars/icezum/wiki). El botón SW1 se usa para incrementar la dirección y el SW2 para decrementarla

## Objetivos

Poner a punto las **herramientas software** para programar el ACC. Tener un primer contacto con el mapa de memoria. Tocar el hardware real desde el primer momento sintentizándolo en **FPGAs libres** y jugando con él.

## Memoria en el AGC

El **bus de direcciones** del AGC es de **12 bits**, lo que permite direccionar hasta **4K**. El mapa de memoria se divide en **4 bloques de 1K**. De ellos, el bloque 0 es de memoria RAM y los 3 siguientes de memoria ROM. 

El tamaño de las **palabras** es de **16 bits**, aunque el bit más significativo contiene un **bit de paridad** para detectar errores, por lo que las instrucciones tienen un **tamaño efectivo de 15 bits**

Al arrancar, el AGC empieza a ejecutar el código que se encuentra en la *dirección 0x800*  (ó 4000 en octal)

## Descripción del ACC0

Empezamos a diseñar nuestro micro con una **memoria ROM de 2K** y **16 bits de datos**, mapeada a partir de la **dirección 0x800** (dirección de arranque).  Esta memoria se direcciona mediante el **registro S**, de **12 bits**, que tiene dos entradas de control: **inc** y **dec**, que permiten incrementar la dirección o decrementarla en 1 unidad, según la señal que está activada:

| inc  |  dec  |  Acción en registro S
|------|-------|------------------------
|  0   |   0   |  Sin modificación
|  1   |   0   |  Incremento en una unidad
|  0   |   1   |  Decremento en una unidad
|  1   |   1   |  Incrento en una unidad (inc tiene prioridad sobre dec)


### Diagrama de bloques

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC0-diagram.png)


