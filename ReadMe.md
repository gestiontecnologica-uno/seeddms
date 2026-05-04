# Información 
## Current version 
The version configured is 6.0.10 of SeedDMS

## To Run

1. Git clone this repo

## Estos pasos son a lo último

2. Run command
```sh
    docker-compose up -d --build
```
3. Go to install , enter url in browser and follow
```
    http://host-ip:8080/install
```
host-ip should be replaced by your docker host(system ip)

### Comandos o instrucciones anteriores para configurar el acceso del servidor al NAS

sudo apt install cifs-utils -y

## Creo la carpeta en el servidor en donde se montara la unidad del NAS

sudo mkdir -p /mnt/dms_nas
## Monto la unidad

sudo mount -t cifs //10.0.2.xxx/DMS /mnt/dms_nas \
   -o username=dms,password=DataDms2025#,iocharset=utf8,file_mode=0777,dir_mode=0777,uid=33,gid=33

## verificar que sea el user id y el grupo id, caso contrario depende el servidor se deberán crear y posteriormente averiguar cual es id para cambiarlo por el que corresponda

## Creo primero un archivo con las credenciales para no colocarlas en el archivo
sudo nano /etc/smbcredentials

username=dms
password=DataDms2025#
domain=*

sudo chmod 600 /etc/smbcredentials

## Cambiar fstab o agregar para mantener persistente la conexión

//10.0.2.xxx/DMS /mnt/dms_nas cifs credentials=/etc/smbcredentials,uid=33,gid=33,iocharset=utf8,vers=3.0,defaults,_netdev 0 0

## Creo estas carpetas dentro del proyecto

mkdir -p seeddms_conf seeddms_ext

sudo chmod -R 777 seeddms_ext seeddms_conf


## verificar que todo se haya creado con el usuario y grupo www-data

## En la instalación sino crea las carpetas lucense y staging se pueden crear a mano por comando , verificar que sea del grupo anterior

## Recién levantar el contenedor y hacer la instalación


## Modelo .env

# .env

# --- NAS BIND MOUNT ---
# Esta variable apunta al directorio local del servidor Ubuntu donde se monta el NAS.
# Este será el nuevo almacenamiento de documentos de SeedDMS.
## Produccion
# NAS_MOUNT_POINT=/mnt/dms_nas
# Desarrollo
NAS_MOUNT_POINT=./mnt
# --- VOLUMENES DE CONFIGURACION (Locales) ---
# Almacenamiento local para configuracion de SeedDMS (settings.xml, etc.)
CONF_VOLUME=./seeddms_conf
# Almacenamiento local para extensiones
EXT_VOLUME=./seeddms_ext

# --- DATABASE (PostgreSQL) ---
DB_HOST=db-postgre
DB_USER=seedadmin
DB_PASSWORD=seedadmin
DB_NAME=seedadmin # Corregimos el nombre para ser más explícito
DB_ROOT_PASSWORD=Belgrano*369*
WEB_HOST=7080
