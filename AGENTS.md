# AGENTS.md — Proyecto Integrador 2 (Estadística Bayesiana)

Guía de contexto para cualquier asistente de IA que trabaje en este repositorio. Responde siempre en **español**. Si algo de este archivo contradice lo que dice el usuario, prevalece lo que dice el usuario (las transcripciones del curso son automáticas y pueden tener errores).

Contexto del curso (temas vistos y recomendaciones del profesor, con su fuente):

@docs/CONTEXTO_CURSO.md

Retroalimentación del simulacro del 31-oct (tiempo, objetivos y ajustes): `docs/RETROALIMENTACION_SIMULACRO.md`.

## 1. Quiénes y para qué

- Materia: **Proyecto Integrador 2 – Aprendizaje Estadístico 3 (PRI2IT)**, Ingeniería Estadística, Escuela Colombiana de Ingeniería Julio Garavito, 2026-2. Es un curso de **Estadística Bayesiana**.
- Docente: **Juan Daniel Triana Manjarres**.
- Autores: **Juan Sebastián Guayazán Clavijo** (el usuario) y **María Paula Bonilla Martínez**.
- Entregables: (1) presentación en Canva, (2) documento en el formato oficial, (3) informe reproducible en R Markdown.

## 2. El proyecto en una página

**Pregunta:** ¿qué tan peligroso es un siniestro vial en cada localidad de Bogotá? Es decir, ¿cuál es la probabilidad de que un siniestro deje al menos un muerto, y es real o azar que unas localidades superen a otras?

**Título en uso:** "Letalidad vial por localidad en Bogotá: estimación bayesiana de la probabilidad de siniestro con muertos (2015–2020)". Versión corta para la portada: "Letalidad vial por localidad en Bogotá, 2015–2020". El título descriptivo anterior ("estimación bayesiana de la proporción de siniestros viales fatales por localidad…") sigue en el README. El título final aún debe enviarse al profesor junto con los integrantes (lo hace el usuario).

**Datos:** "Siniestros Viales Consolidados Bogotá D.C." (Secretaría Distrital de Movilidad, CC BY 4.0), cobertura real 2015-01-01 a 2020-12-31: 196.152 siniestros, de los cuales 2.995 dejaron al menos un muerto (1,5 %). Se dice **siniestro**, no accidente, porque se pueden prevenir. El xlsx (~49 MB) está en `data/raw/` y **no se versiona**; `data/processed/*.rds` se regenera con `scripts/00_importar.R`. Sumapaz se deja fuera del análisis principal (casi no tiene siniestros: 6).

### Los dos modelos (pregunta frecuente del profesor: "¿Binomial o Poisson?")

| | Beta–Binomial (**principal**) | Gamma–Poisson (**complementario**) |
|---|---|---|
| Pregunta | ¿Este siniestro deja al menos un muerto? | ¿Cuántos muertos hay por día? |
| Verosimilitud | Binomial(n, p), p por localidad | Poisson(λ), siniestros con muertos por día |
| Uso | Todo lo central: estimación por localidad, contrastes, decisión, JAGS | Sobre todo la cuarentena de 2020 |
| Bondad de ajuste | χ² en grupos de 50: **p = 0,44**; prueba de rachas **p = 0,25**; razón de dispersión 1,05 | χ²: **p = 0,81** |

Se prueba por grupos porque con tantos datos cualquier prueba rechaza por diferencias mínimas. Homogeneidad de p: se cumple en 2018–2020, no en 2015–2020; por eso el análisis usa **2018–2020**.

### Prior (lo que el profesor más valora)

Beta(4,60; 281,29), calibrada con **101.499 siniestros de 2015–2017 en 19 localidades** (1.634 con muertos, 1,61 %; el total de Bogotá es 101.500 e incluye una fila de Sumapaz que se excluye de la calibración) y la variación entre localidades; equivale a unos 286 siniestros imaginarios. Fuente: la misma base de la Secretaría Distrital de Movilidad (citada en APA en el Rmd). Los datos del análisis son 2018–2020 **sin la cuarentena de 2020**, que se trata aparte. Alternativa sin información previa: Jeffreys, Beta(½, ½). Con la prior conjugada la posterior es exacta; JAGS/MCMC se usa para verificarla y para el modelo jerárquico.

