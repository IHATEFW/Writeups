La máquina W1seGuy de la plataforma TryHackMe.com es una máquina de dificultad "Fácil", que nos enseña los fundamentos del cifrado XOR y por qué es inseguro utilizar una clave corta que se repite, el servicio del puerto 1337 nos entrega la primera flag cifrada con XOR y nos pide la clave, como sabemos que toda flag de TryHackMe comienza con THM{ y termina con }, realizamos un ataque de texto plano conocido (known-plaintext attack) con CyberChef para recuperar la clave completa, descifrar la primera flag y, entregándole dicha clave al servicio, obtener la segunda flag . .

# W1SEGUY

## 🚀 DESPLIEGUE DE MÁQUINA

Para desplegar una máquina en TryHackMe, tendrás que descargar el archivo de la vpn, que tendrá como extensión .ovpn y te conectas desde tu terminal ejecutando sudo openvpn archivo.ovpn. Una vez establecida la conexión (mensaje Initialization Sequence Completed), ingresas a la habitación que deseas resolver y presionas Start Machine. TryHackMe desplegará una máquina virtual víctima y, cuando termine de iniciarse, te entregará la dirección ip de la máquina víctima.

<img width="1885" height="887" alt="wise1" src="https://github.com/user-attachments/assets/6afcc8ff-c230-4ab6-b9d8-4175a57aa3cf" />

<img width="1885" height="887" alt="wise2" src="https://github.com/user-attachments/assets/5a314b09-de3d-488e-ac4d-450b8c4542f8" />

## 🔎 ENUMERACIÓN

Comenzaremos con la fase de enumeración/reconocimiento, en primera instancia, lanzaremos una traza ICMP con el comando ping a la dirección ip que nos entregaron, esto para ver si la máquina víctima está encendida, vemos que efectivamente lo está, a su vez le lanzamos un ping -R (record route) que nos muestra la ruta que siguen los paquetes, confirmando que estamos pasando por nodos intermediarios tanto en la ida como en la vuelta, por eso el TTL es 62 y no 64, lo que indica que nos enfrentamos a una máquina linux.

<img width="1885" height="812" alt="wise3" src="https://github.com/user-attachments/assets/f00e0509-97db-478f-b1bc-ce0ad0339c7f" />

Realizaremos un escaneo de puertos con la herramienta nmap, esto para poder identificar los puertos abiertos/expuestos que tenga la máquina víctima, una vez ejecutado, podemos darnos cuenta que existen los puertos abiertos 22 y 1337, el primero corresponde al servicio SSH, pero el segundo es un servicio que nmap no logra identificar y lo marca como "waste", esto ya nos llama la atención.

```bash
nmap -p- --open --min-rate 5000 -sS -vvv -n -Pn -oN puertos 10.65.191.249
```

<img width="1893" height="575" alt="wise4" src="https://github.com/user-attachments/assets/a4832250-bc1a-48d5-a7d6-92141009860a" />

Una vez ya tenemos los puertos identificados, seguiremos enumerando con la herramienta nmap, pero esta vez, indicándole que nos arroje un conjunto básico de scripts de reconocimiento, a su vez, que nos enumere la versión de dichos servicios, en el puerto 22 vemos OpenSSH 8.2p1 Ubuntu 4ubuntu0.13, nada fuera de lo común, pero lo interesante está en el puerto 1337, en el apartado fingerprint-strings vemos que el servicio nos responde con el mensaje "This XOR encoded text has flag 1: ..." y luego nos pregunta "What is the encryption key?". Como nmap le envía distintas sondas al servicio, vemos varias respuestas y en cada una el texto cifrado es diferente, esto nos indica que la clave se genera de forma aleatoria en cada conexión, además, en una de ellas nos responde "No way you got it! Here is your flag THM{Try_Again} :)", que obviamente es un troll, no caigamos en eso jaja.

```bash
nmap -p22,1337 -sCV -vvv -oN recon 10.65.191.249
```

<img width="1908" height="901" alt="wise5" src="https://github.com/user-attachments/assets/fb10c402-51cd-463e-ba1c-5211e44a5045" />

Ahora nos conectaremos al puerto 1337 con la herramienta netcat para interactuar directamente con el servicio, nos entrega la primera flag cifrada con XOR en formato hexadecimal y se queda esperando a que le ingresemos la clave de cifrado (ojo, la ip cambió a 10.65.174.106 porque tuvimos que reiniciar la máquina), es importante NO cerrar esta conexión, ya que si nos desconectamos se genera una nueva clave y tendríamos que empezar de nuevo.

