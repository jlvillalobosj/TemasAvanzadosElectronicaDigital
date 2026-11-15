# Interfaz de Memorias Flash y RAM Externas para TinyTapeout
Este proyecto busca diseñar y desarrollar una PCB de expansión para una tarjeta TinyTapeout, que permita adaptar e integrar memorias Flash y RAM externas al sistema digital implementado.
La tarjeta estará orientada a ampliar las capacidades de almacenamiento y facilitar la interacción con los módulos digitales desarrollados en la plataforma.
Se busca incorporar interfaces que permitan programar las memorias y desarrollar funcionalidades de análisis lógico para capturar, monitorear y visualizar señales digitales durante las 
pruebas y la depuración de los diseños. De esta manera, la PCB pretende convertirse en una herramienta de apoyo para el desarrollo, la validacióny la experimentación con sistemas digitales
basados en TinyTapeout, integrando en una misma plataforma recursos de memoria, programación y análisis de señales.

## Memoria Flash
<p align="center">
  <img src="../Imagenes/MemoriaFlash_Esquematico.png" style="width: 45%; height: auto;" /  />
  <img src="../Imagenes/DMUX_Esquematico.png" width="45%" />
</p>

### Características
La memoria utilizada es la W25Q32JVSS, fabricada por Winbond. Corresponde a una memoria Flash NOR serial no volátil de 32 Mbit (4 MB), que permite almacenar información de manera persistente incluso cuando el sistema se encuentra apagado.
Su interfaz de comunicación permite trabajar mediante SPI convencional y también dispone de modos Dual y Quad SPI. Opera con una alimentación de 2.7 V a 3.6 V, por lo que es compatible con el nivel lógico de 3.3 V utilizado en el diseño.
### Conexiones
La conexión de la memoria se realizó tomando como referencia las especificaciones y recomendaciones del datasheet del fabricante. Se incorporaron las siguientes señales:
- **CS**: selección de la memoria para iniciar una operación.
- **CLK**: señal de reloj para sincronizar la comunicación.
- **DI/IO0**: entrada de datos durante la comunicación SPI.
- **DO/IO1**: salida de datos hacia el dispositivo maestro.
- **WP/IO2**: protección contra escritura o línea de datos en modo Quad.
- **HOLD/RESET/IO3**: control de pausa o reinicio, según configuración, o línea de datos en modo Quad.
Adicionalmente, se incorporó un condensador de desacoplamiento de 100 nF entre alimentación y tierra, próximo al integrado, para contribuir a la estabilidad de su alimentación.
### Implementación
Para gestionar las conexiones de la memoria Flash se incorporó el circuito integrado PI3B3257LE, de Diodes Incorporated, que corresponde a un demultiplexor de cuatro canales con selección 2:1.

Este componente permite seleccionar entre dos rutas de señales para cada uno de sus cuatro canales, utilizando una señal de selección común. En el proyecto s3e busca seleccionar las señal que va a ingresar a la memoria flash, si es para programacion entra desde una entrada de la PCB, si es para lectura entra desde los Headers provenientes de la PCB de TinyTipeout.

## Memoria RAM
<p align="center">
  <img src="../Imagenes/MemoriaRam_Esquematico.png" style="width: 45%; height: auto;" /  />
</p>

### Características
Se implementó una memoria F-RAM FM25V02A-G, fabricada por Cypress (actualmente Infineon), con una capacidad de almacenamiento de 256 Kbit (32 KB) y una interfaz de comunicación SPI.

### Conexiones
La memoria se conecta directamente a la tarjeta TinyTapeout mediante headers macho, proporcionando acceso a las señales de comunicación SPI y alimentación.

