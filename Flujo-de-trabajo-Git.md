# Flujo de trabajo Git

Resumen operativo de cómo se trabaja con ramas, commits y Pull Requests en BookiaMobile. Las reglas completas están en `docs/CONSTITUTION.md` §6, [`CONTRIBUTING.md`](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/CONTRIBUTING.md) y [`docs/GUIA_GITHUB.md`](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/docs/GUIA_GITHUB.md).

## Principios

- **1 PR = 1 commit.** Cada Pull Request lleva un solo commit con un solo propósito.
- **Ramas cortas desde `develop`.** Todo el trabajo sale de `develop` y vuelve a `develop` por PR. Vida máxima de una rama de trabajo: 3 días.
- **`main` solo recibe releases** (`release/vX.Y.Z`) y, si hiciera falta, `hotfix/*`.
- **Conventional Commits en inglés**, validados por la CI.
- **Merge commit, nunca squash:** así se conserva cada commit pequeño y su autor (VER-07).
- **Nadie aprueba su propio PR.**

## Roles

| Rol | Quién | Puede | No puede |
| --- | --- | --- | --- |
| Administrador | Jaime de Jesús Fuentes Cruz | Configurar el repo, revisar, aprobar y fusionar PR, resolver conflictos, crear `release/*`, `hotfix/*`, tags y releases; Docker, CI/CD y la API | Aprobar su propio PR |
| Colaborador | Elizabeth, Ángel, Karol y Andrés | Crear su rama desde `develop`, hacer commits, subir su rama y abrir PR hacia `develop`; aprobar los PR de Jaime cuando le toque | Push a `main` o `develop`, fusionar, crear tags o releases, cambiar `.github/`, `docker/` o `docker-compose.yml` |

Los PR de Jaime los aprueba el integrante que redacta la bitácora de esa semana.

## Ramas (GitFlow simplificado)

```mermaid
gitGraph
  commit id: "inicio"
  branch develop
  checkout develop
  branch feature
  checkout feature
  commit id: "feat(books)"
  checkout develop
  merge feature
  branch release
  checkout release
  commit id: "chore(release)"
  checkout main
  merge release tag: "v1.0.0"
  checkout develop
  merge main id: "back-merge"
```

| Rama | Propósito | Sale de | Se integra en |
| --- | --- | --- | --- |
| `main` | Código liberado; cada merge es un release con tag | — | — |
| `develop` | Integración | `main` | `main` (por `release/*`) |
| `feature/<issue>-<slug>` | Una funcionalidad o pantalla | `develop` | `develop` |
| `fix/<issue>-<slug>` | Corrección no urgente | `develop` | `develop` |
| `docs/<slug>`, `chore/<slug>`, `ci/<slug>`, `build/<slug>`, `style/<slug>` | Documentación, mantenimiento, pipelines, dependencias, estilo | `develop` | `develop` |
| `release/vX.Y.Z` | Congelar `develop` y preparar el release (solo versión y CHANGELOG) | `develop` | `main` |
| `hotfix/<issue>-<slug>` | Corrección urgente de un release; cuenta para DORA | `main` | `main` y `develop` |

Los nombres van en minúsculas, con guiones y en inglés. Ejemplo: `feature/23-book-detail`.

## Commits: Conventional Commits

Formato: `tipo(alcance): descripción en imperativo`, en inglés. En el cuerpo, `Refs #<issue>`.

```bash
git commit -m "feat(books): add book detail screen with store comparison" -m "Refs #23"
```

| Tipo | Para qué |
| --- | --- |
| `feat` | Funcionalidad nueva |
| `fix` | Corrección |
| `test` | Pruebas |
| `docs` | Documentación |
| `refactor` | Cambio interno sin cambiar comportamiento |
| `style` | Formato o estilo visual |
| `perf` | Rendimiento |
| `build` | Docker y dependencias |
| `ci` | Workflows |
| `chore` | Mantenimiento (incluye `chore(release)`) |
| `revert` | Revertir un commit |

**Alcance:** la feature (`search`, `books`, `stores`, `staff`, `auth`, `reservations`, …) o el módulo (`core`, `network`, `docker`, `ci`, `release`, `dora`).

| ID | Regla |
| --- | --- |
| VER-01 | Todo commit sigue Conventional Commits; lo valida `commitlint` en la CI |
| VER-02 | *Small commits*: un solo propósito y ~150 líneas como máximo (sin generados ni `pubspec.lock`) |
| VER-03 | Cada quien hace commits con su propia cuenta de GitHub (`git config user.email`) |
| VER-04 | Cada commit compila y pasa las pruebas existentes |
| VER-05 | PR enlazado a un issue (`Closes #n`), con la plantilla llena, ~400 líneas como máximo |
| VER-07 | Squash merge prohibido |
| VER-08 | `git push --force` prohibido en `main` y `develop` |
| VER-09 | Solo el administrador crea `release/*`, `hotfix/*`, tags y releases |

