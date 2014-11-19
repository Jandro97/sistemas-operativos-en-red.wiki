# Tema 6  
1. Indica al menos dos desventajas de la utilización de equipos en una red con o sin servidor.
Solución: Una de ellas puede ser la gestión centralizada de los recursos de red, ya que en redes sin servidor, no se puede centralizar este tipo de gestión y en redes con servidor, desde el equipo principal, se pueden administrar los recursos compartidos de forma centralizada. Otra puede ser la flexibilidad de la red a la hora de ampliaciones o cambios. Una red sin servidor es menos flexible, ya que cualquier modificación de la infraestructura informática afecta a todos los equipos. En redes con servidor, los cambios solamente se reflejarán en el servidor, tomando esta configuración el resto de equipos de la red.
2. ¿Puede utilizarse cualquier versión de Linux Ubuntu como servidor de red?
Solución: Sí. Aunque hay versiones Server específicamente diseñadas para este fin, la mayoría de distribuciones de sobremesa de Linux, y en concreto Ubuntu Desktop, se puede utilizar como cliente o como servidor. La diferencia radica en que para que Linux Desktop actúe como servidor tenemos que instalar, posteriormente a la instalación del SO, un conjunto de paquetes extras que le confieran esta característica.
3. ¿Podemos instalar Linux Server y Desktop Server en cualquier tipo de hardware?
Solución: Por lo general sí, cumpliendo los requisitos mínimos para esa distribución.
4. ¿Qué sistema de archivos utilizaremos normalmente para instalar equipos en
entorno Linux? Solución: Ext4 para la partición de sistema y swap para la partición de intercambio. Básicamente, el sistema de archivos ext4 es una versión mejorada de ext2 y ext3, que es la versión del sistema de archivos utilizada en distribuciones anteriores a la 11.10 de forma habitual. Linux también utiliza necesariamente un espacio del disco para realizar la paginación de los programas. Esta zona, llamada de swap, es un espacio del disco que se configura durante el proceso de instalación del sistema y que tiene su propia estructura. El espacio swap en Linux es usado cuando la cantidad de memoria física (RAM) no es suficiente. Si el sistema necesita más memoria y la memoria física está llena, las páginas inactivas de la memoria se mueven al espacio swap. Mientras que el espacio swap puede ser de ayuda para los ordenadores con poca memoria RAM, no debería considerarse como algo que pueda sustituir a la propia RAM ni ampliarla. El espacio swap se encuentra en discos duros o particiones que evidentemente tienen un tiempo de acceso más elevado que la memoria física.
5. Si utilizamos el sistema de archivos ext4 en servidores Linux, ¿qué ventajas ydesventajas encontraremos respecto del sistema de archivos ext3? ![](https://camo.githubusercontent.com/00356fa6892b262b4d02a91490e068f3f1620801/68747470733a2f2f73332d65752d776573742d312e616d617a6f6e6177732e636f6d2f74616d652f657874342e504e47)
6. ¿De qué tipo son las particiones que pueden gestionar los SO de la familia Linux?
Solución: Al igual que en sistemas Microsoft Windows, las particiones que se pueden realizar en Linux son:
•	Primarias. Un máximo de 4.
•	Extendidas. Normalmente una con una o varias unidades lógicas.
•	Lógicas. Particiones dentro de la unidad extendida.
•	Swap. Partición obligatoria para intercambio. Respecto de las versiones de Windows, indicar que el único tipo de partición diferente que puede gestionar Linux es la partición de swap o partición de intercambio, destinada exclusivamente para realizar la paginación de archivos y gestión de memoria virtual.
7. ¿Qué sistemas de archivos pueden gestionar Linux en sus particiones?
Solución: Los sistemas de archivos de las particiones Linux pueden ser del siguiente tipo: • FAT32 o VFAT. Es el sistema de archivos tradicional de MS-DOS y las primeras versiones de Windows. Por esta razón, es considerado como un sistema universal, aunque padece de una gran fragmentación y es un poco inestable. • NTFS. Es el nuevo sistema de Windows, usado a partir del 2000 y el XP. Es muy estable. Tiene el problema de ser privativo, con lo cual otros sistemas operativos no pueden acceder a él de manera transparente. Desde Linux solo se recomienda la lectura, siendo la escritura en estas particiones un poco arriesgada. • Ext2. Hasta hace poco era el sistema estándar de Linux. Tiene una fragmentación bajísima, aunque es un poco lento manejando archivos de gran tamaño. • Ext3. Es la versión mejorada de ext2, con previsión de pérdida de datos por fallos del disco o apagones. En contraprestación, es totalmente imposible recuperar datos borrados. Es compatible con el sistema de archivos ext2. Actualmente es el más difundido dentro de la comunidad GNU/Linux y considerado el estándar de facto. • Ext4. Es un sistema de archivos con registro por diario (en inglés, journaling), anunciado el 10 de octubre de 2006, como una mejora compatible de ext3. La principal novedad en ext4 es Extent, o la capacidad de reservar un área contigua para un archivo. Esto puede reducir y hasta eliminar completamente la fragmentación de archivos. Es el sistema de archivos por defecto desde Ubuntu Jaunty. • ReiserFS. Es el sistema de archivos de última generación para Linux. Organiza los archivos de tal modo que se agilizan mucho las operaciones con éstos. El problema de ser tan actual es que muchas herramientas (por ejemplo, para recuperar datos) no lo soportan. • Swap. Es el sistema de archivos para la partición de intercambio de Linux. Todos los sistemas Linux necesitan una partición de este tipo para cargar los programas y no saturar la memoria RAM cuando se excede su capacidad. En Windows, esto se hace con el archivo pagefile.sys en la misma partición de trabajo, con los problemas que conlleva.
8. ¿Puedo instalar un SO Linux en una partición que no está activa?
Solución: Sí se puede, pero el sistema no arrancará a menos que, por otro medio, indiquemos que la partición activa es en la que acabamos de instalar el SO.
10. ¿Qué diferencia existe entre instalar el SO Linux Server de forma guiada o de
forma manual? Solución: • Particionado guiado. Ubuntu realizará automáticamente el particionado del disco duro asignando el espacio necesario para la partición primaria del sistema y la de intercambio. Al tener más de un disco, podríamos marcar el botón de radio que aparece más abajo y seleccionar uno u otro. • Particionado manual. Es el que vamos a realizar nosotros, y consiste en distribuir el espacio de almacenamiento del disco seleccionado a nuestro gusto. Con este tipo de particionado podemos personalizar el sistema de archivos elegido, el tamaño de las particiones, el tipo, ubicación en el disco y sobre todo, el disco, si es que hay mas de uno, en el que instalaremos el SO.
11. ¿Es obligatoria la partición de swap para instalar Linux Server?
Solución: Sí. Si no la definimos, no podremos instalar el SO ya que no se podrá realizar la paginación de programas en disco.
12. Indica para qué se instalan los siguientes servicios durante la instalación de Linux
Server: DNS, Samba, SSH y Print Server. • DNS Server. Servicio que permite asociar nombres de equipo y de dominio (interno o externo) con direcciones IP de equipos de la red. • Samba File Server. Este servicio es necesario instalarlo para configurar nuestro equipo Samba como un controlador de dominio, y conferirle la opción de compatibilidad de redes Linux y redes Windows, especialmente para poder compartir archivos e impresoras. • OpenSSH Server. Es un protocolo de comunicaciones, utilizado para conectar equipos entre sí, clientes o servidores. Open Secure Shell es una alternativa de código abierto a SSH. Este software incluye servicios y clientes para los protocolos SSH, SFTP y SCP. • Print Server. Este tipo de servicios, se utilizan para hacer que el equipo Linux sea un servidor de impresión.
13. ¿Qué ocurre si durante el proceso de instalación de Linux Server instalamos un
servicio que posteriormente no vamos a utilizar? Solución: Nada. Simplemente que el equipo tardará algo más en iniciarse ya que tendrá que cargar este servicio y los servicios dependientes, pero pasar, no pasará nada aunque no utilicemos el servicio instalado. Después de la instalación, podemos eliminarlo.
14. ¿Se pueden instalar posteriormente en Linux Server los servicios no instalados
durante el proceso de instalación? Solución: Sí. Una vez instalado el SO, manualmente podremos instalar todos los servicios que queramos, e incluso desinstalar servicios que se hubieran configurado durante el proceso de instalación del SO.
15. ¿Puede iniciar sesión el usuario root directamente en el sistema?
Solución: No. De momento el usuario root no tiene contraseña de acceso al sistema, y es por lo que no puede loguearse en el sistema. Cuando el usuario root tenga una contraseña asignada, entonces podrá iniciar sesión en el sistema, a pesar de que esto no sea recomendable.
16. ¿Qué ocurre si durante la instalación de un paquete no ponemos el comando
sudo? Solución: No podremos realizar la mayoría de las operaciones de administración del sistema, como edición de ficheros de configuración, instalación de software, administración de usuarios, etc.
17. ¿Qué ficheros es necesario retocar para cambiar el nombre al equipo?
Solución: En concreto editaremos los ficheros: hosts y hostname. Estos ficheros están situados en /etc.
18. ¿Qué fichero es el que contiene la configuración de IP del equipo?
Solución: El fichero interfaces que está situado en /etc/network.
19. ¿Qué dos valores son obligatorios para configurar la IP de un equipo en modo
consola? Solución: 1. address 192.168.1.X, que indica la dirección IP estática que le asignamos a la interfaz eth0. 2. netmask 255.255.255.0, que es la máscara de subred, indicando el ámbito. Este parámetro es obligatorio siempre y cuando introduzcamos address en la configuración.
20. ¿Es obligatorio poner gateway en la configuración del fichero interfaces?
Solución: No es estrictamente obligatorio, pero en Linux, cada vez que queramos instalar algo necesitaremos tener acceso a los repositorios, y estos están en Internet, por lo que se convierte en algo obligatorio si vamos a configurar nuestro sistema con funcionalidad de servidor. En cambio, si no vamos a hacer nada más que instalar el SO, no es obligatorio.
21. ¿Qué fichero es el que contiene la información referente a los repositorios y en
que ruta se encuentra? Solución: El fichero se llama sources.list y se encuentra en la ruta /etc/apt  

# Tema 7  

1. ¿Puede iniciar root sesión en el equipo directamente?
Solución: No. El usuario root, de momento, tras el proceso de instalación del sistema, no cuenta con contraseña. Es por ello por lo que no puede iniciar sesión en el equipo. Si tuviéramos el entorno gráfico instalado, tendríamos que realizar una configuración especial, en el entorno de entrada al sistema, para permitir que root se pueda loguear al mismo.
2. ¿Qué significa un $ al final del prompt del símbolo del sistema en Linux?
Solución: Indica que el usuario que ha iniciado sesión es un usuario que, independientemente de los permisos que tenga o los grupos a los que pertenezca, es un usuario normal o estándar.
3. ¿Y si aparece el carácter #?
Solución: En este caso, el usuario que ha iniciado sesión es root.
4. ¿Di al menos dos formas de apagar el equipo si hemos iniciado sesión como root?
Solución: Podremos poner cualquiera de estos dos comandos: • root@ubuntuserver:~# reboot • root@ubuntuserver:~# shutdown -r now En este caso no es necesario poner sudo, ya que root es el usuario principal en el equipo. Si estos comandos los ejecutara otro usuario, tendría que poner lo siguiente: • paco@ubuntuserver:~$ sudo reboot • paco@ubuntuserver:~$ sudo shutdown -r now
5. ¿Puede cualquier usuario programar el apagado del SO?
Solución: Sí, pero solo si tiene permisos para ello. Simplemente tendrá que ejecutar cualquiera de estos dos comandos: • paco@ubuntuserver:~$ sudo poweoff • paco@ubuntuserver:~$ sudo shutdown -h now
6. Los comandos shutdown y reboot, ¿pueden utilizarse para lo mismo?
Solución: Sí. Reboot solamente hace eso, reiniciar el equipo, pero shutdown, según el parámetro que le pongamos, puede utilizarse para apagar o para reiniciar el equipo: shutdown -h o shutdown -r
7. ¿Qué hay que tener configurado en el equipo Linux Server para poder instalar
paquetes adicionales? Solución: En el equipo Linux Server debemos tener configurados los siguientes elementos: • El fichero /etc/network/interfaces, para tenerle asignada una dirección IP estática con mascara de subred, puerta de enlace y resolución de nombres, o simplemente tener todo configurado para salir a Internet a través de DHCP. • Que el equipo tenga un nombre único en la red. • Haber actualizado la información de paquetes disponibles en los repositorios: o paco@ ubuntuserver:~$ sudo apt-get update • Haber actualizado el software del equipo: o paco@ ubuntuserver:~$ sudo apt-get upgrade Hecho todo esto, podemos proceder a instalar paquetes en Linux Server.
8. ¿Cómo podemos saber que puertos están abiertos en un equipo Linux Server?
Solución: De varias formas, entre ellas, ejecutando el siguiente comando: • paco@ubuntuserver:~$ netstat -anp --tcp
9. ¿Qué paquete o paquetes son estrictamente necesarios para instalar la
compartición de archivos y compatibilidad con Windows? Solución: En principio bastaría con instalar solamente el paquete samba pero posteriormente tendríamos que añadir otras dependencias para poder configurar determinados accesos a carpetas compartidas a nuestro equipo Linux. Es por lo que directamente, instalaremos todo lo que es necesario para este servidor de recursos compartidos. Los paquetes a instalar son: samba, samba-client, smbfs smbclient, y las dependencias que de ellos se deriven. Para ello se deberá utilizar el siguiente comando. paco@ubuntuserver:~$ apt-get install samba smbclient camba-client smbfs
10. Es necesario reiniciar el equipo tras instalar Samba?
Solución: No. Lo que podemos hacer es reiniciar los servicios de Samba sin tener que reiniciar necesariamente un equipo aunque, a veces, si vemos que el servicio no se reinicia correctamente, podemos hacerlo. Para reiniciar los servicios Samba, podemos ejecutar el siguiente comando: • paco@ubuntuserver:~$ sudo service smbd restart o también • paco@ubuntuserver02:~$ sudo service smbd stop • paco@ubuntuserver02:~$ sudo service smbd start
11. ¿Que significa CUPS?
Solución: Common Unix Printing System o Sistema de Impresión Común de Unix. Es un sistema de impresión, diseñado casi en exclusividad para sistemas operativos tipo Unix, que permite que un ordenador actúe como servidor de impresión. El ordenador que ejecuta CUPS, sea Ubuntu Server o Desktop, actúa como un servidor que es susceptible de aceptar trabajos de impresión desde otros ordenadores de la red.
13. ¿Cuál es el protocolo que se utiliza para iniciar sesión en forma remota en un
equipo Linux Server? Solución: De forma genérica, aunque hay otras muchas formas, realizaremos la conexión mediante los siguientes protocolos: • Telnet. Telnet es un protocolo que permite acceder a la línea de comandos del servidor, para realizar cualquier tipo de administración del sistema, típicamente Linux o Unix. Telnet suele escuchar el puerto 23. Para acceder por Telnet a un servidor necesitaremos que ese servidor de soporte Telnet y además tener una cuenta de usuario en la máquina a la que te conectas. Existen diversos programas cliente que podemos utilizar para hacer Telnet. Uno de los más utilizados es Putty. • SSH. Al ser Telnet es un protocolo poco seguro, en la actualidad prácticamente se ha dejado de usar. Ahora lo normal es utilizar SSH, que es otro protocolo muy similar, aunque con mejoras de seguridad sustanciales. SSH es un protocolo de comunicación en redes muy similar a Telnet, pero en el que todas las comunicaciones viajan de manera encriptada. SSH suele trabajar en el puerto 22 y los programas que permiten comunicación por Telnet lo más normal es que lo permitan también mediante SSH. Por ejemplo, el mencionado Putty también trabaja con SSH.
14. ¿Qué herramienta se utiliza habitualmente para iniciar sesión en forma remota en
Linux Server? Solución: Putty. Normalmente se utilizará esta herramienta para iniciar sesión remota por Telnet o SSH de forma remota tanto desde equipos Windows como Linux.
15. ¿Es lo mismo iniciar sesión con Telnet que con SSH?
Solución: No. La diferencia radica en la seguridad. SSH (Secure SHell) es el nombre de un protocolo y del programa que lo implementa, y sirve para acceder a máquinas remotas de forma segura, a diferencia de Telnet que trabaja sin seguridad de transferencia de datos.
16. Si iniciamos sesión con un usuario estándar de forma remota en Linux Server,
¿podremos instalar software en Linux Server? Solución: Sí. Siempre y cuando el usuario tenga concedidos privilegios o permisos de superusuario en el sistema. La mayoría de los procedimientos sobre máquinas Linux, se pueden realizar remotamente de forma similar a localmente.
17. Si eliminamos un grupo, ¿qué ocurre con los usuarios que pertenecen al mismo?
Solución: Simplemente que pierden los privilegios que se les hubiera concedido al grupo, pero nada más. Los usuarios seguirán existiendo, podrán loguearse en el equipo, tendrán su carpeta personal de trabajo, etc.
18. ¿Que comandos se utilizan para gestionar contraseñas?
Solución: Los comandos chage y passwd.
19. ¿Qué características tienen los usuarios que pertenecen al grupo admin?
Solución:Son usuarios administradores del sistema, y pueden realizar casi todas las operaciones en el mismo, como dar de alta usuarios, impresoras, instalar software, actualizar el equipo. Por defecto el usuario principal del equipo o el usuario que lo instaló pertenecen a este grupo.
20. ¿Puede un grupo contener otros grupos?
Solución: Sí. No es lo más habitual, pero puede darse el caso.
21. ¿Puede tener un usuario dos entradas en el fichero /etc/passwd?
Solución: No. Solamente podrá contener una entrada por cada usuario dado de alta en el sistema, ya que el UID del mismo tiene que ser único.  

# TEMA 8  

1. ¿Qué nombre recibe el servicio de Samba?
Solución: En la versión de Samba que nos ocupa y que es la 3.6, recibe el nombre de smb. En versiones anteriores, recibe el mismo nombre que el paquete: samba.
2. ¿Es necesario reiniciar el equipo cuando terminamos de instalar Samba?
Solución: No. Basta con reiniciar los servicios de Samba, aunque si no hacemos esto sí que tendremos que reiniciar el equipo. paco@ubuntuserver:~$ sudo service smbd stop paco@ubuntuserver:~$ sudo service smbd start
3. ¿Es necesario el paquete smbclient en el Servidor Linux?
Solución: Sí, si lo que queremos es poder explorar los recursos compartidos de otros equipos en la red. En otro caso no es obligatorio.
4. ¿Se puede administrar Samba sin instalar SWAT?
Solución: Sí. Basta con editar el fichero de configuración /etc/samba/smb.conf y modificar manualmente los parámetros deseados. Lo único que ocurre es que, manualmente, es bastante probable cometer errores en los datos introducidos, ya que son muchos los parámetros a modificar.
5. La contraseña de root para administrar SWAT, ¿tiene que ser obligatoriamente la
misma que la que utiliza para entrar al sistema? Solución: No. Pero por cuestiones de compatibilidad y para la posterior integración de clientes en el dominio, es muy conveniente que sea la misma.
6. ¿Qué usuarios pueden hacer que un equipo Linux se convierta en controlador de
dominio? Solución: Cualquier usuario que tenga permisos de administrador en el sistema. Normalmente es el usuario root el que realiza esta operación, o el usuario principal del equipo, ya que cualquiera de ellos pertenece al grupo de usuarios adm, grupo que tiene privilegios para realizar estas u otras operaciones de administración avanzadas. Cualquiera que tenga privilegios de superusuario o root en el equipo que se administrará y dará de alta como controlador de dominio. Lo normal es que estas tareas las realice el usuario root.
7. ¿Con qué comando se establecen contraseñas para los usurarios que desean
administrar SWAT? Solución: Una vez logueado con el usuario adecuado, ejecutaremos los siguientes comandos: paco@ubuntuserver:~$ sudo -s paco@ubuntuserver:~$ passwd
8. ¿De qué forma se puede administrar SWAT desde otro equipo de la red?
Solución: Introduciendo en el equipo desde el que queremos administrar SWAT, sea Windows o Linux, en el cuadro de dirección del navegador: http://localhost:901
9. ¿En qué ubicación podemos encontrar el fichero de configuración smb.conf de
Samba? Solución: En el directorio /etc/samba.
10. ¿Qué indican los caracteres # y ; en el fichero smb.conf ?
Solución: Cada línea precedida de # es una línea que no tiene valor a efectos de configuración ya que se considera un comentario. Si la línea tiene un ; indica que la línea está inactiva. Si la línea no contiene nada, es que es una línea que tiene efectos en la configuración.
11. ¿Qué significa cada una de las partes de esta línea: http://localhost:901?
Solución: • http. Hiper Text Trasfer Protocol o Protocolo de Transferencia de Hipertexto, utilizado normalmente para la navegación en entornos web. • //localhost. Equipo local o máquina en la que nos encontramos situados. • 901. Puerto de comunicaciones utilizado por el protocolo TCP/IP para realizar la transferencia de información por http. • :. Se utilizan para separar las diferentes partes de la orden.
12. ¿Puede cualquier usuario administrar SWAT?
Solución: Sí. Siempre y cuando se haya indicado esta circunstancia a la hora de instalar el paquete, y en vez de indicar que será root el administrador de esta herramienta, indicar que lo sea otro usuario del equipo. No es lo normal, pero cualquier usuario con privilegios de administrador puede administrar SWAT.
13. ¿En qué parte de SWAT podemos modificar la configuración del servidor Samba?
Solución: En la sección Global. En esta pantalla, trabajaremos para definir los parámetros de configuración generales del servidor Samba. Aquí, indicaremos cuestiones tan importantes como que el equipo Linux es el controlador de dominio.
14. ¿Qué significa cada uno de los siguientes parámetros en el fichero smb.conf?
a) Workgroup b) netbios name c) domain logons Solución: • workgroup = DOMINIO. En esta casilla introduciremos el nombre NetBios del dominio que queremos crear. • netbios name = NOMBRE. En esta casilla introducimos el nombre NetBios del equipo, que no debe coincidir con el nombre de workgroup. • domain logons = yes. Habilitamos el soporte para controlador de dominio, es decir, indicamos que el equipo Linux actuará como tal, sobre todo, para cuando en él validemos clientes Windows. Si no activamos esta opción será imposible unir equipos clientes Windows XP y Vista al controlador de dominio.
15. ¿Cómo se reinician los servicios de Samba?
Solución: En la pantalla principal de SWAT, desde la sección Status pulsaremos el botón Restar All. También podemos reiniciar el servicio de samba tecleando el comando: paco@ubuntuserver:~$ sudo /etc/init.d/samba reboot En las últimas versiones de Ubuntu, el comando es diferente: root@server:~# sudo service smbd stop root@server:~# sudo service smbd start
16. ¿Qué entrada del fichero smb.conf se utiliza para habilitar el login de usuarios en el
controlador de dominio? Solución: La entrada: domain logons = yes Habilitamos el soporte para controlador de dominio, es decir, indicamos que el equipo Linux actuará como tal, sobre todo, para cuando validemos en él clientes Windows. Si no activamos esta opción será imposible unir equipos clientes Windows XP/Vista/7/8 al controlador de dominio
17. ¿Qué comando se utiliza para listar los usuarios de Samba en un equipo?
Solución: Se utiliza el comando siguiente: paco@ubuntuserver:~$ sudo pdbedit -L paco@ubuntuserver:~$ sudo pdbedit -Lv
18. ¿Cuántas contraseñas tiene root si es usuarios Linux, administra SWAT y es usuario
Samba? Solución: Tres. Una como usuario Unix, otra como usuario Samba y otra para administrar SWAT. Se recomienda que estas contraseñas, en redes que no requieren demasiada seguridad, sean iguales.
19. ¿De qué forma se asigna una contraseña Samba a un usuario?
Solución: Tecleando el siguiente comando e introduciendo la contraseña Samba. El nombre de usuario Windows que se le asignará a este usuario será el mismo. paco@ubuntuserver:~$ sudo smbpasswd -a pepe New SMB password: ******** Retype new SMB password: ******** Added user pepe. En este ejemplo hemos asignado contraseña al usuario pepe, pero tendríamos que realizar esta operación para todos los usuarios Samba.
20. ¿Qué formas conoces de agregar usuarios Samba al sistema?
Solución: Dos, si trabajamos en entorno terminal y una más si trabajamos en entorno gráfico. Siempre y cuando tengamos añadidos ya los usuarios Linux al equipo, podemos realizar esta operación de las siguientes formas: • Desde system-config-samba. Herramienta a la que podemos acceder desde Sistema > Administración > Samba, solo si trabajamos en entorno gráfico de Ubuntu. • En entorno comando. Tecleando el siguiente comando e introduciremos la contraseña Samba. paco@ubuntuserver:~$ sudo smbpasswd -a nombre_usuario • Desde SWAT. Haremos clic desde la pantalla principal en la sección Password. Introduciremos un nombre de usuario Unix creado con anterioridad, su contraseña por duplicado y pulsaremos el botón Add New User.
21. ¿Cuántas formas conoces de administrar recursos compartidos con Samba?
Solución: Al menos dos: manualmente trabajando con el fichero /etc/samba/smb.conf, y desde SWAT.
22. ¿Qué parámetros hay que indicar para que cualquier usuario de la red pueda acceder
a un recurso Samba y pueda escribir en él? Solución: Deberemos compartir el recurso como público y, de esta forma, utilizando el parámetro writable = yes o read o nly = no, cualquier usuario podrá escribir en la carpeta compartida. Si la carpeta no es pública, la diferencia es que se nos pedirá login y contraseña para acceder a ella, pero indicaremos los mismos valores para poder escribir sobre el recurso compartido.
23. ¿Es correcto el comando $ sudo smbclient //192. 168.1.0/word?
Solución: No. Aunque la sintaxis es correcta, no podemos conectar con un equipo que tiene la dirección de red 192.168.1.0, ya que esta dirección nunca será una dirección válida de host. Es una dirección de red. El resto del comando es correcto.
24. ¿Qué comando se utiliza para saber qué equipos hay en la red en entorno comando?
Solución: El comando utilizado para esto es el comando namp con algún parámetro, tal y como se muestra a continuación: paco@ubuntuserver:~$ sudo nmap -sP 192.168.1.1-255 paco@ubuntuserver:~$ sudo nmap -sT -PI -PT 192.168.1.0/24
25. ¿Con qué comando podemos conocer los recursos compartidos de un equipo en la
red? Solución: Con el comando smbclient y algún parámetro: paco@ubuntuserver:~$ sudo smbclient –L \nombre_equipo
26. ¿De qué forma indicamos que cualquier usuario de la red tiene acceso a un recurso
compartido en Linux? Solución: Marcando la casilla Acceso de invitado cuando compartimos la carpeta que deseamos o en el fichero smb.conf indicando guest ok = yes.
30. ¿Son iguales los usuarios Linux y los usuarios Samba?
Solución: No. Aunque tienen relación, no son iguales, y se dan de alta para cuestiones diferentes. Los usuarios Unix, se utilizan para conectarse al sistema Linux, siendo este un equipo que no es controlador de dominio. Con los usuarios Samba, nos validaremos al equipo siempre y cuando este sea un controlador de dominio y los utilizaremos para acceder a los recursos compartidos desde otros equipos de la red, operación que no posible con los usuarios Unix.
31. ¿De qué forma se gestionan usuarios UNIX? ¿Y los usuarios Samba?
Solución: Con los comandos adduser, deluser, addgroup y usermod, entre otros. Podemos hacerlo de dos formas, siendo la normal utilizando el comando smbpasswd. La otra forma es utilizar la opción Password en SWAT para gestionarlos.
32. ¿Puede existir un usuario Samba si no existe su usuario equivalente en UNIX?
Solución: No. Todos los usuarios Samba deben tener su referencia y asociación con un usuario Linux. A la inversa sí que puede ser, es decir, sí que pueden existir usuarios Linux que no sean usuarios Samba.
33. ¿Con qué herramienta se administran gráficamente los usuarios y recursos Samba?
Solución: Con SWAT en las pestañas Pasword y Shares, respectivamente.
