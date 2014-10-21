# Tema 6
1. Desventajas sin servidor: es muy difícil compartir recursos y es mas incomodo.  
Desventajas con servidor: si se rompe deja de dar servicios a los ordenadores y también si le entra un virus.  
*  Si, cualquier distribución de Linux Ubuntu puede servir como servidor.  
* Requisitos minimos Ubuntu server: *consola*:256 MB de memoria, 2 Gb de espacio en HDD, AMD o Intel de 64-32 bits.  
 *Gráfico*:512 MB de memoria,  4 Gb de espacio en HDD, targeta grafica VGA, monitor de 800x600, AMD o Intel de 64-32 bits.  
* Utilizaríamos Ext2 o Ext3.  
* Ventajas:rendimiento y tasas de transferencia bastantes superiores al Ext3, sistema de ficheros de mayor tamaño, comprobación de ficheros mas rápida...   
Desventajas: Tiene muchos bugs debido a que aun esta en fase temprana de desarrollo.  
* Pueden gestionar: Ext2, Ext3, Fat16, Fat32, HFS, HSF+, JFS, SWAP, NTFS, ReiserFS, Reiser4, UFS, XFS.  

# Tema 7  
1. *¿Puede iniciar root sesion en el equipo directamente?* Si  
* *¿Que significa un $ al final del prompt del simbolo del sistema en Linux?* Que estamos trabajando como un usuario sin privilegios  
* *¿Y si aparece el carácter #?* Que estamos trabajando como root  
* *Di almenos dos formas de apagar el equipo si hemos iniciado sesion como root.* shutdown y poweroff  
* *¿Puede cualquier usuario programar el apagado del S.O.?* Si  
* *¿Los comandos shutdown y reboot pueden utilizarse para lo mismo?* Si, porque reboot sirve para reiniciar y shutdown poniéndole la configuración -r también lo reiniciaría.  
* *¿Que hay que tener configurado en el equipo Linux Server para poder instalar paquetes adicionales?* Un sistema de gestión de paquetes  
* *¿Como podemos saber que puertos estan abiertos en un equipo Linux Server?* Utilizando el comando netstat  
