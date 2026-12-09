# Memoria RAM
Una memoria RAM (Random Access Memory) utiliza un conjunto de señales digitales para controlar las operaciones de lectura y escritura de datos, así como para establecer la comunicación con el dispositivo que la controla. Estas señales permiten seleccionar la memoria, indicar la dirección de acceso, transferir los datos y sincronizar las operaciones.

Entre las principales señales utilizadas en una memoria RAM se encuentran:
- **CLK(Clock)**: Señal de reloj que sincroniza las operaciones de la memoria, determinando los instantes en los que se ejecutan determinadas acciones.
- **CS (Chip Select)**: Permite habilitar o seleccionar la memoria para realizar operaciones de lectura o escritura.
- **WE (Write Enable)**: Controla la operación de escritura, indicando cuándo se deben almacenar datos en una dirección determinada.
- **OE (Output Enable)**: Habilita las salidas de datos de la memoria durante las operaciones de lectura.
- **ADDR (Address)**: Conjunto de señales que especifican la dirección de memoria sobre la cual se desea realizar una operación.
- **DATA**: Conjunto de señales por las cuales se transfieren los datos hacia la memoria durante una escritura o desde la memoria durante una lectura.

Estas señales permiten que el controlador gestione el acceso a la memoria, seleccionando las posiciones de almacenamiento y determinando cuándo y cómo se transfieren los datos.



## Implementación de la memoria SPI RAM en FemtoRV
En el proyecto FemtoRV, el acceso a la memoria RAM externa se realiza mediante un controlador SPI denominado MappedSPIRAM, ubicado en femto_UN/src/MappedSPIRAM.v. Este módulo actúa como intermediario entre el procesador y la memoria, recibiendo las solicitudes de lectura y escritura y gestionando la comunicación con el dispositivo externo mediante el protocolo SPI.
La implementación utiliza dos interfaces principales:

-**Interfaz con el procesador:** permite recibir las solicitudes de lectura (rd) y escritura (wr), la dirección de memoria (word_address) y los datos que se desean almacenar (wdata). Asimismo, proporciona los datos leídos (rdata) y las señales de estado (rbusy y wbusy), que indican si una operación se encuentra en curso.

-**Interfaz SPI:** permite la comunicación con la memoria externa mediante las señales CLK, CS_N, MOSI y MISO. A través de ellas se transmite el reloj, se selecciona el dispositivo, se envían comandos y direcciones, y se reciben los datos almacenados.
En el sistema, el módulo femto.v se encarga de seleccionar la memoria mediante la decodificación de direcciones y conectar el procesador con el controlador. Durante la simulación, la comunicación SPI se conecta al modelo de memoria externa FRAM_SPI, definido en tinytapeout/cores/sim_spi_ram/spiram.v, el cual representa el comportamiento del dispositivo físico.

## Interfaz de comunicación y control de la memoria SPI RAM

La comunicación se distribuye principalmente entre dos archivos:
- femto_UN/src/femto.v: conecta el procesador con el controlador y selecciona la memoria.
- femto_UN/src/MappedSPIRAM.v: genera las señales de comunicación SPI y gestiona las operaciones de lectura y escritura.

  <p align="center">
  <img src="../Imagenes/SeñalesCntrolMemoriaRam.png" style="width: 60%; height: auto;" /  />
</p>

## Diagrama de flujo Memoria RAM

  <p align="center">
  <img src="../Imagenes/Arquitectura FemtoRV32_ Simulación y FPGA.png" style="width:60%; height: auto;" /  />
  <img src="../Imagenes/aRQUITECTURAsOFTWAREram.png" style="width:60%; height: auto;" /  />
</p>

## Simulacion
Para realizar la prueba de escritura y lectura de la memoria SPI RAM, se seleccionó el programa test_ram_load.S en el Makefile del firmware, habilitando su compilación en lugar del programa de demostración UART. Posteriormente, se compiló el código Assembly y se generaron los archivos .hex necesarios para cargar las instrucciones del programa en la simulación. El firmware actualizado se copió al entorno de TinyTapeout para su ejecución.

Adicionalmente, se modificó el bloque de registro de señales del testbench (tt_um_femto_TB.v), ajustando el rango de observación del arreglo de memoria de las posiciones 16–64 a las posiciones 0–11. Esto permitió visualizar directamente las posiciones en las que el programa almacena los datos de prueba y verificar los valores escritos.

  <p align="center">
  <img src="../Imagenes/SenalSPI_RAM.png" style="width:100%; height: auto;" /  />
</p>

## Instrucciones de la memoria RAM.
<p align="center">
  <img src="../Imagenes/SenalSPI_RAM.png" style="width: 40%; height: auto;" /  />
</p>




## FPGA
Como en esta primera implementación no disponemos de una memoria externa para almacenar el firmware, utilizaremos la Block RAM (BRAM) interna de la FPGA Artix-7 de la Nexys 4.

Para ello, reutilizamos y adaptamos archivos de los proyectos FemtoRV y TinyTapeout, integrando el procesador FemtoRV32 con un módulo de memoria BRAM que se inicializa mediante el archivo firmware/firmware.hex.

### Arquitectura implementada

La integración inicial está compuesta por:

**FemtoRV32:** procesador RISC-V encargado de ejecutar las instrucciones.

**BRAM interna:** almacena el firmware y proporciona las instrucciones al procesador.

**Registro de LEDs:** permite comprobar las operaciones de escritura del procesador mediante las salidas de la FPGA.

### Simulación y verificación en GTKWave

Se desarrolló un firmware sencillo en ensamblador para comprobar la comunicación entre el procesador y la BRAM. Este programa ejecuta cuatro instrucciones:

**LUI:** carga la dirección del registro de LEDs (0x00004000).

**ADDI:** prepara el valor 0x0000000F.

**SW:** escribe el valor en el registro de LEDs.

**JAL:** mantiene el procesador en un bucle infinito.

La simulación se realizó con Icarus Verilog y se inspeccionaron las señales mediante GTKWave.

En la gráfica se identifican las instrucciones recuperadas desde la BRAM en la señal mem_rdata, así como las señales de lectura y escritura de memoria:

| Característica | Testbench tradicional |
|---|---|
| mem_addr |Dirección utilizada por el procesador. | 
| mem_rdata | Instrucciones o datos leídos desde BRAM. |
| mem_wdata | Datos enviados durante una escritura. | 
| mem_wmask | Habilitación de los bytes que se escriben. |
| mem_rstrb | Solicitud de lectura. |
| leds[7:0] | Resultado de la escritura en el registro de LEDs. |

Se verificó que el procesador ejecuta correctamente la secuencia de instrucciones y escribe 0x0000000F en la dirección 0x00004000, provocando que la salida de LEDs cambie de 0x00 a 0x0F.
Resultado de simulación: TEST PASSED: LEDs = 0f.

Esta prueba valida funcionalmente la integración del procesador con la BRAM interna y el registro de LEDs en simulación. El siguiente paso será sintetizar e implementar el diseño en la Nexys 4 para realizar la prueba física en la FPGA.



<p align="center">
  <img src="../Imagenes/SimulacionGTKWAVE_BRAM.png" style="width: 100%; height: auto;" /  />
</p>

<p align="center">
  <img src="../Imagenes/PruebaFPGA.png" style="width: 100%; height: auto;" /  />
</p>


