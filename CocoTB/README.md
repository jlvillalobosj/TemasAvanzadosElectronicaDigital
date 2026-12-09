# COCO TEST BENCH
Tradicionalmente, podemos escribir un testbench directamente en Verilog. Sin embargo, Cocotb permite escribir las pruebas utilizando Python.Esto significa que podemos utilizar instrucciones de Python para controlar las entradas del circuito, esperar determinados intervalos de tiempo y comprobar sus salidas. La diferencia principal es el lenguaje utilizado para escribir las pruebas:
<p align="center">
  <img src="/Imagenes/DiagramaCocoTB.png" style="width: 100%; height: auto;" /  />
</p>

| Característica | Testbench tradicional | Cocotb |
|---|---|---|
| Lenguaje | Verilog o VHDL | Python |
| Implementación | Código HDL | Código Python |
| Simulación | Simulador HDL | Simulador HDL |
| Control de señales | Asignaciones HDL | Acceso a señales mediante Python |
| Verificación | Condiciones y comprobaciones HDL | Assertions y funciones de Python |
| Automatización | Mediante código HDL y herramientas de simulación | Mediante scripts y funciones Python |

## 1. Objetivo

El objetivo de esta actividad es implementar un entorno de verificación basado en Cocotb para comprobar la comunicación entre el controlador SPI Flash del sistema FemtoRV32 y una memoria Flash simulada mediante Python.

La verificación se realiza mediante simulación digital utilizando Icarus Verilog y Cocotb. Se busca comprobar tanto la transferencia de datos a través de la interfaz SPI como su posterior utilización por parte del procesador.

## 2. Entorno de simulación

Para realizar las pruebas se utilizaron tres elementos principales:

- **Diseño bajo prueba (DUT):** corresponde al sistema FemtoRV32 descrito en Verilog, que incluye el controlador de memoria SPI Flash.
- **Cocotb:** biblioteca de Python que permite controlar la simulación, modificar señales de entrada, observar señales internas y verificar resultados.
- **Modelo de memoria Flash:** componente desarrollado en Python que emula el comportamiento de una memoria externa y responde a las solicitudes del controlador SPI.

Durante la simulación, el controlador SPI del diseño Verilog se comunica con el modelo de Flash implementado en Python mediante las señales `flash_cs_n`, `flash_clk`, `flash_mosi` y `flash_miso`.

## 3. Organización del código Python

La implementación se encuentra en el archivo [`test_tt_um_femto.py`](./test_tt_um_femto.py), que contiene el programa de prueba, el modelo de memoria Flash y las pruebas de verificación.

El código se divide en cuatro partes principales:

### 3.1. Librerías y programa de prueba

Al inicio del archivo se importan las funciones de Cocotb necesarias para controlar el reloj, esperar eventos de las señales y sincronizar las operaciones durante la simulación.

También se define el arreglo `PROGRAM`, que contiene un pequeño programa RISC-V almacenado en la memoria Flash simulada:

| Dirección | Instrucción | Descripción |
|---|---|---|
| `0x000000` | `lui x6, 64` | Carga el valor `0x00400000` en el registro x6. |
| `0x000004` | `lui x6, 64` | Repite la instrucción anterior. |
| `0x000008` | `jal x0, 0` | Genera un bucle infinito. |

Este programa permite comprobar la recuperación de instrucciones desde la Flash y su posterior ejecución por parte del procesador.

**Referencia en el código:** [`test_tt_um_femto.py`](./test_tt_um_femto.py), sección `PROGRAM`.

### 3.2. Modelo de memoria Flash: clase `SpiFlash`

Se implementó la clase `SpiFlash` en Python para representar una memoria Flash externa durante la simulación.

Esta clase tiene tres elementos principales:

- `__init__()`: inicializa el modelo, recibe el diseño bajo prueba y almacena el contenido de la memoria.
- `read_byte()`: permite obtener el byte correspondiente a una dirección de memoria.
- `run()`: ejecuta el comportamiento de la memoria SPI, esperando solicitudes del controlador y enviando los datos solicitados mediante la interfaz SPI.

El método `run()` realiza las siguientes operaciones:

1. Espera la activación de la señal `flash_cs_n`.
2. Recibe los 32 bits correspondientes al comando de lectura y la dirección.
3. Identifica el comando SPI y la dirección solicitada.
4. Comprueba que el comando recibido sea `0x03`, correspondiente a una operación de lectura.
5. Envía los datos almacenados en la memoria simulada a través de `flash_miso`, sincronizando la transferencia con el reloj SPI.

