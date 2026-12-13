La máquina Inferno de la plataforma TryHackMe.com es una máquina de dificultad "Medio" (Real Life + CTF) ambientada en la Divina Comedia de Dante, que nos enseña a trabajar en un escenario repleto de "demonios": un script que inunda el escaneo con decenas de puertos falsos y que, además, cada cierto tiempo nos tira la shell o la TTY para entorpecernos. Una vez filtramos el ruido, descubrimos un panel protegido con autenticación básica HTTP que crackeamos con Hydra (admin:dante1), accedemos al IDE web Codiad, subimos una reverse shell en PHP para obtener acceso como www-data, encontramos las credenciales del usuario dante ocultas y codificadas en hexadecimal dentro de un archivo .download.dat, y finalmente escalamos a root abusando de un permiso sudo NOPASSWD sobre /usr/bin/tee (GTFOBins) para inyectar un usuario con UID 0 en /etc/passwd . .

# INFERNO

## 🚀 DESPLIEGUE DE MÁQUINA

Para desplegar una máquina en TryHackMe, tendrás que descargar el archivo de la vpn, que tendrá como extensión .ovpn y te conectas desde tu terminal ejecutando sudo openvpn archivo.ovpn. Una vez establecida la conexión (mensaje Initialization Sequence Completed), ingresas a la habitación que deseas resolver y presionas Start Machine. TryHackMe desplegará una máquina virtual víctima y, cuando termine de iniciarse, te entregará la dirección ip de la máquina víctima.

<img width="1869" height="916" alt="inferno1" src="https://github.com/user-attachments/assets/97b8da13-7ba4-4462-8f79-0adc12ab7cbf" />

Una vez desplegada la máquina, TryHackMe nos muestra el panel de información con el estado de la máquina y la dirección ip de la máquina víctima que utilizaremos durante toda la resolución.

<img width="1869" height="916" alt="inferno2" src="https://github.com/user-attachments/assets/33d47023-c86d-4053-aab4-f8b672492de0" />

Si leemos el enunciado de la sala, se nos indica que existen 2 flags en la máquina (local.txt para el usuario y proof.txt para root) y, muy importante, una advertencia resaltada en rojo: "en los nueve círculos del Infierno encontrarás algunos demonios que intentarán impedir tu acceso, ignóralos y sigue adelante (si puedes)". Esta pista es clave, porque más adelante veremos cómo esos "demonios" se traducen en puertos falsos y en un script que nos tirará la sesión constantemente.

<img width="1869" height="916" alt="inferno3" src="https://github.com/user-attachments/assets/12363d37-3e34-4ff8-9c67-6eb3611a28b0" />

## 🔎 ENUMERACIÓN

Comenzaremos con la fase de enumeración/reconocimiento. En primera instancia, lanzaremos una traza ICMP con el comando ping a la dirección ip que nos entregaron, esto para ver si la máquina víctima está encendida, vemos que efectivamente lo está y responde a la traza. A su vez, le lanzamos un ping con la opción -R (Record Route), que nos muestra los nodos intermediarios por los que pasa el paquete tanto en la ida como en la vuelta, por eso el TTL es 62 y no 64, lo que nos indica que nos enfrentamos a una máquina Linux.

```bash
ping 10.64.177.86
ping 10.64.177.86 -R
```

<img width="1888" height="886" alt="inferno4" src="https://github.com/user-attachments/assets/aa5b380d-9687-4395-8f59-051081a33042" />

Realizaremos un escaneo de todos los puertos con la herramienta nmap, esto para poder identificar los puertos abiertos/expuestos que tenga la máquina víctima, con el siguiente comando. Una vez ejecutado, nos llevamos la primera gran sorpresa: aparecen decenas de puertos abiertos (1001, 11201, 4559, 17003, 1300, 27374, 2606, 17002, 1178, 194, 20011, 10082, 2605, etc.). Aquí es donde empezamos a ver a los primeros "demonios": la máquina expone puertos falsos a propósito para confundirnos y hacernos perder el tiempo enumerando servicios que no existen.

