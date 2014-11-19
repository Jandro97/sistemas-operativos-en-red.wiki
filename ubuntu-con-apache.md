1.-tener instalado un ubuntu server 12.04 o otra versión  

2.-Instalar servidor apache  

$ sudo apt-get install apache2  
 
2.1.-Si nos da errores de dependencias incumplidas

$ cd /etc/apt
$ sudo rm sources.list  
$ sudo wget https://help.ubuntu.com/12.04/sample/sources.list  
$ sudo apt-get update  
$ sudo apt-get install apache2  

2.2.-Comprobar que el servidor funciona  

$ ifconfig
Anotar la dirección IP de la tarjeta eth0 (segunda linea)
Poner esa IP en un navegador de windows, si la web dice "it works", nuestro servidor está funcionando