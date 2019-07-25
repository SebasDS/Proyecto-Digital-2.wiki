A continuación, se describe la documentación técnica para la realización del proyecto.

# SOC
![SOC](https://user-images.githubusercontent.com/50491191/61811353-ef56f100-ae06-11e9-9ad8-d0752e019f7d.png)

El sistema se compone a partir de un System On Chip (SOC), que utiliza como procesador un LM32, un bus Wishbone y una serie de 5 periféricos los cuales son: un pantalla LCD, un modulo DAC-I2S, timer, UART y botones. Lo anterior se puede observar en la figura del SOC. La sintetización de la parte del Hardware se hace por medio de una FPGA-Nexys 4, la cual funciona con una frecuencia de 100MHz.

# Procesador

El procesador que se usa para el SOC es un soft-processor LM32 el cual funciona a 32 bits. Por medio de una herramienta denominada Tool Chain-elf, se puede implementar el procesador que se puede controlar por medio de Litex por un sistema de entradas y salidas BIOS. Gracias al LM32, se puede configurar la parte de Software, codificada en lenguaje C, por medio de la cual se ejecuta el programa del SOC en la BIOS de Litex.

# Periféricos

Como se mencionó anteriormente, el SOC consta de 5 periféricos los cuales se manejan por medio de protocolos. Algunos de los periféricos que se manejan ya vienen incluidos en las librerías de Litex; el timer, el SPI y la UART se pueden implementar importándolos desde las librerías de Litex. No obstante, el periférico GIPO (botones) y el I2S se deben hacer para su imlementación. A continuación se analizan estos periféricos que debieron ser creados.

## GPIO 

Para el GPIO ...

## I2S

El modulo DAC para el audio se controla a partir del protocolo I2S y se le envían datos por medio del Software. Específicamente, el modulo de audio es un decodificador PCM5102 con sonido estéreo y funcionamiento en 16,24 o 32 bits. El funcionamiento de este periférico se divide en varios submodulos, los cuales se listan a continuación. También es pertinente resaltar la importancia de haber consultado el datasheet del I2S para tener cierta familiaridad con el funcionamiento del código y cómo se lleva a cabo la descripción de Hardware y el envío de datos por software.