```bash
sudo nmap -p- --open --min-rate 5000 -sS -vvv -n -Pn 10.64.177.86 -oN puertos
```

<img width="1888" height="886" alt="inferno5" src="https://github.com/user-attachments/assets/711314a3-5780-4b0d-9bf0-b0b054d81161" />

Para separar el ruido de lo real, realizamos un escaneo más acotado y revisamos la salida con calma. Los puertos que de verdad corresponden a servicios reales y se mantienen consistentes son el 21 (FTP), 22 (SSH), 23 (Telnet), 25 (SMTP), 80 (HTTP), 110 (POP3) y 443 (HTTPS), mientras que los puertos 139, 445 y 3389 aparecen cerrados.

<img width="1888" height="886" alt="inferno6" src="https://github.com/user-attachments/assets/ebbada3c-8bb4-47f3-b776-f895ebeea25c" />

Una vez ya tenemos los puertos reales identificados, seguiremos enumerando con la herramienta nmap, pero esta vez, indicándole que nos arroje un conjunto básico de scripts de reconocimiento, a su vez, que nos enumere la versión de dichos servicios, enfocándonos en los más interesantes. Vemos que el puerto 22 corre OpenSSH 8.2p1 de Ubuntu, el puerto 80 corre un Apache httpd 2.4.41 (Ubuntu) con el http-title "Dante's Inferno", y los puertos 21 y 443 responden pero sin dar más detalle.

```bash
nmap -p21,22,80,443 -sCV -vvv -oN recon 10.64.177.86
```

<img width="1888" height="886" alt="inferno7" src="https://github.com/user-attachments/assets/cb281643-9122-4cc4-8d54-cd53958dae90" />

Ahora revisaremos la web del puerto 80, en la cual podemos visualizar una página temática de la Divina Comedia, con un fragmento del Infierno de Dante en italiano y la famosa ilustración de los círculos del Infierno. A simple vista no encontramos nada funcional, solo contenido estático.

<img width="1888" height="886" alt="inferno8" src="https://github.com/user-attachments/assets/18823555-2a5b-40d4-b61c-d82ae2e91286" />

Como la web no nos ofrece rutas visibles, haremos fuzzing de directorios y archivos con gobuster para descubrir contenido oculto. Sin embargo, aquí aparecen nuevamente los demonios: la máquina nos devuelve una gran cantidad de errores "context deadline exceeded" (timeouts), producto de los puertos falsos y del comportamiento inestable del servidor, lo que hace muy difícil obtener resultados limpios.

```bash
gobuster dir -u http://10.64.177.86/ -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt -x php,html,txt,py,rb,log,zip,bak -t 200
```

<img width="1888" height="886" alt="inferno9" src="https://github.com/user-attachments/assets/7650deb3-61f0-422b-a532-4cb378207ba8" />

Dado el ruido, cambiaremos a feroxbuster, que gestiona mejor el filtrado automático de respuestas similares (auto-filtering). Con él logramos resultados mucho más limpios: descubrimos el archivo /1.jpg y la raíz /.

<img width="1888" height="886" alt="inferno10" src="https://github.com/user-attachments/assets/b32b5c0f-09b6-4016-b0eb-a91bfdf85f6d" />

Dejando que feroxbuster siga trabajando, aparece la ruta más interesante: /inferno, que nos responde con un código de estado 401 (Unauthorized), lo que indica que está protegida por autenticación básica HTTP. Esta será nuestra puerta de entrada.

<img width="1888" height="886" alt="inferno11" src="https://github.com/user-attachments/assets/ea8be132-5409-4b90-b3ae-6fbdf03a0da7" />

Si visitamos http://10.64.177.86/inferno desde el navegador, efectivamente nos salta un cuadro de autenticación básica solicitando usuario y contraseña ("This site is asking you to sign in").

<img width="1479" height="445" alt="inferno12" src="https://github.com/user-attachments/assets/a4dc65e1-ba4c-4a02-b581-1759ae9058df" />

