IdOS pretende ser un sistema operativo para dispositivos de recursos restringidos. Está escrito incluyendo el framework de Arduino, por lo que está pensado fundamentalmente para traer a los usuarios de Arduino la capacidad de utilizar las bondades de un sistema operativo que incluye multitarea de forma parcial, uso de temporizado-res y gestión de energía.
A pesar de que esté diseñado para ser trabajado en Arduino y las aplicaciones selectivamente se escriban en C++, el código está escrito comple-tamente en C.  
El footprint del código está en el orden de los 4KBytes y de a penas unos 250 Bytes de RAM. 
IdOS está pensado para responder a eventos. Cada tipo de evento será capturado por el kernel y será pasado al protohilo o tarea asociada al evento en concreto.
# Documentación