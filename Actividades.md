# Tema 1  
1. *Indica al menos dos desventajas de la utilización de equipos en una red con o sin servidor.*  
A) Una de las desventajas de la utilizacion de equipos en una red con servidor es que cuando el servidor se cae, a   todos los equipos conectados a este servidor les afecta.  
B) Una desventaja de utilizar equipos en una red sin servidor es que no se pueden compartir datos, hay un riesgo mucho mayor de perdida de informacion y los sistemas de seguridad son casi inexistentes.  
* *¿Cuantos servicios necesita un SO como mínimo para ser servidor?*  
Servicio de compartición de recursos, seguridad, servicios de impresión, servicios de red.    
* *Indica al menos dos SO en entorno cliente y dos en entorno servidor.*  
**Cliente**: Windows XP, Windows 7  
**Servidor**:Windows Server 2008, Ubuntu server    
* *¿Cuantos equipos puedo integrar en una red local con o sin servidor?*  
  en una red de clase A alrededor de 16.000.000  
  en una red de clase B alrededor de 65.000  
  en una red de clase C alrededor de 260  
* *¿Se puede instalar Windows 2008 R2 Server en cualquier tipo de hardware? Indica los requerimientos mínimos de instalación para este sistema operativo.*  
Procesador min.= 1GHz  
Memoria min.= 512 MB de RAM  
Espacio en disco disponible= 8GB  
* *¿Que sistema de archivos utilizaremos normalmente para instalar equipos en entorno Windows Server.* Principalmente se utiliza NTFS 
* *Si utilizamos el sistema de archivos FAT en servidores Windows, ¿que ventajas y desventajas encontraremos respecto del sistema de archivos NTFS?*  
**Ventajas**: utiliza menos espacio en el disco y en la memoria  
**Desventajas**: no permite archivos superiores a 4GB  
* *¿De que tipos son las particiones que pueden gestionar los SO de la familia Server de Windows?*  
Primarias, Logicas y Extendidas    
* *¿Puedo instalar un SO en una particion que no este activa?*  
No, no se puede    
* *¿Se pueden redimensionar particiones durante el proceso de instalacion en Windows Server? Indica si es el caso, en que versión se puede realizar esta operacion.*  
  Sí, se pueden redimensionar durante el proceso de instalación.Las versiones son server 2003 y 2008  
* *¿Se puede instalar Windows 2008 R2 Server en particiones de tipo FAT32?*  
Si    
* *Indica que servicios o funciones estan instalados en Windows 2008 R2 Server al terminar la instalacion del SO*  
Servidor Web, de aplicaciones, de impresoras, servicios de dominio de Directorio Activo, servidor DHCP, DNS, de fax, de archivos, de acceso y politicas de red y terminal services.    
* *¿Puedo decidir, durante el proceso de instalacion, las funciones que incorporara mi SO Windows Server? Indica esta respuesta para las dos versiones.*  
Si, se puede hacer en ambas versiones.    
  
# Tema 2   
1. *¿Todas las versiones de Windows pueden trabajar en varias plataformas hardware?*  
Si    
* *¿Cual es la característica que determina la portabilidad de estos SO?*  
Es que pueden trabajar en varias plataformas  
* *¿Se puede iniciar Windows Server en modo seguro?*  
  Sí, pulsando la tecla F8  
* *Si suspendemos el equipo y se corta el suministro de corriente eléctrica, ¿que ocurre en el sistema?*  
Saltará un mensaje para que especifiques porqué se ha apagado el equipo, aparte de iniciarse Server con las herramientas de diagnostico.  
* *Es lo mismo un dominio que el Directorio Activo o Active Directory?*  
Si, dominio es lo mismo que directorio activo
* *¿Un grupo se considera unidad organizativa?*  
No, un grupo es una agrupación de objetos, y una UO intregra dentro de ella objetos y otras UO.    
* *Pon un ejemplo de un nombre completo de dominio*  
www.serverjandro.com    
* *¿Es lo mismo un bosque que un árbol?*  
No, un bosque son un conjunto de arboles; un árbol es un conjunto de uno o más dominios  
* *¿Cuando se crea el dominio raíz en una organización?*  
Cuando se crea el directorio activo  
* *¿Quien contiene la configuración del bosque?*  
El directorio activo. Ya que es el que contiene todas las carpetas donde se guarda la información del dominio.
* *Cuando agregamos nuevos dominios, ¿que tipo de elemento añadimos a la infraestructura de DA?*  
Subdominios de otros dominios u otra infraestructura de árbol de dominio.  
* *Para crear una nueva estructura de dominio, ¿que pasos tenemos que seguir?*  
Lo primero es ejecutar el comando dcpromo,  seleccionar la opción, crear un dominio nuevo en un bosque nuevo, escribir el FQDN y seguir todos los pasos  
* *¿Se puede instalar un controlador de dominio adicional a un controlador de dominio principal?*  
Si, añadiendo nuevos subdominios    
* *¿Y un controlador de dominio adicional para un bosque?*  
Si, añadiendo nuevos árboles a dicho bosque  
* *¿Que tipos de objetos se manejan normalmente en DA?*  
Usuarios globales, los grupos, equipos y unidades organizativas    
* *¿De que forma se reconoce cada objeto en el sistema?*  
Por los nombres que les ponemos    
* *¿Que tipos de usuarios podemos administrar desde la herramienta administracion de equipos?*  
Si tenemos instalado el active directory, solo podremos administrar usuarios globales, si no está instalado, solo se podrán administrar usuarios locales.  
* *¿Es necesario configurar el servicio de DNS para dar de alta un controlador de dominio en Windows Server?*  
Sí, hay que configurarlo para que llame al localhost, ya que el controlador de dominio, será el que administre los DNS   
  
