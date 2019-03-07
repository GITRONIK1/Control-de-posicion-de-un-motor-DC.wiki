## INTRODUCCIÓN
La empresa Gitronik constituido por Tomas y Joseba ha hecho un proyecto el cual se basa en hacer un control de posición de un motor DC mediante PID.  

Explicaremos como hacer paso a paso este proyecto y dando explicaciones teóricas y prácticas de cada bloque que tiene.

## OBJETIVO
El objetivo inicial de este proyecto es poder manipular una flecha libremente y este automáticamente que retorne a su posición de inicio sin que este pierda ni un pulso en su camino. 


## MEMORIA DE FUNCIONAMIENTO
Como hemos mencionado anteriormente en este apartado explicaremos cada bloque de materiales y herramientas usadas:
-Placa Arduino uno						X1
-Micro Motoreductor DC 6V					X1
-Encoder magnético para micro motorreductor		        X1
-Driver puente H TB6612FNG.				        X1
-Potenciómetro de 10K						X3
-Fuente de alimentación					        X1
-Chasis

Placa Arduino uno

Arduino uno es una placa electrónica con un microcontrolador ATmega328 , cuenta con 14 entradas/salidas digitales, de las cuales 6 son PWM( los pines : 3,5,6,9,10,11) y otras 6 son entradas analogicas (A1,A2,A3,A4,A5,A6).También incluye un resonador cerámico de 16 MHz, un conector USB, un conector de alimentación, una cabecera ICSP y un botón de reseteo. 

<p align="center">
  <img width="460" height="300" src="https://github.com/GITRONIK1/Control-de-posicion-de-un-motor-DC/blob/master/ImagenesProyecto/Arduino.PNG">
</p>

Características técnicas de Arduino Uno
- Voltaje entrada (recomendado): 7-12V
-Voltaje entrada (limites): 6-20V
-Digital I/O Pins: 14 (de los cuales 6 son salida PWM)
-Entradas Analogicas: 6
-DC Current per I/O Pin: 40 mA
-DC Current parar 3.3V Pin: 50 mA
-Flash Memory: 32 KB (ATmega328) de los cuales 0.5 KB son de arranque
-SRAM: 2 KB (ATmega328)
-EEPROM: 1 KB (ATmega328)
 
Mirando a la placa desde la parte de arriba, este es el esquema de lo que puedes ver.

<p align="center">
  <img width="460" height="300" src="https://github.com/GITRONIK1/Control-de-posicion-de-un-motor-DC/blob/master/ImagenesProyecto/Arduinoesquema.PNG">
</p>

Empezando según las agujas del reloj:
-Terminal de referencia analógica (naranja)
-Tierra digital (verde claro)
-Terminales digitales 2-13 (verde)
-Terminales digitales 0-1/ E/S serie – TX/RX (verde oscuro) – Estos pines no se pueden utilizar como e/s digitales (digitalRead() y digitalWrite()) si estás utilizando comunicación serie (por ejemplo Serial.begin).
-Botón de reinicio – S1 (azul oscuro)
-Programador serie en circuito “In-circuit Serial Programmer” o “ICSP” (azul celeste).
-Terminales de entrada analógica 0-5 (azul claro)
-Terminales de alimentación y tierra (alimentación: naranja, tierras: naranja claro)
-Entrada de alimentación externa (9-12VDC) – X1 (rosa)
-Selector de alimentación externa o por USB (coloca un jumper en los dos pines más cercanos de la alimentación que quieras) – SV1 (púrpura). En las versiones nuevas de Arduino la selección de alimentación es automática por lo que puede que no tengas este selector.
-USB (utilizado para subir programas a la placa y para comunicaciones serie entre la placa y el ordenador; puede utilizarse como alimentación de la placa) (amarillo)
 
Nosotros hemos usado una placa de arduino Uno para hacer pruebas junto con un protoboard pero a la hora del montaje final hemos decidido poner el ATmega 328P independientemente de la placa arduino ya que así reduciremos el espacio y podremos crear nuestro circuito mediante la PCB y que todos los elementos queden unidos sin necesitar “cables”.
 
esquema del ATmega 328P:

<p align="center">
  <img width="460" height="300" src="https://https://https://github.com/GITRONIK1/Control-de-posicion-de-un-motor-DC/blob/master/ImagenesProyecto/atmg.PNG">
</p>

La buena noticia es que podemos programarlo directamente en la protoboard conectando los pines TX y RX a la placa Arduino. Ojo, antes hay que quitar el Atmega328P que hay en la placa Arduino

<p align="center">
  <img width="460" height="300" src="https://github.com/GITRONIK1/Control-de-posicion-de-un-motor-DC/blob/master/ImagenesProyecto/ConexionArduino.PNG">
</p>



<p align="center">
  <img width="460" height="300" src="https://github.com/GITRONIK1/Control-de-posicion-de-un-motor-DC/blob/master/ImagenesProyecto/Arduinoesquema.PNG">
</p>