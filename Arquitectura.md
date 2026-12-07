# Arquitectura

La app sigue **Clean Architecture organizada por feature** (*feature-first*), con **MVVM** en la capa de presentación y **Riverpod** para estado e inyección de dependencias. Las decisiones están registradas en dos ADR: [ADR-001](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/docs/adr/ADR-001-architecture.md) (arquitectura) y [ADR-002](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/docs/adr/ADR-002-state-management.md) (estado y DI). Las reglas obligatorias están en `docs/CONSTITUTION.md` §3 y §4.

## Vista general

```
┌──────────────────────────┐        HTTP / JSON        ┌──────────────────────┐
│  App Flutter (app/)      │  ───────────────────────► │  BOOKIA API          │
│  presentation → domain   │   Authorization: Bearer   │  Express + MongoDB   │
│           ↑              │                           │  (BOOKIA-S/BookiaAPI)│
│          data            │ ◄───────────────────────  │  servicio en Docker  │
└──────────────────────────┘                           └──────────────────────┘
```

La API **no se programa en este repositorio**: se levanta como servicio independiente con Docker y la app solo la consume por HTTP. Las reglas de negocio (stock, reservas, roles, auditoría) viven en la API y la app no las duplica.

## Capas y regla de dependencia

```
presentation ──► domain ◄── data
```

| Capa | Contenido | Puede importar |
| --- | --- | --- |
| `domain/` | Entidades, interfaces de repositorio y casos de uso | Solo Dart puro y otras clases de `domain/` |
| `data/` | DTO (`fromJson`), datasources remotos y locales, mappers e implementaciones `*_repository_impl.dart` | `domain/`, `core/`, Dio, Hive |
| `presentation/` | Pages (vista), widgets y controllers (ViewModel = `Notifier` / `AsyncNotifier` de Riverpod) | `domain/` y `core/` mediante providers |

Reglas que se derivan (IDs de la Constitución):

- **ARQ-01:** `domain/` no importa `package:flutter`, `dio`, `hive_ce` ni nada de `data/` o `presentation/`.
- **ARQ-02:** la vista nunca llama a Dio ni a un datasource; los controllers dependen de abstracciones de `domain/`.
- **ARQ-04:** una feature no importa archivos internos de otra; lo compartido se mueve a `core/`.
- **ARQ-05:** los errores cruzan capas como `Failure` (clase *sealed*), nunca como `DioException`.
- **ARQ-06:** ningún archivo pasa de 300 líneas.

## Estructura de carpetas

```
app/
├── lib/
│   ├── main.dart
│   ├── app/            # App, router (go_router), shell con barra inferior, tema, deep links de push
│   ├── core/           # Lo compartido entre features
│   │   ├── config/     #   configuración (API_BASE_URL por --dart-define)
│   │   ├── di/         #   providers globales (ApiClient, TokenStorage, …)
│   │   ├── error/      #   Failure (sealed) y FailureFactory
│   │   ├── network/    #   ApiClient + interceptores
│   │   ├── storage/    #   TokenStorage sobre flutter_secure_storage
│   │   ├── session/    #   estado de la sesión
│   │   ├── location/   #   LocationService (Facade sobre geolocator)
│   │   ├── notifications/ # PushService (Facade sobre FCM)
│   │   └── …           #   alerts, covers, favorites, offers, preferences, reservations, utils, widgets
│   └── features/
│       ├── auth/  books/  home/  notifications/  onboarding/  profile/
│       ├── reservations/  scanner/  search/  splash/  staff/  stores/
│       └── <feature>/{data,domain,presentation}
├── test/               # unitarias y de widget (app/, core/, features/, helpers/)
└── integration_test/   # flujos de punta a punta
```

## Estado e inyección de dependencias (Riverpod)

| Uso | Herramienta | Ejemplo en el código |
| --- | --- | --- |
| ViewModel con datos remotos | `AsyncNotifier` | `StoreDetailController`, `MyReservationsController` |
| ViewModel con estado local | `Notifier` | `SelectedStore` (mapa) |
| Inyección de dependencias | `Provider` | `favoritesRepositoryProvider` devuelve `FavoritesRepositoryImpl` |
| Providers globales | `core/di/providers.dart` | `apiBaseUrlProvider`, `tokenStorageProvider`, `dioProvider` |
| Providers de cada feature | `features/<feature>/presentation/providers.dart` | |
| Pruebas | `ProviderContainer(overrides: [...])` + `mocktail` | Se reemplaza el repositorio por un mock |

Reglas de uso:

- La vista solo lee estado (`ref.watch`) y llama métodos del controller; no contiene lógica de negocio.
- Cada pantalla pinta los tres estados de `AsyncValue`: carga, error y datos.

> **Nota de implementación.** ADR-002 contemplaba `riverpod_annotation`, `riverpod_generator` y `freezed` con `build_runner`. La implementación final usa `flutter_riverpod` sin generación de código: los providers y Notifiers están escritos a mano y los DTO tienen su `fromJson` manual. El `pubspec.yaml` no incluye esos paquetes de generación.

## Red: `ApiClient` e interceptores

Toda petición pasa por `core/network/api_client.dart`. La URL base llega por `--dart-define=API_BASE_URL` y nunca está escrita en el código. Dio encadena tres interceptores (Chain of Responsibility):

