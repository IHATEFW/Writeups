La máquina NerdHerd de la plataforma TryHackMe.com es una máquina de dificultad "Media", basada en la serie Chuck, que nos enseña a encadenar varias pistas de enumeración: partimos de un FTP anónimo y de un mensaje escondido en un servidor web para recuperar un nombre de propietario oculto en los metadatos de una imagen, lo desciframos con un cifrado de Vigenère para obtener la contraseña de SMB del usuario chuck, accedemos a un recurso compartido clasificado que nos revela un directorio oculto en la web con las credenciales SSH, y finalmente abusamos de un kernel desactualizado (CVE-2017-16995) para escalar a root.

# NERDHERD

## 🚀 DESPLIEGUE DE MÁQUINA

Para desplegar una máquina en TryHackMe, tendrás que descargar el archivo de la vpn, que tendrá como extensión .ovpn y te conectas desde tu terminal ejecutando sudo openvpn archivo.ovpn. Una vez establecida la conexión (mensaje Initialization Sequence Completed), ingresas a la habitación que deseas resolver y presionas Start Machine. TryHackMe desplegará una máquina virtual víctima y, cuando termine de iniciarse, te entregará la dirección ip de la máquina víctima.

<img width="1841" height="890" alt="nerd1" src="https://github.com/user-attachments/assets/bb40e00b-a493-4776-90b3-6668e8ac8872" />

<img width="1841" height="890" alt="nerd2" src="https://github.com/user-attachments/assets/36d00fb1-e98a-4225-bc6d-4fd9c0f2a24c" />

<img width="1841" height="890" alt="nerd3" src="https://github.com/user-attachments/assets/d5259b75-1d84-4c89-aa08-f8c150cc72d7" />

## 🔎 ENUMERACIÓN

Comenzaremos con la fase de enumeración/reconocimiento, en primera instancia, lanzaremos una traza ICMP con el comando ping a la dirección ip que nos entregaron, esto para ver si la máquina víctima está encendida, vemos que efectivamente está encendida, a su vez le lanzamos un ping con la opción -R que nos indica que estamos pasando por nodos intermediarios tanto en la ida como en la vuelta, por eso el TTL es 62 y no 64 que indica que nos enfrentamos a una máquina linux.

<img width="1841" height="890" alt="nerd4" src="https://github.com/user-attachments/assets/d3fef1be-dc7a-454e-86bf-8a60630425b4" />

Realizaremos un escaneo de puertos con la herramienta nmap, esto para poder identificar los puertos abiertos/expuestos que tenga la máquina víctima, le indicamos que vaya por todo el rango de puertos a una tasa mínima de 5000 paquetes por segundo, una vez ejecutado, podemos darnos cuenta que existen los puertos abiertos 21, 22, 139, 445 y 1337, correspondientes a los servicios FTP, SSH, NetBIOS/SMB y un HTTP en un puerto no estándar.

<img width="1886" height="593" alt="nerd5" src="https://github.com/user-attachments/assets/1607593f-559a-44cf-ab30-c1da8481a445" />

Una vez ya tenemos los puertos identificados, seguiremos enumerando con la herramienta nmap, pero esta vez, indicándole que nos arroje un conjunto básico de scripts de reconocimiento, a su vez, que nos enumere la versión de dichos servicios, lo primero interesante que salta a la vista es que el FTP (vsftpd 3.0.3) permite el login anónimo (Anonymous FTP login allowed) y que existe un directorio pub, algo que sin duda tendremos que revisar más adelante.

<img width="1906" height="893" alt="nerd6" src="https://github.com/user-attachments/assets/3dd1a28e-2e4a-48b1-a492-deedb68a7459" />

Siguiendo con el resultado del mismo escaneo, vemos que los puertos 139 y 445 corresponden a un Samba smbd (workgroup WORKGROUP) y que el puerto 1337 está corriendo un Apache httpd 2.4.18 sobre Ubuntu, el típico "It works!". El script smb-os-discovery nos confirma que el nombre del equipo es nerdherd. Ya con este panorama tenemos bastantes frentes abiertos por donde empezar.

<img width="1906" height="893" alt="nerd7" src="https://github.com/user-attachments/assets/582551b1-3f14-47e2-9526-e0f8ff911245" />