## 💣 EXPLOTACIÓN

> Nota: entre la fase de enumeración y esta, la máquina expiró y tuvimos que redesplegarla, por lo que la dirección ip cambió de 10.64.177.86 a 10.64.179.164. El procedimiento es exactamente el mismo, solo cambia la ip objetivo.

Como la ruta /inferno está protegida con autenticación básica, lanzaremos un ataque de fuerza bruta con la herramienta Hydra, probando el usuario admin contra el diccionario rockyou.txt sobre el módulo http-get. Lo ejecutamos y, en poco menos de 2 minutos, Hydra encuentra las credenciales válidas: admin:dante1

```bash
hydra -l admin -P /usr/share/wordlists/rockyou.txt http-get://10.64.179.164/inferno -t 64 -I
```

<img width="1836" height="549" alt="inferno13" src="https://github.com/user-attachments/assets/fc88a579-e4b3-4461-bcc2-4ebd35c074ec" />

Al autenticarnos con admin:dante1 pasamos la barrera de la autenticación básica y descubrimos que detrás se encuentra Codiad, un IDE web (editor de código en el navegador). Codiad tiene su propio formulario de login, en el que reutilizamos las mismas credenciales admin:dante1.

<img width="1859" height="841" alt="inferno14" src="https://github.com/user-attachments/assets/35b693fd-21fe-46fb-a23c-c9829f9dbda8" />

Una vez dentro de Codiad, se nos presenta el explorador de archivos del proyecto "inferno", donde podemos navegar por toda la estructura de carpetas del sitio (.git, components, data, js, languages, lib, plugins, themes, etc.). Al ser un editor de código con acceso al sistema de archivos, es el candidato perfecto para subir una web shell.

<img width="1859" height="841" alt="inferno15" src="https://github.com/user-attachments/assets/6bd8db49-b5a5-480e-8f3c-fc2e3c9b9ae6" />

Haciendo clic derecho sobre el explorador, Codiad nos despliega un menú contextual con la opción "Upload Files", que nos permitirá subir nuestro propio archivo PHP malicioso al servidor.

<img width="1859" height="841" alt="inferno16" src="https://github.com/user-attachments/assets/a729cd7a-2875-4193-926d-c958659a053a" />

Navegamos por la estructura de carpetas hasta una ruta donde podamos escribir y desde donde el servidor pueda ejecutar PHP, en este caso dentro de la carpeta del filemanager (images/codiad/manifest/files/codiad/example/INF).

<img width="612" height="722" alt="inferno17" src="https://github.com/user-attachments/assets/3594bd7e-8acc-46e1-b5c7-e4ad4a426490" />

Para generar nuestra reverse shell, utilizaremos la web revshells.com, seleccionando la opción "PHP PentestMonkey", colocando la ip de nuestra máquina atacante (192.168.138.254) y el puerto de escucha (443).

<img width="1698" height="910" alt="inferno18" src="https://github.com/user-attachments/assets/4422c794-922c-4958-b5f6-592b537fec8f" />

Creamos localmente el archivo revshell.php con el contenido de la reverse shell de PentestMonkey, verificando que la ip y el puerto apuntan correctamente a nuestra máquina atacante.

<img width="1698" height="910" alt="inferno19" src="https://github.com/user-attachments/assets/8e2a8dee-23c0-422e-a006-074c06ed9270" />

Volvemos a Codiad y, mediante la opción "Upload Files", subimos nuestro archivo revshell.php al servidor. Vemos que queda correctamente alojado en el explorador de archivos.

<img width="576" height="615" alt="inferno20" src="https://github.com/user-attachments/assets/9bfdf9a2-8b09-4fa4-be25-a890aff8bf71" />

Nos ponemos en escucha en nuestra máquina atacante por el puerto 443 con netcat (sudo nc -nvlp 443) y, acto seguido, visitamos la url de nuestra revshell.php desde el navegador para disparar la ejecución. Recibimos la conexión y ya somos el usuario www-data. En este punto haremos el tratamiento de la TTY, para que tengamos una terminal estable, que podamos ejecutar CTRL + L y se nos limpie la pantalla, que podamos ejecutar CTRL + C y la reverse shell no se caiga, esto lo haremos con los siguientes comandos:

