# Retroalimentación general para todas las presentaciones

Consolida los comentarios del profesor que aplican a todos los grupos. Fuentes:

- **Simulacro del 31-oct-2026** (`docs/RETROALIMENTACION_SIMULACRO.md`). Las citas entre corchetes son minutos de la grabación.
- **Sustentación de la feria del 3-nov-2026** (grabación 191). Las recomendaciones generales se dieron al cierre y aplican a todos los grupos. Algunas las recordó el equipo, no están en la transcripción, y se marcan como tal.
- **Recomendaciones del curso** (`docs/CONTEXTO_CURSO.md`).

Las transcripciones automáticas tienen errores. Lo que aparece entre comillas es paráfrasis.

## 1. Tiempo

- **Problema común.** En el simulacro nos pasamos 17–18 min con un límite de 15 [52:25]. Los otros grupos se pasaron entre 3 y 5 min. En la feria se pidió "tener presente los diez minutos" con rigor de cronómetro.
- **Introducción corta:** las 3 o 4 primeras diapositivas en 1 a 1,5 min [22:05]. Basta un dato de contexto llamativo.
- **Ensayar con cronómetro** los presentadores juntos, con la versión final de las notas.

## 2. Objetivos, hipótesis y preguntas

- **Objetivo general: un solo verbo.** Basta "estimar" [22:51, 54:57]. Si hay dos ideas, la segunda es un específico [1:08:21].
- **Los pasos no son objetivos.** "Limpiar", "explorar" o "analizar si son binomiales o Poisson" son tareas [24:06, 57:11].
- **Comparar con una localidad no va en el general.** "Comparar con Usme" es específico y ya está cubierto por la comparación de cada localidad con el resto [56:12].
- **Los objetivos no hay que leerlos todos.** Basta mencionar el general [22:33].
- **Hipótesis:** cuantas más, mejor [58:44]. Magnitudes más osadas que 1 punto [57:32]. Justificar la magnitud con la tasa base [1:01:26].
- **Preguntas orientadoras (feria, recomendación de clase):** los objetivos deben plantearse como preguntas que la presentación responda, y la conclusión debe responder cada una. Hoy los objetivos son enunciados y las conclusiones son puntos sueltos.
- **Conectar la historia.** Cada parte debe responder a la anterior, no ser un reparto de diapositivas (feria).

## 3. Modelo, prior y supuestos

- **Explicar la prior en una frase:** a partir de la información previa se calculó la media (o proporción) y de ahí se dedujeron α y β de una Beta. La Beta vive en [0, 1], igual que una proporción [26:09–27:13]. Si algo confunde, se puede decir.
- **Fuente y construcción de la prior** deben citarse en APA, con fechas y número de registros (recomendación de clase, 9-sep).
- **Qué modela cada distribución:** Binomial para si un siniestro deja muertos; Poisson para el conteo diario de siniestros con muertos. No decir "muertos por día", porque la Poisson cuenta siniestros, no personas [59:16–1:00:51].
- **Bondad de ajuste:** decir siempre qué prueba se usó [1:04:30], y el resultado. Un valor p alto no demuestra el modelo; es falta de evidencia para rechazarlo [recomendación de clase, 16-sep].
- **Con muchos datos, las pruebas rechazan con facilidad.** Hacerlo por subgrupo o temporada y decir por qué [1:36:34].
- **Comparar muchos datos contra pocos** (32 temporadas contra 1): decirlo como salvedad. En bayesiano el volumen no impide comparar [1:31:54, 1:37:12].
- **Una Poisson con muchos ceros** podría requerir una Poisson cero inflada [1:35:27]. Preparar la respuesta.
- **Modelo logístico:** explicar qué significa cada β [2:17:30]. El profesor pidió esas definiciones por mensaje privado al grupo de tenis.
- **Estimador:** decisión del investigador, pero mostrar cómo se llegó a él (recomendación de clase, 20-oct).

## 4. Comparaciones entre grupos

- **No concluir mirando intervalos que se traslapan.** Hacer contrastes por pares y concluir a partir de ellos [29:15–31:00].
- **En un contraste bayesiano** se decide entre dos poblaciones. Si no se puede decidir, se dice que no hay diferencia.

## 5. JAGS y convergencia

