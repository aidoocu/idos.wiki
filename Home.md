IdOS pretende ser un sistema operativo de código abierto para los usuarios de Arduino. Está pensado fundamentalmente para traer a  Arduino la capacidad de utilizar las bondades de un sistema operativo que incluye multitarea de forma parcial, uso de temporizado-res y gestión de energía.
El footprint del código está en el orden de los 4KBytes y de a penas unos 250 Bytes de RAM. 
IdOS está pensado para responder a eventos. Cada tipo de evento será capturado por el kernel y será pasado al protohilo o tarea asociada al evento en concreto.
# Setting up 
* [vscode](https://github.com/bernardoyla/idos/wiki/vscode)
# Simular
Para la simulación en windows he probado con el Proteus. En Macos X se ha probado con simavr. Este será el comando completo para sinmular un Arduino Nano compilado en PlatforIO: simavr -m atmega328p -f 16000000 ~/Documents/PlatformIO/Projects/idOS/.pio/build/nanoatmega328new/firmware.elf Supongo que en Linux funciones de la misma forma que en Macos X.
# Documentación