# Métricas DORA

Las cuatro métricas DORA miden qué tan rápido y qué tan estable entrega el equipo. En BookiaMobile se calculan de forma automática con el workflow `dora` y quedan registradas en [`docs/DORA.md`](https://github.com/BOOKIA-S/BookiaMobile/blob/develop/docs/DORA.md). Las definiciones operativas están en `docs/QUALITY.md` §2 y las metas en `docs/CONSTITUTION.md` §9.1.

## Qué cuenta como despliegue

Un **GitHub Release publicado desde `main`** con su APK y la imagen Docker de la API (supuesto S-3 de la Constitución). Un merge, un tag sin artefactos o un servicio corriendo en local **no** cuentan. Si en el futuro hay un servidor público, se agrega un job de despliegue y las métricas se miden contra él.

## Definiciones y metas

| Métrica | Cómo se calcula | Meta |
| --- | --- | --- |
| Frecuencia de despliegue | Releases publicados por semana | ≥ 1 por semana |
| Tiempo de entrega de cambios | Para cada PR incluido en un release: fecha del release menos fecha de su primer commit. Se reporta la **mediana** | < 7 días (meta interna: PR abierto → fusionado en < 48 h) |
| Tasa de fallo de cambios | Releases que necesitaron `hotfix/*` o `revert` ÷ releases totales × 100 | ≤ 15 % |
| Tiempo de recuperación (MTTR) | Apertura → cierre de issues con la etiqueta `incident`, en horas. `docs/QUALITY.md` lo define como media; `scripts/dora.sh` reporta la **mediana** | < 24 h |

Si no hay releases, incidentes o PR liberados, la métrica queda **no calculable**, nunca en 0. Un `fix` no se cuenta como incidente si no hay un issue `incident` que lo respalde.

## Cómo se generan

```mermaid
flowchart LR
  A["Viernes 21:00 (Puebla)<br/>o ejecución manual"] --> B["workflow dora"]
  B --> C["scripts/dora.sh<br/>API de GitHub + historial de Git"]
  C --> D["docs/DORA.md"]
  D --> E["PR a develop"]
  C --> F["Resumen de la ejecución"]
```

1. El workflow `dora` corre cada viernes a las 21:00 (hora de Puebla) y también a mano desde *Actions → dora → Run workflow*.
2. `scripts/dora.sh` lee releases, tags, PR fusionados e issues `incident` con la API de GitHub y el historial de `main` y `develop`.
3. Escribe `docs/DORA.md` (resumen, tabla por semana, tabla por release y PR pendientes de liberar) y lo propone en un PR a `develop` desde una rama `docs/dora-AAAA-MM-DD`.
4. El archivo **no se edita a mano**.

Para correrlo en local hacen falta `gh` (con sesión iniciada), `jq` y un clon con los tags descargados:

```bash
bash scripts/dora.sh --repo BOOKIA-S/BookiaMobile
```

## Último resultado registrado

Generado el **2026-12-05** (rama `docs/dora-2026-12-05`), sobre cuatro semanas de proyecto (S01 a S04):

| Métrica | Valor | Meta | Estado | Base |
| --- | --- | --- | --- | --- |
| Frecuencia de despliegue | 0.5 releases/semana | ≥ 1 por semana | ❌ no cumple | 2 releases en 4 semanas |
| Tiempo de entrega de cambios | 7.9 días | < 7 días | ❌ no cumple | 49 PR ya liberados |
| Tasa de fallo de cambios | 0 % | ≤ 15 % | ✅ cumple | 0 de 2 releases con hotfix o revert |
| Tiempo de recuperación (MTTR) | no calculable | < 24 h | — | 0 incidentes cerrados |

### Por semana

| Semana | Fechas | Releases | PR fusionados en `develop` |
| --- | --- | --- | --- |
| S01 | 11-02 a 11-08 | 0 | 13 |
| S02 | 11-09 a 11-15 | 1 | 14 |
| S03 | 11-16 a 11-22 | 0 | 13 |
| S04 | 11-23 a 11-29 | 0 | 10 |

### Por release

| Release | Publicado (UTC) | PR incluidos | Mediana de entrega | Hotfix o revert después |
| --- | --- | --- | --- | --- |
| `v0.2.0` | 2026-11-13 21:17 | 25 | 26.8 h | no |
| `v1.0.0` | 2026-11-30 17:44 | 24 | 12.5 días | no |

Al corte había 15 PR fusionados en `develop` todavía sin release; corresponden a v1.0.1 (ver [[Releases y CHANGELOG]]).

### Evolución

| Corte | Frecuencia | Tiempo de entrega | Tasa de fallo | MTTR |
| --- | --- | --- | --- | --- |
| 2026-11-24 | 0.3 / semana (1 release) | 26.8 h | 0 % | no calculable |
| 2026-12-05 | 0.5 / semana (2 releases) | 7.9 días | 0 % | no calculable |

## Lectura de los resultados

- **Frecuencia:** el Plan preveía un release por semana (`v0.1.0` a `v1.0.0`), pero solo se publicaron dos. S01 no tenía aún app que empaquetar y S03 se liberó junto con S04.
- **Tiempo de entrega:** `v0.2.0` quedó en 26.8 h de mediana, dentro de la meta. `v1.0.0` acumuló el trabajo de dos semanas (S03 y S04) y su mediana subió a 12.5 días, lo que lleva el valor global a 7.9 días. Liberar cada semana es la acción que corrige ambas métricas a la vez.
- **Tasa de fallo:** ningún release necesitó `hotfix` ni `revert`.
- **MTTR:** no se ha abierto ningún issue `incident`, así que no hay datos para calcularlo. La plantilla de issue `incident` está lista para registrar el primero.

## Métricas relacionadas

DORA se complementa con las métricas de calidad CAL-01 a CAL-12 de `docs/QUALITY.md`; las que la CI comprueba en cada PR son:

| ID | Métrica | Meta | Dónde se comprueba |
| --- | --- | --- | --- |
| CAL-01 | Cobertura en `domain/` y `data/` | ≥ 70 % | `app-ci` (falla debajo de la meta) |
| CAL-03 | Avisos del analizador | 0 | `app-ci` (`--fatal-infos --fatal-warnings`) |
| CAL-08 | Corridas de CI en verde | ≥ 90 % por semana | Historial de GitHub Actions |

La equidad del trabajo (EQ-01 y EQ-02) se mide con `scripts/commit-stats.sh`, que cuenta commits por integrante sin incluir merges.