Además, se utiliza la lista `reads` para registrar las solicitudes de lectura detectadas durante la simulación.

De esta manera, Python emula el comportamiento de la memoria externa sin necesidad de disponer de un componente físico.

**Referencia en el código:** [`test_tt_um_femto.py`](./test_tt_um_femto.py), sección `class SpiFlash`.

### 3.3. Prueba 1: comunicación SPI Flash

La primera prueba, denominada `spi_flash_only`, tiene como objetivo verificar la comunicación entre el controlador SPI descrito en Verilog y el modelo de memoria implementado en Python.

Para ello, se inicializan las señales del sistema, se genera el reloj de simulación y se activa el modelo `SpiFlash`.

Posteriormente, la prueba espera una solicitud de lectura y comprueba los siguientes aspectos:

- Recepción de una solicitud SPI.
- Transmisión correcta del comando de lectura `0x03`.
- Dirección de memoria solicitada: `0x000000`.
- Recepción de los primeros 32 bits de datos en la señal `debug_flash_raw`.
- Entrega correcta de los datos en la salida `debug_flash_rdata` (`RAM_rdata`).

El contenido recibido se compara con el programa almacenado en `PROGRAM`, teniendo en cuenta el orden de los bytes utilizado por el controlador.

**Resultado obtenido:**

| Verificación | Resultado |
|---|---|
| Comando SPI | `0x03` |
| Dirección solicitada | `0x000000` |
| Datos recibidos en `debug_flash_raw` | `0x37034000` |
| Datos entregados en `RAM_rdata` | `0x00400337` |
| Estado de la prueba | PASS |

Esta prueba demuestra que el controlador puede solicitar una lectura al modelo de Flash y recibir correctamente los datos correspondientes.

**Referencia en el código:** [`test_tt_um_femto.py`](./test_tt_um_femto.py), función `spi_flash_only()`.

### 3.4. Prueba 2: ejecución de una instrucción desde SPI Flash

La segunda prueba, denominada `execute_lui_from_cocotb_spi_flash`, amplía la verificación anterior al comprobar la utilización de los datos recuperados por el procesador FemtoRV32.

Se inicializan nuevamente las señales, el reloj y el modelo de memoria Flash. Después de liberar el reset, la prueba observa el comportamiento del procesador durante la simulación.

Para ello, se supervisan tres señales internas:

- `debug_pc`: dirección de la instrucción ejecutada por el procesador.
- `debug_instr`: instrucción actual del procesador.
- `debug_x6`: contenido del registro x6.

La prueba espera hasta que el registro x6 alcance el valor esperado:

`x6 = 0x00400000`

Finalmente, también comprueba que las dos primeras solicitudes SPI correspondan a las direcciones `0x000000` y `0x000004`, donde se encuentran las dos instrucciones LUI del programa.

**Resultado obtenido:**

- El procesador alcanzó el valor esperado en el registro x6.
- Se detectaron las dos primeras solicitudes SPI en las direcciones previstas.
- La prueba finalizó satisfactoriamente.

**Estado de la prueba: PASS.**

**Referencia en el código:** [`test_tt_um_femto.py`](./test_tt_um_femto.py), función `execute_lui_from_cocotb_spi_flash()`.

## 4. Resultados generales

Las dos pruebas implementadas se ejecutaron mediante Icarus Verilog y Cocotb.

| Prueba | Descripción | Resultado |
|---|---|---|
| `spi_flash_only` | Verificación de la solicitud SPI y recepción de datos. | PASS |
| `execute_lui_from_cocotb_spi_flash` | Verificación de la recuperación y ejecución de una instrucción. | PASS |

**Resultado global de la simulación:**

- Pruebas ejecutadas: 2
- Pruebas satisfactorias: 2
- Pruebas fallidas: 0


## 5. Evidencia de simulación

### Prueba only SPI FLASH
<p align="center">
  <img src="/Imagenes/PrimeraPruebcOCOtb.png" style="width: 100%; height: auto;" /  />
</p>
### Prueba de recuperacion desde la memoria flash por instruccion LUI
<p align="center">
  <img src="/Imagenes/PrimeraPruebcOCOtbInstruccionLUI.png" style="width: 100%; height: auto;" /  />
</p>


