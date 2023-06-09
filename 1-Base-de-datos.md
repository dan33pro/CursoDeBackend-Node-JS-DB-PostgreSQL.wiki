## Instalación de Docker

Según el sistema operativo que utilices puede variar la instalación, así que a continuación te daré las indicaciones base para la instalación según tu sistema operativo:

### Instalación en Windows con WSL (Recomendada)

Debes descargar el instalador desde la página de [Docker for Windows.](https://docs.docker.com/desktop/install/windows-install/)

Cuando ya tienes instalado Docker Desktop dentro de tus programas debes abrirlo y debes asegurarte que la opción “Use the WSL 2 based engine” está habilitada:

![image](https://github.com/dan33pro/CursoDeBackend-Node-JS-DB-PostgreSQL/assets/52634579/d8e6d151-0132-43bf-aa61-96b40ecac15d)

Luego en la sección “Resources > WSL Integration”, asegurarate que la opción “Enable integration with my default WSL distro”, este habilitada:

![image](https://github.com/dan33pro/CursoDeBackend-Node-JS-DB-PostgreSQL/assets/52634579/e3baed11-aa08-4dcf-9692-4043336dae07)

Puedes ver más detalles de Docker con WLS 👉 [Docker Desktop WSL 2 backend](https://docs.docker.com/desktop/windows/wsl/)

#### Configuración de WSL

Si ya tenías WSL instalado y tienes problemas con la versión del distro de alguna de tus distribuciones de linux, puedes seguir estos pasos

1. Asegúrate de tener actualizada tu distribución de WSL, desde `PowerShell`

```bash
wsl --update
```

2. Reinicia tu WSL

```bash
wsl --shutdown
```

3. Cambia la versión de WSL para las futuras distribuciones de linux

```bash
wsl --set-default-version 2
```

4. Para las que tenias instaladas previamente, puedes listarlas y ver la versión de WSL de cada una con

```bash
wsl -l -v
```

5. Si deseas cambiar la versión de alguna de tus distribuciones previas puedes usar

```bash
wsl --set-version nombreDeLaDistribución numeroDeWSLqueQuieres
```

ejemplo

```bash
wsl --set-version Ubuntu-22.04 2
```

### Instalación en Windows

Cuando ya tienes instalado Docker Desktop dentro de tus programas, una de las cosas que debes tener en cuenta en la instalación con Windows es que debes contar con Windows 10 de 64 Bits o superior y debes habilitar el [Hyper-V](https://docs.docker.com/desktop/install/windows-install/#system-requirements) de Windows.

Si quieres conocer los detalles, aquí te dejo el detalle como [habilitar Hyper-V desde la Interfaz de Windows](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v)

![image](https://github.com/dan33pro/CursoDeBackend-Node-JS-DB-PostgreSQL/assets/52634579/498f1459-01b2-4a2e-92c3-5a663f48bc10)

### Instalación en macOS

En Mac tienes dos opciones. Todo dependerá si tienes los nuevos chips M1 o Intel, ya que hay un instalable apropiado para ambas arquitecturas de chip. Puedes escoger el instalable desde [Install Docker Desktop on Mac](https://docs.docker.com/desktop/install/mac-install/).

Adicionalmente, si cuentas con los nuevos chips M1, debes ejecutar la siguiente instrucción en tu terminal softwareupdate --install-rosetta

Una vez descargues el instalador adecuado, solo debes seguir los pasos y pasar Docker Desktop a tus aplicaciones.

![image](https://github.com/dan33pro/CursoDeBackend-Node-JS-DB-PostgreSQL/assets/52634579/1481d50d-d811-486b-9b86-3b5093c9ff2d)

### Instalación en Ubuntu

Estos son los pasos para instalarlo dentro de Ubuntu, sin embargo, también puedes ver directamente [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

```bash
sudo apt-get update
```

```bash
sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```

```bash
sudo mkdir -p /etc/apt/keyrings
```

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

```bash
sudo apt-get update
```

```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

```bash
sudo docker run hello-world
```

Para otras distribuciones de Linux:

- [Install Docker Engine on CentOS](https://docs.docker.com/engine/install/centos/)
- [Install Docker Engine on Debian](https://docs.docker.com/engine/install/debian/)
- [Install Docker Engine on Fedora](https://docs.docker.com/engine/install/fedora/)

## Configuración de PostgreSQL en Docker

1. En la raíz de nuestro proyecto vamos a crear un `docker-compose.yml` con la configuración inicial de nuestro contenedor:

```yml
version: '3.3'

services:
  postgres:
    image: postgres:13
    environment:
      - POSTGRES_DB=ReactShop
      - POSTGRES_USER=daniel
      - POSTGRES_PASSWORD=admin123
    ports:
      - 5432:5432
``` 

Esta configuración define la versión del `yml` con el que se va a configurar, los servicios que queremos en nuestro contenedor(por buenas practicas ponemos el nombre del motor de BD, pero podría ser otro), la imagen del servicio, las variables de entorno, nombre DB, usuario y contraseña, así como el puerto.

> La contraseña pierde relevancia porque es local.

2. Ahora para lanzar  Postgres desde un contenedor, en nuestra terminal corremos:

```bash
docker-compose up -d postgres
```

> up de levantar y -d para enviar a segundo plano y por ultimo el nombre del servicio.

3. Para revisar si ya esta corriendo podemos usar el comando:

```bash
docker-compose ps
```

4. Para bajar todos los dockers o uno usamos: `docker-compose down` ó `docker-compose down nombreDelDocker`
5. Ahora necesitamos agregarle un volumen a nuestro contenedor, por defecto los contenedores no tiene estado, así que tan ponto bajas el contenedor la información se pierde, así que para persistir la información necesitamos este paso:

En nuestro `.yml` vamos a agregar `volumes` 

```yml
version: '3.3'

services:
  postgres:
    image: postgres:13
    environment:
      - POSTGRES_DB=ReactShop
      - POSTGRES_USER=daniel
      - POSTGRES_PASSWORD=admin123
    ports:
      - 5432:5432
    volumes:
      - ./postgres_data:/var/lib/postgresql/data
```

> Por defecto en `Postgres` la información se guarda en `/var/lib/postgresql/data`, pero esto puede variar dependiendo el gestor de bases de datos que usemos.

Con esto la información va a persistir en un directorio `postgres_data`, lo creamos y añadimos su nombre en nuestro `.gitignore`, puedes revisar la configuración de tus contenedores en [este sitio](https://hub.docker.com/).

6. Por ultimo volvemos a levantar nuestro servcio:

```bash
docker-compose up -d postgres
```
  
7. Adicional podrías trabajar con variables de entorno, para esto nuestro `.yml` quedaría así:

```yml
version: '3.3'

services:
  postgres:
    image: postgres:13
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - 5432:5432
    volumes:
      - ./postgres_data:/var/lib/postgres/data
```

> No olvides añadir tus variables en un archivo `.env`

## Explorando Postgres: interfaces gráficas vs. terminal

En primera instancia vamos a revisarlo vía terminal:

1. Para conectarnos a el contenedor vía terminal, corremos: 
```bash
docker-compose exec postgres bash
```

2. Ahora podemos conectarnos con nuestra base de datos corriendo

```bash
psql -h localhost -d db_name -U db_user
```

Y verificamos con ele comando `\d+` que nos muestra la estructura de la DB, en este caso `Did not find any relations.`

> Desde aquí puedes gestionar tu DB, para salir de la BD corremos `\q` y para salir del contenedor `exit`.

Ahora vamos a revisarlo vía interfaz gráfica:

1. Vamos a usar `pgadmin` para nuestro caso vamos a definir un nuevo servicio en nuestro `.yml`:

```yml
version: '3.3'

services:
  postgres:
    image: postgres:13
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - 5432:5432
    volumes:
      - ./postgres_data:/var/lib/postgres/data
  
  pgadmin:
    image: dpage/pgadmin4
    environment:
      - PGADMIN_DEFAULT_EMAIL=admin@mail.com
      - PGADMIN_DEFAULT_PASSWORD=root
    ports:
      - 5050:80
```

Con variables de entorno:

```yml
version: '3.3'

services:
  postgres:
    image: postgres:13
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - 5432:5432
    volumes:
      - ./postgres_data:/var/lib/postgres/data
  
  pgadmin:
    image: dpage/pgadmin4
    environment:
      PGADMIN_DEFAULT_EMAIL: ${PGADMIN_DEFAULT_EMAIL}
      PGADMIN_DEFAULT_PASSWORD: ${PGADMIN_DEFAULT_PASSWORD}
    ports:
      - 5050:80
```

> No olvides agragar las variables en el `.env`

2. Y corremos nuestro servicio desde la terminal:

```bash
docker-compose up -d pgadmin
```

3. Ahora vamos a nuestra interfaz web en nuestro navegador `http://localhost:5050/` y iniciamos sesión con nuestras credenciales.
4. Agregamos un server a nuestro group server, con el nombre en su general y en conection con (ip del servidor, puerto, nombre de la DB, usuario y password), así como otra configuración que deseemos:

> Para saber la ip de nuestro docker vamos a correr `docker ps`, seleccionamos el id de nuestro `CONTAINER ID`, luego corremos `docker inspect nuestroID` y  veremos nuestro `IPAddress`, esta es la que registraremos en nuestra interfaz de pgadmin, junto con las credenciales de nuestro servicio de postgres.

5. Una buena practica es que en nuestro server de pgadmin, en lugar de poner la ip del contenedor poner el nombre del servicio que agregamos en nuestro `.yml`, ya que la ip varia cada vez que el contenedor se destruye.  

### Estructura de la DB

1. Seleccionamos nuestra base de datos en la interfaz de pgadmin y con la herramienta `Query tool` vamos a crear nuestra primera tabla:

```sql
CREATE TABLE tasks (
	id serial PRIMARY KEY,
	title VARCHAR ( 250 ) NOT NULL,
	completed boolean DEFAULT false
);
```

Al correr nuesra declaración sql con el botón de play, veremos que en nuestra DB ya se habrá creado esta tabla.

