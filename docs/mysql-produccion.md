# Configurar MySQL para Restaurant Controlado en producción

En el servidor `138.68.226.189`, MySQL 8.4 ya está instalado como servicio de Ubuntu. Esta guía configura la primera conexión desde Laravel, crea la base y aplica las migraciones. Reemplaza `AQUI_VA_LA_CLAVE` por una contraseña generada en el servidor. Una contraseña hexadecimal de 64 caracteres funciona tanto en el archivo de entorno como en SQL.

## 1. Preparar el entorno

Conéctate al servidor, entra al directorio donde clonaste el proyecto y ejecuta los siguientes bloques en la misma sesión de Bash.

```bash
ssh root@138.68.226.189
```

En una instalación nueva de Ubuntu 26.04, instala Docker Engine, el complemento Compose y Buildx para construir las imágenes del proyecto.

```bash
apt-get update
apt-get install -y docker.io docker-compose-v2 docker-buildx
systemctl enable --now docker
docker compose version
docker buildx version
```

Desde la raíz del repositorio, comprueba que MySQL esté activo y prepara el archivo privado.

```bash
systemctl is-active mysql
(umask 077 && cp -n .env.production.example .env)
chmod 600 .env
nano .env
```

Configura estos valores en `.env` y conserva las demás opciones de la plantilla:

```dotenv
COMPOSE_FILE=compose.production.yaml
APP_ENV=production
APP_DEBUG=false
APP_URL=http://138.68.226.189
HTTP_PORT=80
DB_CONNECTION=mysql
DB_HOST=host.docker.internal
DB_PORT=3306
DB_DATABASE=restaurant_controlado
DB_USERNAME=restaurant
DB_PASSWORD='AQUI_VA_LA_CLAVE'
```

Para una instalación nueva, genera la clave de Laravel si está vacía. En una instalación existente conserva la clave original.

```bash
if grep -qx 'APP_KEY=' .env; then
  sed -i "s|^APP_KEY=$|APP_KEY=base64:$(openssl rand -base64 32)|" .env
fi
docker compose config --services
```

Comprueba que la salida contenga únicamente `app` y `nginx` antes de continuar.

## 2. Conectar MySQL a la red privada de Docker

Levanta la aplicación y consulta la subred de Compose y la dirección del host que ve PHP:

```bash
docker compose up -d --build
APP_ID=$(docker compose ps -q app)
RED=$(docker inspect -f '{{range $nombre, $_ := .NetworkSettings.Networks}}{{$nombre}}{{end}}' "$APP_ID")
SUBRED=$(docker network inspect -f '{{(index .IPAM.Config 0).Subnet}}' "$RED")
IP_HOST=$(docker compose exec -T app php -r 'echo gethostbyname("host.docker.internal");')
printf 'Subred de la aplicación: %s\nDirección del host: %s\n' "$SUBRED" "$IP_HOST"
```

Verifica que la subred tenga formato CIDR y que la dirección del host sea la IPv4 privada del puente de Docker. Configura MySQL para escuchar en esa dirección y en localhost:

```bash
cp -n /etc/mysql/mysql.conf.d/mysqld.cnf /root/mysqld.cnf.before-restaurant
sed -i -E "s/^bind-address[[:space:]]*=.*/bind-address = 127.0.0.1,$IP_HOST/" /etc/mysql/mysql.conf.d/mysqld.cnf
mysqld --validate-config && systemctl restart mysql && systemctl is-active mysql
mysql -NBe 'SELECT @@bind_address'
ss -ltn 'sport = :3306'
```

Comprueba que aparezcan `127.0.0.1:3306` y la dirección privada. Si usas UFW y está activo, permite la conexión desde la subred de la aplicación:

```bash
ufw allow from "$SUBRED" to "$IP_HOST" port 3306 proto tcp
```

Mantén el puerto 3306 cerrado a Internet, también en el firewall del proveedor.

## 3. Crear la base y el usuario

Muestra la subred que necesitas para el siguiente bloque y abre el cliente MySQL con el historial desactivado para esta sesión:

```bash
printf '%s\n' "$SUBRED"
MYSQL_HISTFILE=/dev/null mysql
```

En el cliente MySQL, sustituye `SUBRED_DE_LA_APP` en **ambas** sentencias por el valor mostrado, incluido el prefijo CIDR. Usa la misma contraseña que guardaste en `.env`. Ejecuta este bloque una sola vez para crear el usuario:

```sql
CREATE DATABASE IF NOT EXISTS restaurant_controlado
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'restaurant'@'SUBRED_DE_LA_APP'
  IDENTIFIED BY 'AQUI_VA_LA_CLAVE';

GRANT ALL PRIVILEGES ON restaurant_controlado.*
  TO 'restaurant'@'SUBRED_DE_LA_APP';

exit
```

## 4. Aplicar y verificar las migraciones

De vuelta en Bash, ejecuta:

```bash
docker compose exec -T app php artisan migrate --force
docker compose exec -T app php artisan migrate:status
curl -sS -o /dev/null -w 'HTTP %{http_code}\n' http://127.0.0.1/
```

Las migraciones deben figurar como ejecutadas y la página de ingreso debe responder con HTTP 200. En despliegues posteriores, `migrate --force` aplica las migraciones pendientes. Si cambia la subred de Docker, actualiza el acceso del usuario MySQL y la regla de UFW correspondiente.
