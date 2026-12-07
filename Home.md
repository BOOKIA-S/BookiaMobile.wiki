# BOOKIA Móvil

App **Flutter** (Android e iOS) que muestra qué librerías y papelerías de Huauchinango, Puebla, tienen cada libro, a qué precio y con cuántas existencias, y permite **apartarlo** para recogerlo y pagarlo en la tienda.

Es el proyecto de equipo de la materia **Desarrollo de Aplicaciones Móviles 2** (TecNM Huauchinango). La app es un cliente más de la API REST de BOOKIA, la misma que usa la versión web.

> **Versión actual:** `1.0.1+5` (ver [[Releases y CHANGELOG]]).

## Qué puede hacer cada usuario

| Perfil | Rol en la API | Qué hace en la app |
| --- | --- | --- |
| Visitante | sin sesión | Busca, escanea el ISBN, ve fichas de libros y librerías y el mapa. No necesita cuenta |
| Lector | `reader` | Lo anterior, más reservar, favoritos, "Avísame cuando llegue" y perfil |
| Encargado de tienda | `store_owner` | Confirma o rechaza reservas, entrega con QR y edita precio y existencias **de su tienda** |
| Administrador | `admin` | Lo mismo que el encargado, en todas las tiendas |

## Equipo y dueños por pantalla

| Integrante | Rol | Pantallas |
| --- | --- | --- |
| Jaime de Jesús Fuentes Cruz | Líder técnico y DevOps: administrador de GitHub, Docker, CI/CD, DORA y la API | 01 Splash · 02 Permiso de ubicación · 13 Notificaciones push |
| Elizabeth de la Cruz Ramírez | Core de la app y búsqueda (proyecto Flutter, tema, rutas, red) | 03 Inicio · 04 Resultados · 05 Filtros |
| Ángel de Jesús Torres Temporal | Libros, escáner y documentación técnica (SPECS, ADR, uso de la API) | 06 Escanear ISBN · 07 Ficha de libro · 12 Mis reservas |
| Karol Hernán López Ortega | Librerías, mapa y panel de tienda (README, CONTRIBUTING) | 08 Mapa · 09 Ficha de librería · 16 Panel de tienda · 17 Editar oferta |
| Andrés Alvarado Lazcano | Cuentas, reservas y calidad (plan de calidad, guía de GitHub, estadísticas) | 10 Reservar · 11 Reserva lista (QR) · 14 Login / registro · 15 Perfil |

El rol indica a quién se le pregunta primero sobre un tema; todos programan pantallas, escriben pruebas y redactan bitácoras.

## Las 17 pantallas

| # | Pantalla | Endpoints principales |
| --- | --- | --- |
| 01 | Splash | `GET /auth/me` |
| 02 | Permiso de ubicación | — (`geolocator`) |
| 03 | Inicio | `GET /books`, `GET /books/filters`, `GET /stores/near` |
| 04 | Resultados | `GET /books?q=&page=` |
| 05 | Filtros | `GET /books/filters`, `GET /stores` |
| 06 | Escanear ISBN | `GET /books?isbn=` |
| 07 | Ficha de libro | `GET /books/:id`, `/favorites`, `/alerts` |
| 08 | Mapa de librerías | `GET /stores/near` |
| 09 | Ficha de librería | `GET /stores/:id` |
| 10 | Reservar | `POST /reservations` |
| 11 | Reserva lista (QR) | `GET /reservations/mine` |
| 12 | Mis reservas | `GET /reservations/mine`, `PATCH /reservations/:id/cancel` |
| 13 | Notificaciones push | `POST /devices`, `DELETE /devices/:token` |
| 14 | Login / registro | `POST /auth/login`, `POST /auth/register` |
| 15 | Perfil | `GET/PATCH /auth/me`, `PATCH /auth/password` |
| 16 | Panel de tienda | `GET /reservations/manage`, `PATCH /reservations/:id/status` |
| 17 | Editar oferta | `PUT /offers/:id` |

**Navegación:** barra inferior con **Inicio · Buscar · Mapa · Reservas · Perfil**. Las rutas que requieren lector (10, 11, 12, 15) redirigen al login si no hay sesión. El acceso staff (16, 17) entra desde el login con "Acceso staff".

## Repositorios

| Repositorio | Qué contiene |
| --- | --- |
| [BOOKIA-S/BookiaMobile](https://github.com/BOOKIA-S/BookiaMobile) | Esta app Flutter, Docker para levantar la API, CI/CD y documentación |
| [BOOKIA-S/BookiaAPI](https://github.com/BOOKIA-S/BookiaAPI) | API REST (Express + MongoDB). Aquí **solo se consume**; su contrato está en `API_CONTRACT.md` |
| [BOOKIA-S/BookiaWeb](https://github.com/BOOKIA-S/BookiaWeb) | Versión web de BOOKIA (React + Vite), cliente de la misma API |

## Documentos del repositorio

| Documento | Para qué |
| --- | --- |
| [`docs/CONSTITUTION.md`](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/docs/CONSTITUTION.md) | Reglas obligatorias: arquitectura, patrones, Git, Docker, CI/CD, métricas, seguridad y pruebas |
| [`docs/SPECS.md`](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/docs/SPECS.md) | Especificación y criterios de aceptación de las 17 pantallas |
| [`docs/API_USAGE.md`](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/docs/API_USAGE.md) | Endpoints que usa la app, formato, estados de reserva y errores |
| [`docs/adr/`](https://github.com/BOOKIA-S/BookiaMobile/tree/develop/docs/adr) | Decisiones de arquitectura (ADR-001 y ADR-002) |
| [`docs/PLAN.md`](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/docs/PLAN.md) | Calendario, reparto de commits por integrante y bitácoras |
| [`docs/QUALITY.md`](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/docs/QUALITY.md) | Plan de calidad: métricas CAL, DORA y equidad |
| [`docs/GUIA_GITHUB.md`](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/docs/GUIA_GITHUB.md) y [`CONTRIBUTING.md`](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/CONTRIBUTING.md) | Flujo de ramas, commits y Pull Requests |
| [`CHANGELOG.md`](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/CHANGELOG.md) | Cambios por versión |

## Páginas de esta wiki

1. [[Arquitectura]]
2. [[Cómo correr el proyecto]]
3. [[Flujo de trabajo Git]]
4. [[CI-CD y Docker]]
5. [[Releases y CHANGELOG]]
6. [[Métricas DORA]]

Licencia: [MIT](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/LICENSE).