## 💣 EXPLOTACIÓN

Partiremos revisando la web que corre en el puerto 1337, al cargarla nos recibe la página por defecto de Apache2, pero inmediatamente salta un pop-up de JavaScript con el mensaje "HACKED by 0xpr0N3rd", dándonos a entender que alguien estuvo jugando por aquí antes que nosotros.

<img width="1906" height="893" alt="nerd8" src="https://github.com/user-attachments/assets/1f489a4d-66dc-4f55-822c-ac989f4f1612" />

Al darle OK aparece un segundo pop-up que nos dice "Just kidding silly.. I left something in here for you to find", o sea que hay algo escondido para que lo encontremos. Tomamos nota y seguiremos tirando del hilo más adelante revisando el código fuente de la página.

<img width="1906" height="893" alt="nerd9" src="https://github.com/user-attachments/assets/33c177bb-c819-4734-aefe-aa51fd14d530" />

Mientras tanto, aprovechamos el FTP que detectamos con login anónimo. Nos conectamos con el usuario anonymous (sin contraseña), listamos el contenido y dentro del directorio pub encontramos un archivo llamado youfoundme.png, el cual nos descargamos con el comando get para analizarlo en nuestra máquina.

<img width="1906" height="893" alt="nerd10" src="https://github.com/user-attachments/assets/58da041d-f749-43fc-9adc-4627fb159288" />

Pero no nos quedamos solo con lo que se ve a simple vista, listamos de nuevo pero mostrando los archivos ocultos con ls -tlra, y aparece un directorio oculto llamado .jokesonyou. Entramos en él y encontramos un archivo hellon3rd.txt que también nos descargamos.

<img width="1905" height="685" alt="nerd11" src="https://github.com/user-attachments/assets/e650995e-2d7d-4590-a4a6-1cfbe0911c38" />

Leemos el contenido de hellon3rd.txt y nos deja una pista bastante sugerente: "all you need is in the leet", lo que parece apuntar al puerto 1337 ("leet"). Acto seguido, le pasamos exiftool a la imagen youfoundme.png para revisar sus metadatos, ya que las imágenes suelen esconder información interesante en ellos.

<img width="1876" height="898" alt="nerd12" src="https://github.com/user-attachments/assets/15476b68-664c-4558-972c-59225242388d" />

Revisando con calma la salida de exiftool, encontramos un campo muy sospechoso: Owner Name con el valor fijbxslz. Eso no parece una palabra normal, sino una cadena cifrada, así que nos la copiamos para intentar descifrarla.

<img width="1876" height="898" alt="nerd13" src="https://github.com/user-attachments/assets/a4ef5030-754d-407f-acf6-18989f3be0ef" />

Nos llevamos esa cadena a CyberChef para probar distintos descifrados. Como no sabemos aún la clave, probamos un Vigenère Decode pero sin key no nos entrega nada útil, por lo que necesitamos encontrar la clave en alguna parte de la máquina.

<img width="1876" height="898" alt="nerd14" src="https://github.com/user-attachments/assets/23d77b92-e057-4f9b-9baa-76e4c4b289c6" />

Recordando la pista del "leet", volvemos a la web del puerto 1337 y revisamos el código fuente / bajamos hasta el final de la página, donde aparece un texto que dice "Maybe the answer is in here" con un enlace (here) que nos lleva a un recurso externo.

<img width="1876" height="898" alt="nerd15" src="https://github.com/user-attachments/assets/5124346e-2ca5-472b-8a4e-0a62ce437e85" />

Ese enlace nos lleva a un video de YouTube de la canción "Surfin' Bird" de The Trashmen, y en el propio título se recalca la frase "Bird is the Word". Esa frase tan repetida es justamente la clave que necesitábamos para el cifrado de Vigenère.

<img width="1876" height="898" alt="nerd16" src="https://github.com/user-attachments/assets/226204cf-4afd-40f2-bc8f-f0b48957d06a" />

Volvemos a CyberChef y, con la cadena fijbxslz como input y la clave BirdistheWord en el Vigenère Decode, obtenemos como resultado la palabra "easypass". Este parece ser una contraseña, y por el contexto (usuarios de SMB) la guardamos para intentar autenticarnos en los recursos compartidos de Samba.

