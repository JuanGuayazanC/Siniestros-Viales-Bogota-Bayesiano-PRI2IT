# Letalidad Vial por Localidad en Bogotá

> ⚠️ Estado: ***EN DESARROLLO*** Versión académica

Estimación bayesiana de la probabilidad de siniestro vial con muertos por localidad de Bogotá (2015–2020), en R.

## Pregunta de investigación

¿Qué probabilidad tiene un siniestro vial de dejar al menos un muerto en cada localidad de Bogotá entre 2018 y 2020, y qué localidades están por encima del resto de la ciudad? Responderla ayuda a decidir dónde intervenir primero. El proyecto también pregunta si la cuarentena de 2020 cambió esa probabilidad y qué tanto dependen las conclusiones de la información previa (la prior) que se use.

## Hipótesis

Qué se esperaba y con qué magnitud, antes de ver los resultados. No son pruebas de hipótesis: el informe las contrasta con los resultados.

| | Hipótesis | Magnitud esperada |
|---|---|---|
| **H1** | La probabilidad de siniestro con muertos en **Usme** supera a la del resto de la ciudad. | Al menos **1 punto porcentual** más, con probabilidad posterior mayor a 0,95. |
| **H2** | En la **cuarentena** de 2020 los siniestros fueron más mortales que en periodo normal. | Razón de probabilidades de al menos **1,25**, con probabilidad posterior mayor a 0,95. |
| **H3** | La conclusión sobre Usme **no depende de la prior** elegida. | $P(p>p_0\mid\text{datos}) > 0{,}99$ con las cuatro priors. |
| **H4** | Un modelo ajustado con 2018–2019 **predice** los siniestros con muertos de 2020 sin cuarentena. | El valor observado cae dentro del intervalo predictivo del 95 % en Bogotá, Usme y Kennedy. |

## Hallazgos principales

- La proporción de siniestros con muertos en Bogotá es 1,53 %, y no es constante ni entre años ni entre localidades.
- Usme (3,2 %), Ciudad Bolívar (2,6 %) y Rafael Uribe Uribe (2,3 %) están claramente por encima de Bogotá (1,40 % en 2018–2020); Kennedy es compatible con la ciudad.
- En la cuarentena de 2020 hubo menos siniestros, pero más mortales: 1,89 % frente a 1,40 %.
- Usme se eligió por tener la mayor proporción observada; el modelo jerárquico corrige ese sesgo de selección y mantiene la conclusión.

![Gráfico de puntos con intervalos de confianza del 95 % de la proporción de siniestros con muertos en cada localidad: Usme, cerca del 3,2 %, y Ciudad Bolívar quedan más a la derecha, lejos de la línea roja de Bogotá, cerca del 1,5 %; Chapinero, Usaquén y Teusaquillo quedan por debajo](outputs/figures/06_localidad_forest.png)

Proporción observada de siniestros con muertos por localidad, 2015–2020, con intervalo exacto de Clopper-Pearson del 95 %; la línea roja es Bogotá. Es descriptiva: las estimaciones bayesianas están en el informe.

## Resultados

