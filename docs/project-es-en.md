# European Recruitment Intelligence — CMS draft
Autor / Author: Joaquín Ferraro Gutiérrez
Categoría propuesta / Proposed category: Data Engineering
Slug: european-recruitment-intelligence
Estado: borrador / draft. Fecha: asignar al publicar.

## ES — Título
European Recruitment Intelligence | Ingeniería de datos aplicada al scouting

### Resumen para tarjeta
Sistema reproducible de procesamiento de datos futbolísticos y preselección ofensiva, con Python, SQLite y un dashboard bilingüe que permite ajustar criterios, comparar perfiles y exportar candidatos.

### Contenido
## Del dato a la decisión deportiva
El proyecto explora cómo automatizar la preparación de datos de rendimiento para apoyar la fase inicial de captación. Es un desarrollo personal independiente del Sevilla FC. La herramienta utiliza cuatro exportaciones históricas atribuidas a FBref, con permiso de reutilización confirmado por el titular del portfolio y temporadas pendientes de confirmación documental.

## Arquitectura y calidad del dato
Un pipeline en Python detecta encabezados, normaliza tipos, conserva valores ausentes y consolida registros de varios clubes mediante una identidad aproximada. Recalcula tasas por 90 minutos desde los totales y conserva la trazabilidad de origen. SQLite almacena los registros por club y los perfiles agregados; los controles verifican unicidad, conservación de minutos y goles y límites de puntuación.

## Modelo de preselección
La evaluación se limita a delanteros y centrocampistas con al menos 900 minutos y métricas esperadas completas. Los percentiles de npxG/90 y xA/90 se calculan dentro de cada competición, temporada y posición principal. El índice pondera amenaza goleadora y creación (70/30 para delanteros, 40/60 para centrocampistas por defecto). Los pesos son ajustables e ilustrativos, no estimados mediante aprendizaje automático.

## Casos de uso
Un scout puede priorizar amenaza goleadora en delanteros o creación en centrocampistas, limitar la edad a 23 años inclusive, comparar hasta tres perfiles y exportar una shortlist. Los filtros no alteran las cohortes de referencia. El dashboard histórico permite reproducir estas operaciones con perfiles reales.

## Alcance y próximos pasos
El índice no predice éxito futuro ni mide calidad global. No ajusta la fuerza de las ligas y carece de contexto defensivo, progresión, vídeo, contratos y tracking. La preselección debe complementarse con observación y análisis contextual. El código se separa de los datos para facilitar la reproducibilidad y respetar los derechos de terceros.

## EN — Title
European Recruitment Intelligence | Data Engineering for Football Scouting

### Card summary
A reproducible football data processing and attacking screening system built with Python, SQLite and a bilingual dashboard for adjusting criteria, comparing profiles and exporting recruitment shortlists.

### Content
## From data to sporting decisions
This personal project explores how automated performance data preparation can support initial recruitment screening. It is independent of Sevilla FC. The tool uses four historical exports attributed to FBref, with reuse permission confirmed by the portfolio owner and seasons awaiting documentary confirmation.

## Architecture and data quality
A Python pipeline detects headers, normalises data types, preserves missing values and consolidates multi-club records using an approximate identity key. Per-90 rates are recalculated from totals and source traceability is retained. SQLite stores club-level records and aggregated profiles; checks verify uniqueness, conservation of minutes and goals, and score bounds.

## Screening model
The assessment covers forwards and midfielders with at least 900 minutes and complete expected metrics. Percentiles for npxG/90 and xA/90 are calculated within each competition, season and primary position. The index weights goal threat and chance creation (70/30 for forwards and 40/60 for midfielders by default). These adjustable weights are illustrative heuristics, not machine-learned estimates.

## Use cases
A scout can prioritise goal threat in forwards or chance creation in midfielders, restrict age to 23 or younger, compare up to three profiles and export a shortlist. Filters do not change reference cohorts. The historical dashboard reproduces these operations using real historical profiles.

## Scope and next steps
The index does not predict future success or measure overall player quality. It does not adjust for league strength and lacks defensive, progression, video, contract and tracking context. Screening should be supplemented by observation and contextual analysis. Code is separated from data to support reproducibility and respect third-party rights.

## Integration notes
- One CMS item with en-GB localisation; separate localised cover fields if text differs.
- Connect the project to Lab 05 and the lab back to the project; use existing CMS and responsive design.
- Reuse permission confirmed by portfolio owner; retain attribution and avoid distributing the original source files unnecessarily.
- Public GitHub URL and lab URL to be added only once created and tested. No placeholder links.
- Cover direction: dark teal #0B1518, lime #C0ED78, abstract data pipeline and football pitch, no real player names or logos; ES/EN title overlays if needed.