## Tema 3  
1. *¿Con que herramienta crearemos usuarios en un equipo Windows Server que ha sido promovido a controlador de dominio?*  
Con la herramienta de administración de equipos.   
* *¿En que equipo de la red podran iniciar sesion estos usuarios?*  
En el Local    
* *Cuando tenemos promovido un equipo Windows Server a controlador de dominio,¿podemos crear usuarios locales para iniciar sesion en el equipo?*  
No, no se podrán crear usuarios locales, sólo globales y estos también podrán entrar en el equipo    
* *¿Desde donde podemos crear grupos en el Directorio Archivo?*  
En la herramienta usuarios y grupos del active directory, en  unidades organizativas    
* *¿Es necesario crear los grupos en la unidad organizativa en la que vienen creados los grupos integrados por el sistema?*  
No es necesario; en cualquier UO se pueden crear    
* *¿Cuantos grupos podemos crear en un equipo con Directorio Activo?*  
No hay limite, los que queramos    
* *Si eliminamos un grupo de usuarios, ¿eliminamos los usuarios que pertenecen al mismo?*  
* *¿Podemos añadir grupos a otros grupos de usuarios?*  
No los usuarios se van del grupo, pero siguen siendo usuarios    
* *¿Podemos tener creados dos grupos con el mismo nombre en dos unidades organizativas diferentes?*  
No, porque te dice que ya existe.   
* *¿Es obligatorio asignar una contraseña cuando se crea un usuario de Directorio Activo?*  
Si, no puede haber un usuario sin contraseña    
* *¿Para que sirve el nombre NetBios de un usuario de Directorio Activo?*  
Para identificarse    
* *¿Que ocurre si modificamos el login de un usuario de Directorio Activo?*  
Que se cambiara el nombre de inicio de sesión    
* *¿Se pueden crear dos usuarios con el mismo nombre pero con distinto login?*  
No, el nombre nunca puede ser el mismo    
* *Si una cuenta de usuario esta deshabilitada, ¿este podrá iniciar sesión en el sistema?*  
No, solo se puede iniciar sesion con la cuenta activada    
* *¿Es obligatorio configurar el servicio de DNS para que los usuarios se puedan validar en el dominio?*  
No, no es necesario, ya que el dominio ya está validado con el active directory.    
* *¿Es necesario configurar el servicio DNS para establecer conectividad entre dominios sin relaciones de confianza?*  
Si, porque para poder establecer una relación de confianza habrá que tener configurado el servicio dns    
* *¿Quienes pueden establecer relaciones de confianza entre estos dominios?*  
Los administradores de la red    
* *Si montamos una relación de confianza bidireccional del **dominio 1** con el **dominio 2** y del **dominio 2** con el **dominio 3**¿que implicaciones tendrá este proceso?*  
Que el dominio 1 y el dominio 3, también tendrán una relación de confianza    
* *¿Cuantas plantillas de usuario se pueden crear en un Directorio Activo*  
Las que uno quiera, no hay limite    
* *Si eliminamos la plantilla de usuario con la que hemos creado otros usuarios,¿estos se eliminan también?*  
No, si se elimina la plantilla será como eliminar un único usuario, los otros no se eliminaran    
* *¿Se puede utilizar el nombre* **paco/user** *como nombre de usuario de Directorio Activo?*  
No, los caracteres especiales no están permitidos a la hora de poner el nombre    
* *¿Quienes pueden establecer delegaciones de uso y administración de dominios?*  
Los administradores de red    
* *Una vez realizada la delegacion de control,¿se podra administrar un dominio desde un cliente?*  
Si, con permisos de administrador    
  
