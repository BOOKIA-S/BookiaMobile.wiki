# Cómo correr el proyecto

Guía para dejar lista una computadora, una sola vez, y correr la app contra la API local. En Windows, los comandos se escriben en **Git Bash** (viene con Git); donde PowerShell cambia, se indica.

## 1. Herramientas

| Herramienta | Para qué | Dónde obtenerla |
| --- | --- | --- |
| Git | Control de versiones | [git-scm.com/downloads](https://git-scm.com/downloads) |
| Docker Desktop | Levanta MongoDB y la API | [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) |
| Flutter **3.47.9** | Compilar la app (versión fijada en `.fvmrc` y `app/pubspec.yaml`) | [docs.flutter.dev/get-started/install](https://docs.flutter.dev/get-started/install) |
| FVM (opcional) | Usar exactamente la versión de Flutter del equipo | [fvm.app](https://fvm.app) |
| Android Studio + emulador | Probar en Android | [developer.android.com/studio](https://developer.android.com/studio) |
| VS Code + extensiones Flutter y Dart | Editor | [code.visualstudio.com](https://code.visualstudio.com) |

Docker Desktop debe estar **abierto y en estado Running** antes de usar `docker`. La compilación para iPhone requiere macOS con Xcode y no se conteneriza (DOC-07).

## 2. Clonar los repositorios

La API vive en su propio repositorio y `docker-compose.yml` la busca **junto a** BookiaMobile, en `../BookiaAPI`:

```
mis-proyectos/
├── BookiaAPI/      ← API (solo se clona y se usa)
└── BookiaMobile/   ← app Flutter, Docker, CI/CD y documentación
```

```bash
mkdir mis-proyectos && cd mis-proyectos
git clone https://github.com/BOOKIA-S/BookiaAPI.git
git clone https://github.com/BOOKIA-S/BookiaMobile.git
cd BookiaMobile
git checkout develop
```

Si la API quedó en otra ruta, se indica en `.env` con `BOOKIA_API_PATH` (ver la tabla de abajo).

Antes del primer commit, configura tu identidad con el **mismo correo de tu cuenta de GitHub**:

```bash
git config user.name "Nombre Apellido"
git config user.email "tu-correo-de-github@ejemplo.com"
```

## 3. Levantar la API con Docker

```bash
cp .env.example .env          # PowerShell: copy .env.example .env
```

Abre `.env` y llena las variables obligatorias. **El archivo `.env` nunca se sube al repositorio** (DOC-04).

| Variable | ¿Obligatoria? | Qué poner |
| --- | --- | --- |
| `JWT_SECRET` | Sí | Cadena larga y aleatoria. En Git Bash: `openssl rand -hex 48` |
| `ADMIN_EMAIL` | Sí (ya viene llena) | Correo de la cuenta admin que crea el seed; por defecto `admin@bookia.local` |
| `ADMIN_PASSWORD` | Sí | Contraseña de esa cuenta admin, mínimo 8 caracteres. La eliges tú |
| `JWT_EXPIRES_IN_SECONDS` | No | Duración de la sesión; por defecto 28800 (8 h) |
| `BCRYPT_SALT_ROUNDS` | No | Costo de bcrypt; la API exige al menos 10 |
| `CLIENT_URL` | No | Origen permitido por CORS para la web; la app móvil no lo necesita |
| `BOOKIA_API_PATH` | No | Ruta a la carpeta de la API si no está en `../BookiaAPI` |

`NODE_ENV`, `PORT` y `MONGODB_URI` los pone `docker-compose.yml`; no se agregan a `.env`.

```bash
docker compose up -d          # MongoDB 7 + API en el puerto 4000
```

Comprueba que funciona abriendo `http://localhost:4000/api/health`; debe responder `{"status":"ok"}`.

### Servicios de `docker-compose.yml`

| Servicio | Qué es | Notas |
| --- | --- | --- |
| `mongo` | MongoDB 7 | Datos en el volumen `mongo_data`; healthcheck con `mongosh` |
| `api` | Imagen `bookiamobile-api` construida con `docker/api/Dockerfile` a partir del código de la API | Puerto `4000`; espera a que `mongo` esté sano |
| `seed` | Reutiliza la imagen de la API y corre `npm run seed` | Perfil `tools`: solo corre cuando se pide |

### Datos de prueba (seed)

```bash
docker compose --profile tools run --rm seed
```

El seed carga el catálogo de libros, librerías y ofertas y crea la cuenta **admin** con `ADMIN_EMAIL` y `ADMIN_PASSWORD` de tu `.env`. Se corre **solo la primera vez**: si lo repites, reemplaza el catálogo completo y borra las cuentas de encargado de tienda. Si falla con `Missing required environment variables`, revisa que `ADMIN_PASSWORD` esté llena.

### Cuentas de prueba locales

Las contraseñas no se publican; cada quien las define en su propio entorno.

| Perfil | Cómo se obtiene |
| --- | --- |
| Administrador | La crea el seed con `ADMIN_EMAIL` / `ADMIN_PASSWORD` de tu `.env` |
| Lector | Se registra desde la propia app, en la pantalla 14 (Crear cuenta) |
| Encargado de tienda | La crea el admin con `POST /api/users` `{ name, email, password, store_id }`. Entra con `must_change_password: true`, así que la app le pide cambiar la contraseña antes de abrir el panel |

Para entrar al panel de tienda (16 y 17) se usa el enlace **Acceso staff** del login.

### Traer cambios nuevos de la API

```bash
cd ../BookiaAPI && git pull && cd ../BookiaMobile
docker compose up -d --build api
```

No ejecutes `npm install` dentro de la carpeta de la API: Docker instala todo.

## 4. Correr la app

La URL de la API se pasa al ejecutar y **nunca** se escribe en el código (COD-06):

| Dónde corre la app | `API_BASE_URL` |
| --- | --- |
| Emulador de Android | `http://10.0.2.2:4000/api` |
| Teléfono físico (misma red Wi-Fi) | `http://<IP-de-la-PC>:4000/api` |

```bash
cd app
flutter pub get
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:4000/api
```

### Funciones que necesitan archivos locales (opcionales)

Ninguno de estos archivos va en Git. Sin ellos la app compila y funciona; solo se desactiva la función correspondiente.

| Función | Qué se necesita | Sin el archivo |
| --- | --- | --- |
| Notificaciones push (13) | `app/android/app/google-services.json` y `app/ios/Runner/GoogleService-Info.plist` del proyecto de Firebase | La app funciona sin notificaciones |
| Mapa de librerías (08) | `MAPS_API_KEY` en `app/android/local.properties` o como variable de entorno | El mapa se ve gris |

## 5. Pruebas y verificación antes de cada commit

```bash
cd app
dart format .
flutter analyze          # debe quedar sin avisos
flutter test             # unitarias y de widget
flutter test --coverage  # reporte de cobertura (meta: 70 % en domain/ y data/)
```

### Pruebas de integración

Viven en `app/integration_test/` y corren contra la API local con datos de prueba, en un emulador o teléfono:

| Archivo | Flujo |
| --- | --- |
| `search_book_store_flow_test.dart` | Buscar → ficha de libro → ficha de librería. Solo lee; no inicia sesión |
| `reserve_flow_test.dart` | Reservar un libro y ver la reserva nueva |
| `reservation_recovery_test.dart` | Una reserva existente abre la pantalla 11 sin crear otra |

```bash
flutter test integration_test/search_book_store_flow_test.dart \
  --dart-define=API_BASE_URL=http://10.0.2.2:4000/api
```

Las pruebas de reserva necesitan además una cuenta de lector de prueba, que se pasa con `--dart-define=BOOKIA_TEST_EMAIL=...` y `--dart-define=BOOKIA_TEST_PASSWORD=...`.

## Problemas comunes

| Situación | Qué hacer |
| --- | --- |
| `docker: command not found` o error de conexión | Abre Docker Desktop y espera a que diga Running |
| `/api/health` no responde | Revisa con `docker compose ps` que `mongo` y `api` estén `healthy` y que la carpeta de la API esté junto a BookiaMobile (o en `BOOKIA_API_PATH`) |
| La app no llega a la API en el emulador | Usa `10.0.2.2`, no `localhost` |
| La app no llega a la API en el teléfono | PC y teléfono en la misma red Wi-Fi; usa la IP de la PC y revisa el firewall del puerto 4000 |
| La pantalla 16 manda a cambiar la contraseña | Es lo esperado para un encargado nuevo (`PASSWORD_CHANGE_REQUIRED`) |
