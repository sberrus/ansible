# Jinja
Jinja es una forma de poder crear ficheros en base a templates que pueden contener entre otras cosas lógica para saber que aspectos y configuraciones puede tener un host.

En este caso, vamos a crear en la ruta `template` un jinja de ejemplo para escribir un fichero en uno de los hosts seleccionados.

Para esto debemos usar el modulo template

```yaml
---
- name: Write hostname
  hosts: all
  tasks:
  - name: write hostname using jinja2
    ansible.builtin.template:
       src: templates/test.j2
       dest: /tmp/hostname
```

En el test.j2 se define lo siguiente:
``` jinja
My name is {{ ansible_facts['hostname'] }}
```