- **En unos 20 segundos:** número de cadenas, adaptación, calentamiento, muestreo, convergencia gráfica y R-hat [32:08–32:41].
- **Aclarar a qué corrida corresponde cada gráfica.** Si la traza es de una localidad, decirlo, y decir cuántas iteraciones se muestran de las totales [1:02:23–1:02:54].
- **Preguntas probables:** qué es la convergencia [32:45], por qué las cadenas coinciden con la solución exacta, que por conjugación es lo esperado [1:39:23].

## 6. Decisión y escenarios

- **Proponer una decisión es mejor que solo concluir** [1:03:28].
- **Explicar qué son los escenarios de riesgo y costo** en una frase, y por qué una localidad entra en todos [1:03:34–1:04:55].

## 7. Conclusiones y redacción

- **Si la evidencia ya quedó clara,** pasar las conclusiones rápido [1:40:00].
- **Mencionar la prueba de bondad de ajuste** en las conclusiones [1:04:15].
- **Revisar tildes** [1:44:12].
- **Frases exactas.** No decir "casi cada siniestro es mortal" cuando la cifra es menor (en el caso de Usme, 3 de cada 100). Distinguir cantidad de probabilidad: Kennedy tiene más muertos por tener más siniestros, Usme tiene más probabilidad [53:59–54:51].

## 8. Demo o aplicativo (recomendación de la feria, según el equipo)

- **Tener algo para mostrar en vivo:** un aplicativo o una demo, si existe. En el repositorio se agregó `app/app.R`, una app Shiny local que reproduce la decisión por localidad. Pendiente: ensayarla y tener un video de respaldo por si falla en la sala.

## 9. Trámites y fechas

- **Título oficial del proyecto:** el profesor pidió confirmarlo al inicio del simulacro, porque comparte los títulos ese mismo día [0:47].
- **Última fecha para revisar presentaciones** con el profesor: el viernes, escribiéndole por privado [1:05:25].
- **Fechas del calendario:** sustentación el 3-nov (ya pasó), avances el 11-nov, entrega del documento el 17-nov. Confirmar si la "Sustentación Final" del 24-nov sigue vigente.

## Estado (al 18-nov-2026)

| Recomendación | Estado |
|---|---|
| Tiempo: bajar de 15 min, ensayar con cronómetro | **Parcial.** Guion en 7:57 estimado. Las notas de Canva en las diapositivas 7, 8, 10 y 11 no están sincronizadas. Falta ensayo cronometrado. |
| "3 de cada 100" en Usme, no "casi todos" | **Hecho** en el guion y las diapositivas. |
| Objetivo general solo "estimar" | **Hecho** (según `CLAUDE.md`). |
| Quitar "comparar con Usme" y "analizar binomial o Poisson" del general | **Hecho** (según `CLAUDE.md`). |
| Preguntas orientadoras y conclusiones que las respondan | **Pendiente.** Es el hueco más grande. |
| Conectar la historia entre diapositivas | **Pendiente.** Va ligado a lo anterior. |
| Qué modela cada distribución y qué prueba se usó | **Hecho** en la diapositiva 6 y el guion. Falta sincronizar las notas de Canva (`docs/BORRADOR_NOTAS_PRESENTACION.md`). |
| Gráfica de JAGS: que es de Usme y son las primeras 1.500 de 40.000 | **Hecho** en el guion. Verificar en la diapositiva. |
| Explicar los 9 escenarios en una frase | **Por verificar** en la diapositiva 12 y las notas. |
| Mencionar la prueba de bondad de ajuste en conclusiones | **Por verificar** en la diapositiva 13. |
| Contrastes por pares entre grupos | **No aplica** a nuestra presentación; es recomendación para el análisis si se compara con otros grupos. |
| Justificar la hipótesis de 1 punto | **Por verificar** en el documento y la diapositiva 3. |
| Prior: fuente en APA y construcción | **Hecho** (Rmd y CLAUDE.md). Cita de Correa & Barrera corregida a 2019 (ITM), según el catálogo bibliográfico; no se encontró edición de 2018. |
| Aplicativo o demo | **Hecho en el código** (`app/app.R`). Pendiente de ensayo y video de respaldo. |
| Título oficial enviado al profesor | **Pendiente** (tarea del equipo). |
