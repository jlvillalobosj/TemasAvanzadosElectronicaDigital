# COCO TEST BENCH
radicionalmente, podemos escribir un testbench directamente en Verilog. Sin embargo, Cocotb permite escribir las pruebas utilizando Python.Esto significa que podemos utilizar instrucciones de Python para controlar las entradas del circuito, esperar determinados intervalos de tiempo y comprobar sus salidas. La diferencia principal es el lenguaje utilizado para escribir las pruebas:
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