### Resultados clave (números que deben coincidir en todos los entregables)

- Bogotá 2018–2020: **1,40 %**. **Usme 3,18 %** (IC 95 % 2,47–3,97 %), Ciudad Bolívar 2,6 %, Rafael Uribe Uribe 2,3 %. De 19 localidades: 3 por encima de Bogotá, 4 por debajo (Teusaquillo, Barrios Unidos, Chapinero, Usaquén) y 12 compatibles (incluida Kennedy: tiene más muertos porque tiene muchos más siniestros, no mayor probabilidad).
- Contraste Usme vs. el resto: diferencia de cerca de 1,8 puntos; P(diferencia ≥ 1 punto) = **0,988**.
- Cuarentena 2020: **1,90 %** (1,59–2,24 %) frente a 1,40 % en periodo normal; 127 siniestros con muertos observados frente a [74; 113] esperados. Menos siniestros, pero más mortales. Se escribe "1,90 %" en la presentación y "1,9 %" en el texto corrido.
- Hipótesis cuantificadas: **H1** (Usme supera al resto en ≥ 1 punto con prob. > 0,95) se cumple; **H2** (cuarentena ≥ 1,25 veces más mortal) **no** se cumple, P = 0,80; **H3** (la conclusión sobre Usme no depende de la prior) se cumple; **H4** (modelo 2018–2019 predice 2020 dentro del intervalo del 95 %) se cumple. Se cumplen 3 de 4 y se dice abiertamente.
- Estimador: media posterior (pérdida cuadrática), comparada con otras cuatro funciones de pérdida (ponderada, lineal asimétrica, todo o nada, entre otras).
- **JAGS:** 3 cadenas, valores iniciales dispersos (0,005 / 0,03 / 0,30), 2.000 de adaptación, 4.000 de burn-in, 40.000 de muestreo. R-hat **1,0001**, tamaño efectivo **74.494**, Geweke máx. |z| = 1,18, Heidelberger–Welch 3/3. Coincide con la solución exacta. La traza que se muestra es la de Usme (primeras 1.500 de 40.000 iteraciones). El modelo jerárquico confirma a Usme como la más alta, con probabilidad cercana a 0,85 (estimación jerárquica de Usme: 3,04 %).

### Decisión de intervención: los 9 escenarios

Sirve para decidir dónde intervenir primero, pesando costos (omitir una localidad peligrosa cuesta más que intervenir de más). Dos parámetros:
- **k**, qué tan exigente es el riesgo: intervenir si p > k·p₀ con p₀ = 1,40 %, k ∈ {1,25; 1,5; 2}, es decir p* = 1,75 %, 2,11 %, 2,81 %.
- **c₂/c₁**, cuánto más cuesta omitir que intervenir: {2; 3; 5}.

Regla: se interviene si P(p > k·p₀ | datos) > c₁/(c₁+c₂), umbrales 0,33 / 0,25 / 0,17. 3 × 3 = **9 escenarios**. Usme entra en **9 de 9**, Ciudad Bolívar en 7 y Rafael Uribe Uribe en 6. Sumapaz entra en los 9 solo por efecto de la prior (6 siniestros), no por evidencia propia. Conclusión: Usme es la prioridad por letalidad y la decisión es robusta a la prior; en número esperado de siniestros con muertos ocupa el puesto 9 de 19.

## 3. Archivos clave