- Informe: [`analysis/informe-letalidad-vial.Rmd`](analysis/informe-letalidad-vial.Rmd); el HTML se genera en el paso 4 de [Reproducción](#reproducción) y todavía no está en el repositorio.
- Tablas y figuras: [`outputs/`](outputs/).
- Aplicación Shiny de decisión por localidad: paso 5 de [Reproducción](#reproducción).

## Material del proyecto

- **Presentación:** [Canva](https://canva.link/xynxhmjw4h1e2em)
- **Documento final:** [OneDrive](https://pruebacorreoescuelaingeduco-my.sharepoint.com/:w:/g/personal/juan_guayazan-c_mail_escuelaing_edu_co/cQpx5Yc9BQyATICCcHTR_fF1EgUDuvo5SzsiM4zlCw4hhnQ5CQ)

## Datos

| | |
|---|---|
| Fuente | [Siniestros Viales Consolidados Bogotá D.C.](https://datosabiertos.bogota.gov.co/dataset/siniestros-viales-consolidados-bogota-d-c), Secretaría Distrital de Movilidad |
| Licencia de los datos | CC BY 4.0 |
| Cobertura | Bogotá, del 2015-01-01 al 2020-12-31: 196.152 siniestros y 422.416 actores viales |
| Unidad de observación | Un siniestro vial (hoja `SINIESTROS`); los actores viales están en la hoja `ACTOR_VIAL` |
| Variables clave | Gravedad del siniestro (con muertos o no), localidad, fecha y hora, y clase de siniestro |

> [!IMPORTANT]
> Los datos crudos no están en el repositorio porque el archivo pesa unos 49 MB. Descárgalos de la fuente y guárdalos en `data/raw/siniestros_viales_consolidados_bogota_dc.xlsx`.

## Metodología

1. **Depuración:** faltantes y duplicados en las variables que se usan.
2. **Análisis exploratorio:** proporción de siniestros con muertos por año, mes, día, hora, clase de siniestro, localidad y actor vial.
3. **Supuestos del modelo Binomial:** independencia (prueba de rachas), probabilidad constante (homogeneidad), bondad de ajuste por grupos y sobredispersión.
4. **Modelo Beta–Binomial por localidad,** con una prior construida con 2015–2017:

$$
p \sim \text{Beta}(a, b), \qquad y \mid p \sim \text{Binomial}(n, p), \qquad p \mid y \sim \text{Beta}(a + y,\ b + n - y)
$$

5. **Contrastes bayesianos** de cada localidad frente al resto de la ciudad, con factor de Bayes y ROPE; efecto de la cuarentena de 2020.
6. **Sensibilidad a la prior** (histórica, Jeffreys, uniforme y escéptica) y **validación predictiva** con 2018–2019.
7. **Modelo Gamma–Poisson** para los siniestros con muertos por día, con predictiva Binomial Negativa.
8. **Intervalos de credibilidad** de colas iguales y HPD, y **teoría de la decisión** con cinco funciones de pérdida.
9. **Verificación con JAGS** (MCMC) y un **modelo jerárquico** que corrige el sesgo de haber elegido la localidad más extrema.

## Verificación

- **Supuestos:** pruebas de rachas, homogeneidad, bondad de ajuste chi-cuadrado y sobredispersión antes de usar el modelo Binomial; bondad de ajuste e índice de dispersión antes del Poisson.
- **Convergencia en JAGS:** $\hat{R}$ de Gelman-Rubin, tamaño efectivo de muestra y prueba de Geweke, con trazas, densidades y autocorrelación en `outputs/figures/jags_*.png`.
- **Validación predictiva:** el modelo ajustado con 2018–2019 se compara con lo observado en 2020.
- **Sensibilidad:** las conclusiones se recalculan con cuatro priors.

## Limitaciones

- El informe final todavía no está tejido ni publicado en HTML.
- `scripts/03_beta_binomial_usme.R` y las salidas `10_usme_*` son un análisis piloto anterior (prior de Bogotá 2015–2019 y Usme 2020); **no son los resultados del diseño final**, que están en el Rmd principal.
- Este proyecto no tiene pruebas automatizadas de código; la verificación es estadística (sección anterior).

## Tecnologías

![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) ![RStudio](https://img.shields.io/badge/RStudio-75AADB?style=flat-square&logo=rstudioide&logoColor=white) ![R Markdown](https://img.shields.io/badge/R%20Markdown-276DC3?style=flat-square&logo=r&logoColor=white) ![JAGS](https://img.shields.io/badge/JAGS-4B6A88?style=flat-square) ![Shiny](https://img.shields.io/badge/Shiny-0071C5?style=flat-square)

## Estructura del proyecto

```
📦 Siniestros-Viales-Bogota-Bayesiano-PRI2IT
 ┣ 📂 analysis/
 ┃ ┗ 📓 informe-letalidad-vial.Rmd     # Informe completo: supuestos, modelos, decisión y JAGS
 ┣ 📂 app/
 ┃ ┗ 📜 app.R                          # Aplicación Shiny de decisión por localidad
 ┣ 📂 data/                            # raw/ y processed/; no se versionan
 ┣ 📂 outputs/
 ┃ ┣ 📂 figures/                       # Figuras del análisis, de JAGS y de la presentación
 ┃ ┗ 📂 tables/                        # 13 tablas del análisis exploratorio y 1 del piloto
 ┣ 📂 scripts/
 ┃ ┣ 📜 00_importar.R                  # Lee el Excel y guarda cada hoja en data/processed/
 ┃ ┣ 📜 01_eda.R                       # Limpia los siniestros para el análisis y la app
 ┃ ┣ 📜 02_eda_completo.R              # Análisis exploratorio: tablas y figuras
 ┃ ┣ 📜 03_beta_binomial_usme.R        # Piloto anterior; no es el diseño final
 ┃ ┗ 📜 04_figuras_presentacion.R      # Figuras de la presentación
 ┣ ⚙️ .gitignore                       # Excluye data/ y archivos de sesión de R
 ┣ 📄 LICENSE                          # Licencia MIT
 ┗ 📄 README.md                        # Este archivo
```

## Reproducción

### 1. Software externo

`rjags` necesita [JAGS](https://mcmc-jags.sourceforge.io) instalado en el sistema:

| Sistema | Cómo instalar JAGS |
|---|---|
| Windows | Instalador de [mcmc-jags.sourceforge.io](https://mcmc-jags.sourceforge.io) |
| macOS | `brew install jags` |
| Linux | `sudo apt install jags` |

### 2. Paquetes

```bash
git clone https://github.com/JuanGuayazanC/Siniestros-Viales-Bogota-Bayesiano-PRI2IT.git
cd Siniestros-Viales-Bogota-Bayesiano-PRI2IT
```

```r
install.packages(c("readxl", "dplyr", "tidyr", "ggplot2", "rjags", "coda", "shiny", "rmarkdown"))
```

### 3. Ejecución

> [!IMPORTANT]
> Todos los comandos se corren desde la raíz del repositorio, después de guardar el Excel en `data/raw/` (ver [Datos](#datos)). Leer el Excel tarda un par de minutos.

| Paso | Archivo | Qué produce |
|---|---|---|
| 1 | `scripts/00_importar.R` | Una tabla `.rds` por hoja del Excel, en `data/processed/` |
| 2 | `scripts/01_eda.R` | `data/processed/siniestros_limpio.rds`, que usa la aplicación Shiny |
| 3 | `scripts/02_eda_completo.R` | 13 tablas (`01_` a `09_`) en `outputs/tables/` y 10 figuras (`02_` a `08_`) en `outputs/figures/` |

```bash
Rscript scripts/00_importar.R
Rscript scripts/01_eda.R
Rscript scripts/02_eda_completo.R
```

### 4. Informe

```bash
Rscript -e "rmarkdown::render('analysis/informe-letalidad-vial.Rmd', output_format = 'html_document')"
```

El informe también se puede generar en PDF con `output_format = 'pdf_document'`; para eso hace falta LaTeX, que se instala una vez con `tinytex::install_tinytex()`.

### 5. Aplicación

```bash
Rscript -e "shiny::runApp('app', launch.browser = TRUE)"
```

### 6. Resultado esperado

Al terminar debe haber 13 tablas en `outputs/tables/`, las figuras del análisis exploratorio y de JAGS (`jags_*.png`) en `outputs/figures/`, y el informe en `analysis/informe-letalidad-vial.html`.

> [!TIP]
> Las simulaciones del informe usan `set.seed(2026)`, así que los resultados se reproducen exactamente.

## Autores

JUAN DANIEL TRIANA MANJARRÉS  
* MARÍA PAULA BONILLA MARTÍNEZ → [maria.bmartinez@mail.escuelaing.edu.co](mailto:maria.bmartinez@mail.escuelaing.edu.co)
* [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC) → [juan.guayazan-c@mail.escuelaing.edu.co](mailto:juan.guayazan-c@mail.escuelaing.edu.co)

Proyecto Integrador 2 – Aprendizaje Estadístico 3 (PRI2IT)  
Coordinación de Ingeniería Estadística (IEST)  
Programa de Ingeniería Estadística  
Escuela Colombiana de Ingeniería Julio Garavito  
2026-2  

## Estadísticas del repositorio

![Tamaño del código](https://img.shields.io/github/languages/code-size/JuanGuayazanC/Siniestros-Viales-Bogota-Bayesiano-PRI2IT?style=flat-square&label=tama%C3%B1o%20del%20c%C3%B3digo)

## Licencia

El código se distribuye bajo la licencia MIT. Ver [LICENSE](LICENSE). Los datos conservan la licencia de su fuente (CC BY 4.0).
