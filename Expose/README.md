# Expose — TryHackMe

## Información de la máquina

| Campo | Detalle |
|---|---|
| Plataforma | TryHackMe |
| Sistema | Linux (Ubuntu) |
| Dificultad | 🟢 Easy |

## Técnicas utilizadas

- Enumeración de servicios y fuzzing web
- SQL Injection
- Path Traversal y LFI
- File Upload y RCE
- SSH y escalada SUID

## Enumeración

### Nmap

Empezamos el reconocimiento de la máquina Expose de TryHackme nivel Easy
con nmap con un escaneo de puertos y versiones.

```text
┌──(root㉿kali)-[/home/kali/THM/expose]
└─# nmap -p- --open -sVC --min-rate 3000 -n -Pn 10.10.60.108
Starting Nmap 7.94SVN ( https://nmap.org ) at 2024-11-26 07:45
EST
Nmap scan report for 10.10.60.108
Host is up (0.052s latency).
Not shown: 62996 closed tcp ports (reset), 2534 filtered tcp ports
(no-response)
Some closed ports may be reported as filtered due to
--defeat-rst-ratelimit
PORT STATE SERVICE VERSION
21/tcp open ftp vsftpd 2.0.8 or later
|_ftp-anon: Anonymous FTP login allowed (FTP code 230)
| ftp-syst:
| STAT:
| FTP server status:
| Connected to ::ffff:10.9.3.90
| Logged in as ftp
| TYPE: ASCII
| No session bandwidth limit
| Session timeout in seconds is 300
| Control connection is plain text
| Data connections will be plain text
| At session startup, client count was 1
| vsFTPd 3.0.3 - secure, fast, stable
|_ End of status
22/tcp open ssh OpenSSH 8.2p1 Ubuntu 4ubuntu0.7 (Ubuntu Linux;
protocol 2.0)
| ssh-hostkey:
| 3072 ca:49:10:4e:89:54:4e:91:b4:1d:e7:6e:1d:91:3b:17 (RSA)
| 256 d4:80:dd:52:03:2b:02:6f:ab:4a:36:6f:7b:5f:3b:16 (ECDSA)
|_ 256 ca:0a:36:cc:77:60:d5:ab:ca:f5:6a:78:0f:96:43:2d (ED25519)
53/tcp open domain ISC BIND 9.16.1 (Ubuntu Linux)
| dns-nsid:
|_ bind.version: 9.16.1-Ubuntu
1337/tcp open http Apache httpd 2.4.41 ((Ubuntu))
|_http-server-header: Apache/2.4.41 (Ubuntu)
|_http-title: EXPOSED
1883/tcp open mosquitto version 1.6.9
| mqtt-subscribe:
| Topics and their most recent payloads:
| $SYS/broker/load/messages/sent/5min: 0.20
| $SYS/broker/heap/maximum: 49688
| $SYS/broker/load/sockets/5min: 0.20
| $SYS/broker/load/bytes/sent/5min: 0.79
| $SYS/broker/load/messages/received/15min: 0.07
| $SYS/broker/load/connections/15min: 0.07
| $SYS/broker/load/connections/1min: 0.91
| $SYS/broker/load/bytes/received/1min: 16.45
| $SYS/broker/load/bytes/sent/1min: 3.65
| $SYS/broker/bytes/received: 18
| $SYS/broker/bytes/sent: 4
| $SYS/broker/load/connections/5min: 0.20
| $SYS/broker/load/messages/sent/15min: 0.07
| $SYS/broker/version: mosquitto version 1.6.9
| $SYS/broker/load/bytes/received/15min: 1.19
| $SYS/broker/uptime: 154 seconds
| $SYS/broker/store/messages/bytes: 179
| $SYS/broker/messages/sent: 1
| $SYS/broker/messages/received: 1
| $SYS/broker/load/sockets/1 min: 0.91
| $SYS/broker/load/bytes/received/5min: 3.53
| $SYS/broker/load/messages/received/1min: 0.91
| $SYS/broker/load/sockets/15min: 0.07
| $SYS/broker/load/bytes/sent/15min: 0.27
| $SYS/broker/load/messages/sent/1min: 0.91
|_ $SYS/broker/load/messages/received/5min: 0.20
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
Service detection performed. Please report any incorrect results at
https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 38.19 seconds
```

Nmap nos reporta un total de 5 puertos abiertos:

21: Puerto ftp con inicio de sesión anonymous activado.

22: Puerto SSH

53: Puerto DNS

1337: Puerto HTTP con un servidor Apache y una página titulada EXPOSED.

1883: Servicio mosquitto versión 1.6.9 que utiliza MQTT un protocolo
ligero de mensajería diseñado para dispositivos de baja potencia y redes
con ancho de banda limitado, muy usado en Internet de las Cosas (IoT).

### FTP

Intentamos contactarnos por ftp con usuario anonymous para ver si
podemos extraer algo de información del servidor pero no hay nada allí.

![Captura image21.png](images/image21.png)

### HTTP: análisis web

Como en ftp no hemos encontrado nada nos iremos al navegador para ver
que nos muestra, solo hay una página sencilla que nos muestra el nombre
de la máquina.

![Captura image5.png](images/image5.png)

Haremos un poco de fuzzing web para intentar encontrar directorios
ocultos con Gobuster.

### Gobuster

Gobuster nos muestra varios directorios ocultos.

![Captura image23.png](images/image23.png)

