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
  <img src="../Imagenes/aRQUITECTURAsOFTWAREram .png" style="width:60%; height: auto;" /  />
</p>

  <p align="center">
  <img src="../Imagenes/Arquitectura FemtoRV32_ Simulación y FPGA.png" style="width:60%; height: auto;" /  />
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
