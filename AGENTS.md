# Restaurant Controlado

Aplicación Laravel 7 para gestionar mesas, pedidos, pagos y cajas. La rama base del proyecto es `master`. El trabajo de Docker se desarrolló en `feat/add-docker-compose` a partir de esa rama.

## Desarrollo local

La plantilla `.env.example` se copia a `.env` y selecciona `compose.yaml`. Los servicios son `nginx`, `app` y `db`. La aplicación escucha en `http://localhost:8090` y se conecta a MySQL 8.4 con `DB_HOST=db`. El código se monta desde el repositorio y los datos de MySQL persisten en el volumen `mysql_master_data`. Los comandos de primera instalación están en el [README](README.md).

## Producción

| Dato | Valor del despliegue |
|---|---|
| Servidor y acceso administrativo | Ubuntu 26.04.1 LTS, `ssh root@138.68.226.189` |
| Directorio del proyecto | `/root/projects/restaurant-controlado` |
| URL de ingreso | https://restaurant.retornio.com/ |
| Proyecto Compose | `restaurant-controlado-prod`, servicios `nginx`, `app` y `cloudflared` |
| Imágenes | Nginx y PHP-FPM 7.4 con Composer. El código y las dependencias de producción se incluyen durante la construcción. |
| Herramientas instaladas | Docker Engine, Compose v2 y Buildx de Ubuntu. Docker y MySQL tienen arranque automático. |
| Base de datos | MySQL 8.4 nativo de Ubuntu, servicio `mysql`, datos en `/var/lib/mysql/` |

El archivo privado `.env` del directorio del proyecto configura el despliegue. La plantilla es `.env.production.example`. En el servidor, `COMPOSE_FILE=compose.production.yaml:compose.tunnel.yaml`, `APP_URL=https://restaurant.retornio.com`, `APP_ENV=production`, `APP_DEBUG=false`, `SESSION_SECURE_COOKIE=true` y `HTTP_PORT=127.0.0.1:80`. Conserva la `APP_KEY` existente entre despliegues. PHP necesita valores para `APP_KEY` y `DB_PASSWORD` al arrancar. Mantén las claves y los archivos de credenciales fuera de Git y de la salida de diagnóstico.

### Conexión a MySQL

Laravel usa `DB_HOST=host.docker.internal`, `DB_PORT=3306`, `DB_DATABASE=restaurant_controlado` y `DB_USERNAME=restaurant`. Compose resuelve ese nombre mediante `host-gateway`. En el despliegue verificado, la dirección del host es `172.17.0.1` y la cuenta MySQL de Laravel admite conexiones desde la subred de la aplicación, `172.18.0.0/16`. Si se recrea la red, comprueba esos valores con [la guía de MySQL en producción](docs/mysql-produccion.md).

La directiva efectiva está en `/etc/mysql/mysql.conf.d/mysqld.cnf` y vale `bind-address = 127.0.0.1,172.17.0.1`. Un ajuste anterior en `99-restaurant.cnf` quedaba sobrescrito por `mysqld.cnf`. Si Laravel devuelve `Connection refused`, comprueba la escucha efectiva con `mysql -NBe 'SELECT @@bind_address'` y `ss -ltn 'sport = :3306'`. Mantén el puerto 3306 fuera de la interfaz pública. Para administración local, el usuario de Ubuntu `root` entra con `mysql` mediante `auth_socket`.

### Arranque tras reiniciar Ubuntu

Docker y MySQL están habilitados en systemd. El archivo del servidor `/etc/systemd/system/mysql.service.d/restaurant-docker.conf` declara `Wants=docker.service` y `After=docker.service` para que la dirección de `docker0` esté disponible cuando MySQL abra su puerto. Los tres servicios de Compose usan `restart: unless-stopped`. Si se detuvieron manualmente o se eliminaron con `docker compose down`, ejecuta `docker compose up -d` desde el proyecto para activarlos de nuevo.

### Datos, accesos y persistencia

En la puesta en marcha se aplicaron todas las migraciones y el seed completo. Se verificaron 5 usuarios, 3 empresas, 293 productos y 68 mesas. Estas cifras corresponden a la carga inicial. Las cuentas recibieron contraseñas individuales. El archivo privado de accesos quedó en `/root/restaurant-reset-tLZsKIve/accesos.tsv` y el respaldo **anterior al reset** en `/root/restaurant-reset-tLZsKIve/antes.sql.gz`.

Los datos de MySQL sobreviven a la reconstrucción de las imágenes. El volumen `restaurant-controlado-prod_storage` conserva `/var/www/html/storage`, incluidas las sesiones y los archivos de Laravel. `docker compose down -v` elimina ese volumen. Con `LOG_CHANNEL=stderr`, los logs habituales se consultan con `docker compose logs --tail=100 app nginx`; su retención depende de Docker.

### Despliegues posteriores

Desde el directorio del proyecto, después de actualizar el código a la revisión que se va a desplegar:

```bash
cd /root/projects/restaurant-controlado
docker compose config --services
docker compose up -d --build
docker compose exec -T app php artisan migrate --force
docker compose exec -T app php artisan migrate:status
docker compose ps
curl -fsS -o /dev/null -w 'HTTP %{http_code}\n' http://127.0.0.1/
```

La lista de servicios esperada en producción es `app`, `nginx` y `cloudflared`. Para las actualizaciones ordinarias se aplican las migraciones pendientes. Reserva `migrate:fresh --seed --force` para un reset autorizado con respaldo previo, ya que elimina las tablas y vuelve a crear las cuentas con las claves fijas del seeder.

### HTTPS con Cloudflare Tunnel

El túnel `restaurant-controlado-prod` publica únicamente `restaurant.retornio.com`. Cloudflare termina TLS y el conector reenvía a `http://nginx:8080` por la red interna de Compose. El puerto 80 del host está ligado a loopback para diagnóstico. El conector monta `/etc/restaurant-controlado/cloudflared/` del servidor en modo lectura. Allí residen `config.yaml` y la credencial privada `credentials.json`. Conserva esos archivos al desplegar.

Comprueba la ruta pública con `curl -I https://restaurant.retornio.com/` y la redirección con `curl -I http://restaurant.retornio.com/`. Para diagnosticar el conector usa `docker compose logs --tail=50 cloudflared`.
