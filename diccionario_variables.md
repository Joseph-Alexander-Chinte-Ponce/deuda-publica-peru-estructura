# Diccionario de variables

**Tema N.º 86:** Estructura y sostenibilidad de la deuda pública peruana
**Estudiante:** Chinte Ponce, Joseph Alexander. Código 2024200494M
**Archivo descrito:** `datos_procesados/datos_procesados_2024200494M.csv` (104 filas, 27 columnas)
**Llave común:** `trimestre` (formato AAAATq, por ejemplo 2025T4). Ventana: 2000T1 a 2025T4 (104 trimestres).
**Fecha de corte:** 2025T4. Extracción: 21/11/2026 (BCRP y Banco Mundial); 21 y 22/11/2026 (MEF).

Cada tabla indica, para cada variable: nombre, definición, unidad de medida, frecuencia, fuente exacta y URL o endpoint de origen (numeral 2.4.1).

## Identificadores

| Variable | Definición | Unidad | Frecuencia | Fuente exacta | URL o endpoint |
|---|---|---|---|---|---|
| `trimestre` | Trimestre calendario (llave de unión) | AAAATq | Trimestral | Construida en `03_limpieza_datos.py` | No aplica |
| `anio` | Año del trimestre | Año | Trimestral | Construida en `03_limpieza_datos.py` | No aplica |
| `q` | Número de trimestre (1 a 4) | Entero | Trimestral | Construida en `03_limpieza_datos.py` | No aplica |

## Vía 1: API del BCRP

Fuente exacta: Banco Central de Reserva del Perú, BCRPData (API REST pública, sin clave).
Endpoint: `https://estadisticas.bcrp.gob.pe/estadisticas/series/api/{códigos}/json/2000-1/2025-4/esp` (series trimestrales) y `https://estadisticas.bcrp.gob.pe/estadisticas/series/api/PN01207PM/json/2000-1/2025-12/esp` (tipo de cambio mensual).

| Variable | Definición | Unidad | Frecuencia | Fuente exacta (serie BCRPData) | URL o endpoint |
|---|---|---|---|---|---|
| `deuda_publica_pbi` | Saldo de la deuda pública del sector público no financiero | % del PBI | Trimestral | BCRP, PN03432FQ | `.../series/api/PN03432FQ/json/2000-1/2025-4/esp` |
| `deuda_externa_pbi` | Deuda pública externa | % del PBI | Trimestral | BCRP, PN03433FQ | `.../series/api/PN03433FQ/json/2000-1/2025-4/esp` |
| `deuda_interna_pbi` | Deuda pública interna | % del PBI | Trimestral | BCRP, PN03442FQ | `.../series/api/PN03442FQ/json/2000-1/2025-4/esp` |
| `deuda_interna_lp_pbi` | Deuda interna de largo plazo | % del PBI | Trimestral | BCRP, PN03443FQ | `.../series/api/PN03443FQ/json/2000-1/2025-4/esp` |
| `deuda_interna_cp_pbi` | Deuda interna de corto plazo | % del PBI | Trimestral | BCRP, PN03469FQ | `.../series/api/PN03469FQ/json/2000-1/2025-4/esp` |
| `deuda_neta_pbi` | Deuda neta del sector público no financiero | % del PBI | Trimestral | BCRP, PN03481FQ | `.../series/api/PN03481FQ/json/2000-1/2025-4/esp` |
| `bonos_no_residentes_pbi` | Bonos globales y soberanos en poder de no residentes | % del PBI | Trimestral | BCRP, PN03484FQ | `.../series/api/PN03484FQ/json/2000-1/2025-4/esp` |
| `tc_promedio` | Tipo de cambio interbancario, promedio de los 3 meses del trimestre | S/ por US$ | Mensual, promediado a trimestral | BCRP, PN01207PM | `.../series/api/PN01207PM/json/2000-1/2025-12/esp` |

## Vía 1: API del Banco Mundial

Fuente exacta: Banco Mundial, API v2 (World Development Indicators e International Debt Statistics), pública y sin clave.
Endpoint: `https://api.worldbank.org/v2/country/PER/indicator/{indicador}?format=json&date=2000:2025`