### Validación automática

El workflow `commitlint` corre en cada PR y revisa dos cosas: los mensajes de todos los commits (`@commitlint/config-conventional` con la lista de tipos de arriba) y el **título del PR**. La configuración está en `commitlint.config.mjs`:

- Ignora los commits de Dependabot, cuyos cuerpos traen notas de versión con líneas largas.
- Ignora tres commits heredados que se hicieron desde la interfaz web y ya están en la historia (`f2314d5`, `16687a0`, `d0730b0`); la historia no se reescribe.

## Paso a paso de un PR

```bash
# 1. Partir de develop actualizado
git checkout develop
git pull --ff-only origin develop
git checkout -b feature

# 2. Programar y verificar
cd app && dart format . && flutter analyze && flutter test && cd ..

# 3. Commit (solo los archivos de tu tarea)
git add app/lib/features/books app/test/features/books
git diff --cached
git commit -m "feat(books): add book detail screen with store comparison" -m "Refs #23"

# 4. Subir la rama
git push -u origin feature
```

5. En GitHub, **Compare & pull request** con **base `develop`** (nunca `main`).
6. Título del PR = mensaje del commit. Llenar la plantilla: qué cambia, `Closes #23`, ID del Plan, pantallas, evidencia (captura o GIF si cambia la interfaz) y la lista de revisión.
7. Esperar la revisión. Si hay cambios pedidos, se corrigen en la misma rama y se vuelve a hacer `git push`.
8. Jaime fusiona con **Create a merge commit**. Después:

   ```bash
   git checkout develop && git pull origin develop && git branch -d feature
   ```

### Lista de revisión de la plantilla de PR

- Commits pequeños en Conventional Commits, con cuenta propia (VER-01 a VER-03).
- `flutter analyze` sin avisos y `dart format .` aplicado (COD-04).
- `flutter test` en verde y pruebas de lo nuevo (PRU-01, PRU-02).
- `domain/` no importa Flutter, Dio, Hive ni `data/` (ARQ-01); la vista no llama a Dio (ARQ-02); errores como `Failure` (ARQ-05).
- Ningún archivo de más de 300 líneas (ARQ-06).
- Sin secretos ni `.env` (COD-06, DOC-04).
- Patrones aplicados y su archivo.

## Releases

1. Crear `release/vX.Y.Z` desde `develop` con **un solo commit**: `chore(release): bump version to X.Y.Z and update CHANGELOG` (versión en `app/pubspec.yaml` y entrada en `CHANGELOG.md`).
2. Abrir el PR `release/vX.Y.Z` → `main` y fusionarlo con merge commit.
3. Crear el tag `vX.Y.Z` sobre `main` (*Releases → Draft a new release*). El workflow `release` compila el APK, publica la imagen de la API y crea el GitHub Release.
4. *Back-merge* de `main` a `develop` con merge commit.

El detalle de cada versión está en [[Releases y CHANGELOG]] y el pipeline en [[CI-CD y Docker]].

## Issues, etiquetas y tablero

- Un issue por tarea, con etiquetas `type:*`, `area:*`, `screen:01`…`screen:17` y `prio:A/M/B`, asignado a un integrante y a un milestone (`S01`…`S04`).
- Plantillas de issue: `bug`, `feature` e `incident` (los `incident` alimentan el MTTR de [[Métricas DORA]]).
- `CODEOWNERS` asigna revisor por carpeta; `.github/`, `docker/` y `docker-compose.yml` solo los revisa el administrador.
- Como los PR van a `develop` y no a la rama por defecto, `Closes #n` no cierra el issue automáticamente al fusionar; se cierra a mano.

## Prohibido

- `git push` directo a `main` o `develop`.
- `git push --force`.
- Fusionar PR, crear tags o releases (salvo el administrador).
- Cambiar `.github/`, `docker/` o `docker-compose.yml` sin pedirlo al administrador.
- Subir `.env` o cualquier secreto.
- Copiar código de la API dentro de `app/`.

## Si algo sale mal

| Situación | Qué hacer |
| --- | --- |
| `rejected ... (fetch first)` al hacer push | `git pull origin <tu-rama>` y repetir `git push` |
| El PR dice **This branch has conflicts** | No resolverlo a ciegas: avisar al administrador con el enlace del PR |
| Commit en `develop` por error (antes del push) | `git branch <nueva-rama>`, `git reset --hard origin/develop` y `git checkout <nueva-rama>` |
| Falla `commitlint` | Corregir el mensaje con `git commit --amend -m "..."` si aún no se hizo push; si ya se hizo, avisar al administrador |
| Falla otro check de la CI | Correr en local lo mismo que la CI, corregir y hacer push |
| Hace falta un endpoint o campo que la API no tiene | No inventarlo: avisar al administrador, que cambia la API en su repositorio |
