# 📌 Letalidad Vial por Localidad en Bogotá

> ⚠️ Estado: ***EN DESARROLLO*** Versión académica

Estimación bayesiana de la probabilidad de que un siniestro vial tenga muertos, por localidad de Bogotá (2015–2020). Combina modelos Beta-Binomial y Gamma-Poisson con pruebas de bondad de ajuste, verificación en JAGS, un modelo jerárquico y una aplicación Shiny local para decidir por localidad.

---

## 👥 Autores

JUAN DANIEL TRIANA MANJARRÉS  
- MARÍA PAULA BONILLA MARTÍNEZ → [maria.bmartinez@mail.escuelaing.edu.co](mailto:maria.bmartinez@mail.escuelaing.edu.co)  
- [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC) → [juan.guayazan-c@mail.escuelaing.edu.co](mailto:juan.guayazan-c@mail.escuelaing.edu.co)  

Proyecto Integrador 2  
Coordinación de Ingeniería Estadística  
Programa de Ingeniería Estadística  
Escuela Colombiana de Ingeniería Julio Garavito  
2026-2  

---

## 🧠 Índice

- 📌 [Nombre del Proyecto](#-letalidad-vial-por-localidad-en-bogotá)
- 👥 [Autores](#-autores)
- 🚀 [Características](#-características)
- ⚙️ [Tecnologías](#️-tecnologías)
- 📦 [Instalación y Requisitos](#-instalación-y-requisitos)
- ▶️ [Uso](#️-uso)
- 🧪 [Pruebas](#-pruebas)
- 📁 [Estructura del Proyecto](#-estructura-del-proyecto)
- 📌 [TODOs / Funcionalidades Futuras](#-todos--funcionalidades-futuras)
- 📊 [Estadísticas del Repositorio](#-estadísticas-del-repositorio)
- 📄 [Licencia](#-licencia)

---

## 🚀 Características

- ✅ Modelos Beta-Binomial por localidad y Gamma-Poisson, con prior histórica, sensibilidad y validación predictiva.
- ✅ Efecto de la cuarentena de 2020 sobre la proporción de siniestros con muertos.
- ✅ Intervalos HPD, funciones de pérdida, ROPE y factor de Bayes.
- ✅ Verificación en JAGS con diagnósticos de convergencia y extensión jerárquica.
- ✅ Aplicación Shiny local de decisión por localidad.

### Hallazgos principales

- Proporción de siniestros con muertos: 1,53 % en Bogotá. No es constante entre años ni entre localidades.
- Usme (3,2 %), Ciudad Bolívar (2,6 %) y Rafael Uribe Uribe (2,3 %) están claramente por encima de Bogotá (1,40 % en 2018-2020); Kennedy es compatible con la ciudad.
- En la cuarentena de 2020 hubo menos siniestros pero más mortales (1,90 % frente a 1,40 %).
- Usme se eligió por tener la mayor proporción observada; el modelo jerárquico corrige ese sesgo de selección y mantiene la conclusión.
- La conclusión es una **prioridad por letalidad**: Usme tiene la mayor probabilidad de que un siniestro deje muertos. En número esperado de siniestros con muertos ocupa el puesto 9 de 19 (unos 58), y el análisis no estima el efecto de intervenir, así que no dice cuántas muertes se evitarían.

---

## ⚙️ Tecnologías

- Lenguaje(s): `R`
- Herramientas: `RStudio`, `R Markdown`, `JAGS`, `Shiny`
- Dependencias: `readxl`, `dplyr`, `tidyr`, `ggplot2`, `rjags`, `coda`

---

## 📦 Instalación y Requisitos

### Clonar el repositorio
```bash
git clone https://github.com/JuanGuayazanC/Siniestros-Viales-Bogota-Bayesiano-PRI2IT.git
```

### Requisitos

* R con los paquetes `readxl`, `dplyr`, `tidyr`, `ggplot2`, `rjags` y `coda`
* **JAGS** instalado en el sistema ([mcmc-jags.sourceforge.io](https://mcmc-jags.sourceforge.io)); `rjags` no funciona sin él

### Instalación

1. Descargar el conjunto de datos «Siniestros Viales Consolidados Bogotá D.C.» (Secretaría Distrital de Movilidad, CC BY 4.0) desde [datosabiertos.bogota.gov.co](https://datosabiertos.bogota.gov.co/dataset/siniestros-viales-consolidados-bogota-d-c). Cobertura real: **2015-01-01 a 2020-12-31** (196.152 siniestros; 422.416 actores viales).
2. Guardar el xlsx en `data/raw/siniestros_viales_consolidados_bogota_dc.xlsx` (no se versiona por su tamaño, ~49 MB).

---

## ▶️ Uso

Abrir `analysis/informe-letalidad-vial.Rmd` en RStudio y ejecutar o hacer Knit. Leer el xlsx tarda un par de minutos.

- `analysis/informe-letalidad-vial.Rmd`: análisis completo y reproducible (supuestos, prior histórica, Beta-Binomial por localidad, cuarentena de 2020, sensibilidad, validación predictiva, Gamma-Poisson, intervalos HPD, funciones de pérdida, ROPE y factor de Bayes, JAGS y extensión jerárquica).
- `app/app.R`: aplicación Shiny local de decisión por localidad.
- `scripts/00_importar.R`, `scripts/01_eda.R` y `scripts/02_eda_completo.R`: EDA exploratorio inicial.
- `scripts/04_figuras_presentacion.R`: genera figuras para Canva con el periodo y prior del diseño final.
- `docs/`: documento final, guion de exposición e informe HTML. El informe HTML es un render anterior y está **desactualizado**; vuelve a tejer el Rmd antes de usarlo como informe final.

> [!NOTE]
> `archivo/` contiene el borrador previo, el script `03_beta_binomial_usme.R` y las salidas `10_usme_*` de un análisis piloto (prior Bogotá 2015–2019 y Usme 2020). **No son los resultados del diseño final**; el análisis vigente está en el Rmd principal.

---

## 🧪 Pruebas

Este proyecto no incluye pruebas automatizadas. La verificación del modelo se hace con los diagnósticos de convergencia de JAGS dentro del Rmd principal.

---

## 📁 Estructura del Proyecto

```bash
📦 Siniestros-Viales-Bogota-Bayesiano-PRI2IT
 ┣ 📂 analysis/
 ┃ ┗ 📜 informe-letalidad-vial.Rmd             # Informe principal
 ┣ 📂 app/
 ┃ ┗ 📜 app.R                                   # Aplicación Shiny local
 ┣ 📂 data/                                     # raw/ y processed/ (no se versionan)
 ┣ 📂 outputs/
 ┃ ┣ 📂 figures/                                # Figuras del análisis y de la presentación
 ┃ ┗ 📂 tables/                                 # Tablas CSV del análisis
 ┣ 📂 scripts/
 ┃ ┣ 📜 00_importar.R
 ┃ ┣ 📜 01_eda.R
 ┃ ┣ 📜 02_eda_completo.R
 ┃ ┗ 📜 04_figuras_presentacion.R
 ┣ 📂 docs/                                     # Documento final, guion e informe HTML
 ┣ 📂 archivo/                                  # Borrador previo y análisis piloto (no es el final)
 ┣ 📜 .gitignore
 ┣ 📜 LICENSE
 ┗ 📜 README.md
```

---

## 📌 TODOs / Funcionalidades Futuras

* [ ] Tejer el informe final con `analysis/informe-letalidad-vial.Rmd`
* [ ] Volver a tejer `docs/informe_siniestros_viales.html` con el Rmd actual

---

## 📊 Estadísticas del Repositorio

![Lenguaje principal](https://img.shields.io/github/languages/top/JuanGuayazanC/Siniestros-Viales-Bogota-Bayesiano-PRI2IT?style=flat-square)
![Tamaño del repositorio](https://img.shields.io/github/repo-size/JuanGuayazanC/Siniestros-Viales-Bogota-Bayesiano-PRI2IT?style=flat-square)
![Stars](https://img.shields.io/github/stars/JuanGuayazanC/Siniestros-Viales-Bogota-Bayesiano-PRI2IT?style=flat-square)
![Forks](https://img.shields.io/github/forks/JuanGuayazanC/Siniestros-Viales-Bogota-Bayesiano-PRI2IT?style=flat-square)
![Issues abiertas](https://img.shields.io/github/issues/JuanGuayazanC/Siniestros-Viales-Bogota-Bayesiano-PRI2IT?style=flat-square)

---

## 📄 Licencia

Este proyecto está licenciado bajo propósitos académicos y educativos. Puedes consultar el archivo [LICENSE](./LICENSE) para más información.

---
