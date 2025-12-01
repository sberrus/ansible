# Configuración de managed nodes

``` bash
# Creamos usuario ansible de sistema 
sudo useradd --system --shell /usr/sbin/nologin --create-home ansible

# bloqueas el uso de password para usuario ansible
sudo passwd -l ansible

# creación de directorios
sudo mkdir /home/ansible/.ssh
sudo chmod 700 /home/ansible/.ssh
sudo chown ansible:ansible /home/ansible/.ssh

# Añadimos clave pública de control-node
sudo nano /home/ansible/.ssh/authorized_keys

# Dar acceso root a usuario ansible con limitación de comandos ejecutables
# IMPORTANTE: Va a ser necesario incorporar los binarios necesarios por los jobs de ansible a esta lista. De lo contrario fallaran por falta de privilegios.

"""
ansible ALL=(ALL) NOPASSWD: ALL
"""

sudo visudo -f /etc/sudoers.d/ansible

# Verificar que no se pueda logear con contraseña. esperado el siguiente texto (This account is currently not available.)
sudo su - ansible
```