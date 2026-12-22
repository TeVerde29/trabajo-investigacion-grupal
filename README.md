# Gestión de riesgos de ciberseguridad en organizaciones y sistemas basados en LLM (Revisión de alcance, 2019–2026)

Repositorio de trabajo del **Grupo 8** para la revisión de alcance (*scoping review*) estructurada bajo el flujo **PRISMA 2020** (Pasos 1 a 5). Centraliza las propuestas, matrices individuales, guías metodológicas, exportaciones crudas de bases de datos académicas y el registro operativo principal (`Grupo 8.xlsx`).

## Tabla de contenidos

- [Resumen del proyecto](#resumen-del-proyecto)
- [Pregunta de investigación y marco PICOD](#pregunta-de-investigación-y-marco-picod)
- [Criterios de elegibilidad](#criterios-de-elegibilidad)
- [Flujo de trabajo PRISMA 2020](#flujo-de-trabajo-prisma-2020)
- [Estado actual: Paso 1 completado](#estado-actual-paso-1-completado)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Equipo de investigación](#equipo-de-investigación)
- [Notas y limitaciones actuales](#notas-y-limitaciones-actuales)
- [Licencia](#licencia)

## Resumen del proyecto

Este repositorio documenta y ejecuta una revisión de alcance sobre **modelos y marcos de gestión de riesgos de ciberseguridad en organizaciones y sistemas basados en Modelos de Lenguaje Grande (LLM)**, abarcando:

- Marcos de gobernanza y gestión de riesgos (p. ej., ISO 27005, ISO 23894, NIST CSF, NIST AI RMF, modelos de madurez).
- Amenazas adversariales y técnicas de evasión (*prompt injection*, *jailbreak*, *data poisoning*, ataques adversariales).
- Mecanismos de defensa y *guardrails*, junto con su cobertura, desempeño y evidencia de validación.

Está dirigido a los integrantes del Grupo 8, al investigador responsable y a lectores que necesiten auditar la trazabilidad de las búsquedas y conteos desde la identificación inicial hasta la inclusión final.

## Pregunta de investigación y marco PICOD

> **Pregunta:** ¿Qué modelos y marcos de gestión de riesgos de ciberseguridad se han propuesto, implementado o evaluado en organizaciones entre 2019 y 2026 para gobernar y mitigar los riesgos asociados a sistemas basados en Modelos de Lenguaje Grande (LLM), incluidas sus amenazas adversariales, técnicas de evasión y mecanismos de defensa o *guardrails*, y cuál es su cobertura, desempeño y evidencia de validación?

| Componente | Descripción registrada en `Grupo 8.xlsx` |
| :--- | :--- |
| **P – Población** | Organizaciones públicas y privadas y sus sistemas de información que adoptan o gobiernan LLM en producción (API, asistentes conversacionales, flujos RAG o agentes). |
| **I/E – Intervención / exposición** | (1) Adopción o evaluación de marcos y modelos de gestión de riesgos de ciberseguridad e IA; (2) exposición a amenazas adversariales en LLM y aplicación de defensas o *guardrails*. |
| **C – Comparador** | No obligatorio (revisión de alcance). Cuando se reporta: comparación entre marcos/etapas de riesgo, o LLM sin defensa frente a LLM con *guardrails*. |
| **O – Desenlaces** | Nivel organizacional (etapas cubiertas, controles, auditoría/madurez), técnico LLM (vectores de ataque, eficacia defensiva, costo operacional) e integrador (articulación marco–defensa y brechas). |
| **D – Diseño** | Estudios primarios empíricos, evaluaciones experimentales u operacionales, estudios de caso organizacionales, auditorías y propuestas de marcos con validación aplicada (2019–2026). Las revisiones previas se registran por separado para evitar doble conteo. |

## Criterios de elegibilidad

| Tipo | Criterios definidos en `Grupo 8.xlsx` (hoja `INICIO`) |
| :--- | :--- |
| **Inclusión** | Publicaciones entre enero de 2019 y diciembre de 2026 (estratificado en 2019–2022 y 2023–2026); idiomas inglés y español; artículos de revista arbitrados y actas de congreso indexadas con texto completo disponible; estudios empíricos, casos, auditorías, evaluaciones experimentales o modelos con validación sobre marcos de riesgo de ciberseguridad/IA o amenazas adversariales y *guardrails* en LLM. |
| **Exclusión** | Estudios anteriores a 2019 o sin fecha verificable; idiomas distintos de inglés/español sin texto completo; editoriales, cartas, resúmenes sin texto completo, tesis de pregrado no indexadas y duplicados; estudios centrados solo en hardware/criptografía de bajo nivel o aplicaciones de LLM sin componente de riesgo, amenaza o defensa; ensayos opinativos sin marco ni evaluación. |

## Flujo de trabajo PRISMA 2020

El libro operativo `Grupo 8.xlsx` organiza el proyecto en 5 pasos enlazados automáticamente con la hoja `RESUMEN_PRISMA`:

```mermaid
flowchart LR
    P1["P1 · Exploración<br/>(88 registros)"] --> P2["P2 · Depuración<br/>(pendiente)"]
    P2 --> P3["P3 · Cribado<br/>(pendiente)"]
    P3 --> P4["P4 · Elegibilidad<br/>(pendiente)"]
    P4 --> P5["P5 · Inclusión<br/>(pendiente)"]
```

## Estado actual: Paso 1 completado

La hoja `P1_Exploracion` de [Grupo 8.xlsx](Grupo%208.xlsx) registra **5 búsquedas** en bases de datos académicas (**88 registros identificados** en total, fecha de registro: `2026-12-22`):

| Search_ID | Base de datos | Archivo exportado | Registros | Años detectados | Observación principal |
| :---: | :--- | :--- | :---: | :---: | :--- |
| `S01` | IEEE Xplore | [`BD/IEEE Xplore.csv`](BD/IEEE%20Xplore.csv) | 11 | 2024–2026 | Open Access Only (10 Journals, 1 Conference). |
| `S02` | ScienceDirect | [`BD/Science Direct.ris`](BD/Science%20Direct.ris) | 7 | 2025–2026 | Ecuación adaptada al límite de 8 operadores y sin `*`; Research articles + Open access & Open archive. |
| `S03` | EBSCOhost | [`BD/EBSCOhost.csv`](BD/EBSCOhost.csv) | 10 | 2026 | Exportada la primera página (10 registros); verificar si falta exportar páginas adicionales. |
| `S04` | SciELO | [`BD/SciELO.csv`](BD/SciELO.csv) | 5 | 2025–2026 | Archivo CSV sin fila de encabezados; incluye registros en inglés, español y portugués. |
| `S05` | IOPscience | [`BD/IOPscience.csv`](BD/IOPscience.csv) | 55 | 2024–2027 | Ecuación adaptada sin `*`; Article + Open access only. Incluye 1 registro de `2027` fuera del rango `2019–2026`. |
| **Total** | | | **88** | | Suma automática en `RESUMEN_PRISMA!B6`. |

> El detalle completo de decisiones de filtrado, ecuaciones adaptadas y notas de la sesión está documentado en [`contexto.md`](contexto.md).

### Pasos pendientes

- **P2 · Depuración (`P2_Depuracion`):** consolidar los 5 archivos de `BD/`, normalizar columnas y eliminar duplicados.
- **P3 · Cribado (`P3_Cribado`):** revisión por título y resumen.
- **P4 · Elegibilidad (`P4_Elegibilidad`):** evaluación a texto completo y registro de motivos de exclusión.
- **P5 · Inclusión (`P5_Inclusion`):** extracción y caracterización de los estudios incluidos.

## Estructura del repositorio

```text
trabajo-investigacion-grupal/
├── BD/                                      # Exportaciones crudas de bases de datos (Paso 1)
│   ├── EBSCOhost.csv                        # 10 registros (CSV, primera página)
│   ├── IEEE Xplore.csv                      # 11 registros (CSV, Open Access Only)
│   ├── IOPscience.csv                       # 55 registros (CSV, Open Access Only, extraído de web)
│   ├── SciELO.csv                           # 5 registros (CSV sin encabezados)
│   └── Science Direct.ris                   # 7 registros (RIS, Research articles + Open access)
├── Ricra Figueroa/                          # Entregables individuales de Pedro Giovanni Ricra Figueroa
│   ├── ANÁLISIS BIBLIOMÉTRICO.docx
│   ├── MATRIZ_DELI_RICRA_FIGUEROA_PEDRO_GIOVANNI.docx
│   └── Ricra_Figueroa_Pedro_Giovanni_Entregable1.docx
├── Rioja Lopez/                             # Entregables individuales de Andy Erick Rioja López
│   ├── ANÁLISIS BIBLIOMÉTRICO_RIOJA_LOPEZ_ANDY_ERICK.docx
│   ├── MATRIZ DE DTI_RIOJA_LOPEZ_ANDY_ERICK.docx
│   └── RIOJA_LOPEZ_ANDY_ERICK_Entregable1.docx
├── Grupo 8.xlsx                             # Formulario operativo PRISMA 2020 (P1 completado)
├── Paso 1.pdf                               # Guía del Paso 1
├── Paso 2.pdf                               # Guía del Paso 2
├── Paso 3.pdf                               # Guía del Paso 3
├── Paso 4.pdf                               # Guía del Paso 4
├── Paso 5.pdf                               # Guía del Paso 5
├── Propuesta_definida.docx                  # Propuesta definida del equipo
├── Propuesta_Tema_Equipo_8.docx             # Propuesta inicial del tema del Grupo 8
├── contexto.md                              # Bitácora detallada de búsquedas, filtros y ecuaciones
└── README.md                                # Documentación principal del repositorio
```

## Equipo de investigación

Según la hoja `INICIO` de `Grupo 8.xlsx`:

- **Investigador responsable:** Dr. Jorge Luis Hilario Rivas
- **Revisor 1:** Pedro Giovanni Ricra Figueroa
- **Revisor 2:** Andy Erick Rioja López

## Notas y limitaciones actuales

- **Acceso abierto:** en esta ejecución de P1 se priorizaron resultados de acceso abierto (*Open Access* / texto completo disponible) en IEEE Xplore, ScienceDirect, EBSCOhost e IOPscience. Esta decisión debe reportarse como delimitación metodológica si se busca reproducir el estudio.
- **Base pendiente:** en el protocolo (`Grupo 8.xlsx`) también se menciona **Scopus**, que aún no cuenta con archivo exportado en la carpeta `BD/`.
- **Estrategias por verificar:** en `P1_Exploracion`, conviene confirmar y pegar la cadena exacta utilizada en las barras de búsqueda de **EBSCOhost (`S03`)** y **SciELO (`S04`)**.
- **Registro fuera de rango:** `BD/IOPscience.csv` contiene 1 artículo con año `2027` (`2024: 4, 2025: 15, 2026: 35, 2027: 1`), pendiente de depuración en P2/P3.
- **Sin código ni entorno de compilación:** este repositorio es estrictamente documental y de datos de investigación; no incluye scripts de ejecución, pruebas automatizadas ni archivo de licencia.

## Licencia

No se ha encontrado un archivo `LICENSE` en el repositorio.