| Variable | Definición | Unidad | Frecuencia | Fuente exacta (indicador) | URL o endpoint |
|---|---|---|---|---|---|
| `deuda_gob_central_pbi_bm` | Deuda total del gobierno central | % del PIB | Anual, asignada a los 4 trimestres del año | Banco Mundial, GC.DOD.TOTL.GD.ZS | `https://api.worldbank.org/v2/country/PER/indicator/GC.DOD.TOTL.GD.ZS?format=json&date=2000:2025` |
| `deuda_externa_ppg_musd_bm` | Stock de deuda externa pública y con garantía pública | Millones de US$ | Anual, asignada a los 4 trimestres del año | Banco Mundial, DT.DOD.DPPG.CD | `https://api.worldbank.org/v2/country/PER/indicator/DT.DOD.DPPG.CD?format=json&date=2000:2025` |
| `servicio_deuda_externa_ppg_musd_bm` | Servicio de la deuda externa pública y con garantía pública | Millones de US$ | Anual, asignada a los 4 trimestres del año | Banco Mundial, DT.TDS.DPPG.CD | `https://api.worldbank.org/v2/country/PER/indicator/DT.TDS.DPPG.CD?format=json&date=2000:2025` |
| `intereses_pct_ingresos_bm` | Pago de intereses | % de los ingresos del gobierno | Anual, asignada a los 4 trimestres del año | Banco Mundial, GC.XPN.INTP.RV.ZS | `https://api.worldbank.org/v2/country/PER/indicator/GC.XPN.INTP.RV.ZS?format=json&date=2000:2025` |

## Vía 2: scraping y descarga programática del MEF

Fuente exacta: Ministerio de Economía y Finanzas, Dirección General del Tesoro Público, boletines trimestrales «Reporte Trimestral: Análisis de la Deuda Pública Bruta», 2010T1 a 2025T4. Cada boletín se descarga en PDF y se parsea con pdfplumber (`02_scraping_web.py`).
Rutas de origen:
- Scraping del listado oficial del MEF en gob.pe: `https://www.gob.pe/institucion/mef/informes-publicaciones/tipos/2-boletin` (boletines desde el 30/06/2024; PDF en `https://cdn.www.gob.pe/uploads/document/file/...`).
- Descarga programática desde la URL oficial del MEF: `https://www.mef.gob.pe/contenidos/deuda_publ/documentos/Boletin_Deuda8_DDMMAAAA.pdf` (boletines del 31/03/2010 al 31/03/2024).

Entre 2000T1 y 2009T4 estas variables quedan vacías porque el MEF no publicó boletines en ese periodo. Por el bloqueo antibots del portal (ver `incidencias_fuente.md`) solo se obtuvieron 8 boletines: 2010T1 y 2024T2 a 2025T4; los demás trimestres quedan vacíos y no se imputan. La URL exacta de cada PDF está en `datos_crudos/mef_manifiesto_descargas.csv`.

| Variable | Definición | Unidad | Frecuencia | Fuente exacta (tabla del boletín) | URL o endpoint |
|---|---|---|---|---|---|
| `saldo_deuda_mef_mmsoles` | Saldo de la deuda pública bruta. Los boletines antiguos lo reportan en millones de US$; se convierte a soles con `tc_promedio` del mismo trimestre | Miles de millones de S/ | Trimestral | MEF, saldo de deuda bruta, fila Total | Rutas de origen indicadas arriba |
| `vida_media` | Plazo promedio que falta para pagar el principal | Años | Trimestral | MEF, saldo de deuda bruta, fila Total | Rutas de origen indicadas arriba |
| `duracion` | Duración (plazo promedio ponderado de los flujos) | Años | Trimestral | MEF, saldo de deuda bruta, fila Total | Rutas de origen indicadas arriba |
| `reprecio_medio` | Plazo promedio en que se fijan nuevas tasas | Años | Trimestral | MEF, saldo de deuda bruta, fila Total | Rutas de origen indicadas arriba |
| `costo_promedio` | Tasa equivalente en soles del portafolio de deuda | % anual | Trimestral | MEF, saldo de deuda bruta, fila Total | Rutas de origen indicadas arriba |
| `pct_soles` | Deuda en soles sobre el saldo total | % | Trimestral | MEF, saldo por moneda | Rutas de origen indicadas arriba |
| `pct_dolares` | Deuda en dólares sobre el saldo total | % | Trimestral | MEF, saldo por moneda | Rutas de origen indicadas arriba |
| `pct_euros` | Deuda en euros sobre el saldo total. Vacía cuando el boletín no separa los euros (p. ej. 2010T1, donde van dentro de "Otras") | % | Trimestral | MEF, saldo por moneda | Rutas de origen indicadas arriba |
| `pct_otras_monedas` | Deuda en yenes y otras monedas sobre el saldo total | % | Trimestral | MEF, saldo por moneda | Rutas de origen indicadas arriba |

## Variables derivadas (calculadas en 03_limpieza_datos.py)

| Variable | Cálculo | Unidad | Frecuencia | Fuente exacta | URL o endpoint |
|---|---|---|---|---|---|
| `participacion_externa_pct` | 100 × deuda_externa_pbi / deuda_publica_pbi | % del total | Trimestral | Calculada con series del BCRP | Endpoint del BCRP (arriba) |
| `participacion_cp_interna_pct` | 100 × deuda_interna_cp_pbi / deuda_interna_pbi | % de la deuda interna | Trimestral | Calculada con series del BCRP | Endpoint del BCRP (arriba) |
| `pct_moneda_extranjera` | 100 − pct_soles | % | Trimestral | Calculada con datos del MEF | Rutas del MEF (arriba) |
