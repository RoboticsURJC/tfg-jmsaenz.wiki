# 02-10-2026

Creado el repositorio. A seguir investigando:

* SNMP
    * ¿Que versión se debería usar de SNMP?
    * ¿Cual es la estructura mínima para un escenario SNMP? <span style="color:red">Respondido el día 06-10-2026</span>
* InfluxDB
* Chart.js

# 06-10-2026

Se ha creado un posible escenario minimo para testear SNMP (localizado en la máquina virtual de Vagrant, en el directorio /home/vagrant/SNMP/).

Preguntas sobre el escenario:
  * ¿Debería estar alguna de las máquinas conectadas (bridged) a Internet? (Necesario para importar paquetes de repositorios y otros elementos necesarios).
  * ¿Es TCP o UDP?

# 15-10-2026

Repositorio copiado en Robotics

# 30-10-2026

Para el diseño del sistema de monitorización, se me ocurrieron dos aproximaciones:

  * Desde la interfaz, ejecuta el escenario y hace la monitorización a la vez. (Puede ser complicada).
  * La interfaz está ubicada en la máquina "manager", y se accede a ella (como si se tratase de una interfaz de un router).

# 12-11-2026

De momento no hay una version de kathara para Debian 13, por lo que la máquina Vagrant será la unica posibilidad para desarrollar.

# 17-11-2026

Plantilla basica para interfaz de arranque de escenarios.

# 18-11-2026

Cambio a versión 5.3.9 de Bootstrap. La versión del último commit (6.0.0) es una versión alpha.

Plantilla basica de display SNMP.

# 15-12-2026

Directorios separados para escenario netgui y kathara.