El directorio /admin parece ser un panel de login, al examinar el código
y hacer un par de pruebas nos damos cuenta de que no existen funciones,
el panel no hace nada.

![Captura image12.png](images/image12.png)

En el directorio /admin_101 nos encontramos el mismo panel de login pero
en este nos sale un email
[<u>hacker@root.thm</u>](mailto:hacker@root.thm), al analizar el código
nos damos cuenta que este panel si funciona.

Abrimos Burpsuite para ver cómo se comporta.

### Burp Suite

Capturamos una petición de login y al ver la respuesta en el Repeater
vemos que estamos tratando con una base de datos SQL (Además un los
directorios ocultos ya vimos que existía un panel de login phpmyadmin
que es el que gestiona las bases de datos de MySQL y MariaDB.)

![Captura image17.png](images/image17.png)

## Explotación

### SQLmap

Capturamos la petición de burpsuite y la guardamos en un archivo de
texto, la usaremos para comprobar si el panel es vulnerable a inyección
SQL con sqlmap.

```bash
sqlmap -r peticion.txt --dbs
```

sqlmap nos dice que el parámetro email es vulnerable a inyección SQL y
nos saca unas cuantas bases de datos.

![Captura image11.png](images/image11.png)

Escogemos la base de datos expose, ahora sacaremos las tablas.

```bash
sqlmap -r peticion.txt -D expose --tables
```

Nos muestra dos tablas user y config.

![Captura image25.png](images/image25.png)

Vamos a escoger la tabla user y ver qué columnas tiene.

```bash
sqlmap -r peticion.txt -D expose -T user --columns
```

Conseguimos sacar varias columnas.

![Captura image7.png](images/image7.png)

Lo volcaremos todo para ver la información.

```bash
sqlmap -r peticion.txt -D expose -T user -C email,password,created --dump
```

Ya tenemos credenciales.

![Captura image24.png](images/image24.png)

Las usaremos en el panel de login para acceder, una vez dentro nos
encontramos una página pero no nos aporta nada de información.

![Captura image6.png](images/image6.png)

Recordamos que existe otra tabla llamada config que quizás pueda darnos
algo.

Nos da unas URLs y un password.

![Captura image2.png](images/image2.png)

Nos vamos a la url de la que disponemos el password y entramos.

![Captura image15.png](images/image15.png)

La página en si no tiene nada solo nos muestra un mensaje que habla
sobre esconder elementos y el fuzzing, pero entonces revisamos el código
y encontramos una pista.

### Path Traversal

![Captura image13.png](images/image13.png)

La pista nos está dando la idea de realizar un path traversal, si
conseguimos acceder al archivo passwd encontraremos los usuarios, de
esta manera encontraremos la contraseña de la otra url que justamente se
llama upload (Quizás podamos subir algun archivo, y conseguir un LFI).

Conseguimos visualizar el archivo passwd ya tenemos el usuario que
empieza por Z , es zeamkish.

![Captura image3.png](images/image3.png)

### LFI y subida de archivos

Accedemos a la url con la contraseña y allí existe la posibilidad de
subir archivos.

![Captura image26.png](images/image26.png)

Hacemos algunas pruebas y solo nos permite subir archivos en formato
imagen, en el código de la página vemos la función de validación, así
que no podremos subir un archivo php.

![Captura image19.png](images/image19.png)

El plan será subir una php reverse shell (Se ha usado la de Pentest
Monkey) en formato de imagen y capturar la petición con Burpsuit para
cambiar el formato a php.

Una vez creado el archivo png con la reverse shell, lo subimos a la
página, capturando la petición con Burpsuite,la enviamos al repeater y
vemos que funciona.

![Captura image1.png](images/image1.png)

Ya podemos incluir nuestro archivo php.

![Captura image16.png](images/image16.png)

La misma web nos dice que miremos el código para encontrar donde se
alojan las imágenes, se alojan en /upload-cv00101011

![Captura image22.png](images/image22.png)

La reverse shell ya está cargada así que lo único que tenemos que hacer
es poner nc en escucha para recibirla. Ya la tenemos, somos www-data.

![Captura image18.png](images/image18.png)

En el archivo del usuario zeamkish encontramos unas credenciales para
ssh.

![Captura image9.png](images/image9.png)

Nos conectamos por ssh para ser zeamkish.

![Captura image10.png](images/image10.png)

## Escalada de privilegios

Una vez conectados ya como usuario a la máquina ya podemos leer la flag
de usuario.

![Captura image20.png](images/image20.png)

Ahora tocará escalar privilegios para convertirnos en root.

La escalada sudo no nos sirve así que intentamos la escalada por
binarios suid.

```bash
find / -perm -4000 2>/dev/null
```

Encontramos el bit SUID de find que podemos ejecutar como root así que
esto nos ayudará a escalar privilegios, nos dirigimos a la web gtfobins
que nos dirá cómo hacerlo.

![Captura image4.png](images/image4.png)

La web gtfobins nos muestra el comando que debemos ejecutar para
convertirnos en root.

![Captura image14.png](images/image14.png)

El comando abrirá una shell con permisos de root.

Ejecutamos el comando y nos convertimos en root y ya podemos leer la última flag. Máquina comprometida.

![Captura image8.png](images/image8.png)

## Máquina comprometida

Se obtuvo acceso como usuario y posteriormente como root en el entorno CTF autorizado.
