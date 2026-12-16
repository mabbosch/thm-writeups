# Silver Platter

## Información de la máquina

- **Plataforma:** TryHackMe
- **Sistema:** Linux (Ubuntu)
- **Dificultad:** Fácil (pendiente de confirmación oficial)

## Técnicas utilizadas

- Enumeración de servicios y directorios web
- Análisis de autenticación en Silverpeas
- Análisis de registros del sistema
- Escalada de privilegios mediante permisos sudo


## Enumeración

### Reconocimiento con Nmap

Empezamos este Writeup de la maquina de Tryhackme como siempre con un escaneo exhaustivo de nmap. Escaneo de puertos, versiones y algunos scripts de vulnerabilidades.

```bash
PORT     STATE SERVICE    VERSION
22/tcp   open  ssh        OpenSSH 8.9p1 Ubuntu 3ubuntu0.4 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 1b:1c:87:8a:fe:34:16:c9:f7:82:37:2b:10:8f:8b:f1 (ECDSA)
|_  256 26:6d:17:ed:83:9e:4f:2d:f6:cd:53:17:c8:80:3d:09 (ED25519)
80/tcp   open  http       nginx 1.18.0 (Ubuntu)
|_http-title: Hack Smarter Security
|_http-server-header: nginx/1.18.0 (Ubuntu)
| http-methods: 
|_  Supported Methods: GET HEAD
8080/tcp open  http-proxy
|_http-title: Error
| fingerprint-strings: 
|   FourOhFourRequest: 
|     HTTP/1.1 404 Not Found
|     Connection: close
|     Content-Length: 74
|     Content-Type: text/html
|     Date: Thu, 30 Jan 2025 11:09:18 GMT
|     <html><head><title>Error</title></head><body>404 - Not Found</body></html>
|   GenericLines, Help, Kerberos, LDAPSearchReq, LPDString, RTSPRequest, SMBProgNeg, SSLSessionReq, Socks5, TLSSessionReq, TerminalServerCookie: 
|     HTTP/1.1 400 Bad Request
|     Content-Length: 0
|     Connection: close
|   GetRequest, HTTPOptions: 
|     HTTP/1.1 404 Not Found
|     Connection: close
|     Content-Length: 74
|     Content-Type: text/html
|     Date: Thu, 30 Jan 2025 11:09:17 GMT
|_    <html><head><title>Error</title></head><body>404 - Not Found</body></html>
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port8080-TCP:V=7.95%I=7%D=1/30%Time=679B5DDD%P=x86_64-pc-linux-gnu%r(Ge
SF:tRequest,C9,"HTTP/1\.1\x20404\x20Not\x20Found\r\nConnection:\x20close\r
SF:\nContent-Length:\x2074\r\nContent-Type:\x20text/html\r\nDate:\x20Thu,\
SF:x2030\x20Jan\x202025\x2011:09:17\x20GMT\r\n\r\n<html><head><title>Error
SF:</title></head><body>404\x20-\x20Not\x20Found</body></html>")%r(HTTPOpt
SF:ions,C9,"HTTP/1\.1\x20404\x20Not\x20Found\r\nConnection:\x20close\r\nCo
SF:ntent-Length:\x2074\r\nContent-Type:\x20text/html\r\nDate:\x20Thu,\x203
SF:0\x20Jan\x202025\x2011:09:17\x20GMT\r\n\r\n<html><head><title>Error</ti
SF:tle></head><body>404\x20-\x20Not\x20Found</body></html>")%r(RTSPRequest
SF:,42,"HTTP/1\.1\x20400\x20Bad\x20Request\r\nContent-Length:\x200\r\nConn
SF:ection:\x20close\r\n\r\n")%r(FourOhFourRequest,C9,"HTTP/1\.1\x20404\x20
SF:Not\x20Found\r\nConnection:\x20close\r\nContent-Length:\x2074\r\nConten
SF:t-Type:\x20text/html\r\nDate:\x20Thu,\x2030\x20Jan\x202025\x2011:09:18\
SF:x20GMT\r\n\r\n<html><head><title>Error</title></head><body>404\x20-\x20
SF:Not\x20Found</body></html>")%r(Socks5,42,"HTTP/1\.1\x20400\x20Bad\x20Re
SF:quest\r\nContent-Length:\x200\r\nConnection:\x20close\r\n\r\n")%r(Gener
SF:icLines,42,"HTTP/1\.1\x20400\x20Bad\x20Request\r\nContent-Length:\x200\
SF:r\nConnection:\x20close\r\n\r\n")%r(Help,42,"HTTP/1\.1\x20400\x20Bad\x2
SF:0Request\r\nContent-Length:\x200\r\nConnection:\x20close\r\n\r\n")%r(SS
SF:LSessionReq,42,"HTTP/1\.1\x20400\x20Bad\x20Request\r\nContent-Length:\x
SF:200\r\nConnection:\x20close\r\n\r\n")%r(TerminalServerCookie,42,"HTTP/1
SF:\.1\x20400\x20Bad\x20Request\r\nContent-Length:\x200\r\nConnection:\x20
SF:close\r\n\r\n")%r(TLSSessionReq,42,"HTTP/1\.1\x20400\x20Bad\x20Request\
SF:r\nContent-Length:\x200\r\nConnection:\x20close\r\n\r\n")%r(Kerberos,42
SF:,"HTTP/1\.1\x20400\x20Bad\x20Request\r\nContent-Length:\x200\r\nConnect
SF:ion:\x20close\r\n\r\n")%r(SMBProgNeg,42,"HTTP/1\.1\x20400\x20Bad\x20Req
SF:uest\r\nContent-Length:\x200\r\nConnection:\x20close\r\n\r\n")%r(LPDStr
SF:ing,42,"HTTP/1\.1\x20400\x20Bad\x20Request\r\nContent-Length:\x200\r\nC
SF:onnection:\x20close\r\n\r\n")%r(LDAPSearchReq,42,"HTTP/1\.1\x20400\x20B
SF:ad\x20Request\r\nContent-Length:\x200\r\nConnection:\x20close\r\n\r\n");
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

NSE: Script Post-scanning.
Initiating NSE at 06:10
Completed NSE at 06:10, 0.00s elapsed
Initiating NSE at 06:10
Completed NSE at 06:10, 0.00s elapsed
Initiating NSE at 06:10
Completed NSE at 06:10, 0.00s elapsed
Read data files from: /usr/share/nmap
Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 104.27 seconds
           Raw packets sent: 67277 (2.960MB) | Rcvd: 65739 (2.630MB)

```

