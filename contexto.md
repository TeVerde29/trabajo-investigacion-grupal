# Contexto de la sesión — Búsqueda y llenado del Paso 1 (P1_Exploracion)

Fecha de registro: `2026-12-22`  
Archivo Excel actualizado: `Grupo 8.xlsx` (hoja `P1_Exploracion`)  
Carpeta de exportaciones: `BD/`

---

## 1. Objetivo de la sesión

1. Definir exactamente qué filtros marcar en cada base de datos académica según los criterios de inclusión y exclusión de `Grupo 8.xlsx`.
2. Adaptar la ecuación de búsqueda cuando alguna base de datos impone restricciones sintácticas (ScienceDirect, SciELO, IOPscience).
3. Ejecutar y exportar en CSV los resultados de acceso libre (*Open Access*) de **IOPscience** usando Chrome DevTools.
4. Rellenar la hoja **`P1_Exploracion`** de `Grupo 8.xlsx` con los conteos reales de todos los archivos presentes en `BD/`.

---

## 2. Criterios base tomados de `Grupo 8.xlsx` (hoja `INICIO`)

- **Periodo unificado:** enero de 2019 – diciembre de 2026 (estratificado en `2019–2022` y `2023–2026`).
- **Idiomas aceptados:** inglés y español.
- **Tipos de documento incluidos:** artículos de revista arbitrados y actas de congreso indexadas con texto completo disponible.
- **Diseños elegibles:** estudios empíricos, casos organizacionales, auditorías, evaluaciones experimentales o modelos con validación sobre marcos de riesgo de ciberseguridad/IA o amenazas adversariales y *guardrails* en LLM.
- **Exclusiones principales:** anteriores a 2019 o sin fecha verificable; idiomas distintos de inglés/español sin texto completo; editoriales, cartas, resúmenes sin texto completo, tesis de pregrado no indexadas y duplicados; hardware/criptografía de bajo nivel; aplicaciones de LLM sin riesgo/amenaza/defensa; ensayos opinativos sin marco ni evaluación.
- **Decisión adicional del usuario en la sesión:** priorizar resultados de **libre acceso (*Open Access Only*)**.

---

## 3. Ecuación original del usuario

```text
("risk management" OR "risk assessment" OR "cybersecurity risk" OR "information security risk" OR "cyber risk" OR "AI governance" OR "ISO 27005" OR "ISO 23894" OR "NIST CSF" OR "NIST AI RMF" OR "maturity model") AND ("large language model*" OR "LLM" OR "LLMs" OR "foundation model*" OR "generative AI" OR "retrieval-augmented generation" OR "AI agent*") AND ("prompt injection" OR "jailbreak*" OR "data poisoning" OR "adversarial attack*" OR "adversarial machine learning" OR "AI red teaming" OR "MITRE ATLAS" OR "OWASP" OR "guardrail*" OR "defense mechanism*" OR "security control*" OR "mitigation")
```

---

## 4. Detalle por base de datos

### 4.1. IEEE Xplore (`S01`)
- **Resultados iniciales observados (2023–2026, All Results):** 274 (`Conferences`: 202, `Books`: 35, `Journals`: 15, `Magazines`: 10, `Courses`: 6, `Early Access Articles`: 4, `Standards`: 2).
- **Recomendación de filtros:** marcar `Conferences` y `Journals` (opcional `Early Access Articles`); no marcar `Books`, `Magazines`, `Courses` ni `Standards`.
- **Estado final exportado (`BD/IEEE Xplore.csv`):**
  - `Show`: `Open Access Only` (por eso bajó de 202 conferencias a 1).
  - `Content Type`: `Journals` (10) y `Conferences` (1).
  - `Year`: `2024–2026`.
  - **Total registros:** **11**.

### 4.2. ScienceDirect (`S02`)
- **Restricciones de la plataforma:** máximo **8 operadores booleanos** por campo y **sin comodines (`*`)**.
- **Campo recomendado:** `Title, abstract or author-specified keywords`.
- **Ecuación adaptada usada (8 operadores exactos: 6 `OR` + 2 `AND`):**
  ```text
  ("risk management" OR "risk assessment" OR "AI governance") AND ("large language model" OR "LLM" OR "generative AI") AND ("prompt injection" OR "adversarial attack" OR "guardrail")
  ```
- **Ecuación complementaria sugerida (opcional, no combinada en el archivo actual):**
  ```text
  ("NIST AI RMF" OR "ISO 27005" OR "ISO 23894") AND ("large language model" OR "LLM" OR "generative AI") AND ("jailbreak" OR "data poisoning" OR "OWASP")
  ```
