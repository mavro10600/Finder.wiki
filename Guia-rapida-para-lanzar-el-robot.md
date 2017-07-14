Primero revisar que ambas computadoras esten en la misma red, la computadora de a bordo debe ser la Lenovo, o la laptop de Mauro, la direccion ip estatica de la Lenovo es 192.168.100.50 y la de la laptop de mauro es 192.168.100.51. Entonces, la computadora del operador es la Asus superpoderosa, en ella, abrimo una terminal Ctrl+Alt+T, bueno, abrimos varias, unas 8 o 9 . Para empezar, si estamos en la computadora asus, debemos entrar a la computadora del robot por ssh (secure shell). Esto , hay dos formas, una usando el clasico ssh finderRobot@192.168.100.50 o mavro@192.168.100.51 y ponemos la contrasena. y la forma f[acil es usando el script que gerardo programo . Primero nos aseguramos dse estar en home $cd ~  y luego ./robot.sh y ponemos la contrasena.
Para la laptop de mauro aunn no hay un script :).

Veamos , lo siguiente es mmm hacer eso en unas seis terminales.
En la primera lanzamos roscore

     $ roscore


En la segunda lanzamos el nodo de control de la stellaris de la base:


    $rosrun beginner_tutorials base_launchpad.py


En la tercera lanzamos el nodo de control de la stellaris del brazo:


    $rosrun beginner_tutorials launchpad_node_brazo.py


En la cuarta lanzamos el nodo de control de la stellaris del dynamixel:
TODO poner los comandos de la stellaris del dynamixel


    $rosrun 

Los tres nodos anteriores deben ser vigilados por el operador que no se pongan en rojo. Si se ponen en rojo es que sucedio algo malo en el robot. Probablemente hubo un falso o un pico de voltaje o corriente que hizoq ue la stellaris correspondiente se desconectara de la computadora o tuviera algun error inesperado. Si se pone en rojo, debemos de darle Ctrl+c y relanzar el nodo, hasta que jale.  

En la quinta ventana, lanzamos teleoperation node, este nodo es importantisimo. Si se nos olvida correrlo, y lanzamos los dos nodos siguientes, el robot comenzar[a a moverse de form automatica, y es muy peligroso.


    $rosrun teleoperation teleoperation_node


Este nodo es el que sirve de intermediario entre el nodo que lee las senales del joystick y las stellaris. Una vez que se lanza. En las tres ventanas anteriores deberiamos de ver que se empiezan a generar mensajes de control de motores. En la de base_launchpad.py la secuencia de comandos son 0 0 64 64 64 64 . Los primeros dos ceros son de control de los dos motores de traccion. Los siguientes cuatro 64's son las senales de control de los motores de los flippers. Son por roboclaw, asi que deben de ser 64 en paro, 127 en maxima hacia un lado y 0 en maxima hacia el otro lado. Si corremos el nodo $ rosrun joy joy_node e intentamos mover los flippers, y el robot esta energizado, se van a  mover. Pero la traccion no va a funcionar, dado que necesita otros dos nodos para funcionar, ya que son nodos de control de velocidad que estan entre las senales del joystick y el nodo de la stellaris_base. 
En el de launchpad_node_brazo, tenemos que aparecen mmm 6 valores , 1500 64 64 64 64 64, el primer 1500 es para el talon de la base. Los siguientes cuatro son de los comandos de hombro, codo y roll y pitch. El ultimo es del ultimo roll, o le llamamos yaw. En fin. 
De el otro nodo, de la stellaris_dynamixel, no tengo ni idea, cesar dabera explicarlo :)

En la sexta ventana corremos el nodo de control de velocidad 


    $rosrun beginner_tutorials left_node.py
Y en la otra 


    $rosrun beginner_tutorials right_node.py


Reitero, si corren estos nodos sin haber lanzado antes el nodo teleoperation node. el robot  va  aempezzar a moverse a maxima velocidad.

Ahora, veamos. mmm. Ahora, en otra ventana, qen la que no hayamos corrido el nodo del robot . Es decir, en  la terminal de la computadora Asus, lanzamos el nodo del joystick


    $rosrun joy joy_node

Ahora, esto es unicamente para lanzar el robot, la parte de las camaras e interfaz y el SLAM. Deberiamos explicarlo en otro momento.

Por cierto. Si ya la confiabiliodad de las placas de stellaris y de la electronica es muy altA. Podemos lanzar directamente un roslaunch que comprime todo lo que acabamos de lanzar:


    $ roslaunch beginner_tutorials base_only_launchpad.launch