- `Analisis PRI2IT Siniestros Viales.Rmd`: informe principal, reproducible. Incluye objetivos (un general, "Estimar…", y seis específicos), hipótesis cuantificadas, fuente de la prior, bibliografía, depuración, EDA, supuestos (rachas, homogeneidad, bondad de ajuste, sobredispersión), Beta–Binomial por localidad (factor de Bayes, ROPE), contrastes, cuarentena, sensibilidad a la prior, validación predictiva, Gamma–Poisson, HPD, cinco funciones de pérdida, decisión de intervención (9 escenarios), JAGS (trazas, autocorrelación, Geweke, Heidelberger–Welch, predictiva posterior), extensión jerárquica, y resumen de supuestos y limitaciones.
- `scripts/00_importar.R` (importa y guarda `.rds`), `01_eda.R`, `02_eda_completo.R`, `03_beta_binomial_usme.R`, `04_figuras_presentacion.R` (figuras con fondo transparente para Canva). Salidas en `outputs/figures` y `outputs/tables`.
- `docs/informe_siniestros_viales.html`: informe renderizado; **fecha del 21-oct, está desactualizado** y hay que volver a renderizarlo.
- `FORMATO PROYECTO - Copia.docx`: formato oficial del documento (introducción, planteamiento y pregunta, hipótesis, justificación, objetivos, metodología, marco referencial, resultados, conclusiones, bibliografía con mínimo 5 referencias).
- `README.md`: resumen y hallazgos. `borrador_usme_JS.Rmd`: borrador anterior (solo referencia).
- `docs/CONTEXTO_CURSO.md`, `docs/RETROALIMENTACION_SIMULACRO.md`: contexto del curso y del simulacro.

**Requisitos:** R con `readxl`, `dplyr`, `tidyr`, `ggplot2`, `rjags`, `coda` y **JAGS 4.3.2** instalado en el sistema (en la máquina del usuario: `C:\Program Files\JAGS\JAGS-4.3.2`; R 4.4.3 en `C:\Program Files\R`). Windows 11.

## 4. La presentación (Canva)

- Diseño de Canva **DAHYr_W_YCU** (se edita el original, vía el conector de Canva; no el navegador Chrome). Plantilla de Slidesgo.
- **Diseño actual: 18 páginas.** Páginas 1–15: presentación principal. Páginas 16–18: anexos A (los 9 escenarios), B (diagnóstico de JAGS) y C (respuestas rápidas). No hay una página 19 independiente.
- Cada página tiene **notas del orador** con el formato: `Presenta: JUAN | Tiempo: 0:35 | Acumulado: 0:50`, línea en blanco y el diálogo (sin título de diapositiva). Juan presenta 2, 3, 6, 7, 11, 13, 14; María 4, 5, 8, 9, 10, 12; ambos 1 y 15. Los anexos dicen "Presenta: quien responda | Tiempo: solo si preguntan | Acumulado: no cuenta".
- Limitaciones del conector: `edit-design` puede cambiar texto, formas, notas, orden y agregar páginas con título, pero **no renombrar páginas existentes** (los títulos de página de 1–15 se ponen a mano en Canva) ni copiar imágenes entre páginas. `read-design` abre una transacción que se confirma con `finalize: "commit"`.
- Evento: **Feria de Ideas Inspiradoras, ECICIENCIA 2026, mar 3-nov-2026**, Sala Distinguidos, bloque A, 3.er piso; franja del profesor 5:10–6:25 p. m. Cada presentación dura **máximo 10 minutos**, más 5 de preguntas de jurados, con rigor de tiempo.

## 5. Fechas

| Fecha | Qué es |
|---|---|
| Mar 3-nov-2026 | **Sustentación / Feria** (10 min + 5 min de preguntas) |
| Mié 11-nov | Avances (solo presentación) |
| Mar 17-nov | **Entrega del documento** |
| Mar 24-nov | Aún aparece "Sustentación Final" en el calendario; ante la duda, pregunta al usuario |

## 6. Reglas del profesor (no negociables)