Las conexiones contemplan las señales de selección del dispositivo (CS), reloj (SCK), entrada y salida de datos (SI y SO), además de las señales de control de escritura (WP) y pausa de comunicación (HOLD).
El circuito opera con una alimentación de 3.3 V e incorpora un condensador de desacoplamiento de 100 nF entre VDD y GND.
Esta implementación permite disponer de almacenamiento externo para el sistema basado en RISC-V, facilitando la experimentación con el acceso a memoria y el almacenamiento de instrucciones o datos, de acuerdo con la arquitectura y la lógica de control implementadas en el sistema.
## Programador
<p align="center">
  <img src="../Imagenes/Programador_Esquematico.png" style="width: 45%; height: auto;" /  />
</p>

### Características
Para implementar la programación de la memoria Flash se incorporó el circuito integrado CH341A/B, fabricado por WCH, que funciona como un puente de comunicación USB a interfaces digitales, incluyendo SPI.
Este dispositivo permite establecer la comunicación entre un computador y la memoria Flash mediante un puerto USB, facilitando las operaciones de lectura, escritura y programación de su contenido.

### Conexiones
El diseño de conexión se realizó tomando como referencia las especificaciones del datasheet del fabricante. Se incorporaron las líneas USB D+ y D− para la comunicación con el computador, así como las conexiones de alimentación y desacoplamiento del integrado.

Las señales SPI generadas por el CH341A/B (CS, CLK, MOSI y MISO) se conectan al multiplexor PI3B3257LE, que permite seleccionar la ruta de comunicación hacia la memoria Flash. De esta manera, se puede alternar entre el programador externo y la interfaz de comunicación del sistema TinyTapeout.

Esta implementación permite programar y verificar el contenido de la memoria Flash desde un computador, sin necesidad de utilizar directamente los recursos de procesamiento del sistema basado en RISC-V.

## Analizador Logico

<p align="center">
  <img src="../Imagenes/LogicAnalizr_Esquematico.png" style="width: 45%; height: auto;" /  />
</p>

### Características
Para implementar el analizador lógico se utilizó el circuito integrado CY7C68013A-56PVX (EZ-USB FX2LP), fabricado por Cypress (actualmente Infineon). Este dispositivo integra un microcontrolador de arquitectura 8051 y una interfaz USB 2.0 de alta velocidad, proporcionando los recursos necesarios para desarrollar sistemas de adquisición y transferencia de señales digitales.

En este proyecto, el controlador se utiliza para capturar y monitorear las señales de comunicación SPI del sistema, correspondientes al reloj (SPI_CLK), transmisión (SPI_MOSI), recepción (SPI_MISO) y selección del dispositivo (SPI_CS). La información adquirida puede transferirse al computador mediante la interfaz USB para su posterior visualización y análisis, de acuerdo con el firmware implementado.

### EEPROM de configuración
Se incorporó una memoria EEPROM 24LC64, con una capacidad de 64 Kbit (8 KB) e interfaz de comunicación I2C, conectada al controlador mediante las líneas SDA y SCL.

Esta memoria permite almacenar información de identificación y configuración USB, así como el firmware del controlador. Durante el arranque, el CY7C68013A puede consultar la EEPROM y cargar la información correspondiente a su memoria interna, permitiendo inicializar el dispositivo sin depender necesariamente de una carga de firmware desde el computador en cada encendido.

## Producto final
La PCB obtenida se presenta a continuación, y el diagrama de bloques diseñado que se uso de base para la creación de la tarjeta electrónica.
<p align="center">
  <img src="../Imagenes/DiagramaBloquesPCB.png" width="45%" />
  <img src="/Imagenes/PCB_Memories.png" style="width: 35%; height: auto;" /  />
</p>


## JLCPCB
Al realizar el pedido por JLCPCB, se encontro que por la cantidad de componentes usados en la PCB, el costo total del pedido eran de 250 dolares (Mucho para el presupuesto :'v) con lo que se incluia 5 PCBs y dos de estas completamente ensambladas, por lo que se pocedio a usar la V1 que contaba únicamente con el acceso a la memoria flash y la memoria RAM por un valor de 70 dolares.
<p align="center">
  <img src="../Imagenes/PCB_V1.png" style="width: 45%; height: auto;" /  />
</p>
