# Memoria Flash
Para el desarrollo de esta práctica se empleó una memoria Flash externa como medio de almacenamiento no volátil para el procesador FemtoRV32. Esta permite almacenar el programa que será ejecutado por el núcleo RISC-V y acceder directamente a las instrucciones durante su ciclo de ejecución, sin necesidad de cargarlas previamente en la memoria RAM. Para ello, se utiliza una interfaz SPI (Serial Peripheral Interface), mediante la cual el procesador puede recuperar la información almacenada a través de un módulo controlador denominado MappedSPIFlash

## Interfaz entre FemtoRV32 y el controlador Flash
Para comprender la integración, es necesario distinguir dos grupos de señales:
- **clk**: Reloj principal del sistema.
- **rstrb**: Solicita una operación de lectura.
- **word_address**: Dirección de la palabra que se desea leer.
- **rdata**: Entrega los datos recibidos de la memoria.
- **rbusy**: Indica que la operación de lectura está en curso.

## Interfaz SPI hacia la memoria externa

- **CLK**: Reloj de sincronización SPI.
- **MOSI**: Transmite comandos y direcciones hacia la Flash.
- **MISO**: Recibe los datos enviados por la Flash.
- **CS_N**: Selecciona la memoria; activa en nivel bajo.

## Diagrama de flujo

## Simulación
Durante el proceso de simulación de la memoria en ASDDDDDDDDDDDDDD se encontró un problema con la cantidad de pulsos enviado por la señal MOSI ya que cuando esta se enviaba los pulsos de la señal de reloj no correspondía con los esperados para una señal ideal, causando un total de 65 pulsos de reloj cuando se esperaban 64 como se presenta en la siguiente imagen, esto causa que la señal MOSI presente una inconsistencia en el valor obtenido, al realizar una investigación de la causa de esta se encontraron dos factores principales

<p align="center">
  <img src="../Imagenes/SenalSPI_Bad.png" style="width: 100%; height: auto;" /  />
</p>
### Documentacion corregida.
Al revisar los archivos editados se encontraron dos principales causas, el primero corresponde al archivo de la carpeta sim_spi_flash al archivo spiflash, ya que el parametro "**io1_oe**" correspondiente a una señal output enable por el cual controla si el módulo spiflash puede escribir un valor en el pin io1 o si debe dejarlo en alta impedancia (Z), es decir controla si la Flash tiene habilitada la salida.
## FPGA




