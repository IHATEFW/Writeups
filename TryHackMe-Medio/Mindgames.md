La máquina Mindgames de la plataforma TryHackMe.com es una máquina de dificultad "Media", que nos enseña a abusar de un intérprete del esotérico lenguaje Brainfuck expuesto en la web: la aplicación ejecuta en el servidor la salida de nuestro programa Brainfuck como código Python, por lo que, codificando una reverse shell de Python a Brainfuck, conseguimos una ejecución remota de comandos (RCE) y una shell como el usuario mindgames. Para la escalada de privilegios abusamos de la capability cap_setuid+ep asignada al binario /usr/bin/openssl, cargando un engine malicioso (.so) que nos devuelve una shell como root.

# MINDGAMES

## 🚀 DESPLIEGUE DE MÁQUINA

Para desplegar una máquina en TryHackMe, tendrás que descargar el archivo de la vpn, que tendrá como extensión .ovpn y te conectas desde tu terminal ejecutando sudo openvpn archivo.ovpn. Una vez establecida la conexión (mensaje Initialization Sequence Completed), ingresas a la habitación que deseas resolver y presionas Start Machine. TryHackMe desplegará una máquina virtual víctima y, cuando termine de iniciarse, te entregará la dirección ip de la máquina víctima.

<img width="1885" height="896" alt="mind1" src="https://github.com/user-attachments/assets/b9c67501-13ee-4558-8c98-1ca63a93335b" />

<img width="1866" height="900" alt="mind2" src="https://github.com/user-attachments/assets/298ea413-4224-41a4-9845-99bd15f31b90" />

## 🔎 ENUMERACIÓN

Comenzaremos con la fase de enumeración/reconocimiento. En primera instancia, le lanzamos una traza ICMP con el comando ping a la dirección ip que nos entregaron, para comprobar si la máquina víctima está encendida; vemos que responde correctamente. Acto seguido, le lanzamos un ping con la opción -R (Record Route), que nos va registrando los nodos por los que pasa el paquete tanto en la ida como en la vuelta, confirmando que atravesamos nodos intermediarios; por eso el TTL es 62 y no 64, lo que nos indica que nos enfrentamos a una máquina Linux.

<img width="1866" height="900" alt="mind3" src="https://github.com/user-attachments/assets/03c199c3-45e7-44bd-aea8-5c8ab38dccd3" />

Realizaremos un escaneo de puertos con la herramienta nmap, esto para poder identificar los puertos abiertos/expuestos que tenga la máquina víctima. Una vez ejecutado, podemos darnos cuenta de que existen 2 puertos abiertos: el 22 y el 80, correspondientes a los servicios SSH y HTTP.

<img width="1885" height="643" alt="mind4" src="https://github.com/user-attachments/assets/4f88cf0a-0f07-4856-8d54-9bbc2bc6a4e4" />

Seguiremos enumerando con nmap, pero esta vez indicándole que nos lance un conjunto básico de scripts de reconocimiento y que nos enumere la versión de dichos servicios. Vemos que el puerto 22 corre OpenSSH 7.6p1 sobre Ubuntu, y que el puerto 80 no es un Apache ni un Nginx tradicional, sino un servidor web escrito en Golang (net/http), con el http-title "Mindgames". Este detalle es importante, porque al tratarse de un servicio hecho a medida suele esconder la vulnerabilidad de la máquina.

<img width="1886" height="868" alt="mind5" src="https://github.com/user-attachments/assets/15c750bc-8568-4f94-a88a-7965471064aa" />

Revisamos la web del puerto 80 en el navegador y nos encontramos con una curiosa aplicación: un intérprete online del esotérico lenguaje de programación Brainfuck. La propia web bromea con que "a veces la gente tiene malas ideas... y a veces esas malas ideas se convierten en una máquina CTF". Nos ofrece dos ejemplos ya escritos (un "Hello, World" y una secuencia de Fibonacci) y, lo más interesante, un cuadro de texto "Try before you buy" donde podemos escribir nuestro propio código Brainfuck para que el servidor lo ejecute.

