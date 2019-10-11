# Informe Laboratorio 2
## Resumen
En el presente informe se encuentra el código de un programa "Blinker", que consiste en la intermitencia del encendido de un led con la ayuda de un arduino, además se le añade un potenciómetro de 10 [kohm], para variar de forma manual la intensidad de la luminosidad.
## Objetivos
* Explicar el funcionamiento de una "Protoboard"
* Potencia de trabajo del Led
* Diagrama eléctrico
* Versionar código
## Método Experimental
Para la conexión de los elementos entre el arduino y la protoboard, se debe seguir el montaje mostrado en la Imagen 1 e Imagen 2 a continuación.
Ambas conexiones se utilizaron con más de un código, el código básico de Blinker (https://github.com/Lucio00/Robotica/commit/170053060306dc5169d41c029f086f0796bec451#diff-75a014b55be4fac246866478c83769c3) proporcionado por el programa de Arduino IDE (https://www.arduino.cc/en/Main/Software), las modificaciones a este para variar el tiempo de encendido y apagado (https://raw.githubusercontent.com/Lucio00/Robotica/master/For%20Blink) y el código con retorno de información a la entrada análoga A0 (https://github.com/Lucio00/Robotica/commit/c174720a4598b80735267adbc5ba6d6c405764c3#diff-75a014b55be4fac246866478c83769c3)

![Conexión LED](https://scontent-scl2-1.xx.fbcdn.net/v/t1.0-9/72480658_10221094503698548_6845621615724593152_n.jpg?_nc_cat=105&_nc_oc=AQmECCSISvBZdQiO9f_naX5Ys9tDED3WRomzt_CCVG1GwcGOQLSWPDcVKTX3U9K5Tcc&_nc_ht=scontent-scl2-1.xx&oh=60d26ae88e77ccdad6df03e18063360f&oe=5E2AA1FA).

Imagen 1. Conexión de un Led y una resistencia.

![Conexión Potenciómetro](https://scontent-scl2-1.xx.fbcdn.net/v/t1.0-9/71758878_10221094451057232_8328555539634061312_n.jpg?_nc_cat=109&_nc_oc=AQmJxGx6AshlZM-ZcA5VmoMjYMBhxGHYCDAZ3MANdQ49e-9GiZ-dCcY3RmYM0MW8i80&_nc_ht=scontent-scl2-1.xx&oh=d94e8333ff01b81eef7c5a96dd144232&oe=5E1915CB)

Imagen 2. Conexión de un Led y un potenciómetro.

## Funcionamiento
### Potencia de Trabajo de un LED
La potencia de trabajo de un Led, va asociada al color de este como se muestra en la Imagen 3, por lo que se debe conectar a una resistencia de modo que el voltaje que pase por este didodo se cercano al que corresponde.

![Potencia de Trabajo de un LED](https://www.inventable.eu/media/EduPaginas/Medir-tension-led/tension-color-leds.png)

Imagen 3. Potencia de trabajo de un LED según su color.

### Protoboard
Una protoboard es un instrumento para facilitar la conexión de elementos en un circuito, debido a su amigable estructura es posible conectar de forma fácil y segura muchos elementos en una misma línea, estén relacionados en el funcionamiento o no, es decir, se accionan simultáneamente.
La forma en que funciona se muestra en la Imagen 4, donde se aprecian las líneas que están conectadas en serie.

![Protoboard](https://scontent-scl2-1.xx.fbcdn.net/v/t1.0-9/73388386_10221095493283287_670686880169197568_o.jpg?_nc_cat=107&_nc_oc=AQl5fvKdTrzLeRmIbzAK0QqRLDMor519VLuT3Xu6lSX_A8oIrz7t_M55jDoUOe7RELk&_nc_ht=scontent-scl2-1.xx&oh=e4bbcfb6fa808f157a6e46514cf8abd8&oe=5E33423E)


Imagen 4. Forma de conexión en una Protoboard.

### Circuitos Eléctricos
A continuación, se presentan los diagramas eléctricos de las conexiones utilizadas entre el Arduino y los elementos correspondientes a cada fase del laboratorio. En la Imagen 5 se encuentra el LED y la resistencia, conectados a los pines GND y 11 del Arduino. Mientras que en la Imagen 6, se observan el LED y el potenciómetro, junto al Arduino, ya que en este caso es el potenciómetro el que actúa como resistencia.

![Circuito Electrico LED](https://scontent-scl2-1.xx.fbcdn.net/v/t1.0-9/72477607_10221095307438641_4973710022988005376_n.jpg?_nc_cat=102&_nc_oc=AQkxP13FTlnMb2BGPn0Oy7RgnUgCsF8D0gO4GRvQZLyLaG5bNvMUwwIED37kuRa90Sk&_nc_ht=scontent-scl2-1.xx&oh=9c2e6098ebba7a474c31b075a2f1c619&oe=5E2D4B76)


Imagen 5. Diagrama eléctrico de la conexión de un LED y una resistencia con un Arduino.


![Circuito Eléctrico Potenciómetro](https://scontent-scl2-1.xx.fbcdn.net/v/t1.0-9/71788765_10221095427321638_7017390010865287168_n.jpg?_nc_cat=109&_nc_oc=AQk144lzaSLT-G2BPqQum9cZM94RXqBdYwEE86LD3E4mH-HCUY4ahYs_M2jo_SNwzfw&_nc_ht=scontent-scl2-1.xx&oh=faf7c79038d374bfebb809e6de9ec688&oe=5E1C64FF)


Imagen 6. Diagrama eléctrico de la conexión de un LED y un potenciómetro con un Arduino.

## Conclusión
Finalmente se concluye que las conexiones realizadas eran las adecuadas, dado que el potenciómetro variaba la intensidad lumínica del LED, no se quemó nigún elemento y se logró recibir un retorno de información de la conexión realizada.
Se versionó el código desde el extraído en Arduino IDLE, pasando por el ciclo "FOR", hasta el código que recibe información a través de un puerto serial. 
