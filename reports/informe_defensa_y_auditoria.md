# Informe de auditoría técnica y preparación de defensa

**Proyecto:** Proyecto-Mercado-Automotriz (`https://github.com/JoReRgEr/Proyecto-Mercado-Automotriz.git`)
**Commit auditado:** `c8d7757` — *"Big Update 3.1 (Final). Se revisaron los notebooks para hacer un report de las imagenes de los graficos. Todo OKEY"* (2026-11-06 23:25, 15 commits en total)
**Método:** verificación del remoto (`git ls-remote` → `HEAD` = `c8d7757`) y auditoría del árbol commiteado. El working tree local tiene solo 2 archivos con cambios sin commitear (`AGENTS.md`, `data/raw/mercado_formal.json`), que **no** afectan a lo publicado en GitHub.
**Fecha del informe:** 2026-12-14

> Criterio: todo lo que se afirma aquí está respaldado por un archivo y línea del repositorio, o por un recálculo hecho sobre los JSON commiteados. Donde no se puede determinar, se dice explícitamente.

---

## 0. Veredicto en una línea

No es una aplicación: es un **proyecto de análisis de datos** (scraping + EDA) con tres fuentes, buena documentación y un notebook maestro presentable, pero con **tres debilidades serias para una defensa**: (1) los datasets finales no se regeneran con el código del repo, (2) varias cifras del notebook principal y de `docs/conclusiones.md` **no coinciden con los datos**, y (3) los 35 tests validan JSON, no código (cobertura efectiva de `src/` ≈ 0 %).

---

## 1. Resumen técnico del proyecto

### 1.1 ¿Qué hace y para qué?

Recolecta y analiza información del mercado de venta de autos en La Habana para responder si el parque automotor cubano se está modernizando. Concretamente:

1. **Scrapea anuncios informales** de Revolico (30 anuncios) → `data/raw/anuncios_revolico.json`.
2. **Registra el mercado formal**: 10 entidades (4 comercializadoras, 4 importadoras, 2 concesionarios) + catálogos de 2 de ellas (Dongfeng Cuba 49 modelos, BDC ONE 16 modelos) → `data/processed_final/mercado_formal_final.json` y `data/raw/catalogos_mercado_formal.json`.
3. **Registra 30 entrevistas** anonimizadas → `data/processed_final/entrevistas_final.json`.
4. **Hace EDA** en 5 notebooks, genera 23 PNG en `reports/figures/` y produce conclusiones (`docs/conclusiones.md`, notebook 04).

El propósito central es **descriptivo/comparativo**, no predictivo: no hay modelos, no hay inferencia estadística, no hay app ni servicio.

### 1.2 Stack tecnológico

| Capa | Tecnología | Evidencia |
|---|---|---|
| Lenguaje | Python 3.15 (entorno de ejecución de los tests) | salida de `pytest`: `Python 3.15.2` |
| Ingesta web | `requests`, `beautifulsoup4` | `src/scraper_revolico.py:20-21` |
| Datos | JSON (único formato), `json` de la stdlib | `data/**/*.json` (14 archivos de datos + 3 ejemplos) |
| Análisis | `pandas`, `numpy`, `matplotlib`, `seaborn` | `requirements.txt`; notebooks 00-04 |
| Notebooks | Jupyter (`jupyterlab`, `nbformat`) | `requirements.txt` |
| Pruebas | `pytest` 9.2.0 | `tests/` (7 módulos, 35 tests, todos pasan) |
| Persistencia estructurada | **ninguna** (no hay SQL, no hay SQLite, no hay ORM) | búsqueda de `sqlite/psycopg/sqlalchemy/CREATE TABLE` en todo el repo: 0 resultados |
| Despliegue / CI | **ninguno** (no hay `.github/`, ni Dockerfile, ni workflow, ni lockfile) | `Test-Path .github` → `False` |
| Control de versiones | Git + GitHub, 15 commits, 1 rama (`main`) | `git log` |

### 1.3 Arquitectura

**No es monolito, ni capas de una app, ni microservicios.** Es un **pipeline batch por etapas, acoplado por archivos**:

```
[fuente web] --scraper--> data/raw/*.json --(scripts / edición manual)--> data/processed*/ --> notebooks --> reports/figures/*.png
```

- **Acoplamiento:** por sistema de archivos (JSON). No hay base de datos, ni API, ni contratos de esquema formalmente validados (no hay JSON Schema ni Pydantic).
- **Orquestación:** manual. No hay `Makefile`, ni DAG (Airflow/Prefect), ni un `main.py` que corra el pipeline completo.
- **Estado real del pipeline:** solo la etapa Revolico tiene código. La recolección de catálogos, el enriquecimiento del mercado formal y la normalización de entrevistas **no tienen script** en `src/` (ver §4.2, falla F-07).
- **Documentación de arquitectura desactualizada:** `docs/ESTRUCTURA.md` describe un flujo `raw → processed → figures → base de datos` y un `src/` con "conexión a base de datos" que **no existe** en el repositorio.

### 1.4 Estructura de directorios y archivos clave

```
Proyecto-Mercado-Automotriz/            (15 commits, rama main)
├── data/
│   ├── raw/                 3 JSON: anuncios_revolico (28 KB), catalogos_mercado_formal (34 KB), mercado_formal (13 KB)
│   ├── processed/           4 JSON: anuncios_revolico (43 KB), anuncios_revolico_processed_update (25 KB),
│   │                               entrevistas (15 KB), mercado_formal_processed (11 KB)
│   ├── processed_final/     3 JSON "definitivos": anuncios_revolico_final (14 KB), mercado_formal_final (15 KB), entrevistas_final (15 KB)
│   └── data_backup/         4 JSON de respaldo
├── src/                     2 archivos, 618 líneas: scraper_revolico.py (253), process_revolico.py (365)
├── notebooks/               5 notebooks (00-04) + carpeta duplicada notebooks/reports/figures/ con 23 PNG idénticos
├── reports/                 figures/ (23 PNG ≈ 1,3 MB) + 18 informes .md/.json
├── docs/                    15 documentos (diccionario, metodologías, plan EDA, conclusiones, auditorías)
├── tests/                   7 módulos, 684 líneas, 35 tests
├── examples/                3 JSON de 140-290 bytes (esquemas de ejemplo, prácticamente vacíos)
└── raíz: README.md, AGENTS.md, requirements.txt, Ideas.txt, "!!! CAMBIOS POR HACER.txt",
          "Captura de pantalla 2026-11-05 130303.png"
```