<img width="1886" height="868" alt="mind6" src="https://github.com/user-attachments/assets/d8de1223-f905-4a3d-84e0-31bd53071861" />

Para entender qué hace realmente el servidor, copiamos el código Brainfuck del ejemplo "Hello, World" y lo pegamos en un intérprete de Brainfuck online (dcode.fr). Al decodificarlo confirmamos que efectivamente imprime la cadena "Hello, World". La clave de esta máquina está en que el servidor no solo interpreta nuestro Brainfuck, sino que toma la SALIDA de ese programa y la ejecuta como código Python del lado del servidor; es decir, si logramos que nuestro programa Brainfuck imprima un comando de Python, el servidor lo ejecutará por nosotros, lo que nos abre la puerta a una ejecución remota de comandos (RCE).

<img width="1886" height="868" alt="mind7" src="https://github.com/user-attachments/assets/670ddd26-ec1e-4524-a630-dea8edc296b5" />

## 💣 EXPLOTACIÓN

Con esa idea en mente, nos vamos a la web revshells.com para generar una reverse shell. Rellenamos nuestra ip de atacante (192.168.138.254) y el puerto de escucha (443), y elegimos la opción "Python3 shortest", que nos entrega una reverse shell de Python de una sola línea, lista para ser ejecutada.

<img width="1886" height="868" alt="mind8" src="https://github.com/user-attachments/assets/873bcd83-1992-416f-8061-481b0dab2c95" />

Ahora copiamos esa reverse shell de Python y, en lugar del intérprete, utilizamos el codificador (encoder) de Brainfuck de dcode.fr: pegamos el one-liner de Python en el campo de texto plano y lo convertimos a Brainfuck. El resultado es un enorme bloque de símbolos Brainfuck que, al ser ejecutado por el servidor, imprimirá nuestra reverse shell de Python, que a su vez será ejecutada por el intérprete de Python del servidor.

<img width="1886" height="868" alt="mind9" src="https://github.com/user-attachments/assets/61f5eacb-5f24-46f1-af2c-92d2972da8fe" />

Antes de lanzar el ataque, nos ponemos en escucha en nuestra máquina atacante por el puerto 443 con la herramienta netcat, para recibir la conexión entrante de la reverse shell.

<img width="1327" height="293" alt="mind10" src="https://github.com/user-attachments/assets/4c95f08c-4693-4d5b-9892-856e112358a5" />

Volvemos a la web de la máquina víctima, pegamos nuestro payload de Brainfuck en el cuadro de texto "Try before you buy" y presionamos "Run it!".

<img width="1604" height="899" alt="mind11" src="https://github.com/user-attachments/assets/14c12e3f-87e4-464d-808d-92d1f7f13779" />

Al cabo de unos segundos, en nuestro listener recibimos la conexión de la reverse shell. Ejecutamos el comando whoami y vemos que somos el usuario mindgames. ¡Ya ganamos acceso a la máquina víctima!

<img width="1447" height="346" alt="mind12" src="https://github.com/user-attachments/assets/c4b48e95-89a5-4bd7-bace-6142faa37144" />

Procederemos a realizar el tratamiento de la TTY, para que tengamos una terminal estable, que podamos ejecutar CTRL + L y se nos limpie la pantalla, que podamos ejecutar CTRL + C y la reverse shell no se caíga, esto lo haremos con los siguientes comandos:

```bash
script /dev/null -c bash
CTRL + Z
stty raw -echo;fg
reset xterm
export TERM=xterm
export SHELL=bash
stty rows 50 columns 358
```

<img width="1450" height="410" alt="mind13" src="https://github.com/user-attachments/assets/b4235894-2610-4f09-a566-7233920af0d3" />

