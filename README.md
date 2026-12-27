# RLC Second-Order Systems

**Circuitos de segundo orden · teoría, polos y respuesta**

**Estado:** Dossier publicado; ejecución SPICE no acreditada. · `TATTO-03`

[Atlas de ingeniería visual](https://github.com/alonsoalvaradohr/engineering-visual-atlas) · [Objetivo](GOAL.md) · [Plan](PLAN.md)

![Validación de los regímenes de segundo orden RLC](figures/validation_rlc_regimes.png)

[Dossier PDF](main.pdf) · [Fuente LaTeX](main.tex) · [Modelo de validación Python](simulations/python/validate_rlc_agnostic.py)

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
  - `rlc_forearm_{clean,math_clean,overlay}.{tex,pdf}` (plantillas 1:1 de antebrazo, `0 G / 0 g`, MediaBox `[-2.5,51] x [-1.5,30] cm`).
  - `equations/eq_01..07.{tex,pdf}` (7 ecuaciones canónicas individuales).
- `figures/renders/`: rasterizaciones a `300 dpi` (`rlc_forearm_*.png` y `equations/eq_01..07.png`).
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

---

**Licencia:** [licencia publicada del Atlas (CERN-OHL-S-2.0)](https://github.com/alonsoalvaradohr/engineering-visual-atlas/blob/main/LICENSE). Este repositorio independiente no incorpora actualmente un archivo `LICENSE` propio; el enlace no amplía por sí mismo los permisos de reutilización.