```
AuthInterceptor  →  LoggingInterceptor  →  ErrorInterceptor
(agrega Bearer)     (registro en debug)    (DioException → Failure)
```

- `AuthInterceptor` agrega `Authorization: Bearer <token>`. Si la API responde 401, borra el token y deja la sesión como visitante.
- `ErrorInterceptor` usa `FailureFactory` para convertir el error HTTP en un `Failure`:

| HTTP | `Failure` |
| --- | --- |
| 400 | `ValidationFailure` |
| 401 | `UnauthorizedFailure` (se borra el token y se va al login) |
| 403 | `ForbiddenFailure`; con `code: PASSWORD_CHANGE_REQUIRED`, `PasswordChangeRequiredFailure` |
| 404 | `NotFoundFailure` |
| 409 | `ConflictFailure` |
| 429 | `RateLimitFailure` |
| 500 / sin red | `ServerFailure` / `NetworkFailure` |

## Patrones de diseño y dónde viven

| ID | Patrón | Ubicación |
| --- | --- | --- |
| PAT-01 | Repository | `features/*/domain/repositories/*_repository.dart` + `features/*/data/repositories/*_repository_impl.dart` |
| PAT-02 | MVVM | `features/*/presentation/controllers/` + `pages/` |
| PAT-03 | Provider / DI | `core/di/providers.dart` y `features/*/presentation/providers.dart` |
| PAT-04 | Singleton | `ApiClient`, `TokenStorage`, `PushService` expuestos por providers de vida larga |
| PAT-05 | Factory | `*Dto.fromJson(...)` en `data/dto/`; `FailureFactory` en `core/error/` |
| PAT-06 | Observer | `ref.watch` / `ref.listen`; stream de mensajes de FCM en `PushService` |
| PAT-07 | Adapter (Mapper) | `features/*/data/mappers/*_mapper.dart` (DTO → entidad); `TypeAdapter` de Hive para la caché de búsquedas |
| PAT-08 | Chain of Responsibility | `core/network/interceptors/` |
| PAT-09 | Strategy | `features/search/domain/sort/sort_strategy.dart`: `SortByTitle`, `SortByPrice`, `SortByDistance` |
| PAT-10 | State | `features/reservations/domain/entities/reservation_status.dart` (*sealed*: `Pending`, `Confirmed`, `Delivered`, `Cancelled`, `Expired`) |
| PAT-11 | Facade | `core/location/location_service.dart`, `core/notifications/push_service.dart` |
| PAT-12 | Middleware | En la API (`requireAuth`, `requireRole`). La app lo hereda, no lo implementa |

### Estados de una reserva (PAT-10)

| Estado en la API | Clase en la app | Lector puede | Staff puede |
| --- | --- | --- | --- |
| `pendiente` | `Pending` | Cancelar | Confirmar, entregar, rechazar |
| `confirmada` | `Confirmed` | Cancelar | Entregar, rechazar |
| `entregada` | `Delivered` | — | — |
| `cancelada` | `Cancelled` | — | — |
| `vencida` | `Expired` | — | — |

Una reserva es de 1 a 5 ejemplares y vence 48 horas después (`expires_at`). Reservar descuenta existencias al instante; cancelar o vencer las devuelve.

## Paquetes principales

`flutter_riverpod`, `go_router`, `dio`, `flutter_secure_storage`, `hive_ce`, `google_maps_flutter`, `geolocator`, `mobile_scanner`, `qr_flutter`, `firebase_core`, `firebase_messaging`, `url_launcher`, `intl`; en pruebas, `mocktail` e `integration_test`. Cualquier paquete fuera de la lista aprobada de la Constitución (§2.2) se consulta antes de agregarlo.

## Seguridad

| ID | Regla |
| --- | --- |
| SEG-01 | El token se guarda solo en `flutter_secure_storage` (Keychain / Keystore), nunca en Hive ni en preferencias |
| SEG-02 | Fuera del entorno local, toda comunicación con la API es HTTPS (el workflow de release rechaza una URL que no sea https pública) |
| SEG-04 | La ubicación solo se usa para ordenar por distancia y trazar rutas |
| SEG-05 | Aviso de privacidad accesible desde Perfil |
| COD-06 | Nada de secretos en el código: URL por `--dart-define`, archivos de Firebase y `.env` fuera de Git |

## Decisiones de arquitectura (ADR)

| ADR | Decisión | Estado | Alternativas descartadas |
| --- | --- | --- | --- |
| [ADR-001](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/docs/adr/ADR-001-architecture.md) | Clean Architecture *feature-first* + MVVM | Aceptado (2026-11-05) | Capas globales, sin capas, MVC/GetX |
| [ADR-002](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/docs/adr/ADR-002-state-management.md) | Riverpod para estado y DI | Aceptado (2026-11-05) | `provider`, `flutter_bloc`, GetX, `setState` |

Motivos principales de ADR-001: cinco personas trabajan en paralelo, y organizar por feature reduce los conflictos de merge y deja claro quién es dueño de cada pantalla; además `domain/` y `data/` se prueban sin Flutter ni red. Motivos de ADR-002: una sola herramienta resuelve estado, DI, singletons y observer, y `AsyncValue` obliga a manejar carga y error en cada pantalla.