```bash
nc -nv 10.65.174.106 1337
```

<img width="1327" height="267" alt="wise6" src="https://github.com/user-attachments/assets/8178ab56-750d-4177-b218-20b68b9b3722" />

## 💣 EXPLOTACIÓN

Antes de seguir, entendamos un poco cómo funciona XOR, si tenemos un texto plano (P) y una clave (K), el texto cifrado se obtiene como C = P ⊕ K, y para descifrar se aplica lo mismo, P = C ⊕ K, pero aquí viene lo interesante, XOR también funciona al revés, es decir, K = P ⊕ C, por lo tanto, si conocemos una parte del texto plano y tenemos su texto cifrado, podemos recuperar esa parte de la clave.

A esto se le llama ataque de texto plano conocido (known-plaintext attack), y en este caso lo tenemos muy fácil, ya que sabemos que todas las flags de TryHackMe tienen el formato THM{...}, y revisando el código fuente que nos entrega la sala, vemos que la clave es de solo 5 caracteres y se repite a lo largo de todo el texto, así que conocemos 4 de los 5 caracteres del inicio con THM{ y el último con }.

Nos vamos a CyberChef y armamos la receta From Hex + XOR, pegamos el texto cifrado en el Input y como clave le ponemos THM{} (5 caracteres, igual que la clave real), en el Output los primeros 4 caracteres son KJYZ, que corresponden a los primeros 4 caracteres de la clave, y el último carácter es h, esto pasa porque el texto cifrado tiene 40 bytes, que es múltiplo de 5, así que el último byte (la llave de cierre }) queda cifrado justo con el quinto carácter de la clave, por lo tanto, ya tenemos la clave completa: KJYZh.

Cambiamos la clave en la receta por KJYZh y ¡tenemos la primera flag en texto claro!

<img width="1882" height="875" alt="wise8" src="https://github.com/user-attachments/assets/7857e589-8474-49a4-b322-4c7d11e4ab07" />

Si prefieren hacerlo desde la terminal sin CyberChef, también se puede con un pequeño script en python, solo tienen que reemplazar el texto cifrado por el que les entregue su conexión:

```python
cifrado = bytes.fromhex("1f021421187a2b35341c0e322d1b1c3f7e3a310b0a242b6909270620323d393e206a1d3932162815")
conocido = b"THM{"

clave = bytes(cifrado[i] ^ conocido[i] for i in range(4))
clave += bytes([cifrado[-1] ^ ord("}")])

print("Clave:", clave.decode())
print("Flag 1:", bytes(b ^ clave[i % 5] for i, b in enumerate(cifrado)).decode())
```

La copiamos y la pegamos en la web de TryHackMe.

<img width="1882" height="875" alt="wise9" src="https://github.com/user-attachments/assets/4c0e3393-77f2-4f86-97ab-473c6d13f091" />

Volvemos a la conexión de netcat que habíamos dejado abierta, le ingresamos la clave KJYZh y ¡el servicio nos entrega la segunda flag!

<img width="1324" height="292" alt="wise10" src="https://github.com/user-attachments/assets/142f7d5a-37e7-49ec-b06d-446f07c3a5c0" />

La copiamos y la pegamos en la web de TryHackMe.

<img width="1791" height="831" alt="wise11" src="https://github.com/user-attachments/assets/eb994c3c-67aa-4c9d-860e-94d6edc37ba4" />

Y listo, máquina hackeada . .

<img width="1836" height="865" alt="wise12" src="https://github.com/user-attachments/assets/c78428b9-5ef8-4ff0-bc1f-5c02cd040444" />

<img width="1882" height="875" alt="wise7" src="https://github.com/user-attachments/assets/9b6efae0-d9ee-4f12-8ea8-458f05df03f7" />

## 🛡️ MITIGACIÓN

XOR con una clave corta que se repite no es cifrado seguro, basta con conocer unos pocos caracteres del texto plano (como el formato THM{...}) para recuperar la clave completa. Para proteger información de verdad se deben utilizar algoritmos estándar y probados como AES-GCM o ChaCha20-Poly1305, con claves generadas de forma segura, y nunca implementar un cifrado propio. Además, no es buena idea exponer un servicio que entregue información sensible sin ningún tipo de autenticación.
