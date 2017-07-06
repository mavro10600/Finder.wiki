Como usar el repositorio
Creas tu cuenta y hacer un fork del repositorio que queramos usar.

Primero, bueno, hay dos formas de usar github, una es directamente en el navegador. La opcion es crear un branch, darle un nombre y modificar lo que quieras. Lo siguiente seria darle en Create new pull request  donde describes los cambios hechos y luego te da la opcion de hacer  algo lamado Merge, Merge une la rama recién creada a la rama original (master) es decir los cambios realizados.
Si no tienen permisos de colaboracion en el repositorio, tienen la opción de incluso hacer el pull request entre repositorios forkeados. 
Si lo hacen en su lap, con ubuntu, y ya hicieron 
$sudo apt-get install git
Ahora en /home 
$git config --global user.name "username"
$git config --global user.email "email"
Usando lo correspondiente a la cuenta que crearon

Luego hacemos un git clone del repositorio que forkeamos,  digamos que si yo me llamo mavro, usariamos algo asi como
$git clone https://github.com/mavro/Finder
Y ahora usen el comando 
$git remote add origin https://github.com/mavro/Finder
Esto hace que los cambios realizados se suben al repositorio clonado. En realidad el proceso es diferente si hubieramos inicializado nosotros el repositorio. En este caso, lo clonamos.
Ahora, lo mas impotante, la metodología de trabajo es que siempre que empiecen a trabajar en algo, usen el siguiente comando

Esta es la metodologia a seguir, el modelo es de repositorio cpmpartido, creo que existen otros, pero este es el mas parecido. En lugar de hacer push hacia el master siempre, creamos una rama (branch), sobre la cual vamos a trabajar, subimos dicha rama al repositorio y nos vamos a la p[agina de github del repo, ahi vemos el branch y hacemos pull request y posteriomente merge (la traduccion es algo como unir) a la rama princpal (master):

Creating a new local branch and creating a pull request

* Update your master branch:  
`git checkout master`  
`git pull`  
* Create new local branch:  
`git checkout -b new_feature_branch`  
* Do your work.  
* Commit your work   
`git add my_work`  
`git commit -m "Issue #N Update to X Y Z"`  
* Update master   
`git fetch --all`  
* Rebase to the tip of master  
`git rebase master`  
* Push local branch  
`git push origin new_feature_branch`  
* Create pull request on Github  


**Documentación del repositorio**

La carpeta llamada Energia tiene las bibliotecas necesarias para compilar los programas en la subcarpeta libraries, se tienen las bibliotecas para usar el dinamixel, para leer los encoders, la biblioteca Messenger es bastante importante.
Además están los programas que se crearon en pruebas para generar el programa final. 

**encoders.ino**
	Este programa controla la base, es decir las ruedas de la actual base móvil, son cuatro ruedas y cuatro encoders optoelectronicos y controladores Talon, este es el programa base para hacer el nuevo programa para usar los OSMC y las roboclaw de los bracitos.Tomando como referencia el programa prueba_roboclaw_serial_node  

**encoders_prueba_ros**
	Este programa se uso para debuggeo del programa  encoders.ino, ya que ese funciona con la biblioteca Messenger y para ver si estas enviando bien los valores de los encoders, este programa tiene una 	funcion de ReadSerial que permite usar el Monitor serial de Energia.

prueba_roboclaw
	Es un programa básico para probar la conexion de dos roboclaw por serial a una stellaris, unicamente haciendo un request de la version del firmware de la roboclaw
	
**prueba_roboclaw_ros**
	Este programa fue una primera version deun programa de control para el brazo, usando rosserial, sin embargo, es muuuuyyy lento, y la conexión es inestable, se traba mucho, y no permite usar en tiempo real el brazo. Sin embargo en su momento funcionó, quizás alguien que tenga tiempo puede revisar el programa y enconrar si moviendo algun parámetro se puede mejorar este problema. Yo, sospecho que es de sincronización de instrucciones. Actualmente se usa el programa prueba _roboclaw_serialnode que usa la biblioteca Messenger para funcionar, actualmente funciona bastante bien

**prueba_roboclaw_ros_1tarjeta**
	Este programa fue de debuggeo para el programa prueba_roboclaw_ros, actualmente no funciona bien

**prueba_roboclaw_serialnode**
	Este programa usa la biblioteca messenger para enviar todo por Serial, sin utilizar Rosserial, enla laptop, se usa otro programa en Python llamado launchpad_node_brazo que usa a su vez otra biblioteca llamada SerialDataGateway que permite convertir la comuncación serial de la Stellaris en tópicos de Ros y a su ves convertir tópicos a instrucciones para los controladores de los motores (roboclaw)

**encoder_digital.ino**
        Es el programa basico para hacer funcionar un encoder as5043 de manera digital usando una stellaris

**encoder_digital_rutina.ino**
        Este programa es para probar de manera digital varios encoders , digamos es un programa intermedio
**encoder_digital_rutina_error_msg.ino** Este programa es para probar varios encoders de foma digital, muestra en el puerto serial a 9600 los valores de los encoders y un codigo de status de cada uno de los encoders conectados. Digamos que el uso de este programa es para probar los encoders solitos, si funcionan o no, sin usar ros, usando unicamente el monitor serial de l IDE.


**traccion_stellaris.ino**
Este es un programa que mueve la base, sin embargo es leyendo los encoders de forma analogica desde la roboclaw. Es un programa intermedio. Ya que se cambio a encoders digitales. Actualmente se cambio al programa traccion stellaris digital.ino

**traccion_stellaris_digital.ino**
Este es una copia del programa traccion digital, pero usando encoders digitales tanto para la parte de traccion como para los flippers. Este es el programa definitivo actual.


**catkin_et**

Esta carpeta, es la de los programas de control usando ROS en la laptop
En /src/beginner_tutorials/scripts :
Los programas mas importantes son:

**launchpad_node.py**
Este programa convierte los mensajes Seriales de la launchpad de la base a topicos en ROS y se suscribe a otros topicos de velocidad para convertirlos en comandos de control para los controladores Talon de la base, hayq ue modificarlo, junto con encoders.ino para la nueva base.

**launchpad_node_brazo.py**
Hace lo mismo que el programa anterior, pero va con el programa prueba roboclaw_serial_node. Actualmente funciona bien

**tele.py**
Este programa hace el control teleoperado de la base, usando el teclado


**En /src/teleoperation/src**
**encoders_values.txt**
Este documento sirve para los valores de mapeo de los encoder lineales, se usa en el programa joint_state_publisher_node.cpp para convertir los valores de los encoders a radianes

**joint_state_ublisher.cpp**
Este progrma convierte los topicos de los encoders a valores en radianes, necesarios para la simulacion en rviz

**teleoperation_node.cpp**
Este programa sirve para hacer el control usando el control de xbox360.
****# ### ## # 