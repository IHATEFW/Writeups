La máquina Fools Mate de la plataforma TryHackMe.com es una máquina de dificultad "Fácil", que nos enseña por qué nunca se debe confiar en las validaciones del lado del cliente. Nos enfrentamos a "Endgame Trainer", una web de ajedrez en Node.js/Express que nos plantea un mate en uno, pero que nos bloquea con una ventana de error al intentar hacer la jugada ganadora. Utilizando Burp Suite interceptamos la petición a /api/move, la modificamos desde el Repeater para enviar el movimiento directamente al servidor y conseguimos el jaque mate junto con la flag.

# FOOLS MATE

## 🚀 DESPLIEGUE DE MÁQUINA

Para desplegar una máquina en TryHackMe, tendrás que descargar el archivo de la vpn, que tendrá como extensión .ovpn y te conectas desde tu terminal ejecutando sudo openvpn archivo.ovpn. Una vez establecida la conexión (mensaje Initialization Sequence Completed), ingresas a la habitación que deseas resolver y presionas Start Machine. TryHackMe desplegará una máquina virtual víctima y, cuando termine de iniciarse, te entregará la dirección ip de la máquina víctima.

<img width="1872" height="887" alt="fools1" src="https://github.com/user-attachments/assets/da7641c2-0a5d-4ee9-8378-3a099e306444" />

Una vez iniciada la máquina, TryHackMe nos indica que está encendida (FoolsM8_Level1) y nos entrega su dirección ip, que en este caso es 10.66.176.87.

<img width="1872" height="887" alt="fools2" src="https://github.com/user-attachments/assets/538a7b01-ddf4-4394-9ccc-7bff98531703" />

## 🔎 ENUMERACIÓN

Antes de comenzar, fijaremos la dirección ip de la máquina víctima como objetivo con settarget, una utilidad de nuestra terminal que nos la deja siempre visible en la barra superior, así la tenemos a mano durante toda la resolución. Cabe destacar que en las capturas verán dos direcciones ip, 10.66.176.87 y 10.67.167.120, ambas corresponden a la misma sala, ya que la máquina se volvió a desplegar durante la resolución y TryHackMe le asignó una ip nueva.

<img width="1430" height="312" alt="fools3" src="https://github.com/user-attachments/assets/f16bb45c-cf8b-47fd-8e97-82ada9e493c5" />

Comenzaremos con la fase de enumeración/reconocimiento, en primera instancia, lanzaremos una traza ICMP con el comando ping a la dirección ip que nos entregaron, esto para ver si la máquina víctima está encendida, vemos que efectivamente responde. A su vez le lanzamos un ping -R para registrar la ruta, que nos indica que estamos pasando por nodos intermediarios tanto en la ida como en la vuelta, por eso el TTL es 62 y no 64, valor que nos sugiere que nos enfrentamos a una máquina Linux.

<img width="1857" height="862" alt="fools4" src="https://github.com/user-attachments/assets/9cf6c9a5-6d4b-446c-8045-d0a389320d00" />

Realizaremos un escaneo de todos los puertos con la herramienta nmap, esto para poder identificar los puertos abiertos/expuestos que tenga la máquina víctima. Una vez ejecutado, podemos darnos cuenta de que existen 2 puertos abiertos, el 22 y el 80, correspondientes a los servicios SSH y HTTP.

```bash
nmap -p- --open --min-rate 5000 -sS -vvv -n -Pn -oN puertos 10.66.176.87
```

<img width="1841" height="649" alt="fools5" src="https://github.com/user-attachments/assets/ab1f3670-ea59-471c-a83d-493aac0465c9" />

Una vez ya tenemos los puertos identificados, seguiremos enumerando con la herramienta nmap, pero esta vez, indicándole que nos lance un conjunto básico de scripts de reconocimiento y que nos enumere la versión de dichos servicios. Vemos que el puerto 22 corre OpenSSH 9.6p1 sobre Ubuntu y que el puerto 80 corre una aplicación en Node.js con el framework Express, cuyo http-title es "Endgame Trainer".

```bash
nmap -p22,80 -sCV -vvv -oN recon 10.66.176.87
```

<img width="1870" height="884" alt="fools6" src="https://github.com/user-attachments/assets/dd653a28-5216-4f8a-8ea9-56371a7863f8" />

