# Control Node

Los control nodes son los nodos donde se encuentra instalado el paquete de ansible para poder realizar las conexiones.

Se debe tener en cuenta que al ser paquetes que realizan tareas por ssh, dependiendo de la configuración y las tareas que se desean ejecutar, se deberá tener una serie de permisos a nivel de sistema y de permisos de ssh y permisos de usuarios para poder realizar segun que tareas.

Si bien esto puede hacerse para que se haga `become` y ejecute como root, a no ser que sea estrictamente necesario, debe evitarse.