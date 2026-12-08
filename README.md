# 📌 Letalidad vial por localidad en Bogotá

> ⚠️ Estado: ***FINALIZADO*** Versión académica

Estimación bayesiana de la probabilidad de que un siniestro vial en Bogotá deje muertos, por localidad, entre 2015 y 2020. Usa modelos Beta-Binomial y Gamma-Poisson, pruebas de bondad de ajuste, verificación en JAGS y un modelo jerárquico. Sirve para identificar en qué localidades los siniestros son más letales y cómo cambió esto durante la cuarentena de 2020.

---

## 👥 Autores

- [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC) → [juan.guayazan-c@mail.escuelaing.edu.co](mailto:juan.guayazan-c@mail.escuelaing.edu.co)
- MARIA PAULA BONILLA MARTINEZ

Proyecto Integrador 2 – Estadística Bayesiana (PRI2IT)
Docente → Juan Daniel Triana Manjarres
Ingeniería de Sistemas e Ingeniería Estadística
Escuela Colombiana de Ingeniería Julio Garavito
2026-2

## 🧠 Índice

- 📌 [Letalidad vial por localidad en Bogotá](#-letalidad-vial-por-localidad-en-bogotá)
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

- ✅ Análisis completo y reproducible en R Markdown: supuestos, prior histórica, Beta-Binomial por localidad, cuarentena de 2020, sensibilidad y validación predictiva
- ✅ Modelo Gamma-Poisson, intervalos HPD, funciones de pérdida, ROPE y factor de Bayes
- ✅ Verificación en JAGS y extensión jerárquica que corrige el sesgo de selección
- ✅ App Shiny local para explorar la letalidad por localidad
- ✅ Enfoque académico y de investigación con datos abiertos de la Secretaría Distrital de Movilidad

### Hallazgos principales

- Proporción de siniestros con muertos: 1,53 % en Bogotá. No es constante entre años ni entre localidades.
- Usme (3,2 %), Ciudad Bolívar (2,6 %) y Rafael Uribe Uribe (2,3 %) están claramente por encima de Bogotá (1,40 % en 2018-2020); Kennedy es compatible con la ciudad.
- En la cuarentena de 2020 hubo menos siniestros, pero más mortales (1,89 % frente a 1,40 %).
- Usme se eligió por tener la mayor proporción observada; el modelo jerárquico corrige ese sesgo de selección y mantiene la conclusión.
- La conclusión es una **prioridad por letalidad**: Usme tiene la mayor probabilidad de que un siniestro deje muertos. En número esperado de siniestros con muertos ocupa el puesto 9 de 19 (unos 58), y el análisis no estima el efecto de intervenir, así que no dice cuántas muertes se evitarían.

---

## ⚙️ Tecnologías

- Lenguaje(s): `R`
- Herramientas: `RStudio`, `R Markdown`, `Shiny`, `JAGS`
- Dependencias: `readxl`, `dplyr`, `tidyr`, `ggplot2`, `rjags`, `coda`, `shiny`

---

## 📦 Instalación y Requisitos

### Clonar el repositorio
```bash
git clone https://github.com/JuanGuayazanC/Siniestros-Viales-Bogota-Bayesiano-PRI2IT.git
```

### Requisitos

* R y RStudio
* Paquetes `readxl`, `dplyr`, `tidyr`, `ggplot2`, `rjags`, `coda` y `shiny`
* **JAGS** instalado en el sistema (<https://mcmc-jags.sourceforge.io>); `rjags` no funciona sin él

### Instalación

1. Descargar el xlsx "Siniestros Viales Consolidados Bogotá D.C." (Secretaría Distrital de Movilidad, CC BY 4.0) desde <https://datosabiertos.bogota.gov.co/dataset/siniestros-viales-consolidados-bogota-d-c>.
2. Guardarlo en `data/raw/siniestros_viales_consolidados_bogota_dc.xlsx`. No se versiona por su tamaño (~49 MB).
3. Instalar los paquetes:
   ```r
   install.packages(c("readxl", "dplyr", "tidyr", "ggplot2", "rjags", "coda", "shiny"))
   ```

---

## ▶️ Uso

Abrir `Analisis PRI2IT Siniestros Viales.Rmd` en RStudio y ejecutarlo o hacer **Knit**. Leer el xlsx tarda un par de minutos.

Para la app Shiny, desde la raíz del proyecto:

```r
shiny::runApp("app")
```

> [!NOTE]
> Datos con cobertura real del **2015-01-01 al 2020-12-31**: 196.152 siniestros y 422.416 actores viales.

> [!IMPORTANT]
> La app necesita `data/processed/siniestros_limpio.rds`. Se genera ejecutando `scripts/00_importar.R` y `scripts/01_eda.R`.

> [!WARNING]
> `docs/informe_siniestros_viales.html` es un render anterior y está **desactualizado** respecto al Rmd actual. Vuelve a tejer el Rmd antes de usarlo como informe final.

> [!CAUTION]
> `scripts/03_beta_binomial_usme.R` y las salidas `10_usme_*` conservan un análisis piloto (prior Bogotá 2015–2019 y Usme 2020). **No son los resultados del diseño final**; el análisis vigente está en el Rmd principal.

---

## 🧪 Pruebas

El proyecto no tiene pruebas unitarias. La validación es estadística y está dentro del Rmd principal:

- Pruebas de bondad de ajuste de los modelos Beta-Binomial y Gamma-Poisson
- Validación predictiva y análisis de sensibilidad a la prior
- Verificación de los resultados conjugados con muestreo MCMC en JAGS

---

## 📁 Estructura del Proyecto

```bash
📦 Siniestros-Viales-Bogota-Bayesiano-PRI2IT
 ┣ 📂 app/
 ┃ ┗ 📜 app.R                              # App Shiny local
 ┣ 📂 data/                                # No se versiona: raw/ (xlsx) y processed/ (rds)
 ┣ 📂 docs/                                # Documento final, guion de exposición e informe HTML
 ┣ 📂 outputs/
 ┃ ┣ 📂 figures/                           # Figuras del EDA y del modelo
 ┃ ┗ 📂 tables/                            # Tablas CSV de resultados
 ┣ 📂 scripts/
 ┃ ┣ 📜 00_importar.R                      # Importación y limpieza
 ┃ ┣ 📜 01_eda.R                           # EDA inicial
 ┃ ┣ 📜 02_eda_completo.R                  # EDA completo
 ┃ ┣ 📜 03_beta_binomial_usme.R            # Análisis piloto (no es el final)
 ┃ ┗ 📜 04_figuras_presentacion.R          # Figuras de la presentación
 ┣ 📜 Analisis PRI2IT Siniestros Viales.Rmd # Informe principal
 ┣ 📜 borrador_usme_JS.Rmd                 # Borrador previo centrado en Usme
 ┣ 📜 README.md
 ┗ 📜 .gitignore
```

---

## 📌 TODOs / Funcionalidades Futuras

* [ ] Volver a tejer `docs/informe_siniestros_viales.html` con el Rmd actual
* [ ] Publicar la app Shiny en un servidor compatible
* [ ] Extender el análisis a años posteriores a 2020 cuando haya datos consolidados

---

## 📊 Estadísticas del Repositorio

![Lenguaje principal](https://img.shields.io/github/languages/top/JuanGuayazanC/Siniestros-Viales-Bogota-Bayesiano-PRI2IT?style=flat-square)
![Tamaño del repositorio](https://img.shields.io/github/repo-size/JuanGuayazanC/Siniestros-Viales-Bogota-Bayesiano-PRI2IT?style=flat-square)
![Stars](https://img.shields.io/github/stars/JuanGuayazanC/Siniestros-Viales-Bogota-Bayesiano-PRI2IT?style=flat-square)
![Forks](https://img.shields.io/github/forks/JuanGuayazanC/Siniestros-Viales-Bogota-Bayesiano-PRI2IT?style=flat-square)
![Issues abiertas](https://img.shields.io/github/issues/JuanGuayazanC/Siniestros-Viales-Bogota-Bayesiano-PRI2IT?style=flat-square)

---

## 📄 Licencia

Este proyecto está licenciado bajo propósitos académicos y educativos. Los datos pertenecen a la Secretaría Distrital de Movilidad de Bogotá y se usan bajo licencia CC BY 4.0.

---
