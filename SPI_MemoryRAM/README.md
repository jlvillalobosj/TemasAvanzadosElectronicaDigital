# Memoria RAM
Una memoria RAM (Random Access Memory) utiliza un conjunto de señales digitales para controlar las operaciones de lectura y escritura de datos, así como para establecer la comunicación con el dispositivo que la controla. Estas señales permiten seleccionar la memoria, indicar la dirección de acceso, transferir los datos y sincronizar las operaciones.

Entre las principales señales utilizadas en una memoria RAM se encuentran:
- **CLK(Clock)**: Señal de reloj que sincroniza las operaciones de la memoria, determinando los instantes en los que se ejecutan determinadas acciones.
- **CS (Chip Select)**: Permite habilitar o seleccionar la memoria para realizar operaciones de lectura o escritura.
- **WE (Write Enable)**: Controla la operación de escritura, indicando cuándo se deben almacenar datos en una dirección determinada.
- **OE (Output Enable)**: Habilita las salidas de datos de la memoria durante las operaciones de lectura.
- **ADDR (Address)**: Conjunto de señales que especifican la dirección de memoria sobre la cual se desea realizar una operación.
- **DATA **: Conjunto de señales por las cuales se transfieren los datos hacia la memoria durante una escritura o desde la memoria durante una lectura.

Estas señales permiten que el controlador gestione el acceso a la memoria, seleccionando las posiciones de almacenamiento y determinando cuándo y cómo se transfieren los datos.

## Instrucciones de la memoria RAM.
<p align="center">
  <img src="../Imagenes/CuadroInstruccionesRAM.png" style="width: 40%; height: auto;" /  />
</p>

## Interfaz entre FemtoRV32 y el controlador Flash
Para comprender la integración, es necesario distinguir dos grupos de señales:
- **clk**: Reloj principal del sistema.
- **rstrb**: Solicita una operación de lectura.
- **word_address**: Dirección de la palabra que se desea leer.
- **rdata**: Entrega los datos recibidos de la memoria.
- **rbusy**: Indica que la operación de lectura está en curso.

## Interfaz SPI hacia la memoria externa
La comunicación utiliza cuatro señales principales:

- **CS_N**: Inicialmente, la señal CS_N permanece en nivel alto, manteniendo deshabilitada la memoria Flash. Cuando el controlador recibe una solicitud de lectura, establece esta señal en nivel bajo, indicando que comenzará una transacción SPI.
- **CLK**: El controlador genera una señal de reloj SPI a partir del reloj principal del sistema (clk), utilizando un divisor de frecuencia. Esto permite establecer la velocidad de comunicación con la memoria externa.
  Es importante diferenciar ambos relojes: clk corresponde al reloj interno que gobierna la lógica digital, mientras que CLK es el reloj que sincroniza la transferencia de información con la memoria Flash.
- **MOSI**: Master Out Slave In. Una vez seleccionada la memoria, el controlador transmite mediante MOSI el comando correspondiente a la operación solicitada, seguido de la dirección de memoria que se desea consultar.
  En el módulo desarrollado se utiliza el comando hexadecimal 0x03, correspondiente a la instrucción estándar Read Data de SPI Flash.
- **MISO**: Master In Slave Out. Después de transmitir el comando y la dirección, la memoria Flash comienza a enviar los datos almacenados en la ubicación solicitada mediante la señal MISO. El controlador sincroniza la recepción con el reloj SPI y almacena los bits recibidos en un registro interno hasta completar la palabra de datos.
- **Finalización de la transacción**: Cuando se completa la recepción, el controlador finaliza la operación, libera la selección de la memoria colocando CS_N nuevamente en nivel alto y desactiva la señal de ocupado (rbusy). De esta manera, los datos pueden ser entregados al sistema de memoria del procesador. Este mecanismo permite que el procesador realice solicitudes de lectura sin tener que controlar individualmente las señales SPI.
<p align="center">
  <img src="../Imagenes/SPISignal.png" style="width: 60%; height: auto;" /  />
</p>

## Implementación interna del módulo MappedSPIFlash
A nivel de hardware, el módulo MappedSPIFlash implementa una máquina de estados finitos (FSM) que controla la secuencia de lectura de la memoria externa.

- **START**: Estado inicial del controlador y preparación para una nueva operación.
- **WAIT_STRB**: Espera la solicitud de lectura y prepara la dirección y el comando que serán transmitidos.
- **SEND**: Transmite el comando de lectura y la dirección mediante la señal MOSI.
- **RECEIVE**: Recibe los datos enviados por la memoria Flash mediante MISO.
- 
## Diagrama de flujo
<p align="center">
  <img src="../Imagenes/DiagrmaSPIFLah.png" style="width: 60%; height: auto;" /  />
</p>

## Simulación
Durante el proceso de simulación de la memoria en tinytapeout/cores/sim_spiflash/spiflash.v se encontró un problema con la cantidad de pulsos enviado por la señal MOSI ya que cuando esta se enviaba los pulsos de la señal de reloj no correspondía con los esperados para una señal ideal, causando un total de 65 pulsos de reloj cuando se esperaban 64 como se presenta en la siguiente imagen, esto causa que la señal MOSI presente una inconsistencia en el valor obtenido, al realizar una investigación de la causa de esta se encontraron dos factores principales.

<p align="center">
  <img src="../Imagenes/SenalSPI_Bad.png" style="width: 100%; height: auto;" /  />
</p>
con el fin de solucionar estos inconvenientes se procedió a revisar los archivos editados se encontraron dos principales causas, el primero corresponde al archivo de la carpeta sim_spi_flash al archivo spiflash, ya que el parametro "**io1_oe**" correspondiente a una señal output enable por el cual controla si el módulo spiflash puede escribir un valor en el pin io1 o si debe dejarlo en alta impedancia (Z), es decir controla si la Flash tiene habilitada la salida.

Por otro lado, con el fin de evitar el inconveniente que al activar la señal del *chip select* se encontraran pulsos de reloj que no correspondían a los datos esperados fue necesario reiniciar la señal de reloj CLK cuadno se activara el estado del *WAIT_STRB* correspondiente a la señal *rstrb* indicando la lectura de una señal. La simulacion corregida se presenta en la siguiente imagen:

<p align="center">
  <img src="../Imagenes/FlashCorregida.png" style="width: 100%; height: auto;" /  />
</p>

## FPGA
