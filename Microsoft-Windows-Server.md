## Windows Server 2008  
El precio varia depende de la edicion que escojas:  
Standar: Esta sobre los 650 euros y puede tener 5 clientes    
Enterprise: El precio esta sobre los 2.220 euros aprox. y puede tener 10 clientes      
Datacenter: El precio esta entre los 4.110 euros aprox. y puede tener 15 clientes    
Los requisitos necesarios son:  

![](http://i.gyazo.com/e8c3f2b253879b9dd17a40d150871c96.png)  

## Windows Server 2012  
El precio varia depende de que edicion escojas:  

![](http://i.gyazo.com/03079b27772c5483c91810ec2f3b90c9.png)  

## Instalación y configuración  
Al comenzar te pedira el idioma que desees  
![](http://i.gyazo.com/aa5b363392db9e302f96a2e14bdfc1ee.png)  
Despues hay que darle a instalar  
![](http://i.gyazo.com/79e6f5fc30f33b46f8f81b58e8fc0521.png)  
Seguidamente te pide la clave del producto(pero hay que desactivar la casilla de abajo)  
![](http://i.gyazo.com/96b83c731ba299cef9e0908aacb11c12.png)  
Luego hay que elegir el sistema que queremos  
![](http://i.gyazo.com/6e445a2a76f70a2e39bab531feb6fd79.png)  
También hay que aceptar los términos de la licencia    
![](http://i.gyazo.com/2cea536453bba6fff484680eab1ddc6f.png)  
Hay que elegir el tipo de instalación que queramos  
![](http://i.gyazo.com/f09d073899cdfe1519e57c7c7aefe8b1.png)  
Después hay que elegir el disco donde se instalara    
![](http://i.gyazo.com/b83e9d5c803d767d20288b330fbf0225.png)  
Una vez escogido comenzara la instalación  
![](http://i.gyazo.com/c3fefe82a48aa42c540d32daa8758029.png)  
Se reiniciara y después continuara instalándose  
![](http://i.grab.la/0511d-a04a3cf2-80c8-4fa8-8ea2-dae8434638d3.png)  
![](http://i.gyazo.com/3570cac40b67d7ab6603e778420021a1.png)    
Al acabar te pedirá que le cambies la contraseña  
![](http://i.grab.la/0511d-3d5dcc58-9562-4164-99fc-48e3477c4b0c.png)    
![](http://i.gyazo.com/f567810caf71f07c01efa9476160ed71.png)    
Una vez puesta esperas a que prepare el escritorio  
![](http://i.gyazo.com/b63f6fecbdbd8717722a60c1e7485000.png)  
Cuando termine de prepararlo empezaremos a configurarlo.  
![](http://i.gyazo.com/88ad6faba63b4d4a0eea590babf618a4.png)  
Si la zona horaria es correcta pasaremos a configurar la red  
![](http://i.gyazo.com/08884f8fddfc9ba575d7bfcc4bc039c9.png)  
![](http://i.gyazo.com/0b85e0f8dba4142544e72386eabbfbd8.png)  
![](http://i.gyazo.com/a7043e2bb819a1f41afb38b3f547ae81.png)   
Al acabar volvemos a la pagina de antes y cambiamos el nombre del equipo    
![](http://i.gyazo.com/7bdc0036974199df78e3aa63379091dc.png)  
![](http://i.gyazo.com/ba6d5602cbca06754b91a9a178992c94.png)  
Pedirá reiniciar el equipo, le diremos que lo reinicia ahora.  
Después del reinicio buscaremos el dcpromo  
![](http://i.gyazo.com/72362f4961f4d602200d58110692f414.png)  
Empezara a cargar  
![](http://i.gyazo.com/0e0b91f9f3608655d4fcca59ba5d250c.png)    
Después saltara un asistente  
![](http://i.gyazo.com/6df2fef49d293eac225be395703a4a5c.png)    
![](http://i.gyazo.com/b91575485552579eff0640ac814c70f1.png)  
Le daremos a siguiente  
![](http://i.gyazo.com/05143674c2ef66a01d755b086b074d84.png)  
Seleccionamos crear un nuevo bosque y dominio  
![](http://i.gyazo.com/9bd29ce2bebd954589dff960a84d5b78.png)  
Escribiremos el nombre de dominio  
![](http://i.gyazo.com/e6cbc8b2de0a51e959aa33aa50e06a5c.png)  
En el nivel funcional elegiremos Server 2008  
![](http://i.gyazo.com/958dcc7499f47ce00c58c5a5bfd26958.png)  
Las opciones adicionales las dejamos activas   
![](http://i.gyazo.com/460ee929236b8079aaf44cf23ca68733.png)  
Si salta esta advertencia le decimos que si  
![](http://i.gyazo.com/ee23b677142fc01ce078838221c5a64a.png)  
y le volvemos a decir que si  
![](http://i.gyazo.com/204790fe0169b88f73906acf5aee8c95.png)  
La ubicacion de la base de datos la dejamos como esta  
![](http://i.gyazo.com/ddb9bc8704c406d79e528e59e029fd53.png)  
El siguiente paso sera escribir una contraseña  
![](http://i.gyazo.com/e4cdc73d035d507d3f9bd305e21a8773.png)  
Al final te sacara un resumen de toda la configuracion  
![](http://i.gyazo.com/3bbf0cbb3cb6606e882136292d8de2aa.png)  
Por ultimo empezara a instalar,y le diremos que reinicie al terminar  
![](http://i.gyazo.com/1e3ca9dc92f3d166aa41e71ac4b11f9b.png)
Al acabar el reinicio veremos como nos a cambiado el usuario por el admin. del dominio  
![](http://i.gyazo.com/fd2a65795e0ceaa0062d13867f6b8ce5.png)  
También podemos comprobar como nos a cambiado el grupo de trabajo por el dominio  
![](http://i.gyazo.com/0cacdcb7419fc779c09abb0070be54b2.png)  

Ahora empezaríamos con la configuración del Windows 7 para que se pueda conectar al servidor.  
  
Primero tenemos que cambiar el nombre del equipo  
![](http://i.gyazo.com/c86ac8983804d6da0e9e44c14ddba156.png)  
Para que guarde el nombre hay que reiniciar.  
Después del reinicio hay que configurar el DNS Preferido con la IP del servidor  
![](http://i.gyazo.com/61c17ddbd6781b130eaad884cf044b5e.png)  
Despues de cambiar el DNS hay que cambiar en grupo de trabajo por el dominio del servidor  
![](http://i.gyazo.com/30a29c398310d0bdd8d7d8a28dfceb40.png)  
Una vez hecho esto te pedirá logearte en el servidor dentro del Windows 7 (si salta un error hay que comprobar que los adaptadores de red estan en **bridget** y no en **Nat**   
![](http://i.gyazo.com/3ad115ac189e3ca41c5404637317b4fc.png)  
![](http://i.gyazo.com/744fa401d456dc04d40f0dbaafd2ce38.png)  
Te avisara de que se a unido correctamente  
![](http://i.gyazo.com/3002dd0b5cbbab439bbd3bd4f30c6e85.png)  
Pedira reiniciarlo  
![](http://i.gyazo.com/597dcd3c6e3fdf8008968fb33283436b.png)  
Después del reinicio se puede observar que te estarás logeando con el usuario conectado al servidor  
![](http://i.gyazo.com/8f8a3e41e287c41a220f426afbb4f2d5.png)  
## Escritorio remoto  
Para configurar el escritorio remoto hay que ir a administración del servidor y darle a configurar escritorio remoto  
![](http://i.gyazo.com/3c964c7ccb7127d6d067c2a04dcf3521.png)  
![](http://i.gyazo.com/e9d9f2e2dea33e705c0bacf2148beec5.png)  
Una vez dentro escogeremos la ultima opción,la de permitir solo equipos a nivel de red  
![](http://i.gyazo.com/17033672d90f768ca540ac35b1ae3c21.png)  
Aceptamos y ya podemos conectarnos remotamente.  
Ahora vamos a Windows 7 y para conectarnos. Para ello le daremos a inicio y en el buscador escribimos remoto  
![](http://i.gyazo.com/c1c2da38f8151b80416870133810c435.png)  
Ejecutamos el programa  
![](http://i.gyazo.com/79fd838013320f179fe16368162e9028.png)  
y le damos a opciones, ahí escribimos el nombre del equipo al que nos conectamos y el usuario  
![](http://i.gyazo.com/51838925a2883478d51a2484f4b313e9.png)  
guardaremos la conexión en el escritorio para tenerla siempre a mano  
![](http://i.gyazo.com/5f5be2f9ec0b460663122c47239f8ae2.png)  
le damos a guardar como  
![](http://i.gyazo.com/50ad30aa4d2ce69ccdf1b69000811b26.png)  
![](http://i.gyazo.com/86a09b2a4ba87c993b1311dbc45ae064.png)  
y le damos a conectar, saltara una pestaña la cual te dirá que pongas las contraseñas    
![](http://i.gyazo.com/ca8f77a274ab258007b2180bb75b98d3.png)  
La escribimos y empezara la conexión, si durante la conexión salta este mensaje le diremos que si  
![](http://i.gyazo.com/efea0a543188fb2e9428b9b68a50f78d.png)  
Seguirá conectando y al final se abrirá una pestaña en la cual veremos la pantalla del servidor.  
![](http://i.gyazo.com/d6ff08a0bb9afe6b06b5475bd298d858.png)  
## Crear una unidad organizativa en Windows Server  
Para crear una OU tenemos que ir a funciones  
![](http://i.gyazo.com/80ed65b9793abc8caaefc3c839522e9d.png)  
luego a servicios de dominio de Active Directory  
![](http://i.gyazo.com/8d3227bc95c52f7919361f4003f2b103.png)  
y despues a usuarios y equipos de Active Directory, y nos metemos en nuestro dominio      
![](http://i.gyazo.com/64dbed5937cae0981fe80d9b6ed4bf37.png)    
![](http://i.gyazo.com/e41ac8e4dfc3fe5adf19a99e34d1c661.png)  
y dentro de aquí le damos al botón derecho y añadimos una nueva OU  
![](http://i.gyazo.com/b54d1423c5a1d90da254dd75b1eadb90.png)  
![](http://i.gyazo.com/3767cea3b8539adbde5b37badfdf1c56.png)  
una vez creada crearemos dentro de esta dos ou más para los usuarios y ordenadores  
![](http://i.gyazo.com/62b83bc8d5ae9e41c42e89fb42df0e0e.png)  
![](http://i.gyazo.com/bf62c38e413ea913a75882e839545852.png)  
![](http://i.gyazo.com/50e4c70e549c8e4c11bcfe6ac6fd9554.png)  
## Crear Usuarios, ordenadores y grupos en la OU    
Para crear usuarios hay que estar dentro de TmUsers y hacer boton derecho, nuevo, usuario  
![](http://i.gyazo.com/7509002eb5e0d6740c8640b083b3083e.png)  
Saltara un asistente  
![](http://i.gyazo.com/13c1c87b5919bc03ebbd22b87d5de542.png)  
![](http://i.gyazo.com/65fc5417cf0160cfe5c3215cc2d68b91.png)    
Y a partir de ahi se rellena con los datos deseados y se repite tantas veces como haga falta.  
Tambien para añadir ordenadores se hace lo mismo, claramente cambiando antes de carpeta y estando en TmComputers, boton derecho, nuevo, equipo.  
![](http://i.gyazo.com/c801c5196541c14c212194cadc8ad711.png)  
Tambien Puedes arrastrar ordenadores que ya tenias (en computers) hasta TfComputers  
![](http://i.gyazo.com/9d6fd0773d41c11ac6e6f5b84d726035.png)  
Si se hace de esta forma saltara una advertencia, se dira que si  
![](http://i.gyazo.com/301987166d23a9f7206e62e5d5a6301f.png)  
Para crear un grupo se hace de la misma forma: boton derecho, nuevo, grupo.  
![](http://i.gyazo.com/bbddbf4bbc849278dcd22d250c870d9e.png)  
  


  
 


  