```bash
script /dev/null -c bash
CTRL + Z
stty raw -echo;fg
reset xterm
export TERM=xterm && export SHELL=bash
stty rows 50 columns 236
```

Aquí es donde los "demonios" se hacen más evidentes: la máquina ejecuta un script en segundo plano (a modo de tarea programada) que periódicamente nos termina la sesión y nos resetea el directorio de trabajo. Por eso en las capturas veremos una y otra vez que tecleamos "bash" o volvemos a lanzar comandos: no es un error nuestro, sino que ese script nos está botando la shell/TTY constantemente, tal como advertía el enunciado de la sala. La estrategia es simplemente insistir e ignorarlos, "ignore them and move on".

<img width="1876" height="877" alt="inferno21" src="https://github.com/user-attachments/assets/0047eaa2-d6c8-4d14-949c-145e5c1fb916" />

Ya como www-data, leemos el archivo /etc/passwd para enumerar los usuarios válidos del sistema, descubriendo al usuario dante (UID 1000) con shell /bin/bash y también a ubuntu (UID 1001).

<img width="1876" height="877" alt="inferno22" src="https://github.com/user-attachments/assets/d0224edd-ee84-4ee6-90db-dc519777d578" />

Nos dirigimos al directorio /home/dante y vemos el archivo local.txt (la primera flag), pero sus permisos (-rw-------) indican que solo dante puede leerlo, por lo que todavía no podemos. También vemos su carpeta Desktop con archivos temáticos (paradiso.txt, purgatorio.txt, inferno.txt). Nótese cómo el demonio vuelve a interrumpirnos, botándonos la sesión y reseteando el directorio en plena ejecución de un comando.

<img width="1876" height="877" alt="inferno23" src="https://github.com/user-attachments/assets/f6ec11aa-d4fd-41e6-87b8-1d6fcba196d5" />

Seguimos enumerando el home de dante y, en la carpeta Downloads, encontramos los Cantos de la Divina Comedia en formato .docx (CantoI a CantoXX) y, lo más interesante, un archivo oculto llamado .download.dat. Al hacerle un cat, vemos que su contenido está codificado en hexadecimal.

<img width="1876" height="877" alt="inferno24" src="https://github.com/user-attachments/assets/c6dfd1ab-da76-4d2d-82c1-666131508a0c" />

Copiamos todo ese contenido hexadecimal (de nuevo soportando que el demonio nos corte la sesión a cada rato).

<img width="1862" height="519" alt="inferno25" src="https://github.com/user-attachments/assets/b78d2f24-5e1e-45f9-9bbd-0bd9ec7604e2" />

Desde nuestra máquina atacante decodificamos el hexadecimal canalizándolo con xxd -r -p. El resultado es otro fragmento del Infierno de Dante, pero al final del texto se esconde el verdadero tesoro: las credenciales del usuario dante → dante:V1rg1l10h3lpm3

```bash
echo 'c2 ab 4f 72 20 73 65 ... 6c 31 30 68 33 6c 70 6d 33 0a' | xxd -r -p
```

<img width="1853" height="874" alt="inferno26" src="https://github.com/user-attachments/assets/0ae76665-97a9-40b5-ba81-fe4e68b0d60a" />

Con esas credenciales, nos conectamos por SSH como el usuario dante y obtenemos una sesión interactiva propia (mucho más cómoda que la reverse shell de www-data).

```bash
ssh dante@10.64.179.164
```

<img width="1853" height="874" alt="inferno27" src="https://github.com/user-attachments/assets/2d987b7b-d088-481b-806a-d773b6caf2a8" />

