# Práctica U00 – Repaso de Linux

> Enunciados organizados según el PDF de la práctica. Las respuestas teóricas se incluyen donde corresponde. Las capturas se referencian por su nombre original en `imagenes/`; hay que colocar allí los PNG del ZIP para que GitHub las muestre.

## 1. Instalación de Debian

### 1.1
Procede a la instalación gráfica de Debian. Nombre de la máquina: `Debian-Hanoi`.

### 1.2
Crea los usuarios: `usuario` (contraseña `usuario`) y `root` (contraseña `peque`).

### 1.3
Debe existir al menos tres particiones: `/`, `/home` y `Swap` o intercambio.

![Captura 1.3](imagenes/1.3.png)

### 1.4
Instala el servidor SSH. ¿Para qué se utiliza?

**Respuesta:** SSH (Secure Shell) permite administrar un equipo de forma remota mediante una conexión cifrada. Sirve para abrir terminales remotas, ejecutar comandos y transferir archivos de forma segura.

![Captura 1.4](imagenes/1.4.png)

### 1.6
¿Cuántos usuarios se crean en la instalación? ¿Cuáles?

**Respuesta:** Según la configuración solicitada, se crean dos cuentas: `root` (administrador) y `usuario` (cuenta normal).

### 1.7
Cambia el nombre del host por tu nombre. Puedes editar `/etc/hostname` o ejecutar `hostnamectl set-hostname TuNombre`.

![Captura 1.7](imagenes/1.7.png)

## 2. Acceso remoto

### 2.1
Desde el equipo anfitrión (Windows o Ubuntu), accede a la máquina virtual.

### 2.2
Crea un nuevo usuario llamado `heidi`.

![Captura 2.2](imagenes/2.2.png)

### 2.3
Averigua los usuarios conectados actualmente con `who`.

![Captura 2.3](imagenes/2.3.png)

### 2.4
Sal de la sesión actual y entra como `heidi`.

![Captura 2.4](imagenes/2.4.png)

### 2.5
¿En qué terminal te encuentras? Utiliza `tty`.

![Captura 2.5](imagenes/2.5.png)

## 3. Características del servidor remoto

Obtén la fecha actual (día-mes-año), versión de Debian, núcleo, RAM libre, tipo y núcleos de CPU, disco y capacidad, espacio libre de `/` y `/home`, y tamaño ocupado por los directorios personales de `usuario` y `heidi`.

![Capturas 3.1–3.6](imagenes/3.1.png)
![Fecha y versión](imagenes/3.2.png)
![Núcleo](imagenes/3.3.png)
![Memoria](imagenes/3.4.png)
![CPU](imagenes/3.5.png)
![Disco](imagenes/3.6.png)
![Uso de usuarios](imagenes/3.9.png)
![Espacio libre de / y /home](imagenes/3.7-3.8.png)

## 4. Red

Averigua la IP, si es estática o dinámica, puerta de enlace y DNS. Después realiza un ping a la puerta de enlace, a `8.8.8.8` y a `google.es`.

![IP](imagenes/4.1.png)
![Tipo de IP](imagenes/4.2.png)
![Puerta de enlace](imagenes/4.3.png)
![DNS](imagenes/4.4.png)
![Ping a la puerta de enlace](imagenes/4.5.png)
![Ping a 8.8.8.8](imagenes/4.6.png)
![Ping a google.es](imagenes/4.7.png)

## 5. Directorios, ficheros y permisos

### 5.0
Desde el directorio personal de `heidi`, muestra todos los archivos, incluidos los ocultos. Explica `.bash_logout`, `.bashrc` y `.profile`.

**Respuesta:**
- `.bashrc`: configuración de las shells Bash interactivas que no son de inicio de sesión; suele definir alias, funciones, historial y prompt.
- `.profile`: configura el entorno del usuario al iniciar sesión, por ejemplo variables de entorno.
- `.bash_logout`: contiene órdenes ejecutadas al cerrar una shell Bash de inicio de sesión.

**Arranque de sesión:** en una sesión de login se procesa primero la configuración global (por ejemplo `/etc/profile`) y después la configuración personal (por ejemplo `~/.profile`). Bash puede cargar también `~/.bashrc` para las shells interactivas. Al cerrar una shell de login se ejecuta `~/.bash_logout`.

### 5.1
Copia `.bashrc` y llama a la copia `.bashrc.ORIGINAL`.

![Captura 5.1](imagenes/5.1.png)

### 5.2
Modifica `.bashrc` para que salude y muestre la fecha día-mes-año. Ejemplo:
```bash
echo "Hola, $USER. ¿Cómo estás?"
echo "Bienvenido al servidor $(hostname)"
echo "Hoy es $(date +%d/%m/%Y)"
```
![Captura 5.2](imagenes/5.2.png)
![Captura 5.2.1](imagenes/5.2.1.png)
![Captura 5.2.6](imagenes/5.2.6.png)

### 5.3
Recarga la configuración con `source ~/.bashrc` o cierra y vuelve a iniciar sesión.

### 5.4
Añade los alias `Fecha` (muestra la fecha día-mes-año) y `Limpiar` (limpia la pantalla y el historial) y comprueba su funcionamiento.

![Captura 5.4](imagenes/5.4.png)

### 5.5
Cierra sesión, vuelve a entrar y muestra los archivos ocultos. ¿Ha aparecido alguno más?

![Captura 5.5](imagenes/5.5.png)

### 5.6
Visualiza el historial con `history`.

### 5.7
Visualiza el contenido de `.bash_history`.

![Captura 5.7](imagenes/5.7.png)

### 5.8
Ejecuta `history -c`, sal del terminal, vuelve a entrar y consulta el historial.