1. **Objetivos**: como objetivos, nunca como tareas. Verbos de análisis: *estimar, comparar, analizar, interpolar*. "Limpiar el dataset", "explorar las variables" o "analizar la bondad de ajuste" son tareas. El objetivo general es solo "Estimar…"; comparar con Usme es específico.
2. **Hipótesis del proyecto** cuantificada (no un test de hipótesis).
3. **Prior**: de dónde sale (fuente en **APA**, fechas, número de registros) y cómo se construyó.
4. **Bondad de ajuste obligatoria**, con conclusión (Binomial para Beta–Binomial; Poisson para Gamma–Poisson).
5. **Explicar el modelo** en lenguaje claro; el público no sabe de la materia.
6. **JAGS / MCMC**: cadenas, valores iniciales, adaptación, burn-in, iteraciones finales; trazas, densidad posterior y predictiva posterior; **R-hat cercano a 1**, tamaño efectivo, autocorrelación, Geweke y Heidelberger–Welch.
7. **Estimador**: decisión del investigador, pero hay que **mostrar cómo se llegó a él**.
8. **EDA**: solo las variables del estudio, con interpretación; explicar qué se excluyó y por qué.
9. **Conclusiones** y **bibliografía** (mínimo 5 referencias) siempre.

**Presentación:** máximo ~15 diapositivas, limpias, con títulos claros; **nada de pantallazos de R** (tablas nativas; los gráficos sí pueden ser imágenes exportadas, legibles); ortografía, tildes y numeración impecables; estricto con tiempo y preguntas. Prepara respuestas a "¿cuántas cadenas?", "¿cómo se construyó la prior?", "¿por qué ese estimador?", "¿cómo sabes que convergió?", "¿Binomial o Poisson?" y "¿qué son los 9 escenarios?".

## 7. Estado (actualizado el 2-nov-2026)

Hecho:
- [x] Rmd con objetivos, hipótesis cuantificadas, fuente de la prior, bibliografía, JAGS completo (trazas, autocorrelación, Geweke, Heidelberger–Welch, predictiva posterior) y explicación de los 9 escenarios.
- [x] Presentación de 15 diapositivas + 3 anexos en Canva, con ortografía revisada y notas del orador (~7:10 en las notas; en vivo tiende a alargarse, vigilar los 10 minutos).
- [x] Ajustes del simulacro aplicados (Usme "3 de cada 100", objetivo general solo "estimar", Binomial vs. Poisson aclarado, traza de Usme explicada).

Pendiente:
- [ ] **Ensayo con cronómetro** de los dos presentadores juntos (tarea del usuario).
- [ ] Poner a mano los **títulos de página** 1–15 en Canva (vista de cuadrícula) y, si el usuario lo confirma, cambiar el encabezado de la diapositiva 6 de "POISSON DIARIO" a "POISSON (COMPLEMENTARIO)".
- [ ] **Enviar al profesor** el título final y los integrantes (tarea del usuario).
- [ ] Volver a renderizar `docs/informe_siniestros_viales.html`.
- [ ] **Documento final** en el formato oficial `.docx`, para el 17-nov.
- [ ] Verificar la cita de Correa & Barrera (2018) y, opcionalmente, añadir otra hipótesis más ambiciosa.
- [ ] Actualizar el remoto de git (apunta a la URL antigua del repositorio, que redirige).

## 8. Convenciones del repositorio

- Idioma: español en texto, comentarios y mensajes de commit. **Conventional Commits** en español: `tipo(ámbito): descripción` (`feat(analisis): …`, `docs: …`). **No añadas `Co-Authored-By` ni menciones de Claude/IA en los commits.**
- No versionar datos (`data/raw/`, `data/processed/`) ni `.RData`; están en `.gitignore`.
- El análisis debe seguir siendo **reproducible**: semillas fijas (`set.seed`), rutas relativas, coma decimal en el informe (`options(OutDec = ",")`).
- Antes de cambiar resultados, vuelve a correr el Rmd (leer el xlsx tarda un par de minutos) y revisa que los números del texto coincidan con las tablas, la presentación y este archivo.
- Figuras con `ggplot2` en `outputs/figures`; tablas como `.csv` en `outputs/tables`.
- No hagas `git push`, no cambies el historial ni borres archivos del usuario sin que lo pida.
- Antes de afirmar que algo está hecho, verifícalo; si algo no se pudo hacer (por ejemplo, una limitación del conector de Canva), dilo con claridad.