## Tema 4
1. *Una vez que tenemos integrado un equipo en un dominio,¿podemos configurarlo para que forme solamente parte de un grupo de trabajo?*   
No, cuando forma parte de un dominio, no puede formar parte de un grupo de trabajo     
* *¿Que hay que tener en cuenta antes de integrar un cliente en un dominio?*  
El nombre de cada equipo de la misma red tiene que ser diferente, la dirección ip de cada equipo dentro de una misma dirección no puede ser la misma y la máscara de subred de los equipos en una misma red debe ser la misma.    
* *¿De que formas se pueden unir clientes Windows a un dominio con windows Server?*  
En mi PC , cambiar el nombre del equipo, id de red y siguiendo el asistente, al reiniciar, podrás entrar en dicho dominio    
* *¿Es necesario que el cliente que se va a integrar en un dominio cuente con una dirección IP válida?*  
Si, si no tiene la ip valida, no podrá integrarse en el dominio    
* *¿Podemos integrar un equipo en dos dominios diferentes?*  
Si, teniendo un usuario en cada dominio    
* *¿Se puede iniciar sesión en modo local si el equipo cliente esta unido a un dominio?*  
Si, lo unico que hay que hacer es cambiar el usuario      
* *¿El inicio de sesion* **yaiza@midominio.es** *es un nombre de inicio de sesion valido?¿En que tipo de cliente Windows?*  
Si, en Windows xp, vista y 7  
* * Si hemos iniciado sesión en un dominio, ¿podemos iniciar una segunda sesión con otro usuario en modo local?*  
No, con un cliente solo podremos iniciar sesión una sola vez, tenemos que cerrar sesión del dominio y entrar de modo local      
* *¿Y con otro usuario de dominio?*  
Tampoco, tenemos que cerrar siempre sesión para poder entrar con otro     
* *¿Se puede iniciar sesion en un dominio con un usuario local del equipo?*  
No    
* *Cuando compartimos un recurso de un controlador de dominio,¿estamos asignando permisos sobre el mismo?*  
Los permisos los asigna el equipo automaticamente    
* *¿Es cierto que los permisos sobre un recurso solamente se pueden aplicar cuando este esta compartiendo?*  
No, los permisos pueden asignarse en cualquier momento    
* *¿Que implica que un usuario tenga concedido el permiso de control total sobre un recurso del controlador de dominio?*  
Puede controlar el dominio y modificiar todo lo que quiera sobre el dominio ya que tiene el control total    
* *Si un usuario tiene concedido el permiso de lectura sobre una carpeta compartida en el dominio,¿pueden crear nuevas carpetas dentro del mismo?*  
No, porque el permiso es solo que pueda leer el contenido de la carpeta no tiene permiso para crear o midificar    
* *¿Que grupo por defecto tiene concedidos permisos sobre cualquier recurso del dominio?*  
Los Grupos de Adminstradores    
* *¿Puede cualquier usuario local compartir recursos del equipo cliente con los usuarios del dominio?*  
Solo el administrador tiene los privilegios suficientes para poder hacer eso   
* *¿Que particularidad tienen los recursos compartidos cuyo nombre termina en $?*  
No pueden ser vistos en la red    
* *¿Que recursos se dan a compartir inmediatamente despues de la instalación y promocion a controlador de dominio de un equipo con Windows Server?*  
ADMIN$, IPC$, NETLOGON, PRINT$, SYSVOL y C$    
* *Cuando compartimos un recurso de un cliente que usuarios podran acceder a el: locales o usuarios del dominio?*  
Al haber compartido el recurso en el dominio los usuarios del dominio pueden acceder a el. Si el recurso ha sido compartido solo en el equipo solo los usuarios locales pueden acceder a el    
  