**Archivos clave para la defensa**

| Archivo | Rol | Tamaño |
|---|---|---|
| `notebooks/04_integracion_y_conclusiones.ipynb` | Notebook maestro (presentación) | 565 KB, 14 celdas de código / 27 de texto |
| `notebooks/01..03` | Apoyo por fuente | 193-258 KB |
| `src/scraper_revolico.py` | Único código de ingesta | 253 líneas |
| `src/process_revolico.py` | Normalización de anuncios | 365 líneas |
| `docs/data_dictionary.md` | Diccionario de datos | 10,7 KB |
| `docs/conclusiones.md` | Conclusiones escritas | 6,1 KB |
| `tests/test_fase4_1_catalogos.py` | Test más "duro" (catálogos) | 189 líneas |

**Métricas objetivas**

- Código fuente real: **618 líneas** en `src/` (0 notebooks, 0 scripts auxiliares).
- Código en notebooks: **911 líneas** de Python repartidas en 47 celdas.
- Ratio código / documentación: ~618 líneas de `src` frente a ~90 KB de Markdown. **El proyecto está sobrerrepresentado en documentación respecto al código que la sustenta.**
- Repositorio con ~1,3 MB en PNG duplicados dos veces y un notebook de 565 KB con imágenes embebidas: los diffs son ilegibles.

---

## 2. Funcionalidades implementadas

### 2.1 Módulos reales (lo que el código hace)

| Módulo | Estado | Evidencia / alcance |
|---|---|---|
| Scraper Revolico | ✅ Completo y funcional | `src/scraper_revolico.py`: CLI (`--max-anuncios`, `--out`, `--descartados`), parseo de `__NEXT_DATA__`/Apollo, deduplicación por `id`, filtro de anuncios que no son autos (`KEYWORDS_DESCARGO`), registro de descartes con motivo y evidencia, `time.sleep(2)` entre páginas |
| Normalización de anuncios | ⚠️ Completo pero con bugs | `src/process_revolico.py`: extracción por regex de marca/modelo/año/motorización/estado/km/transmisión, conversión USD→CUP, nivel de confianza. Ver F-01, F-02, F-03 |
| Dataset final de anuncios | ⚠️ Existe, pero **no lo genera ningún script** | `data/processed_final/anuncios_revolico_final.json` tiene **12 campos** (`ano`, `tipo_motorizacion: combustible/electrico`) mientras el script produce **26 campos** (`anio`, `tipo_motorizacion: gasolina/diésel/...`). No hay transformación en el repo que pase de uno a otro |
| Catálogos del mercado formal | ⚠️ Datos sí, código no | `data/raw/catalogos_mercado_formal.json` (3 entidades, 65 modelos, precios EUR, autonomía). **No hay scraper de catálogos en `src/`** |
| Mercado formal enriquecido | ⚠️ Datos sí, código no | `enriquecimiento_catalogos` con fecha/fuente/campos actualizados, pero sin script reproducible |
| Entrevistas | ✅ Datos correctos; ⚠️ "procesamiento" = copia | `data/processed/entrevistas.json` y `data/processed_final/entrevistas_final.json` tienen **MD5 idéntico** (`31E20E56…`). El test `test_entrevistas_procesadas_coinciden_con_raw` lo consagra como comportamiento esperado |
| EDA | ✅ Completo | 5 notebooks ejecutados de punta a punta (00: 6/6 celdas, 01: 9/9, 02: 10/10, 03: 8/8, 04: 14/14), 23 figuras con títulos y ejes en español |
| Triangulación de fuentes | ✅ Implementada | nb04 celdas 23-27: intersecciones de marcas entre Revolico, entrevistas y formal (`Revolico ∩ Formal = ['Dongfeng']`, `Tres fuentes = []`) |
| Pruebas automatizadas | ✅ Pasan (35/35) | `python -m pytest tests/ -v` → 35 passed, 0 failed |
| Base de datos | ❌ **No existe** | Prometida en `docs/ESTRUCTURA.md`, `README.md` (flujo "→ base de datos") y en la descripción de `src/`. No hay una línea de SQL en el repo |
| API / despliegue / dashboard | ❌ No existen | No formaban parte del alcance, pero conviene decirlo antes de que lo pregunten |

### 2.2 Flujos principales (los que sí existen)

1. **Flujo de ingesta informal:** `scraper_revolico.py` → `data/raw/anuncios_revolico.json` → `process_revolico.py` → `data/processed/anuncios_revolico_processed_update.json` (26 campos). *Después, por un paso no versionado, se llega al archivo final de 12 campos.*
2. **Flujo de análisis:** notebooks cargan los 3 JSON de `processed_final/` con `pandas` → agregan (conteos, medianas, crosstabs) → grafican con seaborn → `plt.savefig(...)`.
3. **Flujo de síntesis:** nb04 cruza marcas/precios/tipos entre fuentes y responde las 5 preguntas en celdas de texto.

### 2.3 Qué está completo, qué no, y qué es de baja calidad

| Bloque | Valoración |
|---|---|
| Recolección Revolico | **Completo.** Es la parte más "ingenieril" del repo: parser robusto a la estructura Apollo, dedupe, descartes auditables |
| Recolección de catálogos | **Incompleta como software.** Los datos son buenos (49 + 16 modelos con precio/motorización/autonomía), pero no hay código: no se puede repetir |
| Normalización | **Completa con deuda.** Regex frágil, sin validación de esquema, con 2 bugs reales |
| Entrevistas | **Completo en datos, vacío en proceso.** 30 registros anonimizados y consistentes; ningún enriquecimiento |
| EDA | **Completo y presentable.** Buenas etiquetas, colores consistentes, 10×6 |
| Tests | **Insuficientes por diseño.** Validan el contenido de los JSON, no el comportamiento del código |
| Documentación | **Abundante, con promesas incumplidas y desalineaciones** (base de datos, P5, tasas de cambio, numeración de figuras) |

