# Inferencia en Modelos de Gauss-Markov

[![R](https://img.shields.io/badge/R-%E2%89%A54.0-blue.svg)](https://www.r-project.org/)
[![LaTeX](https://img.shields.io/badge/LaTeX-XeLaTeX-green.svg)](https://www.latex-project.org/)
[![HTML5](https://img.shields.io/badge/Web-HTML5%20Interactivo-orange.svg)](Presentacion/presentacion.html)
[![Status](https://img.shields.io/badge/Status-Completado-brightgreen.svg)]()

Repositorio del trabajo encomendado para el curso de **Modelos Lineales I** (Departamento Académico de Estadística e Informática — UNALM).

Aborda la aplicación teórica y computacional de modelos lineales de Gauss-Markov con matrices de diseño de rango deficiente, cubriendo estimabilidad, formas cuadráticas, intervalos de confianza y pruebas de hipótesis lineales generales.

---

## Contenido Teórico y Práctico

1. **Modelación Matricial y Estimabilidad:** Formulación $y = X\beta + e$, cálculo de inversas generalizadas $(X^TX)^-$, verificación de estimabilidad ($\lambda^T H = \lambda^T$) y solución particular de ecuaciones normales.
2. **Formas Cuadráticas y ANOVA:** Descomposición matricial de sumas de cuadrados ($SCReg$, $SCE$, $SCTotal$), estimación de $\hat{\sigma}^2$ y contraste global $F$.
3. **Medias Ponderadas e Intervalos de Confianza:** Estimadores B.L.U.E., varianzas e intervalos al $(1-\alpha)$ para combinaciones lineales ponderadas.
4. **Contrastes Lineales y Ortogonalidad:** Construcción de contrastes independientes y ortogonales bajo la métrica $(X^TX)^-$ ($\lambda_i^T G \lambda_j = 0$).
5. **Pruebas de Hipótesis Lineales Generales ($H_0: \Lambda\beta = d$):** Verificación de estimabilidad de $\Lambda$, cálculo de $SCH_0$ y contraste $F$ con regiones críticas.

---

## Estructura del Repositorio

```text
LinearModels_GM_Infe_applications/
├── Draft/
│   ├── draft.pdf             # Resolución manuscrita original de los ejercicios
│   └── MLI.R                 # Script en R con los cálculos matriciales
├── Informe/
│   ├── informe_final.Rmd     # Informe reproducible en R Markdown
│   ├── informe_final.pdf     # Informe final compilado en PDF (XeLaTeX)
│   ├── preamble.tex          # Preámbulo y configuración tipográfica LaTeX
│   └── logo.png              # Escudo institucional UNALM
├── Presentacion/
│   ├── presentacion.html     # Documento web interactivo (LaTeX, código R, gráficos F y formulario)
│   └── logo.png              # Escudo institucional UNALM para la vista web
└── README.md                 # Documentación del proyecto
```

---

## Recursos y Uso Rápido

- **Informe PDF:** [Informe/informe_final.pdf](Informe/informe_final.pdf) (compilable con `rmarkdown::render("Informe/informe_final.Rmd")`).
- **Presentación Web Interactiva:** Abrir [Presentacion/presentacion.html](Presentacion/presentacion.html) en el navegador (incluye desarrollo analítico, pestañas de código en R, gráficas SVG de la distribución $F$ y formulario de la unidad).
- **Borrador y Script:** [Draft/draft.pdf](Draft/draft.pdf) y [Draft/MLI.R](Draft/MLI.R).

---

## Información Académica y Autores

- **Institución:** Universidad Nacional Agraria La Molina (UNALM)
- **Facultad:** Economía y Planificación (FEP) — Departamento Académico de Estadística e Informática
- **Curso:** Modelos Lineales I
- **Docente:** Mg. Samuel Huamaní Flores
- **Grupo 5:**
  - Jonnathan Jesús Pedraza Laboriano (20231505)
  - Luis Cortegana Quispe (20230388)
  - Miguel Encinas Alvarez (20230391)
  - Fiorella Fuente Bueno (20230395)
  - Flavia M. Vasquez Velasquez (20230417)
