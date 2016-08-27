![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC2/ACC2-chip.png)

# ACC2: Apollo CPU Core 2

Almacenando datos en el registro A

## Introducción

Partimos del [ACC1](https://github.com/Obijuan/ACC/wiki/ACC1) al que le añadimos el **registro A** de 15 bits y la **instrucción CA** para cargar datos en él. Los 7 bits menos significativos del registro A se sacan por los leds (en vez de los bits del registro G)

## Objetivos
* Aprender el funcionamiento de **las instrucciones que acceden a memoria** para leer datos

## Resumen de instrucciones y directivas del ACC2

En las siguientes tablas se resumen las **instrucciones** y **directivas** del ensamblador que podemos usar con el **ACC2**

### Directivas del ensamblador

| Nombre       |  Descripción   |  Ejemplo 
|--------------|----------------|--------------
| **SETLOC**  k12 | Establecer la dirección de la siguiente instrucción. k12 es una dirección de 12 bits en **octal** | _SETLOC_ 4000 
| **OCT** k15   | Definir una **constante** de 15 bits, en **octal**,para que se almacene en memoria ROM | _OCT_ 67705 
| **DEC** k15   | Definir una **constante** de 15 bits, en **decimal**, para que se almacene en memoria ROM | _DEC_ 1023 

Se ha añadido la **directiva DEC** que nos permite crear una constante en decimal, en la memoria ROM. Es igual que OCT, pero especificando el **dato en decimal**

### Instrucciones

| Nombre  | Opcode | Descripción | Ejemplo | Código máquina ej. (octal)
|---------|--------|-------------|---------|-------------------
| **TCF** k12 | 1      | Salto incondicional a la dirección k12 | _TCF_ loop | 10000 + loop
| **NOOP** | 1         | No hacer nada. Sólo se consumen ciclos de reloj | NOOP | 10000 + dir_act + 1
| **CA** k12  | 3 | Cargar el dato de la dirección k12 en el registro A | CA dato | 30000 + dato

La **instrucción CA** (Clear and Add) lee un dato almacenado en la dirección indicada y lo carga en el registro A, dejándolo accesible para trabajar con él.

## Descripción del ACC2

**ACC2 = ACC1 + Registro A + Instrucción CA**

### Diagrama de bloques

El diagrama de bloques del ACC2 se muestra en la siguiente figura:

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC2/ACC2-diagram.png)

### Ruta de datos

Partimos de la ruta de datos del [ACC1](https://github.com/Obijuan/ACC/wiki/ACC1#diagrama-de-bloques) y añadimos los nuevos elementos.

La salida de los datos de la ROM se lleva también al nuevo **registro A**. Los datos se capturan cuando se activa la **señal de control WA**

### Unidad de control

### Diagrama de estados

## ACC2 en Icestudio

## ACC2 en Verilog

### Configuraciones

## Programas de pruebas

### test4.ags

## Instrucciones de uso

### Sintetizando y cargando con icestudio

### Sintetizando y cargando con Apio (línea de comandos)

## Probando el ACC2

### Vídeo

## Ejercicios propuestos

## Sobre esta página

[[https://github.com/Obijuan/ACC/raw/master/wiki/inkscape-logo.jpg|width=50px]]  Todas las figuras están hechas con la herramienta libre [Inkscape](https://inkscape.org), en formato SVG

[[https://github.com/Obijuan/ACC/raw/master/wiki/freecad-logo.jpg|width=50px]] Las figuras 3D están hechas con la herramienta libre [FreeCAD](http://www.freecadweb.org/)

Las **fuentes** de todas las figuras están **disponibles** [en este repositorio](https://github.com/Obijuan/ACC/tree/master/hw/roadmap/12-ACC2/doc)
