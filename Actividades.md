# Tema 1  
1. *Indica al menos dos desventajas de la utilización de equipos en una red con o sin servidor.*  
* *¿Cuantos servicios necesita un SO como mínimo para ser servidor?* Servicio de compartición de recursos, seguridad, servicios de impresión, servicios de red.  
* *Indica al menos dos SO en entorno cliente y dos en entorno servidor.*  
**Cliente**: Windows XP, Windows 7  
**Servidor**:Windows Server 2008, Ubuntu server    
* *¿Cuantos equipos puedo integrar en una red local con o sin servidor?*  
* *¿Se puede instalar Windows 2008 R2 Server en cualquier tipo de hardware? Indica los requerimientos mínimos de instalación para este sistema operativo.*  
* *¿Que sistema de archivos utilizaremos normalmente para instalar equipos en entorno Windows Server.* Principalmente se utiliza NTFS 
* *Si utilizamos el sistema de archivos FAT en servidores Windows, ¿que ventajas y desventajas encontraremos respecto del sistema de archivos NTFS?*  
**Ventajas**: utiliza menos espacio en el disco y en la memoria  
**Desventajas**: no permite archivos superiores a 4GB  
* *¿De que tipos son las particiones que pueden gestionar los SO de la familia Server de Windows?*  
* *¿Puedo instalar un SO en una particion que no este activa?*  
* *¿Se pueden redimensionar particiones durante el proceso de instalacion en Windows Server? Indica si es el caso, en que versión se puede realizar esta operacion.*  
* *¿Se puede instalar Windows 2008 R2 Server en particiones de tipo FAT32?*  
* *Indica que servicios o funciones estan instalados en Windows 2008 R2 Server al terminar la instalacion del SO*  
* *¿Puedo decidir, durante el proceso de instalacion, las funciones que incorporara mi SO Windows Server? Indica esta respuesta para las dos versiones.*  
  
# Tema 2   
1. *¿Todas las versiones de Windows pueden trabajar en varias plataformas hardware?*  
* *¿Cual es la característica que determina la portabilidad de estos SO?*  
* *¿Se puede iniciar Windows Server en modo seguro?*  
* *Si suspendemos el equipo y se corta el suministro de corriente eléctrica, ¿que ocurre en el sistema?*  
* *Es lo mismo un dominio que el Directorio Activo o Active Directory?*  
* *¿Un grupo se considera unidad organizativa?*  
* *Pon un ejemplo de un nombre completo de dominio*  
* *¿Es lo mismo un bosque que un árbol?*  
* *¿Cuando se crea el dominio raíz en una organización?*  
* *¿Quien contiene la configuración del bosque?*  
* *Cuando agregamos nuevos dominios, ¿que tipo de elemento añadimos a la infraestructura de DA?*  
* *Para crear una nueva estructura de dominio, ¿que pasos tenemos que seguir?*  
* *¿Se puede instalar un controlador de dominio adicional a un controlador de dominio principal?*  
* *¿Y un controlador de dominio adicional para un bosque?*  
* *¿Que tipos de objetos se manejan normalmente en DA?*  
* *¿De que forma se reconoce cada objeto en el sistema?*  
* *¿Que tipos de usuarios podemos administrar desde la herramienta administracion de equipos?*  
* *¿Es necesario configurar el servicio de DNS para dar de alta un controlador de dominio en Windows Server?*  
  
## Tema 3  
1. *¿Con que herramienta crearemos usuarios en un equipo Windows Server que ha sido promovido a controlador de dominio?*  
* *¿En que equipo de la red podran iniciar sesion estos usuarios?*  
* *Cuando tenemos promovido un equipo Windows Server a controlador de dominio,¿podemos crear usuarios locales para iniciar sesion en el equipo?*  
* *¿Desde donde podemos crear grupos en el Directorio Archivo?*  
* *¿Es necesario crear los grupos en la unidad organizativa en la que vienen creados los grupos integrados por el sistema?*  
* *¿Cuantos grupos podemos crear en un equipo con Directorio Activo?*  
* *Si eliminamos un grupo de usuarios, ¿eliminamos los usuarios que pertenecen al mismo?*  
* *¿Podemos añadir grupos a otros grupos de usuarios?*  
* *¿Podemos tener creados dos grupos con el mismo nombre en dos unidades organizativas diferentes?*  
* *¿Es obligatorio asignar una contraseña cuando se crea un usuario de Directorio Activo?*  
* *¿Para que sirve el nombre NetBios de un usuario de Directorio Activo?*  
* *¿Que ocurre si modificamos el login de un usuario de Directorio Activo?*  
* *¿Se pueden crear dos usuarios con el mismo nombre pero con distinto login?*  
* *Si una cuenta de usuario esta deshabilitada, ¿este podrá iniciar sesión en el sistema?*  
* *¿Es obligatorio configurar el servicio de DNS para que los usuarios se puedan validar en el dominio?*  
* *¿Es necesario configurar el servicio DNS para establecer conectividad entre dominios sin relaciones de confianza?*  
* *¿Quienes pueden establecer relaciones de confianza entre estos dominios?*  
* *Si montamos una relación de confianza bidireccional del **dominio 1** con el **dominio 2** y del **dominio 2** con el **dominio 3**¿que implicaciones tendrá este proceso?*  
* *¿Cuantas plantillas de usuario se pueden crear en un Directorio Activo*  


  
  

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
 
 