## Tema 5  
1. *¿Se pueden asignar perfiles móviles a todos los usuarios del dominio?*  
Si, se puede asignar a todos los usuarios que se quieran del dominio    
* *¿Se pueden asignar perfiles móviles a usuarios locales de un cliente Windows integrado a un dominio?*  
No, ya que los usuarios locales solo se pueden usar dentro del equipo local    
* *¿Donde se guardan los perfiles moviles de usuario, en el equipo cliente o en el servidor?*  
En el equipo servidor    
* *¿Que indica la variable de entrono %username%?*  
Indicará el nombre con el que se creará el perfil dentro de la carpeta Perfiles    
* *¿Que tipo de memoria es la que conviene optimizar en un sistema con Windows Server?*  
La memoria Virtual    
* *¿Se puede modificar la ubicación del archivo de paginación en Windows Server?*  
Sí, pero no es conveniente    
* *¿En que disco es conveniente ubicar el archivo de paginación de Windows Server?*  
En el más rápido de los discos que halla    
* *¿Que usuarios pueden administrar la gestión de cuotas de disco?*  
Los administradores y los administradores del dominio    
* *¿Cuanto espacio de disco se puede utilizar cualquier usuario del dominio sobre un recurso compartido que esta en el controlador de dominio?*  
Tanto como haya en el dominio    
* *¿De que forma podemos saber cuando un usuario ha excedido la cuota de disco que tiene asignada?*  
Según lo que se haya indicado que aparezca cuando le indicamos el limite    
* *Si un usuario tiene acceso a dos carpetas del controlador de dominio y tiene una cuota de disco de 1 MB,¿cuanta información podrá almacenar en cada carpeta?*  
1 Mb entre las 2 carpetas    
* *¿De que formas podemos ejecutar el administrador de tareas en Windows Server?*  
Control+Alt+Supr o sobre la barra de tareas y haciendo clic con el botón derecho del ratón en Administrador de tareas    
* *¿Como se puede detener un proceso en Windows Server?*  
Con el administrador de tareas    
* *¿Se pueden detener todos los servicios que están en ejecución en Windows Server?*  
Los del SO no    
* *Si un servicio no se puede detener,¿a que puede ser debido?*  
Que sea del SO    
* *¿En que ubicaciones se pueden hacer copias de seguridad completas de Windows Server?*  
En discos en el cual quepa el tamaño de la copia    
* *¿Para que se etiqueta un disco de copia de seguridad en Windows Server?*  
Para identificar el servidor de origen y el intervalo de las fechas de realización de copias de seguridad    
* *¿Podemos restaurar una copia de seguridad completa en otro equipo distinto pero de identicas caracteristicas a aquel en el que se realizo una copia de seguridad completa de Windows Server?*  
Si    
* *¿Es conveniente programar tareas en un equipo que utilizamos muy de vez en cuando?*  
Dependiendo del caso, si la persona utiliza las mismas aplicaciones si, pero si cada vez utiliza una distinta no es recomendable    
* *¿Se pueden asociar las tareas programadas a eventos del sistema?*  
Si que se pueden asociar    
* *¿Podemos hacer que una tarea programada apague el sistema?*  
Si que se puede hacer, poniéndole el comando shutdown a la tarea    

# Tema 6
1. Desventajas sin servidor: es muy difícil compartir recursos y es mas incomodo.  
Desventajas con servidor: si se rompe deja de dar servicios a los ordenadores y también si le entra un virus.  
*  Si, cualquier distribución de Linux Ubuntu puede servir como servidor.  
* Requisitos minimos Ubuntu server: *consola*:256 MB de memoria, 2 Gb de espacio en HDD, AMD o Intel de 64-32 bits.  
 *Gráfico*:512 MB de memoria,  4 Gb de espacio en HDD, targeta grafica VGA, monitor de 800x600, AMD o Intel de 64-32 bits.  
* Utilizaríamos Ext3 o Ext4.  
* Ventajas:rendimiento y tasas de transferencia bastantes superiores al Ext3, sistema de ficheros de mayor tamaño, comprobación de ficheros mas rápida...   
Desventajas: Tiene muchos bugs debido a que aun esta en fase temprana de desarrollo.  
* Pueden gestionar: Ext2, Ext3, Fat16, Fat32, HFS, HSF+, JFS, SWAP, NTFS, ReiserFS, Reiser4, UFS, XFS.  
*  
10.que de forma manual puedes configurar mas cosas: particionado, paquetes...  
15.No, hay que poner contraseña  

