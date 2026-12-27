<div align="center">

# RLC Second-Order Systems
### Arquitectura dual serie/paralelo y dinámica de segundo orden

[![LaTeX](https://img.shields.io/badge/LaTeX-TikZ-479A5F?style=for-the-badge&logo=latex)](figures/tikz/master_rlc_second_order.tex)
[![Dossier](https://img.shields.io/badge/Dossier-21_paginas-005596?style=for-the-badge)](main.pdf)
[![Estado](https://img.shields.io/badge/Estado-Dossier_publicado-64748B?style=for-the-badge)](PLAN.md)

[Atlas de ingeniería](https://github.com/alonsoalvaradohr/engineering-visual-atlas) · [Objetivo](GOAL.md) · [Plan](PLAN.md) · [Dossier completo](main.pdf)

</div>

---

## Vista previa del esquema maestro

<div align="center">

[![RLC Second-Order Systems: figura original](docs/visual/main-p13-figure-3-1.png)](main.pdf#page=13)

*Figura 3.1, página 13 de 21 del dossier original.*

[PDF vectorial](figures/tikz/master_rlc_second_order.pdf) · [Fuente](figures/tikz/master_rlc_second_order.tex)

</div>

Ecuación canónica, circuitos duales RLC serie/paralelo, polos, respuestas normalizadas y transferencia del dossier. Se separan los modelos de simulación de las propiedades analíticas.

---

## Arquitectura conceptual

Navegación conceptual de los bloques; la representación técnica exacta está en la figura original.

~~~mermaid
flowchart LR
    A["Topología RLC serie/paralelo"] --> B
    B["Ecuación diferencial canónica"] --> C
    C["Raíces y amortiguamiento"] --> D
    D["Respuesta temporal y frecuencia"]
    classDef a fill:#1e293b,stroke:#3b82f6,color:#f8fafc
    classDef b fill:#0f172a,stroke:#10b981,color:#f8fafc
    class A,B a
    class C,D b
~~~

---

## Validación computacional documentada

<div align="center">

[![Figura de validación original](figures/validation_rlc_regimes.png)](main.pdf#page=18)

*Figura 4.1, página 18 de 21; evidencia publicada del dossier.*

</div>

| Motor | Fuente | Resultados publicados |
| :--- | :--- | :--- |
| Python | [Modelo](simulations/python/validate_rlc_agnostic.py) | [Métricas](simulations/python/results_metrics.json) |
| MATLAB | [Modelo](simulations/matlab/validate_rlc_agnostic.m) | [Métricas](simulations/matlab/results_metrics_matlab.json) |

No se ejecutaron nuevas simulaciones para esta actualización de portada.

Dossier técnico-científico autocontenido, paramétricamente agnóstico y reproducible en **LuaLaTeX** sobre circuitos RLC de segundo orden (serie y paralelo dual), geometría de polos en el plano $s$, respuesta temporal/frecuencial, estabilidad energética de Lyapunov y gemelos digitales embebidos bajo **ISO 32000-1**.

## Estructura de Entregables
- `main.tex` / `main.pdf`: dossier principal compilado con LuaLaTeX (5 gemelos digitales embebidos).
- `KnowledgeBase/`:
  - `CATALOG_PRIMARY_SOURCES.md`
  - `01_second_order_rlc_theory.md`
- `preamble/`: `packages.tex`, `macros.tex`, `circuitikz_styles.tex`.
- `chapters/`: 4 capítulos modulares (`wrapper` + `body`).
- `appendices/A_digital_twins.tex`: incrustación `embedfile` ISO 32000-1 e instrucciones de reproducción.
- `figures/tikz/`:
  - `master_rlc_second_order.{tex,pdf}` (lámina maestra CircuiTikZ + TikZ + PGFPlots).

  - `equations/eq_01..07.{tex,pdf}` (7 ecuaciones canónicas individuales).
- `figures/renders/`: rasterizaciones de ecuaciones canónicas.
- `figures/validation_rlc_regimes.png`: gráfica comparativa monocromática de 4 paneles.
- `simulations/`:
  - `spice/rlc_second_order_parametric.cir` (netlist portable SPICE3f5/NGSPICE).
  - `python/validate_rlc_agnostic.py` + `results_metrics.json`.
  - `matlab/validate_rlc_agnostic.m` + `results_metrics_matlab.json`.

## Reproducción Rápida
```powershell
# 1. Validación Python (NumPy/SciPy DOP853)
python simulations/python/validate_rlc_agnostic.py

# 2. Validación cruzada MATLAB R2026b núcleo (ode45, sin toolboxes)
matlab -batch "run('simulations/matlab/validate_rlc_agnostic.m')"

# 3. Extracción de gemelos digitales desde main.pdf
pdfdetach -saveall main.pdf

# 4. Compilación de dossier
lualatex main.tex
lualatex main.tex
```

> **Nota sobre SPICE:** `ngspice` no está instalado en el entorno anfitrión; el archivo `simulations/spice/rlc_second_order_parametric.cir` se entrega y embebe como gemelo digital portable SPICE3f5/NGSPICE, mientras que la validación numérica documentada compara las ejecuciones cruzadas entre Python y MATLAB R2026b.


## Estado y continuidad

- [x] Dossier existente publicado y portada con figura original.
- [ ] Dossier publicado y gráfica comparativa preservada. Ejecución SPICE no acreditada; revisión integral y aceptación pendientes según el plan.

<details>
<summary>Procedencia verificable de la vista previa</summary>

Rasterización fiel de la página física 13 de main.pdf a 180 dpi. SHA-256 del PDF original: 137d823b31e3d55c04721cc2f85885d6c9a6cdd64a28f0b6cdb3a4e7272066ff. Se conserva el PNG original de validación. No se modificaron fuentes, ecuaciones, simulaciones ni PDF.

</details>

---

## Contribuciones y comunidad

[Guía de contribución](CONTRIBUTING.md) · [Código de conducta](CODE_OF_CONDUCT.md) · [Citación del repositorio](CITATION.cff)

Las sugerencias y revisiones documentadas son bienvenidas mediante issues y pull requests. No se considera aceptado un cambio hasta satisfacer los criterios del proyecto.


**Referencias técnicas:** [catálogo de fuentes primarias](KnowledgeBase/CATALOG_PRIMARY_SOURCES.md) y [plan de validación](PLAN.md). Los estándares descritos son los documentados en el proyecto, no una certificación independiente.


## Licencia y citación

[Licencia CERN-OHL-S-2.0 del proyecto de referencia original](https://github.com/alonsoalvaradohr/linear-regulated-power-supply/blob/v1.0.0/LICENSE). Este repositorio independiente no incorpora actualmente un archivo LICENSE propio; el enlace no amplía por sí mismo los permisos de reutilización.

<div align="center">
<sub>Alonso Alvarado Hernández · Ingeniería, documentación y reproducibilidad.</sub>
</div>
