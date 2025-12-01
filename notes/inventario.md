# Inventario Ansible

Los inventarios en ansible son ficheros que permiten ordenar los hosts donde se van a ejecutar los playbooks de forma ordenada.

El fichero suele ser un `inventory.ini` en el cual dentro, podemos agrupar los hosts en grupos de la siguiente forma:

En el siguiente inventario vamos a tener 3 grupos de hosts

```ini
[gateway]
nombit01
[webserver]
nombit02
[monitoring]
nombit03
```

## Grupos `all` y `ungrouped`

Por defecto, todos los hosts se enrolan en mínimo 2 grupos: `all` y dependiendo de si esta en un grupo o no, al grupo en sí o a `ungrouped`.

`all` para todos los hosts del inventario y `ungrouped` para aquellos hosts que no estan registrados en este fichero.