Descubrimos tres puertos abiertos. El primero es el puerto 22 (SSH), donde encontramos un servicio de OpenSSH 8.9p1 corriendo en una máquina Ubuntu, el siguiente puerto, el 80 (HTTP), está asociado a Nginx 1.18.0 y ofrece una página con el título "Hack Smarter Security", el servidor solo acepta métodos HTTP básicos, como GET y HEAD, y para terminar, el puerto 8080, aparentemente usado como un proxy HTTP, devuelve errores frecuentes. nmap no puede identificar el servicio que corre por el.

### Reconocimiento web

Nos dirigimos a nuestro navegador para ver lo que corre en el puerto 80. Encontramos una web llamada Hack Smarter Security.

![web1.png](images/web1.png)

Haciendo un reconocimiento exhaustivo en el apartado de contactos nos da un potencial usuario y nos dice que se esta usando la plataforma Silverpeas que es una plataforma de colaboración  para la gestión de proyectos, documentos y comunicaciones dentro de los equipos de trabajo.

![webcontact.png](images/webcontact.png)

No hemos encontrado nada mas por aqui asi que vamos al puerto 8080 para ver que nos ofrece.

Error!.

![web8080.png](images/web8080.png)

Miramos los recursos de la pagina y tampoco parece que nos este dando mucha informacion. Intentamos un poco de fuzzing web para ver si nos da alguna pista.

### Gobuster

![gobuster1.png](images/gobuster1.png)

![gobuster2.png](images/gobuster2.png)

Encontramos algunos archivos ocultos y directorios pero todo nos devuelve errores, en el puerto 8080 existe un directorio llamado console pero también nos redirige a un error.

Aquí nos estancamos un poco, también probamos fuerza bruta contra el potencial usuario scr1ptkiddy pero tampoco nos funciona, decidimos investigar sobre la plataforma Silverpeas porque la web nos decía que se estaba usando pero no la vemos en ningún lugar y si se trata de una plataforma para comunicaciones entre equipos debería tener una forma de acceso.

### Investigación de Silverpeas

Descubrimos que comúnmente el directorio de acceso se encuentra en  directorio /silverpeas probamos, en el puerto 80 no nos funciona pero en el 8080 si.

![login.png](images/login.png)

También encontramos las credenciales por defecto que son SilverAdmin como usuario y lo mismo de contraseña, pero eso no funciona.

Seguimos buscando información sobre posibles vulnerabilidades de esta plataforma y nos encontramos un CVE de omisión de autentificación en github.

[https://gist.github.com/ChrisPritchard/4b6d5c70d9329ef116266a6c238dcb2d](https://gist.github.com/ChrisPritchard/4b6d5c70d9329ef116266a6c238dcb2d)

El  CVE-2024-36042 nos dice que permite la elusión de la autenticación al omitir el campo de contraseña en el formulario de inicio de sesión.

## Explotación

Seguimos las instrucciones y utilizamos Burp Suite para interceptar el inicio de sesión y borrar la contraseña.

### Burp Suite

![burp.png](images/burp.png)

Logramos acceder al panel de control de Silverpeas.

![controlpanelprincipal.png](images/controlpanelprincipal.png)

### Reconocimiento Silverpeas

Haciendo el reconocimiento de la plataforma, encontramos un menú de notificaciones donde encontramos un mensaje con un  usuario y contraseña de SSH.

![controlpanelssh.png](images/controlpanelssh.png)

Ya tenemos acceso a SSH.

## Escalada de privilegios

![sshtym.png](images/sshtym.png)

Allí mismo encontramos la flag de Usuario.

Ahora toca escalada de privilegios para convertirnos en root.

Probamos diferentes escaladas pero nada nos funciona de momento, aunque descubrimos que estamos en el grupo de adm, este grupo permite realizar tareas administrativas o de monitoreo del sistema, pero sin otorgarles privilegios completos de superusuario, los permite acceder y ver los registros de logs como syslog o auth.log

![id.png](images/id.png)

Si podemos ver los archivos log, en auth podremos ver intentos de login, cambios de contraseña, accesos remotos etc..

El archivo es interminable así que lo filtraremos por pass por si puede darnos algún cambio de password.

![logauth.png](images/logauth.png)

Después de mucha búsqueda, encontramos un password en texto plano de Tyler para postgresql.

Intentamos hacer un cambio de usuario a Tyler, funciona!

![sutyler.png](images/sutyler.png)

Ya somos Tyler pero queremos ser root asi que usamos `sudo -l`  para ver si tenemos algún privilegio y sorpresa! los tenemos todos!

![sudol.png](images/sudol.png)

Asi que un simple sudo su nos garantiza ser root, y conseguir la flag ¡máquina comprometida!

## Máquina comprometida

![root.png](images/root.png)