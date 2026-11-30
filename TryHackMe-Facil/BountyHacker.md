La máquina Bounty Hacker de la plataforma TryHackMe.com es una máquina de dificultad "Fácil", ambientada en el universo de Cowboy Bebop, que nos enseña lo valioso que resulta un acceso FTP anónimo mal configurado. A partir de él recuperamos un diccionario de contraseñas y una nota firmada por el usuario lin, con esa información lanzamos un ataque de fuerza bruta contra SSH con Hydra para dar con sus credenciales, ganamos acceso al sistema y, finalmente, abusamos de un permiso sudo mal otorgado sobre el binario tar (apoyándonos en GTFOBins) para escalar privilegios y convertirnos en root.

# BOUNTY HACKER

## 🚀 DESPLIEGUE DE MÁQUINA

Para desplegar una máquina en TryHackMe, tendrás que descargar el archivo de la vpn, que tendrá como extensión .ovpn y te conectas desde tu terminal ejecutando sudo openvpn archivo.ovpn. Una vez establecida la conexión (mensaje Initialization Sequence Completed), ingresas a la habitación que deseas resolver y presionas Start Machine. TryHackMe desplegará una máquina virtual víctima y, cuando termine de iniciarse, te entregará la dirección ip de la máquina víctima.

<img width="1846" height="910" alt="bounty1" src="https://github.com/user-attachments/assets/67b7846c-55ad-4016-a75e-b34ab9777b1c" />

<img width="1846" height="910" alt="bounty2" src="https://github.com/user-attachments/assets/6e2ab572-b21b-49fe-8b7a-b9b29b85e7ae" />

## 🔎 ENUMERACIÓN

Comenzaremos con la fase de enumeración/reconocimiento, en primera instancia, lanzaremos una traza ICMP con el comando ping a la dirección ip que nos entregaron, esto para comprobar si la máquina víctima está encendida, vemos que efectivamente responde. A su vez le lanzamos un ping con la opción -R para registrar la ruta, lo que nos indica que estamos pasando por nodos intermediarios tanto en la ida como en la vuelta, por eso el TTL es 62 y no 64, valor que nos sugiere que nos enfrentamos a una máquina Linux.

<img width="1852" height="851" alt="bounty3" src="https://github.com/user-attachments/assets/eaea17a5-0795-427c-bff2-f1ba60479396" />

Realizaremos un escaneo de puertos con la herramienta nmap, esto para poder identificar los puertos abiertos/expuestos que tenga la máquina víctima. Una vez ejecutado, podemos darnos cuenta que existen los puertos abiertos 21, 22 y 80, correspondientes a los servicios FTP, SSH y HTTP.

<img width="1916" height="649" alt="bounty4" src="https://github.com/user-attachments/assets/a385613a-5c68-49ad-9ad1-bc44dcc99ec8" />

Una vez ya tenemos los puertos identificados, seguiremos enumerando con nmap, pero esta vez indicándole que nos arroje un conjunto básico de scripts de reconocimiento y que nos enumere la versión de dichos servicios. Al ejecutarlo podemos visualizar información valiosa: el puerto 21 corre vsftpd 3.0.5, el puerto 22 corre OpenSSH 8.2p1 sobre Ubuntu y el puerto 80 un Apache httpd 2.4.41, lo cual nos confirma además que se trata de un Ubuntu.

<img width="1906" height="905" alt="bounty5" src="https://github.com/user-attachments/assets/64753b67-8a62-4945-a25e-19496bf6c02f" />

Ahora revisaremos la web del puerto 80, en la cual nos encontramos con una temática del anime Cowboy Bebop, con una imagen de la tripulación y algunos diálogos de los personajes, pero nada que a simple vista nos sirva para avanzar, así que seguiremos enumerando.

<img width="1906" height="905" alt="bounty6" src="https://github.com/user-attachments/assets/0c8c4849-fdce-43a3-be66-7969bfa266c8" />

Volveremos a la terminal y lanzaremos un descubrimiento de directorios y archivos con la herramienta feroxbuster para ver si existe algún recurso oculto en la web, encontramos directorios como /images, /javascript y la imagen crew.jpg, pero nada que nos aporte un vector de entrada, por lo que descartamos el puerto 80 y centramos nuestra atención en el servicio FTP.

<img width="1906" height="905" alt="bounty7" src="https://github.com/user-attachments/assets/7940dffa-4c65-4864-b1f3-40bc43f8ab7b" />

Como el servicio FTP corre con vsftpd, intentaremos un inicio de sesión anónimo utilizando el usuario Anonymous, y para nuestra sorpresa el login es exitoso, lo que nos indica que el FTP permite acceso anónimo. Una vez dentro, listamos el contenido con el comando dir y vemos dos archivos interesantes: locks.txt y task.txt, los cuales nos descargaremos a nuestra máquina atacante con el comando get.

<img width="1895" height="809" alt="bounty8" src="https://github.com/user-attachments/assets/0790207e-1847-4b80-a6f5-48fd68de85f6" />

Leeremos el primer archivo, locks.txt, y nos damos cuenta de que se trata de un listado de posibles contraseñas, es decir, un diccionario que posteriormente podremos utilizar para un ataque de fuerza bruta.

