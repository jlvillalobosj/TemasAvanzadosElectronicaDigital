# Memoria Flash
Para el desarrollo de esta práctica se empleó una memoria Flash externa como medio de almacenamiento no volátil para el procesador FemtoRV32. Esta permite almacenar el programa que será ejecutado por el núcleo RISC-V y acceder directamente a las instrucciones durante su ciclo de ejecución, sin necesidad de cargarlas previamente en la memoria RAM. Para ello, se utiliza una interfaz SPI (Serial Peripheral Interface), mediante la cual el procesador puede recuperar la información almacenada a través de un módulo controlador denominado MappedSPIFlash

## Interfaz entre FemtoRV32 y el controlador Flash
Señal	Función
clk	Reloj principal del sistema.
rstrb	Solicita una operación de lectura.
word_address	Dirección de la palabra que se desea leer.
rdata	Entrega los datos recibidos de la memoria.
rbusy	Indica que la operación de lectura está en curso.




