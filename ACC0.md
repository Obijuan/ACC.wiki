![](https://github.com/Obijuan/ACC/raw/c3360f0fc293929ebe60d69839884587f5309207/wiki/ACC0/ACC0-chip-picture.png)

# ACC0: Apollo CPU Core 0

Toma de contacto. Empezamos nuestro viaje espacial

## Introducción

Versión **Hola mundo** de toma de contacto. Es una memoria **ROM de 2K** con el **registro S** para su direccionamiento y el **registro G** (de 15 bits) para la carga de las instrucciones. Los  7 bits más significativos de cada palabra se muestran por los leds de la [tarjeta Icezum](https://github.com/FPGAwars/icezum/wiki). El botón SW1 se usa para incrementar la dirección y el SW2 para decrementarla

## Objetivos

Poner a punto las **herramientas software** para programar el ACC. Tener un primer contacto con el mapa de memoria. Tocar el hardware real desde el primer momento sintentizándolo en **FPGAs libres** y jugando con él.

## Teoría: Memoria en el AGC

El **bus de direcciones** del AGC es de **12 bits**, lo que permite direccionar hasta **4K**. El mapa de memoria se divide en **4 bloques de 1K**. De ellos, el bloque 0 es de memoria RAM y los 3 siguientes de memoria ROM. 

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC0/AGC-basic-mamory-map.png)

El tamaño de las **palabras** es de **16 bits**, aunque el bit más significativo contiene un **bit de paridad** para detectar errores, por lo que las instrucciones tienen un **tamaño efectivo de 15 bits**

Al arrancar, el AGC empieza a ejecutar el código que se encuentra en la **dirección 0x800**  (ó 4000 en octal)

## Descripción del ACC0

Empezamos a diseñar nuestro micro con una **memoria ROM de 2K** y **16 bits de datos**, mapeada a partir de la **dirección 0x800** (dirección de arranque).  Esta memoria se direcciona mediante el **registro S**, de **12 bits**, que tiene dos entradas de control: **inc** y **dec**, que permiten incrementar la dirección o decrementarla en 1 unidad, según la señal que está activada:

| inc  |  dec  |  Acción en registro S
|------|-------|------------------------
|  0   |   0   |  Sin modificación
|  1   |   0   |  Incremento en una unidad
|  0   |   1   |  Decremento en una unidad
|  1   |   1   |  Incrento en una unidad (inc tiene prioridad sobre dec)

Las señales inc y dec están conectadas a los botones **SW1** y **SW2** de la [tarjeta Icezum](https://github.com/FPGAwars/icezum/wiki), a través de un **circuito antirrebotes**. Este circuito genera un pulso de 1 ciclo de reloj de anchura cada vez que se aprieta el botón.

La palabra leída de memoria se almacena en el **registro G**, de **15 bits** (el bit más significativo es el de paridad, que se descarta). Los **7 bits más significativos** del registro G se envían a los **leds** para su visualización

### Diagrama de bloques

El diagrama de bloques del ACC0 se muestra en la siguiete figura:

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC0/ACC0-diagram.png)

## ACC0 en Icestudio

El ACC0 está disponible para [Icestudio 0.2](https://github.com/FPGAwars/icestudio), lo que permite ver todos sus componentes fácilmente y también sintetizarlo para las **FPGAs libres**. Se encuentra en el directorio [ACC0/hw/roadmap/10-ACC0](https://github.com/Obijuan/ACC/tree/master/hw/roadmap/10-ACC0)

![](https://github.com/Obijuan/ACC/raw/master/wiki/ACC0/ACC0-icestudio-screenshot.png)

## ACC0 en Verilog

El **módulo printicpal** (_top entity_) es el **ACC0**. Además se han creado módulos con **prescaler**, **antirrebotes** y **memoria ROM**. El código completo se encuentra en el [fichero ACC0.v en github](https://github.com/Obijuan/ACC/blob/master/hw/roadmap/10-ACC0/ACC0.v)

### Prescaler de N bits

Este módulo se usa dentro del **antirrebotes** (debouncer-pulse) para generar una **pausa de 5.5ms** (N=16)

```verilog
//-- Prescaler N bits
module prescaler(input wire clk_in,
                 input wire ena,
                 output wire clk_out);

//-- Bits of the prescaler
parameter N = 22;

//-- N bits counter
reg [N-1:0] count = 0;

//-- The most significant bit is used as output
assign clk_out = count[N-1];

always @(posedge(clk_in)) begin
  if (!ena)
    count <= 0;
  else
    count <= count + 1;
end
endmodule /// prescaler

```

### Antirrebotes (debouncer-pulse)

El **antirrebotes** se usa para las dos entradas del los **pulsadores** (next, prev) que permiten incrementar o decrementar la dirección de la memoria a visualizar. Este antirrebotes genera **un pulso de 1 ciclo de reloj del sistema** (12MHZ) cada vez que se **suelta el bóton**

```verilog
module debounce_pulse(input wire clk,
                input wire sw_in,
                output wire sw_out);


//------------------------------
//-- CONTROLLER
//------------------------------

//-- fsm states
localparam IDLE  = 0;    //-- Idle state. Button not pressed
localparam WAIT_1  = 1;  //-- Waiting for the stabilization of 1. Butt pressed
localparam PULSE = 2;    //-- 1-clk pulse is generated
localparam WAIT_0 = 3;   //-- Button released. Waiting for stabilization of 0

//-- Registers for storing the states
reg [1:0] state = IDLE;
reg [1:0] next_state;

//-- Control signals
reg out = 0;
reg timer_ena = 0;

assign sw_out = out;

//-- Transition between states
always @(posedge clk)
  state <= next_state;

//-- Control signal generation and next states
always @(*) begin

  //-- Default values
  next_state = state;      //-- Stay in the same state by default
  timer_ena = 0;
  out = 0;

  case (state)

    //-- Button not pressed
    //-- Remain in this state until the botton is pressed
    IDLE: begin
      timer_ena = 0;
      out = 0;
      if (sw_in)
        next_state = WAIT_1;
    end

    //-- Wait until x ms has elapsed
    WAIT_1: begin
      timer_ena = 1;
      out = 0;
      if (timer_trig)
        next_state = PULSE;
    end

    PULSE: begin
      timer_ena = 0;
      out = 1;
      next_state = WAIT_0;
    end

    WAIT_0: begin
      timer_ena = 1;
      out = 0;
      if (timer_trig && sw_in==0)
        next_state = IDLE;
    end

    default: begin

    end
  endcase
end

assign sw_out = out;

//-- Timer

wire timer_trig;


prescaler #(
  .N(16)
) pres0 (
  .clk_in(clk),
  .ena(timer_ena),
  .clk_out(timer_trig)
);

endmodule  // debouncer_pulse
```

## Funcionamiento

TODO

## Herramientas
### Ensamblador yaYUL
### Generador de ROM
### Simulador 

## Programa test.ags

## Instrucciones de uso

TODO

## Sobre esta página

[[https://github.com/Obijuan/ACC/raw/master/wiki/inkscape-logo.jpg|width=50px]]  Todas las figuras están hechas con la herramienta libre [Inkscape](https://inkscape.org). Las fuentes en SVG están disponibles [en este repositorio](https://github.com/Obijuan/ACC/tree/master/hw/roadmap/10-ACC0/doc)