Con la terminal ya estabilizada, nos movemos al directorio /home/mindgames. Listamos su contenido y, además del directorio webserver (donde vive la aplicación web), encontramos el archivo user.txt; también notamos que el .bash_history apunta a /dev/null para que no queden rastros de los comandos. Leemos el archivo user.txt con cat y obtenemos la primera flag.

<img width="1852" height="775" alt="mind14" src="https://github.com/user-attachments/assets/20fe0629-f58f-47ee-bdd8-d53c892d7370" />

Copiamos la flag de usuario y la pegamos en la web de TryHackMe, que nos la da por válida.

<img width="1851" height="865" alt="mind15" src="https://github.com/user-attachments/assets/b8f1d63c-b69e-48e7-8d05-13151d832165" />

## 🔑 ESCALADA DE PRIVILEGIOS

Comenzaremos con la fase de escalada de privilegios. Tras comprobar que no contamos con permisos de sudo interesantes, buscamos binarios con capabilities especiales mediante el comando getcap -r / 2>/dev/null. Nos llama la atención que el binario /usr/bin/openssl tiene asignada la capability cap_setuid+ep, lo que le permite cambiar su UID a 0 (root) aunque no sea un binario SUID. Esta será nuestra vía de escalada.

<img width="1799" height="364" alt="mind16" src="https://github.com/user-attachments/assets/2d1253ae-08e5-4d7d-b8f5-425cd44e1ab9" />

Según GTFOBins, openssl con la capability cap_setuid puede cargar un "engine" (una biblioteca compartida .so) y ejecutar su código con privilegios de root. Así que, en nuestra máquina atacante, creamos un pequeño engine malicioso en C: en su constructor llama a setuid(0), setgid(0) y lanza una shell /bin/bash. Lo compilamos como biblioteca compartida (.so) con gcc de la siguiente manera:

```c
#include <unistd.h>
#include <stdlib.h>

__attribute__((constructor)) void init() {
    setuid(0);
    setgid(0);
    system("/bin/bash");
}
```

```bash
gcc -w -fPIC -shared -o shell.so shell.c
```

<img width="1857" height="850" alt="mind17" src="https://github.com/user-attachments/assets/4f1ae6d8-4180-420e-982a-08c755f99157" />

Para transferir nuestro engine a la máquina víctima, levantamos un servidor web con python3 por el puerto 8000 en nuestra máquina atacante.

<img width="1856" height="265" alt="mind18" src="https://github.com/user-attachments/assets/4bf9bd2f-f3e8-41c2-bd91-061df2f720e4" />

Desde la máquina víctima, situándonos en el directorio /tmp, descargamos el archivo shell.so con la herramienta wget.

<img width="1849" height="665" alt="mind19" src="https://github.com/user-attachments/assets/89cea668-a5e9-4c1e-b1e9-ef7f64d07f58" />

Una vez tenemos shell.so en la máquina víctima, invocamos openssl indicándole que cargue nuestro engine malicioso con openssl req -engine ./shell.so. Al ejecutarse el constructor de nuestra biblioteca heredando las capabilities de openssl, obtenemos una shell como root. Lo confirmamos con whoami y, finalmente, leemos la última flag en /root/root.txt.

<img width="1580" height="460" alt="mind20" src="https://github.com/user-attachments/assets/69382e77-f888-403c-a996-999bd6159d46" />

Copiamos la flag de root, la pegamos en la web de TryHackMe y listo, ¡máquina hackeada! Mindgames nos ha enseñado lo peligroso que es ejecutar entrada del usuario del lado del servidor (en este caso, a través de un intérprete de Brainfuck que terminaba evaluando Python) y cómo una capability mal asignada a un binario tan común como openssl puede costarnos el root de toda la máquina.

<img width="1886" height="885" alt="mind21" src="https://github.com/user-attachments/assets/fe2b6bcb-e4d5-4541-bd58-3f32294d4cca" />
