# Cómo se ejecuta la aplicación

Te dejamos una guía sobre cómo descargar y ejecutar la aplicación desde un equipo local:

## 0: Descargar el repositorio
Antes de empezar, es necesario que el código del repositorio este descargado en la computadora a usar, para esto existen dos formas:

1. Clonar el repositorio usando git
Para poder hacerlo de esta forma es necesario tener [git](https://git-scm.com/) instalado en el dispositivo. Para clonar el repositorio es necesario abrir una terminal en el directorio donde va a estar la aplicacion y luego ejecutar el siguiente comando (via http):

```console
git clone https://github.com/rioivds/No-dat.git
```

Tras esto se tendrá una carpeta con todo el proyecto y sus respectivas versiones gestionadas con git. El repositorio podrá ser actualizando usando el comando:

```console
git pull
```

2. Usando un archivo comprimido:
En caso de no usar git, el repositorio puede ser descargado como un archivo comprimido (.zip) desde [github](https://github.com/rioivds/No-dat), opción disponible desde el menú `Code` (opción `Descargar zip`)

## 1: Instalación de python
La aplicación esta hecha con  el framework de Python [Django](https://www.djangoproject.com/), por lo que es necesario instalar estos dos últimos.
Para instalar Python se puede usar la [página oficial](https://www.python.org/) (recomendado) o instalarlo via winget. Para esta última se debe usar el siguiente comando:

```console
winget install Python.Python.3.12
```

Una vez hecho esto, se puede confirmar la instalación ejecutando el comando `python` en la terminal y viendo que este funcione.

## 2: Instalación de Django y otros paquetes
Una vez instalado python será necesario descargar todos los paquetes y librerias usados por la aplicación, lo cual se puede hacer mediante el suguiente comando (es necesario verificar la instalación de [pip](https://pypi.org/project/pip/) previamente):

```console
pip install django pandas openpyxl jsonify mysqlclient requests pypdf2
```

Ádemas, es necesario que el equipo tenga instalada una versión de [MYSQL](https://www.mysql.com/) para el correcto funcionamiento del sistema.

## 3: Migración de la base de datos
Antes de ejecutar la aplicación, es necesario ejecutar las migraciones de la base de datos para poder operar correctamente. Primero que todo es necesario tener creada una BD con el nombre "No_dat" en MYSQL. En caso de no ser así, puede hacerse con el siguiente comando en una shell de MYSQL:

```sql
CREATE DATABASE No_dat;
```

Tras esto, es necesario ejecutar las migraciones de django. Para esto es necesario ejecutar tres comandos en el siguiente orden:

```console
python server/manage.py makemigrations
python server/manage.py migrate --run-syncdb
python server/manage.py migrate
```

### 3.5: Crear un súper usuario
Puede ser conveniente crear un súper usuario (normalmente llamado root) antes de ejecutar la aplicación. Para hacer esto se debe ejecutar el siguiente comando y seguir las instrucciones:

```console
python server/manage.py createsuperuser
```

## 4: Levantar el servidor
Una vez completados todos los pasos anteriores, el servidor ya puede ser ejecutado sin problema, pudiendo acceder a cualquier view de la aplicación mediante el súper usuario creado en el paso anterior. Para levantar el servidor de manera local se puede usar el siguiente comando:

```console
python server/manage.py runserver
```

Ádemas, se puede ejecutar el servidor para tener acceso desde dispositivos en la red local y la red externa, se puede usar el siguiente comando (reemplazando $PORT por el puerto donde se quiera abrir el programa):

```console
python server/manage.py runserver 0.0.0.0:$PORT
```