![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC2/ACC2-chip.png)

# ACC2: Apollo CPU Core 2

Almacenando datos en el registro A

## Introducción
TODO

## Introducción
TODO

## Objetivos
TODO

## Resumen de instrucciones y directivas del ACC2

En las siguientes tablas se resumen las **instrucciones** y **directivas** del ensamblador que podemos usar con el **ACC2**

### Directivas del ensamblador

| Nombre       |  Descripción   |  Ejemplo 
|--------------|----------------|--------------
| **SETLOC**  k12 | Establecer la dirección de la siguiente instrucción. k12 es una dirección de 12 bits en **octal** | _SETLOC_ 4000 
| **OCT** k15   | Definir un dato de 15 bits, en octal. Para que se almacene en memoria  | _OCT_ 67705 

### Instrucciones

| Nombre  | Opcode | Descripción | Ejemplo | Código máquina ej. (octal)
|---------|--------|-------------|---------|-------------------
| **TCF** k12 | 1      | Salto incondicional a la dirección k12 | _TCF_ loop | 10000 + loop
| **NOOP** | 1         | No hacer nada. Sólo se consumen ciclos de reloj | NOOP | 10000 + dir_act + 1
| **CA**   | 3 | Cargar el dato de la dirección k12 en el registro A | CA dato | 30000 + dato


## Descripción del ACC1
TODO
