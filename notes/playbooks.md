# Playbooks

Para resumir, un playbook es una forma de tener en un formato yaml una serie de instrucciones que ansible ejecutará siempre de la misma forma.

La idea es la de poder, detectado una serie de comandos que son repetitivos, crear un playbook de forma que se pueda automatizar estas ejecuciones para ejecutarlas las veces que las necesitemos.

# Plays

Un playbook consta de varios `plays` de forma ordenada que a su vez, cada `play` tiene dentro `tasks` que son las ejecuciones que se realizan.

Una de las cosas que hay que entender de cada play es que estos pueden ser ejecutados en otros entornos y hosts.

De forma que podemos hacer que unas `tasks` se ejecuten en un servidor de apache, otro en la BBDD etc...

Cada play como mínimo necesita 2 cosas:

- Los hosts donde se va a realizar usando los patterns.
- Las tareas que se van a realizar.

# Tasks

Los `tasks` son las ejecuciones que hacen los `plays` que se basan en los modulos que se ejecutan y realizan las tareas que esperamos que se ejecuten. También son ordenadas en función de como aparezcan en su respectivo YAML.

# Module
Son los bloques de codigo que ejecutan las tasks para realizar las operaciones en los hosts.

# Playbook de ejemplo

En el siguiente playbook, podemos desgranarlo de la siguiente manera:

En el siguiente hay 2 plays que se van a ejecutar en hosts diferentes por sus host_groups.

En primer play ejecutará en el host_group `webserver` 2 tareas: verificar que apache se encuentre en la versión `latest`; luego, va a copiar el jinja en /srv/httpd.j2 y lo va a usar para crear /etc/httpd.conf en el host correspondiente.

En el segundo play, lo que se hace es para los hosts del host_group `databases` lo siguiente: Asegurar que postgresql esta instalado en la versión `latest` y luego asegurar que este started.

``` yaml

# Play 1 actualizar los webservers 
- name: Update web servers # descripción de la play
  hosts: webservers # pattern donde se ejecutará
  remote_user: root 

  # Tarea 1 de play 1
  tasks:
  - name: Ensure apache is at the latest version
    ansible.builtin.yum:
      name: httpd
      state: latest

  # Tarea 2 de play 1
  - name: Write the apache config file
    ansible.builtin.template:
      src: /srv/httpd.j2
      dest: /etc/httpd.conf

# Play 2 actualizar los servidores de BBDD
- name: Update db servers
  hosts: databases
  remote_user: root

  # Tarea 1 de play 2
  tasks:
  - name: Ensure postgresql is at the latest version
    ansible.builtin.yum:
      name: postgresql
      state: latest

  # Tarea 2 de play 2
  - name: Ensure that postgresql is started
    ansible.builtin.service:
      name: postgresql
      state: started
```

# Ejecución de playbooks
Para ejecutar playbooks, se puede hacer de la siguiente forma:

```bash
# Ejecutar playbook (usa por defecto el inventario /etc/ansible/hosts)
ansible-playbook playbooks/playbook.yml


```