# INFORME TÉCNICO Y ESTADÍSTICO DE INVESTIGACIÓN INSTITUCIONAL
## Diagnóstico del Proceso de Corrección de Notas y Propuesta de Automatización Digital
**Institución:** Universidad Tecnológica de El Salvador (UTEC)  
**Unidad Académica:** Facultad de Informática y Ciencias Aplicadas (Escuela de Informática y Ciencias Aplicadas)  
**Marco Normativo:** Artículo 16 del Reglamento de Evaluación, Instructivo Académico 2026 y Acuerdo N.º 124 del MINEDUCYT  
**Responsable del Análisis Estadístico:** Fabio Ramos
**Fecha de Consolidación:** Septiembre 2026  
**Cuaderno de Código Ejecutable:** [`analisis_correccion_notas.ipynb`](file:///c:../Investigacion-CorreccionNotas/analisis_correccion_notas.ipynb)

---

## 1. Resumen Ejecutivo

El presente estudio analiza cuantitativa y cualitativamente el flujo operativo actual del trámite de **Corrección de Notas** en la Universidad Tecnológica de El Salvador, contrastando la experiencia del estudiantado, la carga administrativa del cuerpo docente/directivo y la trazabilidad histórica de expedientes reales.

### Hallazgos Principales:
1. **Severo deterioro de la satisfacción ante los tiempos de respuesta: 4.2 Cruce 2**  
   El **44.6%** de los estudiantes encuestados experimenta tiempos de resolución superiores a 15 días o declara que su caso **nunca se solucionó (14.0%)**. La satisfacción promedio cae estrepitosamente de **3.16/5.00** de forma general, con una satisfacción de **3.92/5.00** si se soluciona en 8-15 días y **2.71/5.00** cuando no se soluciona, y a **2.60/5.00** cuando demora más de 60 días ($F = 32.43$, $p < 0.0001$).
   ; Los datos demuestran matematicamente que el tiempo de respuesta es el detonante principal de la insatisfacción estudiantil. Mientras que un trámite resuelto en menos de 15 días mantiene una evaluación positiva (3.92/5), exceder este plazo penaliza severamente la percepción institucional (cayendo a 2.60 cuando supera los 60 días). Además, el hecho de que 95 estudiantes (14%) declaren que su trámite 'nunca se solucionó' fundamenta la necesidad urgente de automatizar el Artículo 16 con un SLA estricto y trazabilidad digital en el portal.
2. **Brecha crítica entre expectativa y experiencia real: 4.1 Cruce 1**  
   Los estudiantes que efectivamente han gestionado una corrección de nota evalúan el proceso con una satisfacción significativamente inferior (**3.16/5.00**) frente a quienes nunca han necesitado tramitarlo (**3.73/5.00**; prueba $t = -6.14$, $p = 1.4 \times 10^{-9}$).
   ; El cruce entre experiencia y satisfacción evidencia una brecha crítica: mientras que los estudiantes sin incidencias califican el trámite positivamente con 3.73/5.00 (expectativa), quienes efectivamente han tenido que solicitar una corrección de nota evalúan el proceso con un 3.16/5.00 ($t = -6.14, p < 0.001$). Esto demuestra matematicamente que no se trata de un prejuicio estudiantil, sino que el procedimiento operativo actual deteriora activamente la satisfacción del usuario debido a la fricción, la falta de seguimiento y los tiempos de espera del flujo manual.
3. **Poder explicativo del modelo de regresión lineal ($R^2 = 44.6\%$): 5.2 Modelo 1**  
   La satisfacción está determinada principalmente por la accesibilidad con el docente ($\beta = +0.554$, $p < 0.001$), la claridad del trámite formal ($\beta = +0.335$, $p < 0.001$), el tiempo de demora ($\beta = -0.112$, $p < 0.001$) y el factor de experiencia directa ($\beta = -0.317$, $p < 0.001$). Entre quienes vivieron el trámite, el impacto negativo del tiempo de espera casi se duplica ($\beta = -0.186$, $p < 0.001$).
   "El modelo de regresión lineal múltiple ($R^2 = 0.446, F = 135.9, p < 0.001$) demuestra matemáticamente que la satisfacción depende fundamentalmente de la accesibilidad del docente ($\beta = +0.554$) y la claridad de las reglas ($\beta = +0.335$), pero se ve fuertemente castigada por el tiempo de demora ($\beta = -0.112$) y por la fricción del trámite actual ($\beta = -0.317$). Esto justifica que la solución no es solo capacitar docentes, sino eliminar la fricción y los tiempos muertos mediante una plataforma automatizada que acorte los días de respuesta."
   Esta tabla es el resultado del Modelo de Regresión Lineal Múltiple (MCO / OLS). En términos sencillos, es la fórmula matemática que nos dice cuánto influye cada factor en la satisfacción del estudiante cuando se analizan todos juntos al mismo tiempo, demuestra que la relación entre las variables no es casualidad; el modelo es matemáticamente incuestionable.
   
4. **Causas raíz en docentes vs justificación en expedientes: 6. Diagnóstico del Instrumento 2**  
   El **43.8%** de los docentes señala el **error de transcripción manual** y el **26.6%** los **fallos de plataforma** como causas principales. Sin embargo, en los expedientes de casos reales el **53.3%** se clasifica formalmente como "Entrega extemporánea", revelando que la burocracia documental oculta reprocesos manuales bajo justificaciones reglamentarias permitidas por el Art. 16.
5. **Falta de trazabilidad normativa (Acuerdo 124 MINEDUCYT):**  
   Aunque el 100% de los casos analizados utiliza herramientas digitales (hojas de cálculo y correos institucionales), **ningún caso registró procesos digitales de forma continua** (docente, dirección de escuela y administración académica). La digitalización actual es "fragmentada en silos", sin auditoría en tiempo real.
6. **Consenso unánime para la automatización:**  
   El **85.9%** de los directores, coordinadores y docentes respalda la migración total hacia un sistema automatizado integrado en la plataforma académica (78.1% "Totalmente de acuerdo").

---

## 2. Ficha Técnica de la Muestra y Metodología

De acuerdo con el diseño metodológico institucional, se analizaron 3 fuentes de información primaria (descartando el Instrumento 1 por ausencia de datos medibles de entrevistas a directivos):

| Instrumento | Estrato Evaluado | Población / Alcance | Muestra Registrada | Técnica de Recolección |
| :--- | :--- | :--- | :---: | :--- |
| **Instrumento 2** | Directores, Coordinadores y Docentes | Facultad de Informática y Ciencias Aplicadas | **64 encuestados** | Cuestionario estructurado digital |
| **Instrumento 3** | Estudiantes activos | Población estudiantil de la facultad | **679 encuestados** | Encuesta de percepción y satisfacción (Likert) |
| **Instrumento 4** | Casos anonimos de corrección de notas | Facultad de Informática y Ciencias Aplicadas | **15 casos auditados** | Ficha de sistematización documental |

---

## 3. Análisis Descriptivo Univariado

### 3.1 Percepción y Experiencia Estudiantil (Instrumento 3, $N=679$)

```
+--------------------------------------------------------------+---------+------------+
| Variable / Indicador                                         | Casos   | Porcentaje |
+--------------------------------------------------------------+---------+------------+
| 1. ¿Ha solicitado alguna corrección de notas?                |         |            |
|    - No                                                      | 449     | 66.1%      |
|    - Sí                                                      | 230     | 33.9%      |
+--------------------------------------------------------------+---------+------------+
| 2. Accesibilidad con el docente:                             |         |            |
|    - Muy accesible (4)                                       | 139     | 20.5%      |
|    - Accesible (3)                                           | 348     | 51.3%      |
|    - Poco accesible (2)                                      | 149     | 21.9%      |
|    - Nada accesible (1)                                      | 43      | 6.3%       |
+--------------------------------------------------------------+---------+------------+
| 3. Claridad del trámite formal:                              |         |            |
|    - Muy claro (4)                                           | 132     | 19.4%      |
|    - Claro (3)                                               | 352     | 51.8%      |
|    - Poco claro (2)                                          | 164     | 24.2%      |
|    - Nada claro (1)                                          | 31      | 4.6%       |
+--------------------------------------------------------------+---------+------------+
| 4. Tiempo en reflejar la corrección definitiva en portal:    |         |            |
|    - De 8 a 15 días                                          | 376     | 55.4%      |
|    - Más de 15 días                                          | 113     | 16.6%      |
|    - Más de 30 días                                          | 70      | 10.3%      |
|    - Más de 60 días                                          | 25      | 3.7%       |
|    - Nunca se solucionó                                      | 95      | 14.0%      |
+--------------------------------------------------------------+---------+------------+
| 5. Satisfacción Global con el Trámite (Escala 1 - 5):        |         |            |
|    - 1: Muy Insatisfecho                                     | 55      | 8.1%       |
|    - 2: Insatisfecho                                         | 55      | 8.1%       |
|    - 3: Neutral                                              | 205     | 30.2%      |
|    - 4: Satisfecho                                           | 197     | 29.0%      |
|    - 5: Muy Satisfecho                                       | 167     | 24.6%      |
|    Media: 3.54 | Desviación Estándar: 1.18 | Mediana: 4.0    |         |            |
+--------------------------------------------------------------+---------+------------+
```

### 3.2 Diagnóstico Docente y Administrativo (Instrumento 2, $N=64$)

- **Carga Operativa Promedio:** Cada docente procesa en promedio **3.33 solicitudes por ciclo** ($\sigma = 9.08$, mediana = 1.0, máximo reportado = 73 solicitudes en coordinaciones clave).
- **Días dedicados a armar el expediente:** El tiempo medio para recabar comprobantes, firmas y comprobantes es de **2.78 días hábiles** ($\sigma = 2.69$ días, máximo = 15 días hábiles).
- **Causas Principales Reportadas por Docentes:**
  1. *Error de transcripción o digitalización manual:* 28 menciones (**43.8%**)
  2. *Problemas o inconsistencias en la plataforma digital:* 17 menciones (**26.6%**)
  3. *Error en el cálculo o ponderación de fórmulas:* 7 menciones (**10.9%**)
  4. *Estudiantes insolventes / mora / diferidos autorizados:* 7 menciones (**10.9%**)
  5. *Entrega de actividades extemporáneas:* 5 menciones (**7.8%**)
- **Dificultad percibida al adjuntar evidencias:**
  - Moderado: 32 docentes (**50.0%**)
  - Difícil o Muy difícil: 11 docentes (**17.2%**)
  - Fácil o Muy fácil: 21 docentes (**32.8%**)
- **Disposición a migrar hacia sistema automatizado:**
  - Totalmente de acuerdo: 50 docentes (**78.1%**)
  - De acuerdo: 5 docentes (**7.8%**)
  - Neutral: 9 docentes (**14.1%**)
  - En desacuerdo / Totalmente en desacuerdo: 0 docentes (**0.0%**)
  - **Aceptación favorable neta: 85.9%**.

---

## 4. Cruces de Variables e Inferencia Estadística

### 4.1 Cruce 1: Experiencia Directa vs Expectativa en la Satisfacción

Al contrastar la satisfacción según la experiencia directa del trámite:

| ¿Ha solicitado corrección? | $N$ | Media | Desv. Est. | Mediana | Intervalo Confianza 95% |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **No (Expectativa / Referencia)** | 449 | **3.73** | 1.09 | 4.0 | [3.63, 3.83] |
| **Sí (Experiencia Real Directa)** | 230 | **3.16** | 1.26 | 3.0 | [3.00, 3.32] |

- **Prueba $t$ de Student:** $t = -6.1408$, $p = 1.3995 \times 10^{-9}$ (Altamente significativa, $p < 0.001$).
- **Prueba Mann-Whitney $U$:** $U = 38540.0$, $p = 2.063 \times 10^{-8}$.
- **Interpretación:** Vivir el proceso de corrección de notas reduce en promedio **0.57 puntos** la satisfacción del estudiante en la escala de 1 a 5. El trámite real deteriora la imagen del servicio institucional.

---

### 4.2 Cruce 2: Tiempo de Resolución vs Satisfacción Global

| Tiempo de Resolución Reportado | $N$ | % Total | Satisfacción Media | Desv. Est. | Mediana |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **De 8 a 15 días** | 376 | 55.4% | **3.92** | 1.02 | 4.0 |
| **Más de 15 días** | 113 | 16.6% | **3.35** | 0.90 | 3.0 |
| **Más de 30 días** | 70 | 10.3% | **3.26** | 1.16 | 3.0 |
| **Más de 60 días** | 25 | 3.7% | **2.60** | 1.08 | 3.0 |
| **Nunca se solucionó** | 95 | 14.0% | **2.71** | 1.41 | 3.0 |

- **ANOVA de una vía:** $F = 32.429$, $p = 9.599 \times 10^{-25}$.
- **Prueba de Kruskal-Wallis:** $H = 99.977$, $p = 9.950 \times 10^{-21}$.
- **Interpretación:** Existe una penalización drástica e inmediata de la satisfacción una vez el trámite excede los 15 días. Si el trámite no se resuelve o se prolonga más de 2 meses, la evaluación desciende a la zona de reprobación e insatisfacción directa.

---

### 4.3 Pruebas de Independencia $\chi^2$ y Asociación

| Cruce de Variables Contingentes | Estadístico $\chi^2$ | Grados de Libertad | $p$-valor | V de Cramer | Interpretación |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Solicitud Previa $\times$ Satisfacción** | 41.04 | 4 | $2.63 \times 10^{-8}$ | **0.246** | Asociación moderada y significativa |
| **Tiempo de Demora $\times$ Satisfacción** | 168.85 | 16 | $1.43 \times 10^{-27}$ | **0.249** | Fuerte relación de dependencia |
| **Claridad del Trámite $\times$ Satisfacción** | 269.41 | 12 | $1.11 \times 10^{-50}$ | **0.364** | Asociación robusta y determinante |
| **Accesibilidad Docente $\times$ Claridad** | 502.83 | 9 | $2.49 \times 10^{-102}$ | **0.497** | Fuerte correlación intrínseca |

---

## 5. Modelado Econométrico y Estadístico Multivariado

### 5.1 Regresión Lineal Múltiple Global (MCO / OLS)

Ajustamos la ecuación explicativa de la satisfacción estudiantil:
$$\widehat{Satisfacción} = \beta_0 + \beta_1(Accesibilidad) + \beta_2(Claridad) + \beta_3(TiempoDemora) + \beta_4(HaSolicitado)$$

```
==============================================================================
Variable Predictores       Coeficiente β    Error Est.    t-stat     P>|t|      [IC 95%]
------------------------------------------------------------------------------
Constante (Intercepto)         1.3330         0.181       7.364      0.000    [0.978,  1.688]
Accesibilidad con Docente      0.5543         0.065       8.523      0.000    [0.427,  0.682]
Claridad del Trámite Formal    0.3349         0.066       5.070      0.000    [0.205,  0.465]
Tiempo de Demora              -0.1122         0.026      -4.312      0.000    [-0.163, -0.061]
Experiencia (Ha Solicitado)   -0.3174         0.073      -4.375      0.000    [-0.460, -0.175]
==============================================================================
R² = 0.446 (44.6% de la varianza explicada) | R² Ajustado = 0.443
Estadístico F = 135.9 | p-valor del Modelo = 4.31 × 10⁻⁸⁵
Durbin-Watson = 2.063 (Ausencia de autocorrelación en residuos)
Diagnóstico de Multicolinealidad (VIF):
  - Accesibilidad: 2.31 | Claridad: 2.26 | Tiempo: 1.18 | Ha Solicitado: 1.04 (Todos < 2.5)
```

#### Interpretación de los Parámetros:
1. **Accesibilidad Docente ($\beta = +0.554$):** Es el factor positivo de mayor impacto. Por cada nivel de incremento en la disposición y facilidad de contacto con el docente, la satisfacción sube **0.55 puntos**.
2. **Claridad del Trámite ($\beta = +0.335$):** Un procedimiento normativo comprensible aporta **0.33 puntos** directos a la percepción del servicio.
3. **Penalización por Demora ($\beta = -0.112$):** Cada salto en el intervalo de tiempo (e.g., pasar de 8-15 días a más de un mes) resta de forma directa e independiente **0.11 puntos** a la satisfacción.
4. **Efecto Fricción Real ($\beta = -0.317$):** Controlando por accesibilidad, claridad y tiempo, haber tenido que gestionar una corrección en el sistema actual descuenta **0.32 puntos** netos por la carga de incertidumbre y burocracia que experimenta el alumno.

---

### 5.2 Regresión Segmentada: Submuestra de Estudiantes Afectados ($N=230$)

Cuando aislamos exclusivamente a los estudiantes que han solicitado correcciones de notas:
$$\widehat{Satisfacción}_{Reales} = 1.437 + 0.517(Accesibilidad) + 0.278(Claridad) - 0.186(TiempoDemora)$$
- $R^2 = 0.446$, $F = 60.75$, $p = 7.71 \times 10^{-29}$.
- **Hallazgo Crítico:** Para el estudiante que está esperando su nota corregida, el impacto del retraso se agrava drásticamente: el coeficiente de demora pasa de **$-0.112$ a $-0.186$** ($t = -3.75$, $p < 0.001$). El tiempo de espera es casi un **66% más destructivo** para la satisfacción en los usuarios reales que en la muestra general.

---

### 5.3 Regresión Logística Binaria: Probabilidad de Alta Satisfacción

Modelamos la probabilidad de pertenecer al grupo satisfecho ($\ge 4$ puntos):

| Variable Independiente | Coeficiente $B$ | Error Est. | $z$-stat | $p$-valor | Odds Ratio ($e^B$) | IC 95% Odds Ratio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Accesibilidad Docente** | +1.2525 | 0.200 | 6.261 | 0.000 | **3.50** | [2.36, 5.18] |
| **Claridad del Trámite** | +0.9618 | 0.195 | 4.942 | 0.000 | **2.62** | [1.79, 3.83] |
| **Tiempo de Demora** | -0.1482 | 0.073 | -2.037 | 0.042 | **0.86** | [0.75, 0.99] |
| **Ha Solicitado** | -0.3963 | 0.207 | -1.918 | 0.055 | **0.67** | [0.45, 1.01] |

- **Odds Ratio Accesibilidad ($OR = 3.50$):** Un estudiante que califica la accesibilidad un punto superior tiene **3.5 veces más probabilidades** de estar plenamente satisfecho.
- **Odds Ratio Demora ($OR = 0.86$):** Cada escalón de retardo temporal reduce la probabilidad de estar satisfecho en un **14%**.
- **Odds Ratio Solicitud ($OR = 0.67$):** Haber solicitado una corrección reduce la probabilidad de estar satisfecho en un **33%**.

---

## 6. Triangulación Metodológica de Resultados

Cruzando las tres fuentes de evidencia (Docentes, Estudiantes y Casos Reales):

```
+--------------------------+------------------------------+------------------------------+------------------------------+
| Dimensión                | Docentes/Directores (N=64)   | Estudiantes (N=679)          | Ficha de Casos (N=15)        |
+--------------------------+------------------------------+------------------------------+------------------------------+
| Causa Raíz Predominante  | 43.8% Error de transcripción | 33.9% de prevalencia en      | 53.3% Entrega Extemporánea   |
|                          | 26.6% Falla de plataforma    | solicitud de corrección      | 13.3% Cálculo de promedio    |
|                          |                              |                              | 13.3% Fallo plataforma       |
+--------------------------+------------------------------+------------------------------+------------------------------+
| Canales de Soporte       | Hojas de cálculo (Drive),    | Ventanillas presenciales,    | 100% Hoja compartida         |
|                          | Correos electrónicos         | correos institucionales      | 100% Correo institucional    |
|                          |                              |                              | 100% Sistema académico       |
|                          |                              |                              | 0% Papel físico              |
+--------------------------+------------------------------+------------------------------+------------------------------+
| Cuellos de Botella       | Administración Académica     | Tardanza de actualización    | Fechas intermedias vacías;   |
|                          | y cadena de firmas           | en portal estudiantil        | falta de marcas de tiempo    |
+--------------------------+------------------------------+------------------------------+------------------------------+
| Impacto Temporal         | 2.78 días hábiles dedicados  | 44.6% demora >15 días o      | Tiempos de ciclo indefinidos |
|                          | a recopilar expediente       | nunca se resuelve (14%)      | por falta de registro formal |
+--------------------------+------------------------------+------------------------------+------------------------------+
| Auditoría / Trazabilidad | 67.2% dificultad moderada/   | Fuerte insatisfacción por    | No cumple trazabilidad       |
|                          | alta al adjuntar evidencias  | opacidad del estado del caso | requerida por MINEDUCYT 124  |
+--------------------------+------------------------------+------------------------------+------------------------------+
```

### Diagnóstico de la Brecha Operativa:
- **La Paradoja de la Digitalización Fragmentada:**  
  Aunque el formulario de papel físico ha desaparecido (0% en los casos auditados), el proceso opera en tres canales inconexos simultáneos (hojas de cálculo de Google Drive, correos y portal académico). Esta fragmentación imposibilita el control de SLA (tiempos de acuerdo de servicio) y genera duplicidad de trabajo.
- **Falta de Auditoría Normativa (Acuerdo 124 MINEDUCYT):**  
  El análisis del Instrumento 4 demostró que las columnas de "Fecha Firma Dirección" y "Fecha Recepción Administración Académica" están vacías en los registros institucionales. Esto significa que **la institución no puede auditar con precisión en qué oficina permanecen retenidos los casos**, vulnerando los principios de gobernanza de datos y trazabilidad exigidos por el Ministerio de Educación.

---

## 7. Propuesta y Recomendaciones para la Vicerrectoría de Investigación

Con base en la evidencia econométrica y el consenso del **85.9%** de los docentes a favor de la automatización, se proponen los siguientes lineamientos técnicos para el nuevo módulo digital bajo el Artículo 16:

1. **Flujo de Trabajo Digital Automatizado (BPMN Institucional):**  
   - Eliminar el uso de hojas de cálculo compartidas y correos como canal de trámite.
   - El docente o estudiante inicia la solicitud directamente en el portal académico.
   - Cálculo automático de ponderaciones mediante el motor de base de datos para erradicar el 43.8% de errores por transcripción manual.
2. **Sistema de correccion de notas y Aprobación Jerárquica con Trazabilidad (MINEDUCYT 124):**  
   - Roles definidos: Docente $\rightarrow$ Coordinador de Escuela $\rightarrow$ Director de Escuela $\rightarrow$ Administración Académica.
   - Registro automático en base de datos de fecha, hora, usuario y dirección IP para cada acción de visto bueno.
3. **Tablero de Control de SLAs y Alertas Preventivas:**  
   - Establecer un plazo máximo de resolución de **5 días hábiles** (actualmente el 44.6% tarda más de 15 días).
   - Generación de alertas escaladas a jefaturas si una solicitud pasa más de 48 horas sin revisión en una bandeja.
4. **Notificaciones Automáticas Multicanal al Estudiante:**  
   - Notificación por correo y aplicación institucional en cada cambio de estado (Recibida $\rightarrow$ En Revisión $\rightarrow$ Aprobada $\rightarrow$ Impactada en Portal). Esto ataca directamente la opacidad que hoy causa una caída de satisfacción de 3.92 a 2.71.

---

## 8. Recursos y Archivos

- Cuaderno Jupyter con código completo, visualizaciones y salidas: [`analisis_correccion_notas.ipynb`](file:///c:/Users/fabio.ramos/source/repos/Investigacion-CorreccionNotas/analisis_correccion_notas.ipynb)
- Gráfico 1: Satisfacción vs Tiempo de Resolución: [`graficos/grafico1_satisfaccion_tiempo.png`](file:///c:/Users/fabio.ramos/source/repos/Investigacion-CorreccionNotas/graficos/grafico1_satisfaccion_tiempo.png)
- Gráfico 2: Experiencia Previa vs Satisfacción: [`graficos/grafico2_experiencia_vs_satisfaccion.png`](file:///c:/Users/fabio.ramos/source/repos/Investigacion-CorreccionNotas/graficos/grafico2_experiencia_vs_satisfaccion.png)
- Gráfico 3: Triangulación de Causas de Error: [`graficos/grafico3_causas_error_triangulacion.png`](file:///c:/Users/fabio.ramos/source/repos/Investigacion-CorreccionNotas/graficos/grafico3_causas_error_triangulacion.png)
- Gráfico 4: Coeficientes de Regresión OLS: [`graficos/grafico4_coeficientes_regresion.png`](file:///c:/Users/fabio.ramos/source/repos/Investigacion-CorreccionNotas/graficos/grafico4_coeficientes_regresion.png)
- Gráfico 5: Cuellos de Botella y Disposición a Migrar: [`graficos/grafico5_cuellos_botella_docentes.png`](file:///c:/Users/fabio.ramos/source/repos/Investigacion-CorreccionNotas/graficos/grafico5_cuellos_botella_docentes.png)
- Métricas consolidadas en JSON: [`metricas_analisis.json`](file:///c:/Users/fabio.ramos/source/repos/Investigacion-CorreccionNotas/metricas_analisis.json)
