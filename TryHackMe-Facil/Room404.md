# ROOM 404

La máquina Room 404 de la plataforma TryHackMe.com es una máquina de dificultad "Fácil", parte del evento Hacker Holidays 2026 (Día 2), que nos enseña a detectar un repositorio .git expuesto en un servidor web y a reconstruirlo por completo para filtrar información sensible. El objetivo es la plataforma de huéspedes "Byte Lotus", levantada apresuradamente sobre un servidor Werkzeug/Flask en el puerto 8080, donde el desarrollador del turno de noche dejó publicado el directorio .git del proyecto. Aprovechando esto, dumpeamos el repositorio completo con git-dumper, recuperamos el código fuente y encontramos la flag olvidada dentro del README.md de staging.

## 🚀 DESPLIEGUE DE MÁQUINA

Para desplegar una máquina en TryHackMe, tendrás que descargar el archivo de la vpn, que tendrá como extensión .ovpn y te conectas desde tu terminal ejecutando sudo openvpn archivo.ovpn. Una vez establecida la conexión (mensaje Initialization Sequence Completed), ingresas a la habitación que deseas resolver y presionas Start Machine. TryHackMe desplegará una máquina virtual víctima y, cuando termine de iniciarse, te entregará la dirección ip de la máquina víctima.

<img width="1880" height="908" alt="room1" src="https://github.com/user-attachments/assets/47b200bf-2358-4f71-83fc-dc794b0a19f2" />

Una vez iniciada la sala, TryHackMe nos levanta la máquina víctima (Room404v2) y nos entrega su dirección ip 10.64.191.211, que será nuestro objetivo durante toda la resolución.

<img width="1880" height="908" alt="room2" src="https://github.com/user-attachments/assets/37c5440a-b5e5-4c63-9708-4a452f3427b3" />

Antes de empezar, leemos el briefing de la sala, que nos entrega el contexto: un hotel llamado "Byte Lotus" con una plataforma de experiencia para huéspedes que "salió en vivo con prisa" y donde el desarrollador del turno de noche "entregó más que solo el sitio web". Ya nos están adelantando que hay algo expuesto de más y que el puerto 8080 está abierto de par en par.

<img width="1880" height="908" alt="room3" src="https://github.com/user-attachments/assets/8a095ad8-02d3-4372-bfbd-1aa7f8051f30" />

## 🔎 ENUMERACIÓN

Comenzaremos con la fase de enumeración/reconocimiento. En primera instancia, lanzaremos una traza ICMP con el comando ping a la dirección ip que nos entregaron, esto para comprobar si la máquina víctima está encendida, vemos que efectivamente responde. A su vez le lanzamos un ping -R para registrar la ruta y notamos que pasamos por nodos intermediarios tanto en la ida como en la vuelta, además el TTL es 62 y no 64, lo que nos indica que nos enfrentamos a una máquina Linux.

<img width="1880" height="908" alt="room4" src="https://github.com/user-attachments/assets/ff075742-8a95-4714-898b-3261b59e7408" />

Realizaremos un escaneo de todos los puertos con la herramienta nmap, esto para poder identificar los puertos abiertos/expuestos que tenga la máquina víctima. Una vez ejecutado, podemos darnos cuenta de que existen 2 puertos abiertos, el 22 y el 8080, correspondientes a los servicios SSH y HTTP (http-proxy).

<img width="1864" height="638" alt="room5" src="https://github.com/user-attachments/assets/25cb5d75-de72-41b2-8b55-25e182d68da7" />

Ya con los puertos identificados, seguiremos enumerando con nmap, pero esta vez indicándole que nos lance el conjunto básico de scripts de reconocimiento y que nos enumere la versión de dichos servicios. Una vez ejecutado, vemos que el puerto 22 corre OpenSSH 9.6p1 sobre Ubuntu, y el puerto 8080 corre un servidor Werkzeug httpd 3.0.1 (Python 3.12.3), es decir, una aplicación Flask. Lo más interesante es que el script http-git ya nos está avisando de que existe un repositorio Git expuesto en /.git/, con el último commit "initial Byte Lotus guest platform".

<img width="1856" height="862" alt="room6" src="https://github.com/user-attachments/assets/ce0bcfea-6ef8-4bee-9ccd-5654d00179ae" />

Para confirmar las tecnologías, lanzaremos el comando whatweb, el cual actúa como un wappalyzer pero a nivel de consola, detectando todas las tecnologías que se están empleando en la web del puerto 8080. Nos confirma el HTTPServer Werkzeug/3.0.1 Python/3.12.3 y el título "Byte Lotus — Stay Noticed".

<img width="1841" height="325" alt="room7" src="https://github.com/user-attachments/assets/f5b03a66-5d9a-44c2-ab01-958c9991d0a5" />

Ahora revisaremos la web del puerto 8080 desde el navegador, donde nos encontramos con la landing del hotel Byte Lotus, una página elegante que habla de su "plataforma inteligente de experiencia para huéspedes", con un botón "Reserve a stay". A simple vista no hay nada explotable, pero ya sabemos por el nmap que hay un .git corriendo por detrás.

