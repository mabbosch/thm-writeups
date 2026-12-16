# Hammer

## Información de la máquina

- **Plataforma:** TryHackMe
- **Sistema:** Linux
- **Dificultad:** pendiente de confirmar

## Técnicas utilizadas

- Enumeración de servicios y aplicaciones web
- Análisis de recuperación de contraseña y limitación de intentos
- Análisis de JWT y control de acceso
- Herramientas: Nmap, FFUF, Burp Suite y curl

## Escaneo de puertos (Nmap)

Hacemos un escaneo de puertos abiertos con nmap, incluimos reconocimiento de versiones y algunos scripts de vulnerabilidades.

`nmap -p- --open -sVC --min-rate 3000 -n -Pn -vv 10.10.254.120`

![nmap1.png](images/nmap1.png)

Nos encontramos el puerto SSH (22) abierto y un puerto 1337 HTTP, en el se aloja lo que parece ser un panel de login que por lo que vemos en mnap no tiene configurada httponly.

Nos dirigiremos al navegador para ver de que se trata.

## Reconocimiento web

![login.png](images/login.png)

Intentamos con credenciales habituales pero no conseguimos acceso y probamos en forgot your password pero no reconoce el email que ponemos. Intentamos mirar los recursos de la web para ver si encontramos alguna pista y encontramos algo interesante.

![codigopista.png](images/codigopista.png)

En el código encontramos una linea comentada que nos dice como son los directorios ocultos, deben llevar delante las letras hmr y un guion bajo. Y habiamos realizado fuzzing antes con Gobuster pero no nos habia llebado a nada.

Utilizamos en esta ocasion FFUF ya que para este tipo de cosas siempre da resultados mas satisfactorios.

`ffuf -w /usr/share/wordlists/dirbuster/directory-list-lowercase-2.3-medium.txt -u '[http://10.10.254.120:1337/hmr_FUZZ](http://10.10.254.120:1337/hmr_FUZZ)'`

![ffuf.png](images/ffuf.png)

Ffuf nos muestra 4 directorios pero uno especialmente interesante llamado logs, en este quizás podamos encontrar alguna credencial en texto claro.

Llegamos a otro directorio de lo que parecen ser errores de login.

![errorlogs.png](images/errorlogs.png)

Allí encontramos un usuario llamado tester  y su email user tester@hammer.thm.

![credenciales1.png](images/credenciales1.png)

Nos dirigimos al navegador y probamos de recuperar nuestra contraseña a reset your password, 

![reset.png](images/reset.png)

Enseguida nos encontramos con un temporizador que nos da un tiempo para poner un codigo de 4 digitos que se nos ha enviado a nuestro email.

![countdown.png](images/countdown.png)

## Explotación — Rate limit bypass

Tenemos un limite de segundos para meter el código de 4 dígitos sino nos devuelve al panel de login.

Para ver como se comporta a la hora de validar el código de verificación capturaremos la solicitud con Burpsuite.

Primeramente vemos que tenemos un limite que va disminuyendo cada vez que enviamos una solicitud.

![test1.png](images/test1.png)

Aunque cambiemos la IP de origen.

![test2.png](images/test2.png)

Primero deberiamos crear un diccionario con los posibles códigos de verificaión, nuestro archivo deberia empezar po 1000 y terminar por 9999 , , esto podriamos hacerlo con este script en Python.

```python
with open("diccionario.txt", "w") as f:
    for i in range(1000, 10000):  # De 1000 a 9999
        f.write(str(i) + "\n")
```

![creadicc.png](images/creadicc.png)

![diccionario.png](images/diccionario.png)

Intentamos fuerza bruta con Burpsuit pero no sale bien porque tenemos un limite de intentos como vimos anteriormente., aunque seria posible de bypassear con X-Forwarded-For, que se utiliza para indicar la dirección IP original del cliente cuando se pasa a través de un proxy o balanceador de carga. Hacemos la prueba añadiendo en la solicitud de Burpsuite y al canviar la IP los intentos suben y no bajan.

![pendiente1.png](images/pendiente1.png)

![pendiente2.png](images/pendiente2.png)

Así que los servidores lo interpretan como una nueva solicitud desde una IP diferente y restablecen el contador de intentos.

Para realizar el **rate limit bypass** con X-Forwarded-For lo realizaremos con ffuf y necesitaremos :

- El diccionario: diccionario.txt
- La página de recuperación: [http://10.10.113.175:1337/reset_password.php](http://10.10.99.113:1337/reset_password.php)
- Nuestra Cookie: PHPSESSID: kmgqhcv71apqimke0ba4v4lf13
- El Content-Type: application/x-www-form-urlencoded

Con todo esto ya podemos confeccionar nuestro comando para conseguir el código de verificación.

`ffuf -w diccionario.txt -u "[http://10.10.113.175:1337/reset_password.php](http://10.10.113.175:1337/reset_password.php)" -X "POST" -d "recovery_code=FUZZ&s=60" -H "Cookie: PHPSESSID=ck83n6tifagfkikss76e1gnnuv" -H "X-Forwarded-For: FUZZ" -H "Content-Type: application/x-www-form-urlencoded" -fr "Invalid" -s`

Lo ejecutamos y conseguimos el codigo de verificacion.

![ffufnew.png](images/ffufnew.png)

Lo introducimos y conseguimos introducir una contraseña nueva.

![newpass.png](images/newpass.png)

Nos logueamos de nuevo y conseguimos la primera flag.

![userflag.png](images/userflag.png)

## Escalada de privilegios mediante JWT

La pagina nos invita a introducir comandos pero en realidad solo funciona ls para listar los archivos, segundos mas tarde nos echa y nos devuelve al panel de login.

![comandos.png](images/comandos.png)

El archivo mas interesante que encontramos es un archivo .key que puede contener algún tipo de clave.

Probamos de ver su contenido con `curl`

![curl.png](images/curl.png)

Se trata de una cadena de números y letras, podria ser un hash pero no conseguimos identificarlo.

Seguimos investigando en los recursos de la pagina y encontramos un token JWT.

![token.png](images/token.png)

Analizamos su contenido en [jwt.io](http://jwt.io) .

![tokenio.png](images/tokenio.png)

Es un token de usuario con algoritmo HMAC con SHA256, nos dice que podría estar cargando una clave secreta de `/var/www` . Podriamos intentar falsificar el token para ver si nos ejecuta mas comandos como admin. Como tenemos problemas de tiempo usaremos Burpsuit y nos mandaremos una petición para intentar interactuar directamente con el servidor.

![newtoken1.png](images/newtoken1.png)

Primero Modificaremos el token cargando la ruta en `/var/www/html/188ade1.key` (kid), 

Cambiamos el role a admin.

![newtoken2.png](images/newtoken2.png)

Y agregamos 188ade1.key como secreto.

![newtoken3.png](images/newtoken3.png)

Con nuestro nuevo token creado, volvemos a Burpsuite y lo reemplazamos como token de Authorization: Bearer , probabamos si nos da alguna información extra y nos permite ejecutar algún comando mas como `id`

![idsi.png](images/idsi.png)

Conseguimos respuesta del servidor asi que buscamos la flag de root en la ruta que nos indica el ejercicio. **`/home/ubuntu/flag.txt`**

## Máquina comprometida

Se consiguió la segunda flag solicitada por el laboratorio.

![root.png](images/root.png)