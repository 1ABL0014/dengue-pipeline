# Identificación de regiones candidatas en proteínas del virus del dengue para diagnóstico (ADN/ARN/proteína) o vacuna

Pipeline bioinformático, paso a paso, para identificar regiones conservadas y específicas de las proteínas del dengue (DENV-1 a DENV-4) a partir de datos públicos de GenBank/NCBI Virus (y GISAID si se dispone de acceso), con validación experimental posterior en laboratorio.

## Objetivo

Identificar regiones candidatas para:

1. **Diagnóstico molecular** (primers/sondas para ADN o ARN, RT-qPCR).
2. **Diagnóstico por proteína** (p. ej. NS1 o dominio III de la proteína E para serología o antígeno).
3. **Antígeno vacunal** (epítopos B y T conservados entre serotipos).

Contexto: en el Perú se administra TAK-003 (Qdenga), vacuna tetravalente atenuada de dos dosis. En Brasil, Butantan-DV es una vacuna tetravalente atenuada de dosis única. Ambas son atenuadas, lo que exige distinguir la viremia vacunal de la infección silvestre (ver Paso 07).

## Índice de pasos

| Paso | Carpeta / archivo | Qué produce |
|------|-------------------|-------------|
| 00 | `pasos/00-criterios.md` | Objetivo y criterios de selección |
| 01 | `pasos/01-adquisicion.md` | Secuencias descargadas y metadatos |
| 02 | `pasos/02-curacion.md` | Dataset curado |
| 03 | `pasos/03-alineamiento.md` | Alineamientos por proteína y serotipo |
| 04 | `pasos/04-conservacion.md` | Entropía y bloques conservados |
| 05 | `pasos/05-accesibilidad.md` | Regiones expuestas y estructura |
| 06 | `pasos/06-epitopos.md` | Epítopos B y T (rama vacunal) |
| 07 | `pasos/07-especificidad.md` | Especificidad y diferenciación vacuna vs silvestre |
| 08 | `pasos/08-diseno.md` | Primers, sondas y péptidos |
| 09 | `pasos/09-scoring.md` | Ranking de candidatos |
| 10 | `pasos/10-validacion.md` | Plan de validación experimental |
| 11 | `pasos/11-documentacion.md` | Documento final y bitácora |

## Cómo usar este repositorio

- Cada paso tiene una sección **Continuar** (criterio para avanzar) y **Registro de resultados** (tabla para completar).
- Los resultados (figuras, tablas, capturas) se guardan en `resultados/imagenes/` y se enlazan desde el paso correspondiente con el formato `![descripción](../resultados/imagenes/archivo.png)`.
- Los datos crudos no se suben al repositorio si las licencias de GISAID lo prohíben. Se registran accesiones y metadatos en su lugar.

## Estructura

```
dengue-pipeline-github/
├── README.md
├── pasos/           (00 a 11, un archivo por paso)
└── resultados/
    └── imagenes/    (figuras y capturas por paso)
```

## Licencia y citas

Pendiente de definir por el autor antes de publicar.
