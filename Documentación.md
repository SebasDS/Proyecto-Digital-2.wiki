# Descripción 

El proyecto corresponde a la implementación de un dispositivo reproductor de archivos de audio .wav, cuyo software se puede programar en lenguaje C. Su implementación está realizada en una tarjeta Nexys 4 utilizando el procesador LM32. Para la descripción de hardware se hizo uso de la Herramienta Litex basadas e Migen y sintetizadas en lenguaje Python, una herramienta bastante útil que permite la implementación del System On Chip de manera rápida. 

# Especificaciones

El proyecto esta diseñado para alojarse en una FPGA, principalmente Artyx7 de la Tarjeta Nexys 4, en la que podemos conectar nuestro modulo conversor digital-análogo (DAC) PCM5102 por medio de pines digitales. Este conversor tiene una salida de audio Estéreo en un  conector Jack. La información que se le comunica al DAC debe ser controlada con el protocolo I2S, ademas se manejan salidas digital adicionales para controlar el filtro digital que posee la placa PCM en el puerto de Salida. El DAC trabaja con una Modulación de pulsos codificados (PCM), justamente la modulación en la que esta codificada la información de Audio en un archivo WAV. 

# Funcionamiento

El Reproductor wav primero debe hacer una lectura de la información guardada en los archivos wav, estos archivos de audio deben estar en formato estéreo de 16 bits a una frecuencia de muestreo de 44100 Hz para su correcto funcionamiento. Parte de la compilación del programa incluye obtener la información relevante del archivo y almacenarla en una arreglo de datos que puedan ser leídos por el Software. Cabe recalcar que debido a que la codificación en PCM no tiene ningún tipo de compresión de datos, se requiere una memoria de tamaño considerable para poder cargar la totalidad de la información de un típico archivo de audio wav. Al tener la información disponible, solo resta inicializar los perifericos, enviando al periférico I2S la información de la frecuencia a la que saldrán los datos (1411 Kbps) y  el tamaño en bits de cada muestra. 
Una vez inicializado el programa queda en espera, cuando se presiona el botón de "Play", el programa entra en un ciclo recurrente de envío de datos que se almacenan en una memoria ram cada segundo aproximadamente. Una vez la primer memoria este llena la reproducción toma lugar y por la salida del PCM5102 se debe escuchar el audio.

Poner fotos de la LCD y una breve descripción

Poner fotos del I2S y una breve descripción 

Poner funcionamiento de acuerdo a como quede mañana en la noche

Poner periféricos que se usen al final de todo 

