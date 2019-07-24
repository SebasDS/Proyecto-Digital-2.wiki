A continuación, se describe la documentación técnica para la realización del proyecto.

# SOC
![SOC](https://user-images.githubusercontent.com/50491191/61811353-ef56f100-ae06-11e9-9ad8-d0752e019f7d.png)

El sistema se compone a partir de un System On Chip (SOC), que utiliza como procesador un LM32, un bus Wishbone y una serie de 5 periféricos los cuales son: un pantalla LCD, un modulo DAC-I2S, timer, UART y botones. Lo anterior se puede observar en la figura del SOC. La sintetización de la parte del Hardware se hace por medio de una FPGA-Nexys 4, la cual funciona con una frecuencia de 100MHz.

# Procesador

El procesador que se usa para el SOC es un soft-processor LM32 el cual funciona a 32 bits. Por medio de una herramienta denominada Tool Chain-elf, se puede implementar el procesador que se puede controlar por medio de Litex por un sistema de entradas y salidas BIOS. Gracias al LM32, se puede configurar la parte de Sofware, codificada en lenguaje C, por medio de la cual se ejecuta el programa del SOC en la BIOS de Litex.

# Periféricos

Como se mencionó anteriormente, el SOC consta de 5 periféricos los cuales se manejan por medio de protocolos. Algunos de los periféricos que se manejan ya vienen incluidos en las librerías de Litex; el timer, el SPI y la UART se pueden implementar desde las librerías de Litex.
