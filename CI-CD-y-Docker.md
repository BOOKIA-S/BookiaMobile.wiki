# CI/CD y Docker

La integración y la entrega continuas corren en **GitHub Actions**. Los workflows viven en `.github/workflows/` y los mantiene el administrador del repositorio. Las reglas están en `docs/CONSTITUTION.md` §7 (Docker) y §8 (CI/CD).

## Workflows

| Workflow | Cuándo corre | Qué hace |
| --- | --- | --- |
| `app-ci` | PR y push a `develop`/`main` que tocan `app/` | Formato, análisis, pruebas con cobertura mínima de 70 % y APK de depuración |
| `api-service` | Todo PR y push a `develop`/`main` | Levanta MongoDB + API con Docker Compose y hace pruebas de humo |
| `commitlint` | Todo PR | Valida Conventional Commits en los commits y en el título del PR |
| `release` | Al subir un tag `vX.Y.Z`, o a mano con un tag existente | APK de release firmado, imagen de la API en `ghcr.io` y GitHub Release |
| `dora` | Viernes 21:00 (hora de Puebla) y a mano | Calcula las métricas DORA y propone `docs/DORA.md` en un PR a `develop` |

Además, **Dependabot** revisa cada semana las versiones de las GitHub Actions y abre PR con prefijo `ci`.

CI-01 exige que `main` y `develop` pidan los checks `app-ci`, `api-service` y `commitlint` antes de fusionar. CI-02: un pipeline roto en `develop` se corrige antes que cualquier otro trabajo. CI-03: ningún check se desactiva para pasar un PR.

## `app-ci`: calidad de la app

Corre en `app/` con la versión de Flutter que fija `app/pubspec.yaml` y Java 17.

| Paso | Comando | Regla |
| --- | --- | --- |
| Formato | `dart format --output=none --set-exit-if-changed .` | COD-04 |
| Análisis | `flutter analyze --fatal-infos --fatal-warnings` | COD-04, CAL-03 |
| Pruebas | `flutter test --coverage` | PRU-01, PRU-02 |
| Cobertura | Falla si la cobertura total **o** la de `domain/` + `data/` queda debajo de 70 % | CAL-01 |
| Reporte | Sube `coverage/lcov.info` como artefacto `lcov` y escribe la tabla de cobertura en el resumen | |
| Compilación | `flutter build apk --debug` | |

## `api-service`: la API como servicio Docker

1. Clona BookiaMobile y, a su lado, `BOOKIA-S/BookiaAPI` (igual que en una computadora del equipo).
2. Crea un `.env` de CI con valores aleatorios desechables (el `.env` real nunca se versiona).
3. Construye la imagen con `docker/api/Dockerfile` y levanta `docker compose up -d --wait`.
4. Pruebas de humo: `GET /api/health` responde `{"status":"ok"}`; carga el seed y `GET /api/books?limit=1` devuelve `items`.
5. Si falla, muestra los logs; al final, `docker compose down -v`.

## `release`: entrega

Se dispara al subir un tag `vX.Y.Z` (ver [[Releases y CHANGELOG]]). Tiene cuatro jobs:

| Job | Qué hace |
| --- | --- |
| `checks` | Prueba el guardia de entradas (`scripts/check_release_inputs_test.sh`), verifica que existan los secretos de firma y que `API_BASE_URL` sea una URL **https pública**, y corre `flutter analyze` y `flutter test` |
| `apk` | Compila `flutter build apk --release` firmado con la llave de release, con la versión del tag y `API_BASE_URL` de producción; genera `bookia-vX.Y.Z.apk`, su `.sha256` y un reporte de dependencias (LIC-02) |
| `api-image` | Construye la imagen de la API y la publica en `ghcr.io/bookia-s/bookia-api` con las etiquetas `vX.Y.Z` y `latest` (DOC-06) |
| `publish` | Crea el GitHub Release con el APK, su checksum y el reporte de dependencias |

Un APK de release nunca se firma con la llave de depuración ni se compila apuntando a la dirección del emulador.

**Configuración que necesita** (en *Settings → Secrets and variables → Actions*; los valores nunca van en el repositorio):

| Nombre | Tipo | Para qué |
| --- | --- | --- |
| `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` | Secretos | Firmar el APK de release. Sin ellos el workflow se detiene antes de compilar |
| `API_BASE_URL` | Variable | URL https pública de la API |
| `MAPS_API_KEY` | Secreto opcional | Google Maps en la pantalla 08; sin él el mapa se ve gris |
| `BOOKIA_API_TOKEN` | Secreto opcional | Token de solo lectura si el repositorio de la API fuera privado |

## `dora`: métricas

Corre `scripts/dora.sh` con la API de GitHub, muestra el resultado en el resumen de la ejecución y abre un PR a `develop` con `docs/DORA.md` actualizado. Como los PR abiertos con `GITHUB_TOKEN` no disparan otros workflows, ese PR se cierra y reabre antes de fusionarlo para que corran los checks obligatorios. Detalle en [[Métricas DORA]].

## Docker

| ID | Regla |
| --- | --- |
| DOC-01 | `docker compose up -d` desde BookiaMobile levanta MongoDB + API sin instalar Node ni Mongo |
| DOC-02 | La API se construye con `docker/api/Dockerfile` tomando el código del repositorio de la API como contexto adicional |
| DOC-04 | Secretos solo en `.env` (no versionado); se versiona `.env.example` |
| DOC-05 | Volumen nombrado para Mongo y servicio `seed` (perfil `tools`) |
| DOC-06 | La imagen de la API se publica en `ghcr.io` con el tag del release |
| DOC-07 | La compilación de iOS no se conteneriza (requiere macOS con Xcode) |

### `docker/api/Dockerfile`

- *Multi-stage* sobre `node:24-alpine`: primero instala solo dependencias de producción (`npm ci --omit=dev`), luego arma la imagen final.
- El código llega como contexto adicional `api_src` (en local, `../BookiaAPI` o `BOOKIA_API_PATH`).
- Nunca incluye un `.env` local, las pruebas ni el `node_modules` de la máquina.
- Corre como usuario `node` (no root), expone el puerto 4000 y tiene `HEALTHCHECK` contra `/api/health`.

### Usar la imagen publicada

Cada release publica la imagen en el registro de contenedores de GitHub:

```bash
docker pull ghcr.io/bookia-s/bookia-api:v1.0.0
```

La imagen necesita una base MongoDB y las mismas variables de `.env` (`JWT_SECRET`, `MONGODB_URI`, …); la forma más simple de correrla en local es el `docker-compose.yml` del repositorio (ver [[Cómo correr el proyecto]]).

## Scripts

| Script | Para qué |
| --- | --- |
| `scripts/check_release_inputs.sh` | Guardia del release: secretos de firma presentes y `API_BASE_URL` https pública |
| `scripts/check_release_inputs_test.sh` | Pruebas del guardia anterior |
| `scripts/dora.sh` + `scripts/dora_report.jq` | Cálculo de las cuatro métricas DORA y generación de `docs/DORA.md` |
| `scripts/commit-stats.sh` | Estadísticas de commits por integrante (equidad EQ-01, EQ-02), sin contar merges |