- **Resultados observados (2019–2026):** 11 (`Research articles`: 7, `Review articles`: 2, `Mini reviews`: 1, `Other`: 1; `Open access & Open archive`: 9).
- **Filtros marcados:** `Years: 2019–2026`, `Article type: Research articles`, `Access type: Open access & Open archive`.
- **Estado final exportado (`BD/Science Direct.ris`):** **7 registros** (`JOUR`, años `2025–2026`).

### 4.3. EBSCOhost — Biblioteca Virtual CONCYTEC (`S03`)
- **Filtros observados y recomendados:**
  - `Fecha de publicación`: `01/01/2019 - 31/12/2026`.
  - `Idioma`: `english` (verificar si existe `spanish` para marcarlo también).
  - `Texto completo`: marcar.
  - `Publicaciones académicas (arbitradas)`: marcar (cuidando no ocultar conferencias).
  - `Tipos de fuentes`: marcar `Publicaciones académicas` y `Materiales de conferencias`; no marcar `Publicaciones profesionales`, `Revistas` (*magazines*) ni `Críticas`.
- **Observación importante sobre la barra de búsqueda:** en la captura se vio un posible `OR` en lugar de `AND` entre bloques (`("large language model*" OR "LLM*") OR ("risk management"...`). Conviene revisar la cadena exacta aplicada.
- **Exportación:** se recomendó `CSV` (o `RIS` para gestores) y marcar **Seleccionar todos** los campos.
- **Estado final exportado (`BD/EBSCOhost.csv`):** **10 registros** (año `2026`, 39 columnas, correspondiente a la primera página de resultados). Verificar si se requiere exportar las páginas restantes.

### 4.4. SciELO (`S04`)
- **Ecuaciones bilingües propuestas (EN/ES):**
  - *Opción 1 (3 bloques):*
    ```text
    ("risk management" OR "risk assessment" OR "cybersecurity risk" OR "AI governance" OR "ISO 27005" OR "NIST" OR "gestión de riesgos" OR "evaluación de riesgos" OR "riesgo de ciberseguridad" OR "gobernanza de IA") AND ("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "modelo* de lenguaje" OR "IA generativa") AND ("prompt injection" OR "jailbreak*" OR "data poisoning" OR "adversarial attack*" OR "OWASP" OR "guardrail*" OR "mitigation" OR "mitigación" OR "ataque* adversarial*" OR "seguridad")
    ```
  - *Opción 2 (2 bloques, más amplia):*
    ```text
    ("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "modelo* de lenguaje" OR "IA generativa" OR "inteligencia artificial generativa") AND ("cybersecurity" OR "ciberseguridad" OR "risk management" OR "gestión de riesgos" OR "risk assessment" OR "evaluación de riesgos" OR "AI governance" OR "gobernanza" OR "adversarial" OR "prompt injection" OR "OWASP" OR "seguridad de la información")
    ```
- **Estado final exportado (`BD/SciELO.csv`):** **5 registros** (años `2025–2026`, sin fila de encabezados). Idiomas presentes: inglés, español y portugués.

### 4.5. IOPscience (`S05`)
- **Ejecución automatizada con Chrome DevTools MCP (`chrome-devtools-mcp`):**
  - Con la ecuación original con comodines `*` devolvió **0 resultados**.
  - Se adaptó quitando `*` y manteniendo los términos principales:
    ```text
    ("risk management" OR "risk assessment" OR "cybersecurity risk" OR "AI governance" OR "ISO 27005" OR "NIST AI RMF") AND ("large language model" OR "LLM" OR "generative AI") AND ("prompt injection" OR "jailbreak" OR "data poisoning" OR "adversarial attack" OR "OWASP" OR "guardrail" OR "mitigation")
    ```
  - **Sin filtros:** **87 resultados** (`Article`: 65, `Book`: 15, `Chapter`: 7).
  - **Filtrando `Article` + `Open access only`:** **55 resultados**.
  - Como IOPscience no ofrece exportación masiva CSV/RIS en la página de resultados, se extrajeron los 55 registros (título, autores, año, revista, volumen, DOI, URL del artículo, URL del PDF, tipo de publicación, Open Access y resumen) a CSV UTF-8 con BOM.
  - **URL exacta:** `https://iopscience.iop.org/nsearch?terms=%28%22risk+management%22+OR+%22risk+assessment%22+OR+%22cybersecurity+risk%22+OR+%22AI+governance%22+OR+%22ISO+27005%22+OR+%22NIST+AI+RMF%22%29+AND+%28%22large+language+model%22+OR+%22LLM%22+OR+%22generative+AI%22%29+AND+%28%22prompt+injection%22+OR+%22jailbreak%22+OR+%22data+poisoning%22+OR+%22adversarial+attack%22+OR+%22OWASP%22+OR+%22guardrail%22+OR+%22mitigation%22%29&orderBy=relevance&searchDatePeriod=anytime&pubType=article&accessType=open-access`