**Respuesta:** `history -c` borra el historial de la sesión actual en memoria. El resultado después de volver a entrar depende de cuándo y cómo Bash escriba el historial en el fichero.

![Captura 5.8](imagenes/5.8.png)

### 5.9
Ejecuta `history -w`, sal del terminal, vuelve a entrar y consulta el historial.

**Respuesta:** `history -w` escribe el historial actual de la shell en el fichero indicado por `$HISTFILE` (normalmente `~/.bash_history`).

![Captura 5.9](imagenes/5.9.png)

### 5.10
Escribe tu prompt y coméntalo.

**Respuesta:** en la captura aparece `heidi@Tauro:~$`: `heidi` es el usuario, `Tauro` el hostname, `~` representa el directorio personal y `$` identifica una shell de usuario normal (root suele mostrar `#`).

![Captura 5.10](imagenes/5.10.png)

### 5.11
Utilizando `grep -rn`, indica en qué fichero y línea aparece definida la variable `PS1`.

![Captura 5.11](imagenes/5.11.png)

### 5.12
Añade al final de `.bashrc` el prompt `PS1='[\u@\h \W]\$ '` y recarga el fichero con `source ~/.bashrc`.

![Captura 5.12](imagenes/5.12.png)

### 5.13–5.20. Copias de seguridad como root
Inicia sesión como root. Crea `/root/basesDatos/` con `bd1.sql`, `bd2.sql` y `bd3.sql`, y `/root/CopiasSeguridad/`. Introduce texto en los SQL. Crea `crearCopias.sh` para generar un archivo `.tar.gz` con fecha en el nombre, visualiza la copia y sus permisos, dale permiso de ejecución, ejecútalo sin anteponer `sh`, borra los SQL y restaura los archivos desde la copia tras comprobar su contenido.

**Ejemplo de script:**
```bash
#!/bin/bash
tar -czvf "/root/CopiasSeguridad/copia-$(date +%d-%m-%Y).tar.gz" /root/basesDatos/
```
**Respuestas:** el permiso de ejecución se añade, por ejemplo, con `chmod u+x crearCopias.sh`. Después se ejecuta con `./crearCopias.sh`. Para inspeccionar el contenido del archivo: `tar -tzvf copia.tar.gz`. Para restaurar en la ruta original indicada en el archivo: `tar -xzvf copia.tar.gz -C /`.

## 6. Filtros: registros del sistema

Muestra las cinco primeras y últimas líneas de `registros.log`; cuenta los registros INFO, WARNING y ERROR; filtra los errores SSH; extrae el texto del error sin fecha/hora/tipo, ordénalo y elimina duplicados; genera `informe_errores.txt` con la fecha, total de errores y mensajes sin duplicados.

![6.1](imagenes/6.1.png)
![6.2](imagenes/6.2.png)
![6.3](imagenes/6.3.png)
![6.4](imagenes/6.4.png)
![6.5](imagenes/6.5.png)

## 7. Filtros: datos de trabajadores

Combina nombres y correos con `:` en `empleados.txt`; combina trabajadores y salarios por identificador en `trabajadores_salarios.txt`; muestra nombre y salario sin ID; ordena por salario descendente; y filtra salarios superiores a 1750 €.

![7.1](imagenes/7.1.png)
![7.2](imagenes/7.2.png)
![7.3](imagenes/7.3.png)
![7.4](imagenes/7.4.png)
![7.5](imagenes/7.5.png)

## 8. Instalación y puesta en marcha de un servidor web

Localiza los repositorios APT; actualiza la información de paquetes y revisa actualizaciones; consulta la ficha del paquete Apache; instala Apache, comprueba el servicio y abre la página por defecto desde el anfitrión; localiza y personaliza el HTML; detén el servicio, comprueba el acceso y vuelve a iniciarlo.

![8.1](imagenes/8.1.png)
![8.2](imagenes/8.2.png)
![8.2.1](imagenes/8.2.1.png)
![8.2.2](imagenes/8.2.2.png)
![8.4](imagenes/8.4.png)
![8.4.1](imagenes/8.4.1.png)
![8.6](imagenes/8.6.png)
![8.7](imagenes/8.7.png)
![8.8](imagenes/8.8.png)

## 9. Despliegue de una página web

Accede a Free Website Templates, descarga una plantilla con `wget`, identifica su formato y descomprímela, examina su estructura (HTML, imágenes y CSS), despliega el sitio en Apache conservando la estructura, comprueba su visualización desde el anfitrión y personaliza un texto de `index.html`.

![9.1](imagenes/9.1.png)
![9.2](imagenes/9.2.png)

## 10. Instalación de software desde repositorios externos (Brave)

Consulta las instrucciones oficiales de Brave para Linux; sigue los pasos para Debian y explica los comandos; localiza la clave GPG y el fichero del repositorio; comprueba versión y procedencia del paquete; elimina el repositorio y verifica que Brave sigue instalado; desinstala Brave y su configuración, elimina la clave, revisa y elimina dependencias innecesarias y limpia la caché.

![10.1](imagenes/10.1.png)
![10.2](imagenes/10.2.png)
![10.3](imagenes/10.3.png)
![10.4](imagenes/10.4.png)
![10.4.2](imagenes/10.4.2.png)
![10.5](imagenes/10.5.png)
![10.6](imagenes/10.6.png)
![10.6.2](imagenes/10.6.2.png)
![10.7](imagenes/10.7.png)

---

**Nota sobre las evidencias:** las imágenes se nombran según el número de ejercicio del ZIP. Para que aparezcan en GitHub, los PNG deben estar en la carpeta `imagenes/` junto a este README.
