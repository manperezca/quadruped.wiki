En la siguiente página se observan los distintos componentes que será utilizados para un funcionamiento satisfactorio del proyecto.

## Módulo ESP32 - WROOM
Se escogió el módulo WROOM para la realización del diseño debido a la distibución de sus pines, tomando en cuenta el limitado espacio en el cual se trabajó.

![image4](https://github.com/manperezca/quadruped-gas-detector/blob/main/multimedia/ESP32-WROOM.png)
## ServoMotores - MG90D
Para garantizar el movimiento de las cuatro patas del dispositivo, se optó por los servomotores MG90D, debido a su bajó consumo y fácil trabajo.

![mage5](https://github.com/manperezca/quadruped-gas-detector/blob/main/multimedia/MG90D.jpg)
## Módulo monitor de corriente - INA219
Se plantea el uso de este componente con el fin de monitorear el consumo de corriente, debido a la cantidad de servomotores que serán utilizados.

![image6](https://github.com/manperezca/quadruped-gas-detector/blob/main/multimedia/ina219.jpg)
## Acelerómetro - Giroscopio MPU9250
Este componente se utiliza para garantizar el rastreo en hasta 9 ejes, el cual en este proyecto se utiliza para monitorear los movimientos de los servomotores.

![image7](https://github.com/manperezca/quadruped-gas-detector/blob/main/multimedia/mpu9250.jpg)
## Conversor DC-DC Mini 360
Este dispositivo en capaz de entregar una corriente constante de 3A a 1.8A, de los cuales dos estarán destinados a cuatro servos cada uno, mientras que el último estará destinado al ESP32.

![image8](https://github.com/manperezca/quadruped-gas-detector/blob/main/multimedia/mini360.jpg) 
## Alimentación - Baterías 18650
Finalmente, para la alimentación, se plantea el uso de dos baterías recargables 18650, las cuales entregan un voltaje de salida de 3.7V, el cual conectando las baterías en serie, nos da un voltaje de salida total de 7.4V, suficiente para alimentar todos los dispositivos utilizados.

![image9](https://github.com/manperezca/quadruped-gas-detector/blob/main/multimedia/baterias.png)