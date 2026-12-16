# European Recruitment Intelligence | Football Intelligence

**V2 — proyecto de investigación y data engineering.** Los datos históricos se incluyen en la demostración con autorización de reutilización confirmada por el titular del portfolio; no se otorga una licencia adicional sobre los datos de terceros. No es un trabajo realizado para el Sevilla FC ni utiliza datos internos del club.

## Ejecutar
Python 3.10+; no requiere dependencias externas. Colocar los cuatro CSV de origen suministrados en una carpeta `data/` (no incluidos en el paquete).

```bash
python pipeline.py --input data --output output
```

Abrir `output/dashboard.html` en un navegador: funciona sin servidor. V2 añade filtros por nacionalidad, ordenación, ponderaciones FW/MF ajustables, comparador de hasta tres perfiles, selección de candidatos independiente de filtros/idioma durante la sesión y exportación separada de resultados o shortlist. El CSV conserva el índice original, el ajustado y los pesos. Los percentiles de referencia no se recalculan con los filtros. No es aún un dashboard Power BI ni una integración Framer.

## Fuentes y datos
- LaLiga: `fbref_laliga_19.csv`, `fbref_laliga21.csv`
- Premier League: `fbref_premier_19.csv`
- Ligue 1: `fbref_liga1_19.csv`
- Temporadas 2019/20 y 2020/21 inferidas por equipos, edades y nombres de fichero; confirmar metadatos de origen antes de publicar. No se incluyen los archivos Clasificacion.csv ni Clustering.csv en esta versión porque describen otros granos y variables.

## ETL y modelo
1. Detectar encabezado real y comprobar las 33 columnas, diferenciando totales de tasas por 90. Mantener la línea y fichero de origen para trazabilidad. Convertir tipos; mantener nulos; no usar la columna de tasas redondeadas.
2. Identidad aproximada: slug del jugador + nacionalidad + año de nacimiento. Agregar por liga, temporada e identidad, sumar minutos y totales, guardar los clubes. Posición principal: primeros dos caracteres del registro con más minutos. No es un identificador global fiable.
3. Recalcular tasas desde los totales (por 90 minutos). Si falta cualquier total de una métrica, su agregado es nulo. Conservar tanto registros por club como agregados.
4. Cohortes FW/MF con >=900 minutos y npxG/xA no nulos, por liga, temporada y posición. Percentil de rango medio: 100*(número inferior + 0.5*número igual)/N. Índice: FW = 70% percentil npxG/90 + 30% percentil xA/90; MF = 40% + 60%. Ponderaciones heurísticas; no entrenadas ni validadas. La edad máxima 23 es filtro de exploración, no condición de la cohorte. Sin ajuste de fuerza de liga.
5. Exportar CSV normalizados y SQLite; generar informe de calidad y dashboard HTML autónomo.

## Resultados verificados
2.216 registros por club; 2.172 perfiles jugador-liga-temporada; 44 grupos multi-club; 3 perfiles sin métricas esperadas completas; 1.286 perfiles con >=900 min; 695 perfiles ofensivos puntuados; 220 perfiles de edad <=23. No representan 220 personas únicas, pues pueden repetirse en temporadas o ligas.

## SQLite
Tablas `source_stints`, `player_seasons`, `sources`; vista `u23_shortlist`. Ejemplo:
```sql
SELECT player, clubs, season, minutes, npxg_90, xa_90, score
FROM u23_shortlist
WHERE league = 'LaLiga' AND season = '2020/21' AND position = 'FW'
ORDER BY score DESC, minutes DESC;
```

## Limitaciones
Histórico, no recomendación de fichaje actual. Datos de producción ofensiva, no evaluación integral: faltan progresión, defensa, tracking, contexto táctico, lesiones, contratos, nivel de liga y vídeo. Las tasas pueden ser inestables con pocos minutos. Los percentiles son relativos al contexto observado. No comparar como niveles absolutos entre competiciones ni roles. Confirmar derechos de uso del proveedor y del máster, temporadas y definiciones originales de métricas antes de difusión. Las temporadas están inferidas a partir de las exportaciones; requieren confirmación documental. La demostración contiene datos históricos y no otorga derechos adicionales sobre ellos.

## Verificación V2
Pruebas automatizadas con Chromium/Playwright: integridad SQLite, conteos iniciales, filtros, orden, ponderaciones, fichas, comparación, guardado de candidatos, exportaciones CSV, idioma y desbordamiento horizontal en móvil. Ejecutar `python test_dashboard.py` tras instalar Playwright y Chromium (ruta configurable con `CHROMIUM_PATH`). El test carga el HTML en memoria porque el entorno de ejecución bloquea la navegación file://. No incluye una evaluación deportiva externa ni pruebas sobre Framer.

Los 220 registros U23 corresponden a 195 identidades aproximadas distintas; no son necesariamente 220 jugadores únicos. Los pesos configurables son hipótesis exploratorias, no un modelo predictivo.

## Public dashboard
The standalone historical-data dashboard is in `docs/index.html`. Source CSV files are not included here. Historical exploratory screening only; not current recruitment advice. Attribution: FBref exports supplied through Sports Data Campus.
