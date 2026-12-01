# Restaurant Controlado

Cada máquina usa un único archivo `.env` en la raíz del proyecto. La plantilla de cada entorno incluye `COMPOSE_FILE`, que selecciona los servicios al ejecutar `docker compose`.

## Desarrollo local con Docker Compose

Con Docker Desktop o Docker Engine y Compose v2, ejecuta estos comandos desde la raíz del proyecto. La primera vez, crea la configuración local y prepara Laravel y MySQL.

```sh
cp -n .env.example .env
docker compose up -d --build
docker compose exec app composer install
docker compose exec app php artisan key:generate
docker compose exec app sh -c 'chown -R www-data:www-data storage bootstrap/cache'
docker compose exec app php artisan migrate
```

Si ya tienes un archivo `.env`, conserva su `APP_KEY` y omite `key:generate`. Para usar MySQL del entorno local, configura `DB_HOST=db` y usa el puerto y las credenciales de `.env.example`.

Para cargar los datos de demostración, ejecuta una sola vez sobre una base recién migrada:

```sh
docker compose exec app php artisan db:seed
```

Abre [Restaurant Controlado](http://localhost:8090). Con los datos de demostración puedes ingresar con `osvaldo.alvarado.dev@gmail.com` y la contraseña `password`.

En los siguientes arranques basta con `docker compose up -d`. El código se monta desde este directorio. PHP-FPM 7.4 y Composer se ejecutan en el servicio `app`. Para detener los servicios usa `docker compose down`. Los datos de MySQL se conservan en el volumen `mysql_master_data`.

## Producción con MySQL en el servidor

Para preparar la máquina por primera vez, sigue la [guía de configuración de MySQL en producción](docs/mysql-produccion.md).

El Compose de producción construye dos imágenes con el código de la versión desplegada. Nginx publica HTTP en el puerto 80 y PHP-FPM ejecuta Laravel. Las sesiones y los archivos de Laravel persisten en un volumen. Los contenedores se pueden construir y arrancar antes de instalar MySQL.

Desde la raíz del proyecto, prepara el archivo privado de configuración:

```sh
(umask 077 && cp -n .env.production.example .env)
```

Si el servidor ya tiene un `.env`, edítalo y establece `COMPOSE_FILE=compose.production.yaml`, `APP_ENV=production` y `APP_DEBUG=false`.

Configura `APP_URL` con la URL pública y `HTTP_PORT` con el puerto que publicará Nginx. Para una instalación nueva, genera la clave con `openssl rand -base64 32` y guarda el resultado con el prefijo `base64:` en `APP_KEY`. Si migras una instalación existente, usa su clave actual. Conserva esa clave entre despliegues.

Configura `DB_DATABASE`, `DB_USERNAME` y `DB_PASSWORD` con los valores que usarás en MySQL. Para MySQL nativo en la misma máquina, usa `DB_HOST=host.docker.internal` y `DB_PORT=3306`. Para MySQL en otro servidor, cambia el host y el puerto. Usa comillas simples para contraseñas con signos de dólar.

```sh
docker compose up -d --build
```

Cuando instales MySQL, crea la base de datos y un usuario con permisos para ejecutar las migraciones y operar sobre esa base. Configura MySQL para escuchar en una dirección del host accesible desde la red de Docker y permite la conexión desde esa red en MySQL y en el firewall. Mantén el puerto de MySQL fuera de Internet.

Aplica el esquema cuando la base esté disponible:

```sh
docker compose exec app php artisan migrate --force
```

Si cambias las variables, vuelve a ejecutar el comando de arranque para que Compose recree los servicios afectados. El despliegue de [Restaurant Controlado](https://restaurant.retornio.com/) usa Cloudflare Tunnel. En esa máquina, conserva los valores del túnel y su directorio de credenciales indicados en [AGENTS.md](AGENTS.md#https-con-cloudflare-tunnel).
