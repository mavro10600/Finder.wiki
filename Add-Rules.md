Para agregar una regla a un dispositvo realizar:

Ejecutar en la terminal:
`udevadm monitor -u`

Conectar el dispositivo y aparecerá algo como lo siguiente:

> UDEV  [10584.553328] add      /devices/pci0000:00/0000:00:14.0/usb1/1-1 (usb)
> UDEV  [10584.553870] add      /devices/pci0000:00/0000:00:14.0/usb1/1-1/1-1:1.0 (usb)
> UDEV  [10584.554428] add      /devices/pci0000:00/0000:00:14.0/usb1/1-1/1-1:1.1 (usb)
> UDEV  [10584.554448] add      /devices/pci0000:00/0000:00:14.0/usb1/1-1/1-1:1.0/tty/ttyACM0 (tty)

el dispositivo de interes es: "**ttyACM0**", por lo tanto agregamos lo siguiente:

`udevadm info -a --path=/devices/pci0000:00/0000:00:14.0/usb1/1-1/1-1:1.0/tty/ttyACM0`

Nos lista varios atributos dentro de los primeros nos interesan elementos claves que diferencien un dispositivo de otro:
> ... looking at parent device '/devices/pci0000:00/0000:00:14.0/usb1/1-1': ...

> ATTRS{idVendor}=="15d1"
> ATTRS{idProduct}=="0000"
> ATTRS{manufacturer}=="Hokuyo Data Flex for USB"

creamos un archivo de 'rules':

`sudo subl /etc/udev/rules.d/90-finder.rules`

y agregamos:

> ACTION=="add", ATTRS{idVendor}=="15d1", ATTRS{idProduct}=="0000", ATTRS{manufacturer}=="Hokuyo Data Flex for USB", SYMLINK+="hokuyo"


guardamos y ejecutamos:

`sudo /etc/init.d/udev restart`

para comprobar que se agregó, desconectamos y volvemos a conectar el dispositivo y listamos:

`ls /dev`

Y debería aparecer