# Tema 7  
1. *¿Puede iniciar root sesion en el equipo directamente?* Si  
* *¿Que significa un $ al final del prompt del simbolo del sistema en Linux?* Que estamos trabajando como un usuario sin privilegios  
* *¿Y si aparece el carácter #?* Que estamos trabajando como root  
* *Di almenos dos formas de apagar el equipo si hemos iniciado sesion como root.* shutdown y poweroff  
* *¿Puede cualquier usuario programar el apagado del S.O.?* No 
* *¿Los comandos shutdown y reboot pueden utilizarse para lo mismo?* Si, porque reboot sirve para reiniciar y shutdown poniéndole la configuración -r también lo reiniciaría.  
* *¿Que hay que tener configurado en el equipo Linux Server para poder instalar paquetes adicionales?* Un sistema de gestión de paquetes  
* *¿Como podemos saber que puertos estan abiertos en un equipo Linux Server?* Utilizando el comando netstat  
* *¿Que paquetes son estrictamente necesarios para instalar la compartición de archivos y compatibilidad con windows?* Los paquetes de Samba  
* *¿Es necesario reiniciar el equipo tras instalar Samba?* No es necesario  
* *¿Que significa CUPS?*  Common UNIX Printing System en español sistema de impresión común de UNIX  
* *¿Es lo mismo iniciar sesión en modo local que en modo remoto?* No, porque no tiene las mismas herramientas  
* *¿Cual es el protocolo que se utiliza para iniciar sesión en forma remota en un equipo Linux Server?* SSH y telnet   
* *¿Que herramienta se utiliza habitualmente para iniciar sesión en forma remota en Linux Server?* OpenSSH Server y putty    
* *¿Es lo mismo iniciar sesión con telnet que con SHH?* No, porque aunque sean similares con SSH es mas seguro ya que todas las comunicaciones viajan de manera incriptada, aparte telnet utiliza el puerto 23 y SSH el puerto 22   
* *Si iniciamos sesión con un usuario estandar de forma remota en Linux Server,¿podremos instalar software en Linux Server?* No, solo es el administrador quien podrá si se encuentra de forma física en el equipo   
* *Si eliminamos un grupo,¿que ocurre con los usuarios que pertenecen al mismo?* Que se van del grupo pero los usuarios siguen existiendo  
* *¿Que comandos se utiliza para gestionar contraseñas?* Los comandos change y passwd  
* *¿Que características tienen los usuarios que pertenecen al grupo admin?* los invitados tendran de forma predeterminada el mismo acceso que los del grupo Usuarios pero se puede cambiar por el usuario configurado en la instalación del SO. pueden tener los mismos privilegios  
* *¿Puede un grupo contener otros grupos?* si  
* *¿Puede tener un usuario dos entradas en el fichero /etc/passwd?* no  
  
# Tema 8
1. *¿Que nombre recibe el servicio de Samba?* Antiguamente SMB (Server Message Block), actualmente CIFS (Common Internet File System)  
* *¿Es necesario reiniciar el equipo cuando terminamos de instalar Samba?* En teoria con reiniciar los servicios bastaría aunque es más cómodo reiniciar el equipo  
* *¿Es necesario el paquete smbclient en el servidor Linux?* Si, porque ahi es donde se almacena la informacion de los clientes  
* *¿Se puede administrar Samba sin instalar SWAT?* Si pero dentro de un entrono de comandos  
* *La contraseña root para administrar SWAT,¿Tiene que ser obligatoriamente la misma que la que se utiliza para entrar en el sistema?* No  
* *¿Que usuarios pueden hacer que en un equipo Linux se convierta en controladora de dominio?* los administradores  
* *¿Con que comando se establecen contraseñas para los usuarios que desean administrar SWAT?* directamente desde samba se puede cambiar  
* *¿De que forma se puede administrar SWAT desde otro equipo en la red?* Conectandote por ssh  
* *¿En que ubicación podemos encontrar el fichero de configuración smb.conf de samba?* en /etc/samba/smb.conf  
* *¿Que indican los caracteres # y ; en el fichero smb.conf?* La # quiere decir que la linea es un comentario y si tiene ; quiere decir que esa linea esta inactiva  
* *¿Que significa cada una de las partes de esta linea: http://localhost:901?*  
* *¿Puede cualquier usuario administrar Samba?* No solo el administrador  
* *¿en que parte de swat podemos modificar la configuración del servidor samba?* en configuration files, smb.conf  
* *¿Que significa cada uno de los siguientes parámetros en el fichero smb.conf?* **workgroups** grupo de trabajo, **netbios name** nombre de la maquina, **security** la seguridad que queremos, **preferred master**  controla si Samba es un examinador principal de listas principal para su grupo de trabajo, **domain logons**  
* *¿como se reinician los servicios de samba?* [root@ localhost ~]# /etc/init.d/smb restart  
* *¿Que entrada del fichero smb.conf se utiliza para habilitar el inicio de sesión de usuarios en el controlador de dominio?*
20. mediante comandos y desde el propio samba  
25.sudo mount -t cifs //nombre equipo/nombre recurso compartido y punto de montaje  
30.no
 
 