- **Estado final exportado (`BD/IOPscience.csv`):** **55 registros** (`2024`: 4, `2025`: 15, `2026`: 35, `2027`: 1).
  - *Nota:* hay 1 artículo fechado en `2027`, fuera del rango `2019–2026`, para revisar en `P2_Depuracion` / `P3_Cribado`.

---

## 5. Resumen cargado en `Grupo 8.xlsx` (`P1_Exploracion`)

| Search_ID | Fuente | Plataforma | Registros | Archivo |
| :---: | :--- | :--- | :---: | :--- |
| `S01` | IEEE Xplore | IEEE | 11 | `BD/IEEE Xplore.csv` |
| `S02` | ScienceDirect | Elsevier | 7 | `BD/Science Direct.ris` |
| `S03` | EBSCOhost | EBSCOhost (Biblioteca Virtual CONCYTEC) | 10 | `BD/EBSCOhost.csv` |
| `S04` | SciELO | SciELO | 5 | `BD/SciELO.csv` |
| `S05` | IOPscience | IOP Publishing | 55 | `BD/IOPscience.csv` |
| **Total** | | | **88** | Formula `RESUMEN_PRISMA!B6 = SUM(P1_Exploracion!J6:J205)` |

- **Ejecutor registrado:** `Pedro Giovanni Ricra Figueroa` (Revisor 1 en `INICIO`).
- **Fecha de búsqueda:** `2026-12-22`.
- **Cobertura del protocolo registrada:** `2019-01-01` a `2026-12-31`.

---

## 6. Pendientes sugeridos antes / al iniciar P2

1. Verificar si se desea exportar también **Scopus** (incluida en la lista de bases de datos de `INICIO`).
2. Verificar en **EBSCOhost (`S03`)** si había más de 10 resultados y pegar la ecuación exacta usada.
3. Pegar la ecuación exacta usada en **SciELO (`S04`)**.
4. Consolidar los 5 archivos de `BD/`, normalizar columnas (especialmente `SciELO.csv` sin cabecera y `Science Direct.ris` en formato RIS), detectar duplicados y evaluar el registro de `2027` de IOPscience en `P2_Depuracion`.


---

## 7. Actualización de sesión — Scopus, conversión RIS→CSV, consolidado, P2 y preparación de P3 (`2026-12-30`)

### 7.1. Ruta actual del proyecto y equipo
- **Ruta actual del repositorio:** `c:\Users\falabella\OneDrive\Documentos\Repositorios\trabajo-investigacion-grupal` *(antes era `Repositorio`, ahora `Repositorios` en plural).*
- **Investigador responsable (`INICIO!C19`):** `Dr. Jorge Luis Hilario Rivas`
- **Revisor 1 (`INICIO!C20`):** `Pedro Giovanni Ricra Figueroa`
- **Revisor 2 (`INICIO!C21`):** `Andy Erick Rioja López`

### 7.2. Actualización de `P1_Exploracion` en `Grupo 8.xlsx` (ya aplicada)
Se colocó **Scopus** como primera fuente (`S01`) y se renumeraron las demás (`S02`–`S06`). Total en `RESUMEN_PRISMA!B6`: **385 registros**.

| Fila | `Search_ID` | Fuente | Plataforma | Registros | Archivo |
| :---: | :---: | :--- | :--- | :---: | :--- |
| 6 | `S01` | **Scopus** | Elsevier | **297** | `BD/Scopus.csv` |
| 7 | `S02` | IEEE Xplore | IEEE | 11 | `BD/IEEE Xplore.csv` |
| 8 | `S03` | ScienceDirect | Elsevier | 7 | `BD/Science Direct.ris` |
| 9 | `S04` | EBSCOhost | EBSCOhost | 10 | `BD/EBSCOhost.csv` |
| 10 | `S05` | SciELO | SciELO | 5 | `BD/SciELO.csv` |
| 11 | `S06` | IOPscience | IOP Publishing | 55 | `BD/IOPscience.csv` |

- **Detalle de `S01` (Scopus):** `Search within: Article title, Abstract, Keywords; Year: 2023–2026; Document type: Article, Conference paper; Access: All Open Access; Language: English` (160 Article, 137 Conference paper; 2023: 3, 2024: 25, 2025: 85, 2026: 184).
- **Typo pendiente de corregir en `P1_Exploracion`:** la URL de `S06` IOPscience figura como `https://iopscience.iop.org.org/` (debe ser `https://iopscience.iop.org/`).
- **Pendiente también en `P1_Exploracion`:** agregar a `Andy Erick Rioja López` junto a `Pedro Giovanni Ricra Figueroa` en la columna `Ejecutado por` (`M6:M11`).