<img width="1871" height="907" alt="room8" src="https://github.com/user-attachments/assets/5c253e32-c52a-4d9b-b3c8-028a8bd62602" />

El botón de reserva apunta a /booking, pero al visitarlo nos devuelve un 404 Not Found, por lo que esa ruta no está implementada. Esto encaja perfecto con el nombre de la sala: lo interesante no está en las rutas visibles, sino en las que "nunca se listan".

<img width="1431" height="433" alt="room9" src="https://github.com/user-attachments/assets/84871f2f-baa9-4508-90a1-bd3c98afef7d" />

En lugar de eso, vamos directo al hallazgo del nmap y visitamos /.git/ en el navegador. Efectivamente, el servidor tiene habilitado el listado de directorios y podemos visualizar toda la estructura interna del repositorio (HEAD, config, logs/, objects/, refs/, etc.). Con esto confirmamos que el repositorio Git completo está expuesto y es totalmente descargable.

<img width="1410" height="643" alt="room10" src="https://github.com/user-attachments/assets/022f7407-7b84-4955-8478-4fbe987f07c8" />

## 💣 EXPLOTACIÓN

Para reconstruir el repositorio a partir de los objetos expuestos, utilizaremos la herramienta git-dumper, la cual automatiza la descarga de un .git publicado en un sitio web y la recomposición de todo el árbol de archivos del proyecto. Buscamos en el navegador su repositorio oficial en GitHub (arthaud/git-dumper).

<img width="1900" height="890" alt="room11" src="https://github.com/user-attachments/assets/1e338474-300e-4f98-bf23-408e90a99153" />

Para no ensuciar nuestro sistema con dependencias, nos creamos un entorno virtual de Python, lo activamos e instalamos git-dumper con pip dentro de él.

<img width="1900" height="890" alt="room12" src="https://github.com/user-attachments/assets/7af7bac7-d444-4f02-8b04-d37b8eb0ac98" />

Con la herramienta ya lista, lanzamos git-dumper apuntando a http://10.64.191.211:8080/.git y le indicamos que vuelque todo en una carpeta llamada archivos_recuperados. La herramienta va recorriendo recursivamente todos los objetos del repositorio (HEAD, config, objects/, logs/, refs/...) y los descarga uno a uno.

<img width="1900" height="890" alt="room13" src="https://github.com/user-attachments/assets/a1483124-e2fb-4f79-8285-ea7bdf666444" />

Una vez terminado el volcado, nos dirigimos a la carpeta archivos_recuperados para revisar todo lo que logramos reconstruir del repositorio.

<img width="1900" height="890" alt="room14" src="https://github.com/user-attachments/assets/848936f3-5ced-4206-90bb-4a8be86d4e92" />

Dentro de ella encontramos el código fuente del proyecto ya recuperado: un app.js, un index.html y un README.md. Justamente el README suele ser el archivo donde los desarrolladores dejan notas internas, así que será el primero que revisaremos.

<img width="1900" height="890" alt="room15" src="https://github.com/user-attachments/assets/727be544-9702-4bee-8a68-c010901caa23" />

Abrimos el README.md y ahí está lo que buscábamos: una nota del desarrollador que dice "Staging flag (remove before launch)" seguida de la flag THM{byt3_l0tus_n3v3r_f0rg3ts}. El desarrollador del turno de noche dejó la flag commiteada en el repositorio y olvidó quitarla antes de publicar, tal como nos adelantaba el briefing de la sala.

<img width="1900" height="890" alt="room16" src="https://github.com/user-attachments/assets/b3d71645-a41e-4274-963d-bfb0291bcb55" />

Copiamos la flag y la pegamos en la web de TryHackMe, dando la sala por completada. ¡Máquina resuelta!

<img width="1900" height="890" alt="room17" src="https://github.com/user-attachments/assets/986ae7a5-3adb-4ed6-b3a4-74cdc0ef5b49" />

## 🛡️ MITIGACIÓN

Esta sala no cuenta con una fase de escalada de privilegios: todo el impacto proviene de una mala práctica de despliegue. La raíz del problema es que el directorio .git quedó publicado y accesible desde la web, permitiendo a cualquier persona reconstruir el código fuente completo del proyecto y, con él, información sensible. En este laboratorio fue una flag, pero en un entorno real podrían ser credenciales, claves de API, tokens o la propia lógica de negocio de la aplicación.

Para remediarlo recomendamos: nunca subir el directorio .git a producción (desplegar solamente el código, no el repositorio); configurar el servidor web para denegar explícitamente el acceso a cualquier ruta que contenga .git; deshabilitar el listado de directorios; y, sobre todo, no almacenar secretos ni flags dentro del repositorio (en su lugar usar variables de entorno o un gestor de secretos) y rotar de inmediato cualquier credencial que haya quedado expuesta en el historial de commits.