<img width="1876" height="898" alt="nerd17" src="https://github.com/user-attachments/assets/8d0a5b9f-7c91-4b66-a44a-b2c078469d54" />

Antes de usar esa contraseña, enumeramos el servicio Samba con la herramienta enum4linux, que nos automatiza la obtención de usuarios, grupos y recursos compartidos del equipo.

<img width="1876" height="898" alt="nerd18" src="https://github.com/user-attachments/assets/5f2f47bd-7f0e-403a-8910-74b9dadfbc20" />

De la salida de enum4linux sacamos dos cosas valiosas: existe un usuario válido llamado chuck (ChuckBartowski) y, en la enumeración de recursos compartidos, además de los típicos print$ e IPC$, aparece un share muy interesante llamado nerdherd_classified. Ese nombre "clasificado" es justo donde apuntaremos.

<img width="1876" height="898" alt="nerd19" src="https://github.com/user-attachments/assets/1fac3097-2e8a-4f57-87a0-a399e60ef349" />

Con el usuario chuck y la contraseña easypass que desciframos antes, nos conectamos al recurso compartido nerdherd_classified usando smbclient. Las credenciales funcionan y, al listar el contenido, encontramos un archivo llamado secr3t.txt que nos descargamos con get.

<img width="1876" height="898" alt="nerd20" src="https://github.com/user-attachments/assets/bbff5b7f-5be4-4819-8b08-ead2352b3d49" />

Leemos secr3t.txt y nos da la siguiente pista, firmada otra vez por 0xpr0N3rd: nos dice que revisemos la ruta "/this1sn0tadirect0ry". Claramente es un directorio oculto que debemos probar en el servidor web.

<img width="1876" height="898" alt="nerd21" src="https://github.com/user-attachments/assets/26c29e64-0f7b-48d3-ba68-0b58a1088983" />

Nos vamos al navegador y accedemos a http://IP:1337/this1sn0tadirect0ry/, donde efectivamente se nos despliega un listado de directorio (Index of) que contiene un archivo creds.txt.

<img width="1414" height="453" alt="nerd22" src="https://github.com/user-attachments/assets/cb67a3eb-b394-47d6-9345-2cef8556b938" />

Abrimos el creds.txt y por fin se acaban los juegos: nos entrega directamente las credenciales SSH del usuario chuck, con la contraseña th1s41ntmypa5s.

<img width="1414" height="453" alt="nerd23" src="https://github.com/user-attachments/assets/9084704a-05c4-486e-a598-8018996d8918" />

Con esas credenciales nos logueamos por SSH como chuck, ¡y conseguimos acceso a la máquina víctima! Confirmamos con un whoami que efectivamente somos el usuario chuck.

<img width="1206" height="683" alt="nerd24" src="https://github.com/user-attachments/assets/37bd6a9d-393d-4ad2-bbd0-49120e16c3b0" />

Ya dentro, listamos el home del usuario chuck y encontramos el archivo user.txt. Lo leemos y obtenemos nuestra primera flag: THM{7fc91d70e22e9b70f98aaf19f9a1c3ca710661be}.

<img width="1090" height="895" alt="nerd25" src="https://github.com/user-attachments/assets/4212c8d6-99bd-4447-af30-7f43dc3675a0" />

Copiamos la flag y la pegamos en la web de TryHackMe, dándonos como válida la User Flag.

<img width="1837" height="895" alt="nerd26" src="https://github.com/user-attachments/assets/1a566fd5-3749-4ad0-aa4b-d7e728d55229" />

## 🔑 ESCALADA DE PRIVILEGIOS

Ya como chuck, empezamos a enumerar el sistema para buscar un vector de escalada. Con lsb_release -a y uname -a vemos que estamos ante un Ubuntu 16.04.1 LTS con un kernel 4.4.0-31-generic, una versión bastante antigua y conocida por tener varios exploits de escalada local.

<img width="1184" height="373" alt="nerd27" src="https://github.com/user-attachments/assets/13388e7e-d651-4b9f-b697-632ea32d54dc" />

Desde nuestra máquina atacante usamos searchsploit para buscar exploits conocidos para Ubuntu 16.04, y nos aparece un buen listado de escaladas de privilegios locales a nivel de kernel. Entre ellas nos llama la atención la ruta linux/local/45010.c.

