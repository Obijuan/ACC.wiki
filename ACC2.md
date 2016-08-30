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

La **salida de dato de la ROM** se conecta al registro G (como antes) y al nuevo **registro A** (de 15 bits). Cuando la **señal de control WA** se activa, el regitro A captura los datos (Necesario para la ejecución de la instrucción **CA**)

El **direccionamiento de la memoria ROM** (12 bits) ahora se puede hacer desde dos registros diferentes: S ó G, dependiendo de la configuración de la **señal de control SelSG** del multiplexor. Cuando **SelSG=0**, se lee la **dirección del registro S**. Así es como se hacía siempre en el ACC1. Esto permite la **lectura de instrucciones**. Cuando **SelSG=1,** se usa el **registro G**, lo que permite acceder a la ROM para **leer datos**

Los **7 bits menos significativos** del registro A se sacan por los **leds**, para poder visualizar los valores cargados en el registro A (y comprobar que la instrucción CA está funcionando correctamente)

El resto de la ruta de datos es exactamente igual que la del ACC1

### Unidad de control

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC2/ACC2-control-unit-1.png)

La unidad de control es la misma que la del ACC0, pero incluyen dos señales nuevas WA y SelGS

* **WA**: Esta señal se activa para cargar datos en el registro A, y poder implementar con ella la instrucción CA
* **SelSG**: Permite seleccionar qué registro se usará para direccionar la memoria. Cuando se están leyendo instrucciones, se usa la dirección proveniente de S. Cuando se leen datos para cargarlos en el registro A (instrucción CA) se debe usar la dirección del registro G

### Resumen de las señales de control

| Nombre  | Descripción 
|---------|--------------
| **WA**     | (Write A) Cargar el registro A
| **WS**      | (Write S) Cargar el registro S
| **WG**      | (Write G) Cargar el registro G
| **INCS**    | (Increment S) Incrementar el registro S en una unidad
| **SelSG**   | (Select S or G) Seleccionar qué registro (S ó G) se usará para direccionar la memoria

### Diagrama de estados

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC2/ACC2-control-unit-fsm.png)

La unidad de control del ACC2 se implementa con un **autómata finito de 5 estados**. En el estado **FETCH**, todas las señales de control están a 0, por lo que se usa el registro S para direccionar la memoria 
ROM. En el siguiente ciclo se pasa al estado **READ_INST** para leer la instrucción, que se almacena en el registro G, y se incrementa el registro S para apuntar a la dirección de la siguiente instrucción. En el siguiente ciclo se entra en el estado **EXEC** de ejecución. Si el código de operación, almacenado en G, es igual al de la **instrucción TCF**, se carga en el **registro S **la nueva dirección y se pasa al estado de **WAIT**. Si el código de oepración se corresponde con la **instrucción CA**, se selecciona el **registro G** para direccionar la memoria ROM (en esa dirección es donde se encuentra el dato a cargar en A). En el siguiente ciclo el dato ya está disponible y se pasa al estado **EXEC_CA**, donde se guarda en el **registro A**. En el siguiente ciclo se pasa a WAIT, concluyendo la ejecución de la instrucción CA

## ACC2 en Icestudio

El proyecto se encuentra en el fichero **ACC2.ice**. Se ha utilizado el **icestudio 0.2.1-dev**. Se ha dividido en sus tres componentes básicos: **la ruta de datos**, **unidad de control** y la **consola de entrada**

* **Diagrama principal**:

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC2/ACC2-icestudio-1-main.png)

* **Ruta de datos**:

Como icestudio 0.2.1-dev todavía no soporta buses, el cableado es un poco complicado. Y sobre todo hacer modificaciones:

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC2/ACC2-icestudio-2-datapath.png)

En los próximos ACCs la ruta de datos se implementará en icestudio con un bloque de código, que incluya todo el código verilog, en vez de dividirlo en subpartes que compliquen el cableado

* **Consola de entrada**:

Es la **misma que en el ACC1**, pero se ha metido en un bloque separado para que el proyecto principal quede más limpio:

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC2/ACC2-icestudio-3-input-console.png)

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