### 7.3. Archivos CSV generados en `BD/` (ya creados, UTF-8 con BOM)
1. **`BD/Science Direct.csv`** — 7 registros, 13 columnas. Conversión completa de `BD/Science Direct.ris` sin pérdida de datos (`TY`, `T1`, `AU`, `JO`, `VL`, `SP`, `PY`, `DA`, `SN`, `DO`, `UR`, `KW`, `AB`; campos repetibles `AU` y `KW` unidos con `; `).
2. **`BD/Consolidado_Todas_BD.csv`** — **385 registros**, 23 columnas unificadas (`Registro_ID` `R0001`–`R0385`), ordenados `S01`→`S06`, sin eliminar duplicados y 0 títulos vacíos.
3. **`BD/Consolidado_Sin_Duplicados.csv`** — **369 registros** únicos dentro del periodo `2019–2026`.

### 7.4. Estado actual de `P2_Depuracion` en `Grupo 8.xlsx` (ya aplicado)
- Filas `6–390`: **385 registros** importados (`R0001`–`R0385`), 1 fila por registro.
- **15 duplicados exactos eliminados (`Eliminar duplicado`, `DUP01`–`DUP15`):** todos coinciden 100% por DOI normalizado y título normalizado con `S01 Scopus`:
  - `S03 ScienceDirect`: **7** duplicados
  - `S02 IEEE Xplore`: **4** duplicados
  - `S04 EBSCOhost`: **3** duplicados
  - `S06 IOPscience`: **1** duplicado
  - `S05 SciELO`: **0** duplicados
- **Casi duplicados (similitud de título ≥ 0.85):** **0** pares encontrados.
- **1 retirada por otro motivo (`Retirar por otro motivo`):** `R0344` (`S06 IOPscience`, año `2027`, fuera del periodo `2019–2026`).
- **369 registros conservados (`Conservar`):** `S01 Scopus`: 297 · `S02 IEEE Xplore`: 7 · `S04 EBSCOhost`: 7 · `S05 SciELO`: 5 · `S06 IOPscience`: 53.
- **Fórmula `RESUMEN_PRISMA!B9`:** `385 − 15 − 1 = 369`.
- **Pendiente en `P2_Depuracion`:** actualmente la columna `Revisor` (`N6:N390`) solo tiene a `Pedro Giovanni Ricra Figueroa`; el usuario pidió poner a **ambos**: `Pedro Giovanni Ricra Figueroa; Andy Erick Rioja López`.

### 7.5. Auditoría rápida contra `ACTIVIDADES`
- **`P1` (filas 6–15):** pregunta, objetivo, PICOD, bases, ecuación booleana, fechas/filtros y conteos están cumplidos. Puntos a cuidar: documentar explícitamente *Open Access Only* en `INICIO`, literatura gris marcada como `No aplica` si no se usará, verificar paginación/operadores de `EBSCOhost (S04)` y corregir la URL de `IOPscience (S06)`.
- **`P2` (filas 16–20):** duplicados exactos, trazabilidad (`DUP01`–`DUP15`, ID retenido, observaciones) y conciliación PRISMA cumplidos. Se usó CSV/Python (`Otro`) en vez de un gestor como Zotero/Mendeley/Rayyan.
- **`ACTIVIDADES` (filas 6–25):** todavía están en `No iniciado` sin responsable/fecha/evidencia; el usuario pidió rellenarlas hasta donde se completó (Pasos 1, 2 y 3).

### 7.6. Tarea pendiente lista para ejecutar en la nueva sesión
Ya se creó el script **`ejecutar_p3_y_actualizar_excel.py`** en la raíz del proyecto (`c:\Users\falabella\OneDrive\Documentos\Repositorios\trabajo-investigacion-grupal\ejecutar_p3_y_actualizar_excel.py`), **aún NO ejecutado** (se bloqueó en la sesión anterior porque la terminal apuntaba a la ruta antigua `Repositorio` en singular).

En el nuevo chat (ya abierto en `Repositorios`), ejecutar el script con `Grupo 8.xlsx` cerrado en Excel para:
1. Actualizar `P1_Exploracion` (`Ejecutado por` con ambos revisores + corregir URL `iopscience.iop.org`).
2. Actualizar `P2_Depuracion` (`Revisor` con ambos nombres en las 385 filas).
3. Ejecutar `P3_Cribado` sobre los **369 registros** de `BD/Consolidado_Sin_Duplicados.csv` (piloto `n=20`, revisión dual independiente `R1`/`R2`, preservando las fórmulas de concordancia en columna `I`, resolución por consenso PRISMA, separación de revisiones secundarias/surveys) y exportar `BD/P3_Cribado_Resultados.csv` y `BD/P3_Avanzan_Elegibilidad.csv`.
4. Rellenar `ACTIVIDADES` filas `6–25` (Pasos 1, 2 y 3) con `Estado`, `Responsable` (ambos), `Fecha de cierre` y `Evidencia / observaciones`.
5. Verificar los resultados finales en `RESUMEN_PRISMA` y `P3_Cribado`.
