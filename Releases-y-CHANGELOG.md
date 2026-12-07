# Releases y CHANGELOG

BOOKIA Móvil usa **versionado semántico** (`MAJOR.MINOR.PATCH`) en `app/pubspec.yaml` y en tags `vX.Y.Z`. Los cambios se anotan en [`CHANGELOG.md`](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/CHANGELOG.md) con el formato [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/). Un **GitHub Release publicado desde `main`** con su APK y la imagen de la API es lo que cuenta como despliegue para las [[Métricas DORA]].

## Historial de versiones

| Versión | Fecha | Entrega | Pantallas o alcance | Estado |
| --- | --- | --- | --- | --- |
| [v0.2.0](#v020--2026-11-13) | 2026-11-13 | Segunda entrega (S01 + S02) | 01, 03, 04, 07, 09, 14 | Publicada (tag `v0.2.0`) |
| [v1.0.0](#v100--2026-11-29) | 2026-11-29 | Entrega final (S03 + S04) | 02, 05, 06, 08, 10, 11, 12, 13, 15, 16 | Publicada (tag `v1.0.0`, Release del 2026-11-30) |
| [v1.0.1](#v101--2026-12-07) | 2026-12-07 | Cierre de pendientes y paridad con la web | 16, 17 y mejoras en varias pantallas | Preparada en `release/v1.0.1` y fusionada en `develop`; falta llevarla a `main` y crear el tag |

> No existe `v0.1.0` ni `v0.3.0`: el Plan preveía un release por semana, pero S01 terminó sin app que empaquetar y S03 se liberó junto con S04 en `v1.0.0`. Esa diferencia se refleja en la frecuencia de despliegue de [[Métricas DORA]].

## Cómo se publica un release

1. **Rama de release.** Desde `develop`, crear `release/vX.Y.Z` con un solo commit: `chore(release): bump version to X.Y.Z and update CHANGELOG` (versión en `app/pubspec.yaml`, por ejemplo `1.0.1+5`, y nueva entrada en `CHANGELOG.md`).
2. **PR a `main`.** Abrir el PR `release/vX.Y.Z` → `main` y fusionarlo con merge commit cuando los checks estén en verde.
3. **Revisar la configuración del workflow.** Deben existir los secretos de firma `ANDROID_KEYSTORE_*` y la variable `API_BASE_URL` con una URL https pública; sin ellos el workflow se detiene a propósito.
4. **Tag.** En *Releases → Draft a new release*, crear el tag `vX.Y.Z` con destino `main`. El workflow `release` compila y firma el APK, publica la imagen `ghcr.io/bookia-s/bookia-api:vX.Y.Z` y adjunta al Release el APK, su `.sha256` y el reporte de dependencias.
5. **Back-merge.** Fusionar `main` → `develop` con merge commit para que ambas ramas compartan la historia.

Solo el administrador crea ramas `release/*`, tags y releases (VER-09). Un `hotfix/*` sale de `main`, sube PATCH y se fusiona a `main` y a `develop`; cuenta como fallo para la tasa de fallo de cambios.

---

## v1.0.1 · 2026-12-07

Cierre de pendientes de la entrega final y paridad con BookiaWeb. Versión de la app: `1.0.1+5`.

**Agregado**
- **Panel de tienda (16, 17):** editar precio y existencias de una oferta (I4-10, #112), escanear el QR de la reserva para marcar la entrega (I4-11, #112) y sección "Por entregar" con Entregar y Cancelar (#117).
- **Avísame cuando llegue (I3-10):** botón en libros agotados respaldado por `/api/alerts` y lista en Perfil → Alertas; la API manda el push "¡Ya llegó!" (#121).
- **Eliminar mi cuenta:** el lector borra su cuenta desde Perfil con su contraseña (#116).
- **Portadas y nota del librero:** portada guardada por la API con portada dibujada de respaldo (#118).
- **Inicio con vitrinas de la web:** carrusel, "Selección del librero", recién llegados y lo más apartado (#120).
- **Horario en vivo:** "Abierto hasta las 20:00" o "Cerrado · abre a las 9:00" en cada librería (#119).
- **Correo de contacto oficial** en Perfil y aviso de privacidad (#124).

**Cambiado**
- Identidad visual de BOOKIA: tipografías Literata y Source Sans 3, paleta de la web y barra superior espresso (#123, #125).
- Contraste AA en textos secundarios, texto base más grande y "ejemplares" como en la web (#122).

**Calidad y DevOps**
- Pruebas del panel de tienda, formulario de oferta y entrega por QR (I4-12, #114).
- El workflow `release` se detiene si faltan los secretos `ANDROID_KEYSTORE_*` o si `API_BASE_URL` no es una URL https pública, y corre analyze y pruebas antes de compilar (#115).

## v1.0.0 · 2026-11-29

Entrega final (S03 + S04).

**Agregado**
- **Permiso de ubicación (02):** pantalla de permiso y `LocationService` (Facade); sin permiso la app sigue sin distancias (#64).
- **Filtros y orden (05):** hoja de filtros alimentada por `/books/filters`, consulta con género, tienda y precio, y orden por precio, distancia y título con el patrón Strategy (#58, #59, #60).
- **Escáner de ISBN (06):** lector con `mobile_scanner`, validación EAN-13 y apertura de la ficha del libro (#67).
- **Ficha de libro (07):** favorito y compartir (#96).
- **Mapa de librerías (08):** Google Maps con marcadores y tarjeta rápida (#73).
- **Reservar y reserva lista (10, 11):** cantidad de 1 a 5, caso de uso de reserva, código QR para recoger y recordatorio en el calendario (#69, #70, #71, #105).
- **Mis reservas (12):** lista con cancelación y cuenta regresiva (#80).
- **Notificaciones push (13):** registro del token FCM en `/api/devices` al iniciar sesión y baja al cerrar sesión; deep links a la reserva o al libro (#102, #103). Se desactiva sola si no hay archivos de Firebase.
- **Perfil (15):** edición del nombre y aviso de privacidad (#104).
- **Panel de tienda (16):** el encargado confirma o rechaza las reservas de su tienda (#75).
- **Inicio (03):** librerías cercanas y libros más buscados (#90).
- **Caché offline:** últimas búsquedas guardadas con `hive_ce` (#89).

**Corregido**
- Abrir la ficha del libro desde las filas de resultados.

**Calidad y DevOps**
- Pruebas de búsqueda, auth y reservas, librerías y mapa, mis reservas y perfil (#58, #71, #77, #97, #106), y prueba E2E de buscar → ficha → librería (#91).
- Workflow `release`: APK de release e imagen de la API en `ghcr.io` al subir un tag `vX.Y.Z` (#63).
- Workflow `dora`: genera `docs/DORA.md` con las cuatro métricas DORA (#101).
- `commitlint` ignora los commits heredados de la web (#54).

**Pendiente en esta versión** (resuelto en v1.0.1 salvo lo indicado)
- Avisarme cuando haya existencias (I3-10): la API aún no tenía `/api/alerts`.
- Editar oferta y QR de entrega (I4-10, I4-11, I4-12).
- Envío real de push desde la API (BookiaAPI solo registraba tokens).

## v0.2.0 · 2026-11-13

Segunda entrega (S01 + S02).

**Agregado**
- **App base:** proyecto Flutter *feature-first*, tema BOOKIA (Material 3), `go_router` con navegación inferior y `ApiClient` con interceptores y mapeo de errores.
- **Splash (01):** revisa la sesión guardada en almacenamiento seguro.
- **Inicio y resultados (03, 04):** barra de búsqueda, géneros y resultados paginados con disponibilidad.
- **Ficha de libro (07):** comparación entre librerías y búsqueda por ISBN con `/api/books?isbn=`.
- **Ficha de librería (09):** lista ordenada por distancia con `/api/stores/near`, llamar y cómo llegar.
- **Login y registro (14):** `AuthRepository` sobre `/api/auth` con token Bearer.

**Calidad y DevOps**
- CI de la app (formato, análisis, pruebas y cobertura) y CI del servicio API con Docker Compose.
- `commitlint` y título de PR en Conventional Commits (#52).
- `docs/QUALITY.md` con métricas y definiciones DORA, y script `commit-stats.sh`.

---

Comparaciones entre versiones: [v0.2.0](https://github.com/BOOKIA-S/BookiaMobile/releases/tag/v0.2.0) · [v0.2.0…v1.0.0](https://github.com/BOOKIA-S/BookiaMobile/compare/v0.2.0...v1.0.0) · [v1.0.0…v1.0.1](https://github.com/BOOKIA-S/BookiaMobile/compare/v1.0.0...v1.0.1) (disponible cuando exista el tag `v1.0.1`).
