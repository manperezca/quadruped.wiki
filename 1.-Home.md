#  Quadruped Dog
 ### Integrantes:
 * Manuel Alejandro Pérez Carvajal 🧑‍🔧
 * Daniel Castellanos Flórez 🧑‍💻
 * Alejandro Fernández Astaiza 🧑‍💼
 * Eddy Santiago Delgado Caro 🧑🔬

  ## Introducción
  Este es el repositorio del proyecto de la asignatura **Sistemas Embebidos** del semestre 2022-II (Universidad Nacional de Colombia - Sede Bogotá). A continuación se mostrará el proyecto de un robot cuadrúpedo de SoC, donde a partir de un microprocesador y diferentes periféricos se realizan operaciones que permiten el movimiento del robot.

  *Requerimientos principales:* 
  * Comunicación dispositivo - Aplicación mediante WiFi.
  * Moviemiento simple e intuitivo acorde a las instrucciones dadas por el usuario.
  * Sistema de alimentación sencillo de reemplazar.

  *Otros requerimientos:* 
  * Amigable con el usuario.
  * Posibilidad de agregar funciones extra por medio de pines GPIO no programados.

  *Alcance:* Apto para todo el público que este interesado en el funcionamiento de un robot cuadrúpedo con similitudes animales.

  ## Diagrama de bloques
  A continuación, se presenta el diagrama de bloques general sobre el funcionamiento del robot.
    ![image1](https://github.com/manperezca/quadruped-gas-detector/blob/main/multimedia/Imagenes/introduccion/diagramabloques.png)
Sin embargo, debido a la complejidad del proyecto, se optó por eliminar el componente detector de gas, por lo tanto, el resultado final es el 
    siguiente diagrama de bloques.
![image2](https://github.com/manperezca/quadruped-gas-detector/blob/main/multimedia/Imagenes/introduccion/diagramabloques2.png)
 
  ## SoC
  A continuación, se presenta el SoC planteado luego de realizar los cambios pertinentes.
    ![image3](https://github.com/manperezca/quadruped-gas-detector/blob/main/multimedia/Imagenes/introduccion/SOC2.jpg)
   

  ## Objetivos:
* Diseñar y realizar el montaje de un sistema capaz de alimentar y mover 12 servomotores de forma coherente, y así asimilar el comportamiento animal de un perro.
* Implementar una aplicación web que tenga como objetivo controlar el movimiento del dispositivo mediante un elemento externo, como un celular, con la ayuda de un conexión unidireccional mediante una red WiFi.