Ya como dante, los demonios siguen presentes botándonos la sesión (de ahí que tengamos que teclear "bash" repetidamente para recuperar una shell utilizable). Notamos además que el archivo .bash_history es un enlace simbólico a /dev/null, una técnica anti-forense para que no quede historial de comandos.

<img width="1853" height="874" alt="inferno28" src="https://github.com/user-attachments/assets/107eee57-3617-4b83-b2b4-c75f0dd51eb3" />

Ignorando a los demonios, nos situamos en /home/dante y leemos nuestra primera flag con cat local.txt.

```bash
cat local.txt
```

<img width="1853" height="874" alt="inferno29" src="https://github.com/user-attachments/assets/0b102101-2d50-4b5f-a568-c838ded4f8a1" />

Copiamos la flag y la pegamos en la web de TryHackMe, que nos la valida como correcta, avanzando el progreso de la sala al 50%.

<img width="1853" height="874" alt="inferno30" src="https://github.com/user-attachments/assets/6cbd534c-7e5b-4a99-9f22-90343512b8de" />

## 🔑 ESCALADA DE PRIVILEGIOS

Ya con una shell estable como dante, lo primero que haremos para buscar un vector de escalada es revisar qué podemos ejecutar con privilegios de sudo, con el comando sudo -l. Vemos algo muy interesante: el usuario dante puede ejecutar como root y sin contraseña (NOPASSWD) el binario /usr/bin/tee.

```bash
sudo -l
```

<img width="1856" height="386" alt="inferno31" src="https://github.com/user-attachments/assets/5075ee39-76a4-439d-a518-38e9c880ffb2" />

Consultamos la página GTFOBins para ver cómo abusar de tee. Como tee sirve para escribir datos en archivos, y nosotros podemos ejecutarlo como root, esto significa que podemos escribir como root en cualquier archivo del sistema. La idea será inyectar nuestro propio usuario con UID 0 (root) en el archivo /etc/passwd.

<img width="1856" height="834" alt="inferno32" src="https://github.com/user-attachments/assets/afed015a-6c86-425e-b28b-e0896d2fca5b" />

Primero generamos un hash de contraseña compatible con /etc/passwd usando openssl. Creamos el hash de la contraseña "password" con la sal T1T.

```bash
openssl passwd -1 -salt T1T password
```

<img width="1816" height="340" alt="inferno33" src="https://github.com/user-attachments/assets/813f60c5-b808-42db-af3d-a2816c979c99" />

Con el hash generado, construimos una línea de /etc/passwd que define un nuevo usuario llamado ihatefw con UID 0 y GID 0 (es decir, root) y shell /bin/bash, y la escribimos al final de /etc/passwd abusando del permiso sudo sobre tee.

```bash
echo 'ihatefw:$1$T1T$c3CSVsBbVmCH4AEflrBcy.:0:0:root:/bin/bash' | sudo -u root /usr/bin/tee -a /etc/passwd
```

<img width="1888" height="355" alt="inferno34" src="https://github.com/user-attachments/assets/c2474d85-3376-4e4f-a8b3-3dc1e66c6f66" />

Una vez inyectada la línea, hacemos su ihatefw e introducimos la contraseña "password". Nuevamente los demonios nos interrumpen con sus cortes de sesión, pero tras insistir, logramos cambiar de usuario y un whoami nos confirma que ¡somos root!

```bash
su ihatefw
```

<img width="1821" height="612" alt="inferno35" src="https://github.com/user-attachments/assets/e53928bf-6cac-4247-81d8-bf3a181cc951" />

Finalmente, ya como root, nos dirigimos al directorio /root y leemos la última flag con cat proof.txt, que nos saluda con un "Congrats! You've rooted Inferno!".

```bash
cd /root
cat proof.txt
```

<img width="1807" height="859" alt="inferno36" src="https://github.com/user-attachments/assets/fdcdb47b-8f40-4840-b5a7-b3168b056755" />

La pegamos y listo, máquina hackeada . .

<img width="1807" height="859" alt="inferno37" src="https://github.com/user-attachments/assets/09231606-d745-4418-9d19-a90cd42f08e6" />