---

## 3. Calidad del código y buenas prácticas

### 3.1 Organización y legibilidad

**Bien:**
- `src/` con docstrings de módulo que explican la fase y el uso (`python -m src.scraper_revolico --max-anuncios 30`).
- Type hints consistentes (`Dict[str, Any]`, `Optional[str]`, `Tuple[...]`).
- Constantes al inicio del módulo (`BASE_URL`, `BRANDS`, `EXCHANGE_RATE_CUP_PER_USD`), funciones pequeñas de responsabilidad única.
- Nombres en español coherentes con el dominio (`_extraer_motorizacion`, `_normalizar_anuncio`).

**Mal:**
- **Duplicación de código entre notebooks:** la celda de configuración (imports + `FIG_DIR` + `BASE` + `cargar_json`) está copiada literalmente en las 4 notebooks de análisis. Un cambio de ruta obliga a editar 4 archivos.
- **Código muerto:** `_extraer_tipo_vehiculo` (`src/process_revolico.py:130-137`) no se llama nunca y además es conceptualmente erróneo: devuelve `"eléctrico"` como *tipo de vehículo*, confundiendo carrocería con motorización.
- **Números mágicos:** `1.09` (EUR→USD) dentro del notebook maestro (celda 25), `920` y `1005` como constantes de conversión sin fuente ni fecha en el código.
- **Rutas relativas al directorio de trabajo:** `FIG_DIR = Path("reports") / "figures"` en los 4 notebooks. Consecuencia medible: existe `notebooks/reports/figures/` con **23 PNG idénticos (mismo MD5) a los de `reports/figures/`**. El proyecto generó dos copias de sus propios resultados porque la ruta dependía del CWD.
- **Nombres de figuras inconsistentes:** dos `f05`, dos `f09` (`f09_autonomia_ev.png` y `f09_precios_formales.png`, contenidos distintos), dos `f11`, dos `f13`, **no hay `f14`**, y `f18`-`f20` no estaban en el plan. `docs/eda_plan.md` lista una numeración que no coincide con los archivos.

### 3.2 Manejo de errores y validaciones

- `scraper_revolico.py:175-183`: hay `raise_for_status()` y `timeout=30` (bien), pero **no hay `try/except`**: un 429, un 503 o un timeout aborta todo el scraping sin reintento ni backoff. Tampoco hay rotación ni respeto de `robots.txt`, y se envía un `User-Agent` de Chrome (`:45-48`) para simular un navegador.
- `scraper_revolico.py:182-183`: si una página no trae anuncios, el bucle termina en silencio (`break`). Un cambio de HTML de Revolico se manifestaría como "0 anuncios", indistinguible de "no hay autos".
- `process_revolico.py:346`: `open(...)` sin manejo de archivo ausente ni validación del JSON. `json.load` puede devolver cualquier cosa y el código asume lista de dicts.
- **Cero validación de esquema:** no hay JSON Schema ni Pydantic. Los "contratos" son la prosa de `docs/data_dictionary.md` y los asserts de los tests.
- **Sin `logging`:** todo con `print()`. No hay niveles, ni timestamps, ni archivo de log.

### 3.3 Seguridad y privacidad

