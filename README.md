# TemasAvanzadosElectronicaDigital
## [PCB](/MemoryFlash_RAM)
Se busca diseñar una PCB que permita integrar memorias Flash y RAM externas con una tarjeta TinyTapeout, incorporando interfaces para la programación de los dispositivos y la implementación de un analizador lógico que facilite la captura y visualización de señales digitales.
<p align="center">
  <img src="/Imagenes/PCB_Memories.png" style="width: 45%; height: auto;" /  />
</p>

## [16 Septembre...Dioferencia entre Multiplicacion por hardware y software](/MemoryFlash_RAM)
Se busca diseñar una PCB que permita integrar memorias Flash y RAM externas con una tarjeta TinyTapeout, incorporando interfaces para la programación de los dispositivos y la implementación de un analizador lógico que facilite la captura y visualización de señales digitales.
<p align="center">
  <img src="/Imagenes/PCB_Memories.png" style="width: 45%; height: auto;" /  />
</p>

## [Funcionamiento memoria FLASH](/SPI_MemoryFlash)
Se implementó una memoria Flash externa como medio de almacenamiento de instrucciones para el procesador Femto, basado en la arquitectura RISC-V. Su integración permite almacenar y suministrar las instrucciones que serán ejecutadas por el procesador, mediante una interfaz de comunicación SPI. 

Se presento un error en la señal SPI ya que no presentaba la señal de pulsos de reloj en el tiempo adecuado generando error en el dato obtenido. Se bajo el archivo orioginal donde se encontrron algunos cambios que causaban el desplazamiento de la señal MOSI causando una secuencia de conteo de pulsos de reloj erronea lo que terminaba en un dato equivocado por parte de la señal de reloj
<p align="center">
  <img src="/Imagenes/SPISignal.png" style="width: 100%; height: auto;" /  />
</p>

## [Funcionamiento memoria RAM](/SPI_MemoryRAM)
Se integró una memoria RAM externa como espacio de almacenamiento temporal para el procesador Femto, permitiendo almacenar y acceder a datos durante la ejecución de los programas. Esta permite realizar operaciones de lectura y escritura, proporcionando espacio de trabajo utilizados por la arquitectura RISC-V. Adicionalmente, se analizaron los módulos de implementación y adaptación de la memoria, evaluando su funcionamiento y compatibilidad con las instrucciones del conjunto RISC-V, con el fin de identificar posibles limitaciones en las operaciones de acceso a memoria.
<p align="center">
  <img src="/Imagenes/RAMmemoryIcon.png" style="width: 60%; height: auto;" /  />
</p>

## [Simulacion CocoTestBench](/MemoryFlash_RAM)
Es un framework que permite hacer pruebas de una unidad bajo prueba que tenga verilog y VHDL (5 Octuber 1:10:01), cuenta con una interfaz con Python generando una señal tanto para la memoria flash como para la memoria RAM y evaluar si el funcionamiento se estas respectivas señales es el esperado
<p align="center">
  <img src="/Imagenes/CocoTestBenchIcon.png" style="width: 60%; height: auto;" /  />
</p>