<img width="1870" height="856" alt="nerd28" src="https://github.com/user-attachments/assets/64a2def9-6c4c-46a4-af09-8fab014e62ea" />

Nos descargamos el exploit a nuestro directorio de trabajo con searchsploit -m 45010.c. Este exploit corresponde a la CVE-2017-16995, una escalada de privilegios local que abusa del verificador de eBPF del kernel de Linux y está marcado como Verified: True.

<img width="1891" height="905" alt="nerd29" src="https://github.com/user-attachments/assets/42e577f5-54a4-481d-8af7-18d2de4e9c29" />

Copiamos el exploit 45010.c al directorio /tmp y levantamos un servidor web con python3 por el puerto 8000 para poder transferirlo a la máquina víctima.

<img width="1295" height="320" alt="nerd30" src="https://github.com/user-attachments/assets/5c007b5f-530e-4bf1-8e48-078923a6b0c4" />

En la máquina víctima nos movemos a /tmp y, con el comando wget apuntando a nuestra ip y puerto, nos traemos el archivo 45010.c. Luego le damos permisos de ejecución con chmod 777.

<img width="1871" height="776" alt="nerd31" src="https://github.com/user-attachments/assets/1c1efefe-13e4-4a8b-8c53-688dc29a0374" />

Compilamos el código C directamente en la víctima con gcc 45010.c -o 45010 y ejecutamos el binario resultante con ./45010. El exploit hace su magia (crea el mapa de eBPF, cuela el backdoor pasando el verificador, parchea la estructura de credenciales) y nos lanza una shell. Hacemos un whoami y ¡ya somos root!

<img width="1886" height="899" alt="nerd32" src="https://github.com/user-attachments/assets/83821e66-1ca8-44c4-a7c7-908108947e12" />

Ya como root, vamos a buscar la flag final. Probamos lo obvio, un cat /root/root.txt, pero el autor nos vuelve a trolear con el mensaje "cmon, wouldnt it be too easy if i place the root flag here?", así que la flag no está en la ruta habitual.

<img width="1886" height="899" alt="nerd33" src="https://github.com/user-attachments/assets/b16219e9-e67f-46e2-a890-ab62c405cbff" />

No hay problema, buscamos el archivo por todo el sistema con find / -iname "*root.txt" 2>/dev/null y vemos que, además del troll en /root/root.txt, existe uno en /opt/.root.txt. Lo leemos y obtenemos la flag real de root: THM{5c5b7f0a81ac1c00732803adcee4a473cf1be693}.

<img width="1886" height="899" alt="nerd34" src="https://github.com/user-attachments/assets/2e19fc7c-a4d9-485e-bbdb-94ddceaacd83" />

Copiamos la flag de root y la pegamos en la web de TryHackMe, dándonos como válida la Root Flag.

<img width="1886" height="899" alt="nerd35" src="https://github.com/user-attachments/assets/30d30186-e21c-4210-be16-2d789f586030" />

## 🎁 FLAG BONUS

La máquina tiene además una tercera flag de bonus. Ya que somos root, un buen lugar donde husmear es el historial de comandos del administrador. Nos vamos a /root y leemos el archivo .bash_history para ver todo lo que hizo el autor al montar la máquina.

<img width="1886" height="899" alt="nerd36" src="https://github.com/user-attachments/assets/dcabf4e3-ceb3-4e8b-8417-644aaa25697f" />

Revisando el historial, entre los comandos con los que se preparó la imagen youfoundme.png (el mismo PNG del FTP), se asomó la flag de bonus: THM{a975c295ddeab5b1a5323df92f61c4cc9fc88207}. La copiamos y la pegamos en la web de TryHackMe para validar la Bonus Flag.

<img width="1886" height="899" alt="nerd37" src="https://github.com/user-attachments/assets/e5e99a35-6435-416a-b2f3-19ce71cced84" />

Con las tres flags validadas (User, Root y Bonus), la plataforma nos felicita con el mensaje "Great work IHATEFW! Room completed!" y listo, máquina NerdHerd completada . .

<img width="1886" height="899" alt="nerd38" src="https://github.com/user-attachments/assets/9e0c6a53-3c92-45d0-abbb-c5e623f9366c" />