<img width="1891" height="909" alt="bounty9" src="https://github.com/user-attachments/assets/fc17f7ce-ad1f-4d74-b7eb-435d7fc8d781" />

Ahora leeremos el segundo archivo, task.txt, el cual contiene una pequeña lista de tareas y, lo más importante, se encuentra firmado por el usuario "lin", por lo que ya tenemos un nombre de usuario válido que podríamos asociar al diccionario de contraseñas que encontramos.

<img width="1907" height="419" alt="bounty10" src="https://github.com/user-attachments/assets/42ed1359-bdf6-4f07-81bc-952601fd1bdc" />

Con esta información respondemos la primera pregunta de la sala de TryHackMe, que nos consulta quién escribió la lista de tareas, siendo la respuesta el usuario lin.

<img width="1905" height="894" alt="bounty11" src="https://github.com/user-attachments/assets/35e85aa1-6da9-4fb5-b5f9-b99afa812339" />

## 💣 EXPLOTACIÓN

Como ya tenemos un nombre de usuario válido (lin) y un diccionario de contraseñas (locks.txt), lanzaremos un ataque de fuerza bruta contra el servicio SSH con la herramienta Hydra, indicándole el usuario con -l y el diccionario con -P. Lo arrojamos y, tras unos segundos, Hydra nos reporta una contraseña válida: RedDr4gonSynd1cat3.

<img width="1905" height="492" alt="bounty12" src="https://github.com/user-attachments/assets/13c14c1a-569a-4da8-a0e5-7547221df289" />

Con las credenciales en mano, nos conectamos por SSH al usuario lin, introducimos la contraseña que encontramos y ganamos acceso a la máquina víctima. Comprobamos con el comando whoami que efectivamente somos el usuario lin. ¡Ya tenemos acceso al sistema!

<img width="1316" height="916" alt="bounty13" src="https://github.com/user-attachments/assets/34891309-8285-47e8-bad6-127da01e14e0" />

Aprovechando este punto, respondemos la pregunta de la sala que nos consulta qué servicio podemos atacar por fuerza bruta con el archivo de texto encontrado, siendo la respuesta SSH.

<img width="1905" height="912" alt="bounty14" src="https://github.com/user-attachments/assets/9e1736d2-d928-4ff9-ab68-678f4c088683" />

Y también la pregunta que nos pide la contraseña del usuario, que como ya vimos es RedDr4gonSynd1cat3.

<img width="1905" height="912" alt="bounty15" src="https://github.com/user-attachments/assets/b9faf7a1-c146-476f-9cac-3d9859af5b37" />

Una vez dentro de la máquina, nos situamos en el directorio del usuario lin y, dentro de Desktop, encontramos la primera flag en el archivo user.txt, la leemos con cat y la copiamos para pegarla en la web de TryHackMe.

<img width="1521" height="341" alt="bounty16" src="https://github.com/user-attachments/assets/2ada4a96-db53-4dcd-8561-7d7efeac1cb5" />

Pegamos la flag de user.txt en la sala y nos la da como correcta.

<img width="1911" height="905" alt="bounty17" src="https://github.com/user-attachments/assets/7e8543b4-7e31-4d73-b72c-7f2b84c933eb" />

## 🔑 ESCALADA DE PRIVILEGIOS

Ya como el usuario lin, comenzaremos la fase de escalada de privilegios. Lo primero que haremos será ejecutar el comando sudo -l para listar qué comandos podemos ejecutar como otro usuario mediante sudo, introducimos la contraseña de lin y vemos algo muy interesante: podemos ejecutar el binario /bin/tar como el usuario root sin restricciones.

<img width="1461" height="900" alt="bounty18" src="https://github.com/user-attachments/assets/39834848-6e07-4b75-a8b9-0ffc8b192e9b" />

Buscaremos en la web de GTFOBins, que es un repositorio donde se documenta cómo abusar de binarios legítimos del sistema para romper restricciones, en este caso buscamos el binario tar y vemos que, si contamos con permisos sudo sobre él, podemos generar una shell interactiva aprovechando la opción --checkpoint junto con --checkpoint-action, ya que esta última nos permite ejecutar un comando (en este caso /bin/sh) durante el proceso.

<img width="1881" height="906" alt="bounty19" src="https://github.com/user-attachments/assets/37825181-6163-41a0-88e3-96f03ce35826" />

Copiamos el comando de GTFOBins y lo ejecutamos anteponiendo sudo -u root, de esta forma tar correrá como root y nos entregará una shell con sus privilegios. Lo lanzamos, verificamos con whoami y confirmamos que ¡ya somos el usuario root!

<img width="1881" height="906" alt="bounty20" src="https://github.com/user-attachments/assets/2e8fafe2-30e2-4684-a7d8-b5bb935b2f7c" />

Como ya somos root, nos dirigimos al directorio /root y encontramos la última flag en el archivo root.txt, la leemos con cat y la copiamos para pegarla en la web de TryHackMe.

<img width="1881" height="906" alt="bounty21" src="https://github.com/user-attachments/assets/90866a3c-5e1d-4037-bb18-f1e6b5262916" />

Pegamos la flag de root.txt en la sala y listo, ¡máquina hackeada! . .

<img width="1881" height="906" alt="bounty22" src="https://github.com/user-attachments/assets/6a3b7dee-b2bd-4e5c-b003-1f9673e67bb3" />