| Aspecto | Estado |
|---|---|
| Secretos / credenciales | ✅ Ninguno. Búsqueda de `api_key`, `token`, `password`, `secret`, `ghp_` en `.py/.ipynb/.md`: solo falsos positivos (`modelo_tokens`) |
| Autenticación/autorización | No aplica (no hay servicio, ni usuarios, ni endpoints) |
| Datos personales de entrevistados | ✅ Correcto: los registros son `E01…E30` con `zona`, `ocupacion`, `relacion_con_el_mercado`; sin nombres ni teléfonos. La metodología lo exige explícitamente (`docs/interview_methodology.md`) |
| **Datos personales de terceros (vendedores)** | ❌ **2 de 30 anuncios publicados incluyen un teléfono real**: `"…PRECIO NEGOCIABLE. TLF [REDACTED]"` en `data/processed_final/anuncios_revolico_final.json` (líneas 215 y 229) y en la URL; también aparece en `data/processed/anuncios_revolico.json` y en `data/data_backup/`. La anonimización se aplicó a las entrevistas pero **no** a los anuncios |
| Ética de scraping | ⚠️ No hay verificación de `robots.txt` ni de los términos de uso. Hay un `delay` de 2 s (mitigación razonable), pero el UA es suplantado |
| Exposición de rutas locales | ✅ Ninguna ruta absoluta (`D:\`, `C:\`) en notebooks ni scripts |

### 3.4 Pruebas

- **35 tests, 7 módulos, 100 % en verde** (`pytest` 9.2.0). Ese es un acierto real y hay que mostrarlo.
- Pero: **ningún test importa `src/`**. Verificado con búsqueda de `from src` / `import src`: 0 coincidencias. Es decir, **cobertura del código ≈ 0 %**: no se prueba `_extraer_marca`, ni `_extraer_precio_y_moneda`, ni el parser de Apollo, ni el filtro de descartes. Si mañana se rompe una regex, los 35 tests siguen pasando.
- Los tests son **validaciones de datos acopladas a valores concretos**: `assert len(dongfeng["modelos"]) == 49`, `assert ids == [...]`, 30 registros con IDs fijos. Sirven como "congelado" del corpus, no como red de seguridad del software.
- Hay tests que **codifican el bug**: `tests/test_fase3_data.py:46` y `tests/test_fase4_1_catalogos.py:147` aceptan `"nivel_confianza" in registro or "nivel_confiencia" in registro`, legitimando el typo del §4.2/F-01.
- No hay `pytest-cov`, ni configuración en `pyproject.toml`/`pytest.ini`, ni CI. Los tests solo se ejecutan si alguien se acuerda.

### 3.5 Documentación

**Fortalezas (esto es lo mejor del repo):** `docs/data_dictionary.md` (10,7 KB), `docs/interview_methodology.md` + `interview_questionnaire.md`, `docs/mercado_formal_source_audit.md`, `docs/revolico_inspection.md`, `reports/ambiguedades_*.md`, `reports/recuperacion_anuncios_descartados.md`. La trazabilidad de decisiones está por encima de la media de un trabajo de primer semestre.

**Debilidades:**
- El README y `docs/ESTRUCTURA.md` prometen una **base de datos** que no existe.
- `docs/research_questions.md` define **5 preguntas**, pero la P5 planificada ("¿en qué medida los anuncios informales difieren de los concesionarios?") **no es la que se responde** en el notebook 04 ni en `docs/conclusiones.md` (allí la P5 es "¿cómo afecta la llegada de nuevas marcas al mercado informal?").
- La tasa **1005 CUP/EUR** que usan los catálogos aparece **solo** como constante de test (`tests/test_fase4_1_catalogos.py:12`) y no está documentada; `docs/exchange_rate_reference.md` dice literalmente que las monedas distintas de USD/CUP **no se convierten** sin tasa verificable.
- Datos contextuales potentes (40 % de importaciones eléctricas en 2025, apagones > 20 h, combustibles a 2,60/2,20 USD/L en mayo 2026, salario medio 6 930 CUP) se usan en las conclusiones **sin una sola cita ni archivo de fuentes** en el repo.
- `reports/` mezcla 18 informes de fases internas (fase3, fase3_1, fase3_2, fase3_3, fase4, fase4_1, fase4_2, "final_proyecto") que un jurado no va a leer y que compiten con los 2 documentos que sí importan (`conclusiones.md`, notebook 04).

---

## 4. Análisis crítico

### 4.1 Aciertos (defendibles con orgullo)

1. **Triangulación real de tres fuentes** con esquemas distintos y un cruce explícito de marcas entre ellas (nb04, celda 23): no es un EDA de una sola tabla.
2. **Scraper con criterio de calidad de dato**: filtro de anuncios que no son autos, registro de descartes con `motivo_exclusion` y `evidencia`, deduplicación. Eso es curación de datos, no solo extracción.
3. **Documentación de decisiones y ambigüedades** (qué se descartó y por qué) — exactamente lo que un jurado de ciencia de datos quiere ver.
4. **Anonimización correcta de las entrevistas** y coherencia con la metodología declarada.
5. **Honestidad metodológica en el notebook 04 §9**: la lista de limitaciones (muestra pequeña, Alamar 20/30, precios pedidos, sin impuestos, sin año-modelo) es precisa y coincide con la realidad de los datos.
6. **EDA ejecutable de punta a punta**: 5 notebooks sin errores, 23 figuras con títulos/unidades en español, colores consistentes.
7. **35 tests que congelan el corpus** (útil como control de regresiones de datos).
8. **Cifras base sólidas y verificadas**: 30 anuncios, 0 nulos en los 12 campos del dataset final, 10 entidades, 65 modelos de catálogo, 30 entrevistas; precios 10 000-100 000 USD (mediana 31 000), Hyundai 19/30, SUV 15/30, 3 eléctricos.

### 4.2 Fallas (con evidencia, impacto y gravedad)

| # | Falla | Evidencia | Impacto en defensa | Gravedad |
|---|---|---|---|---|
| **F-01** | El esquema de confianza está mal escrito en el código: claves `nivel_confiancia` y `nivel_confiencia` en el mismo bloque, y la función se llama `_nivel_confiancia` | `src/process_revolico.py:259, 263, 267, 271, 275, 279, 284` | Si el jurado abre el código, ve 3 grafías distintas del mismo campo. Los tests lo toleran (`test_fase3_data.py:46`) | Alta |
| **F-02** | `detalles_pintura` se rellena con `detalles_carroceria` (copy-paste) | `src/process_revolico.py:332` | Dos campos con el mismo contenido; dato de pintura inexistente | Media |
| **F-03** | Números del notebook maestro que no coinciden con los datos: "9 anuncios 2009-2015" y "18 (2021-2026)" | `notebooks/04…ipynb`, celda 11 | Real: **6** y **21**. Es la primera cosa que un jurado puede recalcular | **Crítica** |
| **F-04** | "30 % de anuncios anteriores a 2015" | `docs/conclusiones.md:12`; nb04 celda 31 ("9 anuncios, 30%") | Real: 5/30 = **16,7 %** (6/30 = 20 % si se incluye 2015). Cifra inflada ~2× | **Crítica** |
| **F-05** | "Los eléctricos cuestan aproximadamente el doble que los de combustión" | `docs/conclusiones.md:27`; nb04 celda 34 | Los datos del propio repo dicen otra cosa: Revolico mediana EV 35 000 vs 29 500 USD (**1,19×**); catálogos, media EV 33 682 vs 31 028 EUR (**1,09×**); por entidad, Dongfeng **0,95×** y BDC **1,59×**. La afirmación no se sostiene | **Crítica** |
| **F-06** | Los datasets finales no se regeneran: el script produce 26 campos y otro esquema; catálogos, enriquecimiento y entrevistas no tienen script | `data/processed_final/anuncios_revolico_final.json` (12 campos) vs `src/process_revolico.py:312-341`; MD5 idéntico entre `data/processed/entrevistas.json` y `…_final.json` | Es la falla más profunda: "¿puedo ejecutar tu pipeline y obtener tus datos?" → **no**. El enriquecimiento fue asistido/edición manual y no queda registrado como código | **Crítica** |
| **F-07** | No existe scraper de catálogos ni de mercado formal, aunque los datos existen y se documentan como "scrapeados" | `src/` solo tiene 2 archivos; búsqueda de `requests.get`/`BeautifulSoup`: solo `scraper_revolico.py` | Pregunta inevitable: "¿de dónde salieron los 65 modelos?" → hubo scraping asistido, pero no es reproducible por terceros | Alta |
| **F-08** | Dos tasas de cambio no documentadas: 1005 CUP/EUR (datos y test) y 1.09 USD/EUR (hardcode en el notebook maestro) | `tests/test_fase4_1_catalogos.py:12`; nb04 celda 25; `docs/exchange_rate_reference.md:14` dice que no se convierten otras monedas | Toda comparación de precios formal vs informal descansa en supuestos invisibles. Y la comparación mezcla EUR sin impuestos con USD de particulares | Alta |
| **F-09** | PII de terceros publicada: 2 anuncios con teléfono real | `data/processed_final/anuncios_revolico_final.json:215,229`; también en `data/processed/` y backups | Riesgo ético/legal y contradicción con la política de anonimización que sí se aplicó a las entrevistas | Alta |
| **F-10** | Los 35 tests no tocan el código | 0 coincidencias de `import src` en `tests/` | "¿Qué pasa si cambias una regex?" → nada lo detecta. Cobertura real del software: 0 % | Alta |
| **F-11** | Carpeta de figuras duplicada y numeración rota | `notebooks/reports/figures/` (23 PNG idénticos, MD5 iguales); `f05`, `f09`, `f11`, `f13` repetidos; falta `f14` | Se ve como descuido en el entregable principal | Media |
| **F-12** | La P5 planificada no es la P5 respondida | `docs/research_questions.md:27` vs nb04 celda 35 y `docs/conclusiones.md` | Rompe la trazabilidad plan → análisis → conclusión | Media |
| **F-13** | Base de datos prometida e inexistente | `docs/ESTRUCTURA.md`; `README.md` (flujo); descripción de `src/` | Promesa incumplida fácil de detectar | Media |
| **F-14** | Datos contextuales sin fuente (40 % EV 2025, apagones > 20 h, 2,60/2,20 USD/L, 6 930 CUP) | nb04 celdas 2, 33, 34; `docs/conclusiones.md:23,27` | El jurado preguntará "¿de dónde sale el 40 %?" y no hay archivo que lo respalde | Alta |
| **F-15** | Ruido en el repo: `!!! CAMBIOS POR HACER.txt`, `Ideas.txt`, `Captura de pantalla …png`, `AGENTS.md` con instrucciones a un agente; mensajes de commit informales | raíz del repo; `git log` ("!SE ME FUE LA LUZ!", "Se me acabaron los prompts gratuitos de los asistentes de codigo") | Distrae y expone el proceso de forma poco profesional | Media |
| **F-16** | Salidas de notebook con `FutureWarning` de seaborn por `palette` sin `hue` | salidas de celdas 9, 15, 20, 25 de nb04 | Detalle visible al proyectar el notebook | Baja |
| **F-17** | Esquema de entrevistas no uniforme: `marcas_modernas_observadas` es `null` en 2 registros (no `[]`); `experiencia_vehiculos_electricos` tiene 5 variantes de texto; `propietario_vehiculo` con espacios ("No ") | `data/processed_final/entrevistas_final.json` (recálculo) | Cualquier agregación futura tiene que defenderse de `None`; ya obligó a filtrar en el análisis | Media |
| **F-18** | Datos duplicados en 4 carpetas (raw / processed / processed_final / data_backup): 14 JSON para 3 datasets | `data/**` | Un lector no sabe cuál es la fuente de verdad | Media |

### 4.3 Qué debí haber hecho (alternativa correcta para cada falla)

| Falla | Práctica que faltó |
|---|---|
| F-01 | Una **única constante** para el nombre del campo (`CONFIANZA_KEY = "nivel_confianza"`) o, mejor, un esquema tipado (`dataclass`/Pydantic) que falle al construir un registro con clave desconocida. Test de esquema **estricto** (`set(registro) == CAMPOS_ESPERADOS`), nunca `or` |
| F-02 | Revisión por pares del diff + test unitario por campo (`assert registro["detalles_pintura"] != registro["detalles_carroceria"]` si la fuente los distingue) |
| F-03 / F-04 / F-05 | **Nunca escribir números a mano en la prosa**: generarlos desde el `DataFrame` (`f"anteriores a 2015: {n} ({p:.1%})"`) o, como mínimo, un test que compare las cifras citadas en el Markdown con las calculadas. Regla de oro: si una cifra no la imprime el código, no va en la conclusión |
| F-06 / F-07 | Un `src/build_dataset.py` (o `make data`) **idempotente** que reproduzca `data/processed_final/` desde `data/raw/` en un comando, más un `sha256` por archivo para probar que el resultado es idéntico. Cada transformación manual debe convertirse en script o quedar marcada como `manual: <enlace al reporte>` |
| F-08 | Un archivo `data/reference/rates.json` con `{moneda, tasa, fuente, fecha}` y una columna `tasa_usada` en cada precio convertido. Prohibido convertir sin tasa fechada |
| F-09 | Etapa de **anonimización** en el pipeline: regex de teléfonos/emails sobre `titulo_original` y `descripcion_original`, con test que falle si aparece un patrón de teléfono en un archivo versionado |
| F-10 | Tests unitarios de las funciones puras del parser (marca, año, precio, kilometraje) con casos límite (texto vacío, "precio a convenir", millas vs km), `pytest-cov` y un workflow de GitHub Actions que corra `pytest` en cada push |
| F-11 | `FIG_DIR = PROJECT_ROOT / "reports" / "figures"` derivado de `Path.cwd()` **solo una vez** y en un módulo compartido (`src/eda_utils.py`), más `.gitignore` para `notebooks/reports/` y un esquema de nombres fijo (`f01…f17`), con un test que verifique que existen exactamente esas figuras |
| F-12 | Congelar las preguntas en `docs/research_questions.md` y **mapear** cada pregunta a sus figuras y a su celda de respuesta. Si cambia una pregunta, se anota la decisión y la fecha |
| F-13 | O se implementa (SQLite + `src/load_db.py`, 40 líneas) o se **borra la promesa** de README/ESTRUCTURA. No se documenta lo que no existe |
| F-14 | `docs/fuentes_contexto.md` con una fila por dato: valor, fuente, URL, fecha de consulta. Sin eso, esos datos no pueden sostener una conclusión |
| F-15 | Limpieza previa al entregable: mover notas personales a `docs/notas/`, borrar capturas sueltas, y commits con formato (`feat:`, `fix:`, `docs:`) — idealmente reescritos antes de publicar |
| F-16 | Actualizar la llamada (`hue=` + `legend=False`) o fijar `seaborn` en `requirements.txt` con versión exacta; ejecutar "Restart & Run All" antes de commitear para que las salidas queden limpias |
| F-17 | Normalizar en ingesta: listas siempre `[]`, categorías cerradas (`NO`, `SI_VISTO`, `SI_INVESTIGADO`), `strip()` en textos |
| F-18 | Una sola carpeta canónica (`data/processed_final/`) y `data_backup/` fuera del repo (o en `archive/` con fecha). El README debe decir cuál es la fuente de verdad |

### 4.4 Deuda técnica priorizada (si hubiera una hora / un día)

**P0 — antes de la defensa (1-2 h):**
1. Corregir F-03, F-04 y F-05 en nb04 (celdas 11, 31, 34) y en `docs/conclusiones.md:12,27`. Reejecutar el notebook. Son 6 líneas de texto.
2. Anonimizar los 2 teléfonos (F-09) y reejecutar tests.
3. Borrar `notebooks/reports/` (F-11) y decidir la numeración definitiva de figuras.

**P1 — antes de entregar el repositorio (1 día):**
4. `src/build_dataset.py` que reproduzca los 3 archivos finales (F-06) o, si no da el tiempo, un `docs/pipeline_manual.md` que documente paso a paso qué se hizo a mano.
5. 8-10 tests unitarios del parser (F-10).
6. `docs/fuentes_contexto.md` (F-14) y quitar la promesa de base de datos o implementarla en SQLite (F-13).
7. Alinear P5 (F-12).

**P2 — trabajo futuro:** JSON Schema/Pydantic, CI, anonimización automática, 4-6 figuras más con valor analítico (ver §4.5), ampliación de muestra.

### 4.5 Lecciones: competencias demostradas vs pendientes

**Demostradas:**
- Diseño de un esquema de datos propio para un dominio desordenado (anuncios con texto libre) y **degradación honesta a `null`** en lugar de inventar valores.
- Ingeniería inversa de una web con estado Apollo (`__NEXT_DATA__`) — scraping no trivial.
- Curación: descartes documentados, ambigüedades registradas, auditoría de fuentes.
- EDA comunicativo: gráficos legibles, etiquetas en español, narrativa con preguntas de investigación.
- Conciencia de limitaciones (rara en un primer semestre).

**Pendientes (lo que la defensa va a poner a prueba):**
- **Reproducibilidad**: separar "dato que obtuve" de "código que lo obtiene".
- **Testing de software** (no solo de datos) y CI.
- **Rigor numérico en la prosa**: la conclusión debe salir del código, no de la memoria.
- **Gestión de supuestos económicos** (tasas de cambio) con fuente y fecha.
- **Ética de datos de terceros** más allá de los entrevistados.
- **Disciplina de repositorio** (commits, ramas, artefactos, limpieza).

**Oportunidad analítica no explotada (la más rentable para subir nota):** el repo tiene los insumos para un indicador de **asequibilidad** y no lo calculó. Mediana informal 31 000 USD = 28 520 000 CUP a 920 → **≈ 4 115 meses de salario medio (≈ 343 años)** con 6 930 CUP/mes. Una sola frase así, con la tasa citada, convierte una descripción en un hallazgo. Igual de barato: comparar el **precio mediano informal (31 000 USD ≈ 28,5 M CUP)** con el **precio mediano de catálogo (28 900 EUR)** y mostrar que el mercado formal, aun sin impuestos, no es más caro que el informal — un resultado contraintuitivo y muy defendible.

---

## 5. Preguntas probables de defensa (15) y respuestas sugeridas

> Todas las respuestas están redactadas para ser **honestas y cortas**, apoyadas en lo que el código y los datos muestran. Donde la respuesta correcta es "eso está mal", se dice.

**1. "¿Puedo clonar tu repo y obtener tus datasets finales ejecutando tu código?"**
> No del todo, y es mi principal deuda técnica. El scraper de Revolico y su normalización sí son reproducibles (`src/scraper_revolico.py`, `src/process_revolico.py`). Los catálogos, el enriquecimiento del mercado formal y el archivo final de 12 campos se construyeron con apoyo de scraping asistido y consolidación manual, documentada en `reports/`, pero sin un script único. Mi plan inmediato es un `build_dataset.py` idempotente.

**2. "El notebook dice 9 anuncios anteriores a 2015 y 30 %. Recalculé y me sale 6 y 20 %."**
> Tiene razón: la cifra de la prosa está mal; los datos son 6 anuncios de 2009-2015 (20 %), 5 estrictamente anteriores a 2015 (16,7 %) y 21 de 2021-2026. El error vino de escribir la conclusión a mano en lugar de generarla desde el `DataFrame`. Lo corrijo en el notebook y en `docs/conclusiones.md`. *No defenderse: reconocer y corregir.*

**3. "¿En qué se basa que los eléctricos cuestan el doble?"**
> En nada verificable, y lo retiro. Con mis datos: mediana en Revolico 35 000 vs 29 500 USD (1,19×); en catálogos, media 33 682 vs 31 028 EUR (1,09×); Dongfeng 0,95× y BDC 1,59×. Lo defendible es que **el eléctrico no es más barato de entrada**, y que su barrera es la infraestructura y el precio del combustible, no el precio del auto.

**4. "¿Por qué 30 anuncios y 30 entrevistas? ¿Son representativos?"**
> 30 es el mínimo exigido por la asignatura. No son representativos: son una **muestra de conveniencia** y el trabajo lo declara como limitación (nb04 §9). No calculé intervalos de confianza ni pruebas de significación, y con n=30 no tendría sentido afirmar proporciones poblacionales; solo describo el corpus.

**5. "20 de 30 entrevistas son de Alamar. ¿No sesga todo?"**
> Sí, y está reconocido. Alamar concentra el 67 % de la muestra y ahí el 20/20 percibe predominio de clásicos. En Vedado y Playa (5 entrevistas) la percepción es la contraria. Es un indicio de variación territorial, no un resultado: con 5 casos por zona no se puede concluir nada.

**6. "¿Los precios son reales? ¿Negociaste?"**
> No. Son **precios pedidos** en anuncios, no precios de cierre; el informal está en USD y el formal en EUR sin impuestos (Resolución 172/2026). Comparar ambas cosas es una aproximación, y por eso la figura 16 se rotula "USD aproximado".

**7. "¿Con qué tasa convertiste EUR y USD? ¿Por qué 1005 y 1.09?"**
> El 920 CUP/USD está documentado en `docs/exchange_rate_reference.md`. El 1005 CUP/EUR y el 1.09 USD/EUR **no están documentados**, y eso es una falla: aparecen como constante de test y como número mágico en el notebook. Debí tener una tabla de tasas con fuente y fecha y una columna `tasa_usada`.

**8. "¿Tu scraper respeta los términos de uso y robots.txt de Revolico?"**
> No lo verifiqué en el código, y es una omisión. Tomé medidas parciales: 2 segundos entre páginas, solo datos públicos, volumen mínimo (30 anuncios). Pero uso un User-Agent de navegador y no consulto `robots.txt`. Si lo repitiera, lo haría con identificación honesta del cliente y revisión previa de términos.

**9. "Encontré un teléfono real en tu dataset publicado."**
> Es un error. La anonimización se aplicó a las entrevistas, pero no a los anuncios: 2 de 30 títulos incluyen "TLF [REDACTED]". Debí añadir una etapa de anonimización con test que falle si aparece un patrón de teléfono. Lo elimino antes de cualquier publicación.

**10. "Tus 35 tests, ¿prueban el código?"**
> No: validan el contenido de los JSON. Ningún test importa `src/`, así que la cobertura del código es prácticamente 0 %. Sirven para congelar el corpus, no como red de seguridad. El siguiente paso son tests unitarios del parser con casos límite.

**11. "Si Revolico cambia su HTML mañana, ¿qué pasa?"**
> El scraper devuelve 0 anuncios y termina en silencio (`scraper_revolico.py:182-183`). Depende de `__NEXT_DATA__` y de la clave `adsPerPage` del estado Apollo. No hay reintentos ni alerta. Debí lanzar una excepción explícita cuando una página trae 0 anuncios, y tener un test con un HTML de fixture.

**12. "¿Por qué el README habla de una base de datos que no existe?"**
> Porque quedó como intención de diseño y nunca se implementó. Con 70 registros en total, JSON es suficiente; lo correcto era no prometerlo o hacer un `load_db.py` a SQLite en 40 líneas. Voy a corregir la documentación.

**13. "¿Por qué hay dos carpetas `reports/figures` y números de figura repetidos?"**
> Por un bug de ruta: `FIG_DIR` era relativa al directorio de trabajo, así que al ejecutar desde `notebooks/` se creó `notebooks/reports/figures/` con copias idénticas. Se resuelve con una ruta anclada al proyecto y un `.gitignore`. La numeración (`f05`, `f09`, `f11`, `f13` repetidos, sin `f14`) es consecuencia de haber añadido figuras sin renumerar.

**14. "¿Qué papel jugó la IA en este proyecto?"**
> Herramientas de asistencia para escribir y refactorizar código, documentación y revisión. El riesgo de eso es exactamente lo que usted acaba de ver: cifras en la prosa que no coinciden con los datos. Cada decisión de datos la puedo defender: por qué 30 anuncios, por qué se descartaron X publicaciones, por qué 920 y no 1005, por qué los clásicos persisten. *(Preparar 3 decisiones propias y explicarlas sin apoyo.)*

**15. "¿Cuál es el hallazgo más sólido y cuál el más frágil?"**
> **Sólido:** la asimetría formal-informal. El informal es Hyundai/Kia, en USD, con 27 de 30 vehículos de combustión y una mediana de 31 000 USD; el formal ofrece 65 modelos con 21 eléctricos, en EUR y sin impuestos, y **solo 1 marca (Dongfeng) aparece en ambas fuentes**. **Frágil:** cualquier afirmación sobre la opinión pública respecto a los eléctricos, porque son 30 entrevistas declarativas, 20 de un mismo barrio.

---

## 6. Material para la defensa

### 6.1 Elevator pitch (30 segundos, ~75 palabras)

> "Analicé el mercado de autos de La Habana con tres fuentes propias: 30 anuncios scrapeados de Revolico, los catálogos de las dos únicas entidades formales que publican precios —Dongfeng y BDC ONE, 65 modelos— y 30 entrevistas anonimizadas. El resultado es una modernización asimétrica: el mercado formal ya ofrece 21 modelos eléctricos, pero el informal sigue siendo Hyundai y Kia de combustión, y el 83 % de los entrevistados dice que en la calle predominan los clásicos. La barrera no es el precio del auto: es la electricidad y el combustible."

### 6.2 Los 5 puntos que deben mencionarse (y nada más)

1. **Tres fuentes, un cruce:** informal (30 anuncios) + formal (10 entidades, 65 modelos con catálogo) + 30 entrevistas → intersección de marcas entre fuentes (solo Dongfeng está en informal y formal).
2. **Asimetría formal-informal:** informal = Hyundai 19/30, SUV 15/30, 27/30 combustión, mediana 31 000 USD; formal = 21/65 eléctricos, 14 849-99 000 EUR sin impuestos, sin año-modelo.
3. **Los clásicos no desaparecieron:** 21 de 30 anuncios son 2021-2026, pero 6 son 2009-2015 y el 83 % de los entrevistados percibe predominio de clásicos; 21 de 30 observan clásicos en la calle.
4. **El eléctrico es una promesa de catálogo, no una realidad de calle:** 21/65 modelos formales vs 3/30 anuncios informales; 26/30 entrevistados con opinión "Mala"; barrera = apagones e infraestructura.
5. **Rigor y límites:** 35 tests en verde, 5 notebooks reproducibles, 23 figuras, y una lista explícita de limitaciones (n pequeño, Alamar 20/30, precios pedidos, sin impuestos, sin año-modelo).

### 6.3 Limitaciones que conviene reconocer **antes** de que las pregunten

- Muestra de conveniencia (30 + 30), sin significación estadística.
- 20/30 entrevistas en Alamar.
- Precios pedidos, no de cierre; informal en USD, formal en EUR sin impuestos.
- 15 modelos de Dongfeng sin precio público ("A consultar"); 8 de 10 entidades sin catálogo.
- Catálogos sin año-modelo → imposible analizar depreciación.
- Una sola plataforma informal (Revolico).
- Datos contextuales (40 % EV 2025, apagones, precios de combustible, salario) provienen de fuentes externas que **no están citadas en el repo**.
- Los datasets finales no se regeneran con un solo comando.

### 6.4 Frases de cierre (elegir una)

- "El mercado formal ya tiene la oferta eléctrica; lo que falta no es el auto, es el enchufe."
- "La modernización del parque no avanza al ritmo de los catálogos, avanza al ritmo de los apagones."
- "Con 30 casos puedo describir un mercado; no puedo hablar en nombre de La Habana. Y eso también es un resultado."

### 6.5 Guion de 5 minutos (si hay que presentar en vivo)

| Min | Contenido | Recurso |
|---|---|---|
| 0:00-0:40 | Pitch + pregunta que guía: ¿se modernizó el parque? | — |
| 0:40-1:30 | Metodología: 3 fuentes, 30/10/30, JSON, limitaciones de muestreo | Tabla de la celda 0 de nb04 |
| 1:30-2:30 | Informal: Hyundai 19/30, SUV 15/30, mediana 31 000 USD, 3 EV | `f01`, `f03`, `f18` |
| 2:30-3:30 | Formal: 2 de 10 con catálogo, 65 modelos, 21 EV, 15 sin precio | `f07`, `f08`, `f19` |
| 3:30-4:20 | Entrevistas y triangulación: 83 % clásicos, 87 % mala opinión, solo Dongfeng en ambas fuentes | `f11`, `f15`, `f20` |
| 4:20-5:00 | Respuesta a las 5 preguntas + 1 limitación + 1 mejora concreta | nb04 §8-§9 |

---

## Anexo A — Verificación reproducible (comandos usados)

```bash
git ls-remote https://github.com/JoReRgEr/Proyecto-Mercado-Automotriz.git   # HEAD = c8d7757
git log --oneline                                                          # 15 commits
python -m pytest tests/ -v                                                 # 35 passed
python -c "..."   # recálculo de: mediana 31000, años (6 / 3 / 21), marcas, motorización,
                  # ratio EV/comb (1.19 informal; 0.95 Dongfeng; 1.59 BDC; 1.09 global),
                  # autonomía EV 216-700 (19 modelos), MD5 de entrevistas, PII
md5sum reports/figures/*.png notebooks/reports/figures/*.png                # 23 pares idénticos
```

## Anexo B — Tabla de discrepancias numéricas (lo que más riesgo tiene)

| Afirmación en el entregable | Dónde | Dato real (recálculo) | Veredicto |
|---|---|---|---|
| "9 anuncios de 2009-2015" | nb04 celda 11 | **6** | ❌ |
| "18 anuncios de 2021-2026" | nb04 celda 11 | **21** | ❌ |
| "9 anuncios, 30 % anteriores a 2015" | nb04 celda 31; `docs/conclusiones.md:12` | **5 (16,7 %)**; 6 (20 %) incluyendo 2015 | ❌ |
| "Los eléctricos cuestan ~el doble" | nb04 celda 34; `docs/conclusiones.md:27` | **1,19×** informal; **1,09×** catálogos | ❌ |
| "40 % de importaciones 2025 eléctricas" | nb04 celda 33; `docs/conclusiones.md:23` | Sin fuente en el repo | ⚠️ no verificable aquí |
| Hyundai 19/30 (63 %) | nb04 celdas 8 y 32 | 19/30 = 63,3 % | ✅ |
| SUV 15/30 (50 %) | nb04 celda 32 | 15/30 | ✅ |
| 3 EV en Revolico | nb04 celdas 10, 34 | 3 (Ioniq 2024, Ioniq 5 2024, Dongfeng BOX 2026) | ✅ |
| 21/65 modelos eléctricos | nb04 celdas 14, 34 | 21 eléctricos, 21 gasolina, 12 híbridos, 11 diésel | ✅ |
| 83 % / 87 % entrevistas | nb04 celda 21 | 25/30 y 26/30 | ✅ |
| 15 modelos sin precio | nb04 celda 17 | 15 de 49 en Dongfeng | ✅ |
| Autonomía EV 220-700 km | `docs/eda_plan.md` | 216-700 km (19 modelos); los 1026/1300 km son híbridos | ✅ con matiz |

## Anexo C — Lo que no se puede determinar con el repositorio

1. **Cómo se generaron exactamente** `catalogos_mercado_formal.json`, el enriquecimiento de `mercado_formal_final.json` y el archivo final de 12 campos: no hay script, ni registro de comandos, ni fecha de ejecución.
2. **La fuente de los datos de contexto** (40 %, apagones, precios de combustible, salario): no hay enlace ni archivo de fuentes.
3. **El origen de la tasa 1005 CUP/EUR** y la fecha de la tasa 920.
4. **El proceso real de las 30 entrevistas** (fecha, lugar exacto, duración, consentimiento): la metodología lo describe, pero no hay registro por entrevista.
5. **Si el corpus de anuncios es íntegramente producto del scraper**: `raw` (30) y `processed/anuncios_revolico.json` (30) no son idénticos en estructura, y el archivo final usa IDs que no siempre aparecen en `raw`; sin un log de ejecución no se puede reconstruir la secuencia.
6. **Cobertura de tests**: no hay herramienta configurada; la afirmación "≈ 0 % sobre `src/`" se basa en que ningún test importa `src/`, no en una medición de `coverage`.

---

**Resumen ejecutivo de riesgos para la defensa**

| Riesgo | Probabilidad de que lo pregunten | Preparación |
|---|---|---|
| Cifras de la prosa vs datos (F-03/04/05) | Muy alta si el jurado abre el notebook | **Corregir antes** (30 min) |
| Reproducibilidad del dataset final (F-06/07) | Alta | Respuesta honesta + plan (§5.1) |
| Tasas de cambio (F-08) | Media-alta | Tabla de tasas con fuente |
| Tests que no prueban código (F-10) | Media | Reconocer + 8 tests unitarios |
| PII en anuncios (F-09) | Baja, pero letal si aparece | **Eliminar antes** |
| Base de datos prometida (F-13) | Media | Corregir README/ESTRUCTURA |
| Fuentes del contexto (F-14) | Alta | `docs/fuentes_contexto.md` |