Ahora revisaremos la web del puerto 80, en la cual nos encontramos con un entrenador de finales de ajedrez, que nos indica "Mate-in-one · White to move", es decir, jugamos con las blancas y tenemos que dar mate en un solo movimiento. Si analizamos el tablero, el rey negro está en g8 encerrado por sus propios peones (f7, g7 y h7) y nuestra torre en a1 tiene la columna completamente libre, por lo que la jugada ganadora es mover la torre de a1 a a8, el clásico mate del pasillo.

<img width="1870" height="884" alt="fools7" src="https://github.com/user-attachments/assets/c5894345-23c2-4df1-b6c4-72250fa53a5a" />

Intentamos realizar la jugada ganadora, pero la web no nos deja, nos muestra una ventana de error que imita a las de Windows con el mensaje "I'll shut down your PC if you play that." y la torre se queda en su lugar. Esto nos hace sospechar que el bloqueo se está aplicando solamente en el navegador, es decir, del lado del cliente, y que quizás el servidor sí acepte el movimiento.

<img width="1870" height="884" alt="fools8" src="https://github.com/user-attachments/assets/3ed27ed7-0842-4dd4-89e9-991078ff4caf" />

## 💣 EXPLOTACIÓN

Para comprobar nuestra sospecha, abriremos Burp Suite desde la terminal, el cual nos permitirá interceptar las peticiones que viajan entre nuestro navegador y el servidor. Le agregamos un & al final para dejarlo en segundo plano y no perder la terminal.

<img width="1870" height="884" alt="fools9" src="https://github.com/user-attachments/assets/2b03a7e1-a90c-44a1-af38-7bdc3ef644b0" />

Con el proxy configurado y el Intercept activado, volvemos a la web y realizamos un movimiento que sí esté permitido, por ejemplo, mover el peón de g2 a g3. Vemos que se intercepta una petición por POST a /api/move, que es el endpoint encargado de procesar las jugadas.

<img width="1525" height="361" alt="fools10" src="https://github.com/user-attachments/assets/383c4dd3-43c6-4f8e-8387-27615d24e151" />

Enviamos dicha petición al Repeater con CTRL + R para poder modificarla y reenviarla las veces que queramos. Al enviarla, vemos que la jugada viaja en un JSON muy simple, con la casilla de origen (from) y la de destino (to), y que el servidor nos responde con el movimiento realizado, el estado de la partida ("ongoing") y la respuesta del bot, que movió su rey de g8 a h8.

<img width="1860" height="891" alt="fools11" src="https://github.com/user-attachments/assets/59295b36-817b-4fbe-af55-b3e704ee1030" />

Hay un detalle importante, nuestra petición no lleva ninguna cookie y el servidor nos asigna un sid nuevo en cada respuesta, por lo que cada envío comienza una partida desde la posición inicial. Esto nos favorece, ya que no tenemos que reiniciar el tablero para probar la jugada ganadora.

En este punto, modificaremos el JSON para enviar directamente la jugada que la web nos bloqueaba, mover la torre de a1 a a8:

```json
{"from":"a1","to":"a8"}
```

Reenviamos la petición y listo, el servidor acepta el movimiento sin ningún problema, nos responde con el estado "checkmate", como ganador "white" ¡y nos entrega la flag! Con esto confirmamos que la restricción solo existía en el navegador.

<img width="1860" height="891" alt="fools12" src="https://github.com/user-attachments/assets/42e37f4d-d8e3-4351-961d-8160fdca06a2" />

Copiamos la flag, la pegamos en la web de TryHackMe y listo, máquina hackeada . .

<img width="1860" height="891" alt="fools13" src="https://github.com/user-attachments/assets/7e5baaf0-0a46-400d-94a0-c385c61ca608" />

## 🛡️ MITIGACIÓN

Esta sala no cuenta con una fase de escalada de privilegios, ya que el objetivo se cumple abusando de la lógica de la aplicación web. La raíz del problema es que la restricción de la jugada se aplicaba únicamente en el navegador, mientras que el endpoint /api/move la aceptaba sin comprobarla. Todo lo que se ejecuta en el cliente está bajo el control del usuario, por lo que basta con un proxy como Burp Suite para saltárselo.

Para remediarlo recomendamos: aplicar en el servidor todas las reglas de negocio y restricciones, dejando las validaciones del navegador solo como una ayuda visual para el usuario; validar en el backend cada dato que llega a la API, sin asumir que la petición proviene de la interfaz web; y registrar las peticiones que la interfaz nunca debería generar, ya que son un buen indicador de que alguien está manipulando el tráfico.
