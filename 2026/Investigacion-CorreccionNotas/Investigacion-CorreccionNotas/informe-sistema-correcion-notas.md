# INFORME TÉCNICO-FUNCIONAL DEL SISTEMA DIGITALIZADO DE CORRECCIÓN DE NOTAS
## Arquitectura del Flujo Automatizado, Trazabilidad Normativa y Fundamentación Empírica

**Institución:** Universidad Tecnológica de El Salvador (UTEC)  
**Unidades Vinculadas:** Dirección de Investigaciones / Facultad de Informática y Ciencias Aplicadas / Administración Académica  
**Marco Normativo de Referencia:** Artículo 16 del Reglamento de Evaluación, Instructivo Académico 2026 y Acuerdo N.º 124 del MINEDUCYT  
**Sustento Estadístico y Documental:**
- Informe Estadístico Base: [`INFORME_EJECUTIVO_CORRECCION_NOTAS.md`](INFORME_EJECUTIVO_CORRECCION_NOTAS.md)
- Cuaderno Reproducible de Análisis: [`analisis_correccion_notas.ipynb`](analisis_correccion_notas.ipynb)
- Consolidado de Indicadores Cuantitativos: [`metricas_analisis.json`](metricas_analisis.json)

---

## 1. Introducción y Fundamentación Empírica

La modernización del trámite de **Corrección de Notas** en la Universidad Tecnológica de El Salvador responde a una necesidad institucional demostrada con rigor estadístico y documental. A partir de la triangulación metodológica desarrollada en [`analisis_correccion_notas.ipynb`](analisis_correccion_notas.ipynb) e [`INFORME_EJECUTIVO_CORRECCION_NOTAS.md`](INFORME_EJECUTIVO_CORRECCION_NOTAS.md) —que integró la percepción de **$N = 679$ estudiantes** (Instrumento 3), el diagnóstico operativo de **$N = 64$ directores, coordinadores y docentes** (Instrumento 2) y la auditoría de **$N = 15$ expedientes reales** (Instrumento 4)— se determinó que el esquema previo operaba bajo una **"digitalización fragmentada en silos"** (hojas de cálculo compartidas, correos aislados y carga manual en sistema), deteriorando significativamente la satisfacción estudiantil y comprometiendo la trazabilidad exigida por el Ministerio de Educación, Ciencia y Tecnología (MINEDUCYT).

### Síntesis de Evidencia Estadística que Fundamenta el Nuevo Sistema

1. **Alta incidencia y deterioro significativo por fricción del trámite manual:**  
   El **33.9%** ($n = 230$) del estudiantado encuestado ha requerido gestionar al menos una corrección de nota. Mientras que los estudiantes sin incidencias mantienen una expectativa favorable de **3.73/5.00**, quienes efectivamente han transitado por el procedimiento previo evalúan la experiencia con **3.16/5.00** (prueba $t = -6.1408$, $p = 1.40 \times 10^{-9}$; Mann-Whitney $U = 38540.0$, $p = 2.06 \times 10^{-8}$). En el modelo de Regresión Lineal Múltiple ($R^2 = 0.446$, $F = 135.9$, $p = 4.31 \times 10^{-85}$), el solo hecho de enfrentar la burocracia del flujo previo descuenta **$\beta = -0.317$ puntos netos** ($p < 0.001$) y reduce en un **33%** la probabilidad de alta satisfacción ($OR = 0.67$ en regresión logística).
2. **El tiempo de respuesta como detonante crítico de insatisfacción:**  
   El **44.6%** ($n = 303$) de los estudiantes reporta demoras superiores a 15 días (**16.6%** >15 días; **10.3%** >30 días; **3.7%** >60 días) o manifiesta que su solicitud **nunca se solucionó (14.0%, $n = 95$)**. El Análisis de Varianza confirma un desplome severo de la satisfacción ($F = 32.43$, $p = 9.60 \times 10^{-25}$; Kruskal-Wallis $H = 99.98$, $p = 9.95 \times 10^{-21}$): de **3.92/5.00** cuando se resuelve entre 8 y 15 días, cae a **2.71/5.00** en casos sin respuesta y hasta **2.60/5.00** cuando supera los 60 días. En la submuestra de estudiantes afectados ($N = 230$), la penalización marginal del retardo temporal se intensifica un **66%**, pasando de $\beta = -0.112$ a **$\beta = -0.186$** ($t = -3.75$, $p < 0.001$).
3. **Factores impulsores de satisfacción (Accesibilidad y Claridad):**  
   Econométricamente, la satisfacción estudiantil se potencia de forma determinante por la **accesibilidad con el docente** ($\beta = +0.554$, $p < 0.001$; incrementa **3.50 veces** la probabilidad de alta satisfacción, $OR = 3.50$) y por la **claridad del trámite formal** ($\beta = +0.335$, $p < 0.001$; $OR = 2.62$; $\chi^2 = 399.36$, $V \text{ de Cramer} = 0.443$). No obstante, un **28.7%** de los alumnos aún percibía el procedimiento previo como poco o nada claro.
4. **Carga operativa docente, causas raíz de error y brecha de auditoría (Acuerdo N.º 124 MINEDUCYT):**  
   - El cuerpo docente procesa en promedio **3.33 solicitudes por ciclo** (alcanzando picos de hasta **73 casos** en coordinaciones académicas) e invierte una media de **2.78 días hábiles** ($\sigma = 2.69$, máx. 15 días) únicamente en recopilar firmas y respaldos, reportando un **67.2%** de dificultad moderada a alta para adjuntar evidencias.
   - Las causas operativas primarias identificadas por los docentes son el **error de transcripción o digitación manual (43.8%)**, las **inconsistencias de plataforma (26.6%)** y los **errores de cálculo o ponderación de fórmulas (10.9%)**, mientras que en los expedientes formales auditados ($N = 15$) el **53.3%** se tipificó documentalmente como *"Entrega extemporánea"*.
   - El **100%** de los expedientes auditados operaba simultáneamente en tres canales desconectados (hojas compartidas en la nube, correo electrónico y sistema académico), dejando **vacíos los registros de fechas intermedias de firma en Dirección y recepción en Administración Académica**, lo que impedía auditar cuellos de botella conforme al **Acuerdo N.º 124 del MINEDUCYT**.
5. **Respaldo institucional contundente hacia la automatización:**  
   El **85.9%** de directores, coordinadores y docentes expresó su respaldo directo a migrar hacia un flujo 100% integrado en el portal institucional (**78.1%** *"Totalmente de acuerdo"*, **7.8%** *"De acuerdo"* y **0.0%** en desacuerdo).

![Impacto del Tiempo de Resolución en la Satisfacción Estudiantil](graficos/grafico1_satisfaccion_tiempo.png)

![Determinantes Econométricos de la Satisfacción Estudiantil (Modelo OLS)](graficos/grafico4_coeficientes_regresion.png)

En respuesta directa a esta evidencia empírica, el presente informe documenta el funcionamiento integral del **Sistema Digitalizado de Corrección de Notas**, detallando la intervención de cada actor institucional, las validaciones de seguridad implementadas y su correspondencia con los hallazgos de la investigación.

---

## 2. Arquitectura del Flujo de Trabajo y Gobernanza por Roles

El nuevo módulo sustituye el intercambio disperso de hojas de cálculo y correos independientes por una **máquina de estados secuencial, trazable e inmutable**, integrada nativamente entre el **Portal Estudiantil**, el **Portal Docente** y el sistema administrativo **UTEC Empresarial**.

```mermaid
flowchart LR
    A["0. Administración Académica (Habilitación de Periodos)"] --> B["1. Estudiante (Solicitud en Portal)"]
    B -->|"Estado: EN REVISIÓN POR DOCENTE"| C["2. Docente (Dictamen + Evidencia Obligatoria)"]
    C -->|"Estado: EN REVISIÓN POR DIRECTOR"| D["3. Director / Coordinador (Aval de Escuela)"]
    D -->|"Estado: EN REVISIÓN POR ADMINISTRACIÓN"| E["4. Administración Académica (Auditoría y Cierre)"]
    E -->|"Publicación + Recálculo NF"| F["5. Expediente Estudiantil (APROBADO NOTA CORREGIDA)"]
```

### Matriz de Responsabilidades y Controles del Sistema

| Etapa | Actor Responsable | Plataforma | Acción Principal en el Flujo | Control Normativo y de Auditoría |
| :---: | :--- | :--- | :--- | :--- |
| **0** | **Administración Académica** | UTEC Empresarial | Parametriza y habilita ventanas de corrección por ciclo, tipo de estudio y evaluación. | Control estricto de vigencia (`Desde` / `Hasta` en formato 24h); soporta múltiples periodos activos. |
| **1** | **Estudiante** | Portal Estudiantil | Selecciona materia/evaluación activa, expone justificación, adjunta evidencia opcional e inicia el trámite. | Precarga automática de nota original desde base de datos; asignación de código único (`codscornot`) y acuse por correo. |
| **2** | **Docente** | Portal Docente | Revisa el caso, aprueba o deniega, ingresa la calificación corregida y fundamenta su resolución. | **Carga obligatoria de evidencia documental**, comentario técnico y sello automático de fecha y hora exacta. |
| **3** | **Director o Coordinador** | UTEC Empresarial | Audita la justificación del alumno y el respaldo PDF del docente para otorgar o denegar el aval de Escuela. | Tablero visual de pendientes; bloqueo secuencial que impide el pase a Administración sin dictamen directivo. |
| **4** | **Administración Académica** | UTEC Empresarial | Efectúa la verificación normativa final del expediente electrónico y autoriza su aplicación definitiva. | Impacto transaccional inmediato en el portal del alumno, recálculo automático de Nota Final (`NF`) y cierre inmutable. |

### Diagrama de Secuencia General del Proceso e Interacción de Actores

El siguiente diagrama de secuencia numerado modela paso a paso la intervención de cada actor institucional (`Administración Académica`, `Estudiante`, `Docente Titular` y `Director / Coordinador`) junto con los componentes tecnológicos del ecosistema UTEC (portales web, base de datos académica y servicio de correo institucional), detallando las validaciones probatorias, las decisiones jerárquicas y la actualización transaccional del expediente:

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administración Académica
    actor Est as Estudiante
    participant Portal as Sistema Web (Portales UTEC)
    actor Doc as Docente Titular
    actor Dir as Director / Coordinador
    participant DB as Base de Datos Académica
    participant Mail as Correo Institucional (din@mail.utec.edu.sv)

    Note over Admin,DB: Fase 0 — Parametrización y Gobernanza Temporal (UTEC Empresarial)
    Admin->>Portal: Define periodo habilitado (Estudio, Ciclo, Evaluación, Desde-Hasta 24h)
    Portal->>DB: Registra ventana activa (codpcnot) — permite múltiples periodos simultáneos
    DB-->>Portal: Confirmación de periodo activo

    Note over Est,Mail: Fase 1 — Solicitud en Línea y Trazabilidad Inicial (Portal Estudiantil)
    Est->>Portal: Consulta notas (detecta Eval. 2 = 5.7) e ingresa a Trámites Académicos
    Portal->>DB: Consulta materias inscritas, docente titular y calificación actual
    DB-->>Portal: Precarga datos oficiales del expediente estudiantil
    Est->>Portal: Envía solicitud (Materia, Evaluación, Evidencia opcional y Comentario)
    Portal->>DB: Crea registro inmutable (codscornot) — Estado EN REVISIÓN POR DOCENTE
    Portal->>Mail: Solicita envío de notificaciones de apertura
    Mail-->>Est: Acuse de recibo con código de solicitud y detalle
    Mail-->>Doc: Alerta de nueva solicitud pendiente de revisión

    Note over Portal,Mail: Fase 2 — Validación Académica y Evidencia Obligatoria (Portal Docente)
    Doc->>Portal: Revisa solicitud pendiente en bandeja filtrable
    alt Docente aprueba la corrección
        Doc->>Portal: Ingresa Nota corregida (7.5), Comentario y adjunta Evidencia obligatoria
        Portal->>DB: Guarda respaldo, estampa Fecha/Hora exacta y pasa a EN REVISIÓN POR DIRECTOR
        Portal->>Mail: Notifica avance jerárquico con nota original y solicitada
        Mail-->>Dir: Alerta de solicitud pendiente de aval de Escuela

        Note over Portal,Mail: Fase 3 — Supervisión y Aval Jerárquico de Escuela (UTEC Empresarial)
        Dir->>Portal: Consulta matriz de estados y verifica el PDF probatorio del docente
        alt Director / Coordinador aprueba la solicitud
            Dir->>Portal: Otorga visto bueno e ingresa comentario ("Favor proceder")
            Portal->>DB: Estampa Fecha/Hora directiva y pasa a EN REVISIÓN POR ADMINISTRACIÓN
            Portal->>Mail: Notifica escalamiento para cierre administrativo
            Mail-->>Admin: Alerta de solicitud lista para revisión final

            Note over Admin,Mail: Fase 4 — Auditoría Final y Publicación Automática (UTEC Empresarial)
            Admin->>Portal: Audita cadena completa de aprobaciones, marcas de tiempo y evidencias
            alt Administración Académica aprueba el cierre
                Admin->>Portal: Autoriza aplicación en expediente y publicación en portal
                Portal->>DB: Estado APROBADO NOTA CORREGIDA + Actualiza nota (7.5) y recalcula NF (4.6)
                DB-->>Portal: Transacción académica confirmada e inmutable
                Portal->>Mail: Emite notificación de cierre definitivo
                Mail-->>Est: Correo de confirmación (APROBADO NOTA CORREGIDA)
                Est->>Portal: Visualiza de inmediato la nota corregida y nuevo promedio en su portal
            else Administración Académica deniega por normativa
                Admin->>Portal: Registra motivo de rechazo administrativo
                Portal->>DB: Cierra estado como DENEGADO (conserva historial auditable sin borrar)
                Portal->>Mail: Notifica resolución fundamentada a Estudiante, Docente y Dirección
            end
        else Director / Coordinador deniega la solicitud
            Dir->>Portal: Registra observación de denegación jerárquica
            Portal->>DB: Cierra estado como DENEGADO POR DIRECTOR (historial inmutable)
            Portal->>Mail: Notifica resolución a Estudiante y Docente
        end
    else Docente deniega la solicitud
        Doc->>Portal: Registra justificación técnica y carga evidencia de denegación
        Portal->>DB: Cierra estado como DENEGADO POR DOCENTE (historial inmutable)
        Portal->>Mail: Notifica dictamen fundamentado al Estudiante
    end
```

---

## 3. Documentación Funcional Paso a Paso por Actor

A continuación, se documenta el recorrido completo de una transacción real dentro del sistema (caso demostrativo sobre la asignatura *Prácticas Psicológicas II* — `PPS2N-H`, Evaluación 2, Ciclo `02-2026`), vinculando cada pantalla con los problemas operativos que resuelve según [`analisis_correccion_notas.ipynb`](analisis_correccion_notas.ipynb).

---

### 3.1 Fase 0: Parametrización y Apertura de Ventanas Operativas
**Actor:** Administración Académica

Previo a la recepción de solicitudes, **Administración Académica** administra la gobernanza temporal del proceso desde el módulo `CORRECCIONES DE NOTAS` (opción `Definir periodos`). La interfaz permite configurar con precisión de fecha y hora (` formato 24h`) el rango de apertura y cierre por **Tipo de estudio** (e.g., *Pre grado*), **Ciclo** (`02-2026`) y **Evaluación** (`Eval 1`, `Eval 2`, etc.), ofreciendo flexibilidad para **habilitar más de un periodo de evaluación de manera simultánea** cuando el calendario académico o las autorizaciones institucionales así lo requieran.

![Definición de periodos habilitados por Administración Académica](graficos/Documentacion%20proceso%20de%20correcion%20de%20notas/Screenshot_0.png)
*Figura 1 (`Screenshot_0.png`): Configuración administrativa de periodos activos y creados en el ciclo (`codpcnot: 3`, Evaluación 2, vigente del `26/11/2026` al `30/11/2026`).*

> **Fundamento empírico vinculado:** Esta parametrización estandariza las reglas de acceso y elimina la ambigüedad sobre cuándo y cómo gestionar el trámite, incidiendo directamente sobre la variable **Claridad del Trámite Formal** ($\beta = +0.335$, $p < 0.001$; $OR = 2.62$), factor que el **28.7%** del estudiantado calificaba previamente como deficiente.

---

### 3.2 Fase 1: Identificación de la Inconsistencia, Solicitud en Línea y Notificación Inicial
**Actor:** Estudiante (Iniciador del flujo)

#### Paso 1.1: Verificación de calificación en el expediente estudiantil
El flujo se origina cuando el estudiante consulta su registro de calificaciones en el módulo `CONSULTA DE NOTAS` del Portal Estudiantil e identifica una discrepancia. En el caso documentado, la estudiante visualiza una calificación de **`5.7`** en la **Evaluación 2** de la asignatura *Prácticas Psicológicas II* (`PPS2N-H`), arrojando una Nota Final acumulada (`NF`) de **`4.3`**.

![Consulta inicial de notas en el portal del estudiante](graficos/Documentacion%20proceso%20de%20correcion%20de%20notas/Screenshot_1_1.png)
*Figura 2 (`Screenshot_1_1.png`): Estado inicial en el expediente del estudiante (`Eval. 2: 5.7`, `NF: 4.3`) previo al inicio de la gestión.*

#### Paso 1.2: Acceso centralizado al trámite digital
Desde el menú lateral `Trámites Académicos`, el estudiante selecciona la opción **`Corrección de notas`**, integrando esta gestión en el ecosistema único de autoservicio en línea de la universidad y suprimiendo traslados a ventanillas físicas o consultas informales dispersas.

![Menú de Trámites Académicos del estudiante](graficos/Documentacion%20proceso%20de%20correcion%20de%20notas/Screenshot_1.png)
*Figura 3 (`Screenshot_1.png`): Punto de entrada estandarizado en el Portal Estudiantil donde el alumno actúa como iniciador formal del flujo.*

#### Paso 1.3: Registro guiado de la solicitud
El formulario digital despliega automáticamente el periodo habilitado y vincula los datos académicos oficiales del estudiante (Ciclo, Carnet y Nombre completo). Para completar la petición, el usuario únicamente debe:
1. Seleccionar la **Materia** inscrita (que identifica explícitamente la sección y el docente titular).
2. Elegir la **Evaluación** correspondiente (en caso de existir más de una evaluación activa simultáneamente), tras lo cual el sistema consulta y muestra en modo lectura la **`Nota actual: 5.7`**.
3. Adjuntar de manera **opcional** un archivo de evidencia recolectada para respaldar su petición.
4. Redactar en **Comentarios adicionales** el contexto detallado del reclamo (e.g., *"El docente no subió las notas de actividades de esa evaluación la nota correcta es 7.5"*) y presionar **`Solicitar corrección`**.

![Formulario digital de solicitud de corrección de notas](graficos/Documentacion%20proceso%20de%20correcion%20de%20notas/Screenshot_2.png)
*Figura 4 (`Screenshot_2.png`): Formulario intuitivo con precarga de nota actual, carga opcional de respaldos y contextualización del problema.*

#### Paso 1.4: Trazabilidad inmediata y notificación electrónica dual
Al confirmar el envío (`27/11/2026 10:58:45 PM`), el motor de flujo ejecuta dos acciones automáticas:
- Registra la transacción con un identificador inmutable (`Código solicitud: 1`) en el tablero inferior del portal estudiantil bajo el estado **`EN REVISION POR DOCENTE`**.
- Despacha de forma inmediata un **correo electrónico institucional** (`din@mail.utec.edu.sv`) de acuse de recibo al estudiante —detallando materia, evaluación, nota actual, comentario, código de seguimiento y estado— y notifica paralelamente al docente responsable sobre la nueva tarea pendiente.

![Confirmación por correo y actualización de estado para el estudiante](graficos/Documentacion%20proceso%20de%20correcion%20de%20notas/Screenshot_3.png)
*Figura 5 (`Screenshot_3.png`): Acuse automático por correo institucional y visualización inmediata del estado `EN REVISION POR DOCENTE` en el portal del alumno.*

> **Fundamento empírico vinculado:** En el diagnóstico base ([`INFORME_EJECUTIVO_CORRECCION_NOTAS.md`](INFORME_EJECUTIVO_CORRECCION_NOTAS.md), Sección 5.1), experimentar el trámite tradicional restaba **$-0.317$ puntos** de satisfacción por la incertidumbre de no saber si la petición había sido ingresada o extraviada. La confirmación instantánea con número de ticket y estado público elimina desde el minuto cero la opacidad percibida por el **33.9%** de estudiantes usuarios del servicio.

---

### 3.3 Fase 2: Revisión Académica y Carga Obligatoria de Evidencia
**Actor:** Docente Titular

#### Paso 2.1: Recepción en bandeja del Portal Docente
Al ingresar al Portal Docente (`Registro Académico > Corrección de notas`), el catedrático dispone de una bandeja estructurada con filtros dinámicos por ciclo, asignatura, estado y evaluación, visualizando de inmediato las solicitudes en estado **`PENDIENTE REVISION DOCENTE`** junto con los datos del estudiante, la nota original (`5.7`) y la marca exacta de solicitud.

![Bandeja de solicitudes pendientes en el Portal Docente](graficos/Documentacion%20proceso%20de%20correcion%20de%20notas/Screenshot_4.png)
*Figura 6 (`Screenshot_4.png`): Vista centralizada del docente con acceso directo a la revisión del expediente digital.*

#### Paso 2.2: Dictamen docente y validación probatoria obligatoria
Al accionar **`Revisar`**, el sistema despliega la ficha integral del caso. Para procesar la solicitud, el docente debe:
1. Definir el **Estado** de su dictamen (`Aprobado` o `Denegado`).
2. Consignar numéricamente la **`Nota corregida`** (`7.5`).
3. Incorporar un **Comentario** justificativo de respaldo técnico.
4. **Cargar de forma obligatoria las evidencias documentales** que sustentan la modificación de la calificación, requisito indispensable para habilitar el guardado del registro.

![Modal de revisión docente con carga obligatoria de evidencia](graficos/Documentacion%20proceso%20de%20correcion%20de%20notas/Screenshot_5.png)
*Figura 7 (`Screenshot_5.png`): Interfaz de resolución docente donde se registra la nota corregida (`7.5`), el comentario y el respaldo documental obligatorio.*

#### Paso 2.3: Confirmación de procesamiento y escalamiento automático
Una vez guardada la revisión (`23:06:02`), el portal docente actualiza el estatus del registro a **`APROBADO POR DOCENTE`** y el sistema remite automáticamente las notificaciones institucionales de seguimiento indicando que el expediente ha transitado al estado **`EN REVISION POR DIRECTOR`**, dejando constancia explícita tanto de la `Nota actual: 5.7` como de la `Nota solicitada: 7.5`.

![Solicitud procesada por el docente y notificación de seguimiento](graficos/Documentacion%20proceso%20de%20correcion%20de%20notas/Screenshot_6.png)
*Figura 8 (`Screenshot_6.png`): Actualización de estado tras el dictamen docente y correo automático de escalamiento hacia la Dirección de Escuela.*

> **Fundamento empírico vinculado:** Esta etapa ataca simultáneamente tres hallazgos críticos del estudio:
> 1. Potencia la **Accesibilidad con el Docente**, que constituye el predictor de mayor peso positivo en los modelos OLS ($\beta = +0.554$), Logit ($OR = 3.50$) y Random Forest ([`analisis_correccion_notas.ipynb`](analisis_correccion_notas.ipynb), Sección 5).
> 2. Sustituye los **2.78 días hábiles promedio** que el profesorado invertía en armar expedientes por una gestión de pocos minutos en una sola ventana, resolviendo la dificultad para adjuntar evidencias señalada por el **67.2%** de los encuestados en el Instrumento 2.
> 3. Asegura la integridad documental exigida por el **Artículo 16** sin recurrir a hojas de cálculo externas.

---

### 3.4 Fase 3: Supervisión Académica y Aval Jerárquico
**Actor:** Director o Coordinador Responsable de la Asignatura

#### Paso 3.1: Control gerencial de solicitudes pendientes
En el entorno administrativo **UTEC Empresarial** (`Registro Académico > Correcciones de notas`), el Director o Coordinador de Escuela cuenta con un panel de control filtrable por rangos de fecha, estado y búsqueda rápida. Cada fila exhibe una **matriz visual de progreso por actor**: un ícono de verificación verde (`✔`) confirma la aprobación previa del **Docente**, mientras que el ícono de reloj de arena (`⏳`) resalta claramente los casos pendientes de dictamen por parte del **Director** y de **Administración Académica**.

![Panel de pendientes del Director de Escuela](graficos/Documentacion%20proceso%20de%20correcion%20de%20notas/Screenshot_7.png)
*Figura 9 (`Screenshot_7.png`): Tablero de control directivo con indicadores gráficos de avance por etapa y detalle consolidado de la solicitud.*

#### Paso 3.2: Auditoría del respaldo docente y resolución directiva
Al abrir el detalle del caso, el Director visualiza en una sola pantalla la trazabilidad acumulada: los argumentos iniciales del estudiante, el dictamen del catedrático, el acceso directo para **descargar y verificar el documento PDF de evidencia** cargado por el docente y el sello exacto de tiempo (`Fecha revision: 27/11/2026 23:06:02`). Tras auditar la pertinencia académica, el Director selecciona `Aprobado` o `Denegado`, registra sus observaciones (e.g., *"Favor proceder."*) y guarda su resolución. Nótese que la sección inferior de *Administración Académica* permanece bloqueada (`Esperando otras revisiones o fue denegado`) hasta que se cumple este requisito jerárquico.

![Revisión y aprobación por el Director de Escuela](graficos/Documentacion%20proceso%20de%20correcion%20de%20notas/Screenshot_8.png)
*Figura 10 (`Screenshot_8.png`): Validación jerárquica del Director con acceso directo al archivo probatorio del docente y bloqueo preventivo de etapas posteriores.*

#### Paso 3.3: Escalamiento trazable hacia Administración Académica
Al confirmarse el aval directivo (`23:09:08`), el indicador de la columna **Director** cambia a verificado (`✔`), el estado general pasa a **`EN REVISION POR ADMINISTRACION`** y el sistema dispara automáticamente la alerta por correo electrónico a Administración Académica informando que la solicitud cuenta con las aprobaciones académicas reglamentarias y aguarda su revisión final.

![Notificación de escalamiento a Administración Académica](graficos/Documentacion%20proceso%20de%20correcion%20de%20notas/Screenshot_9.png)
*Figura 11 (`Screenshot_9.png`): Confirmación visual del visto bueno de Dirección y notificación automática a Administración Académica para el cierre del trámite.*

> **Fundamento empírico vinculado:** En la auditoría documental del Instrumento 4 ($N = 15$), el **100%** de los casos carecía de marcas temporales intermedias (*"Fecha Firma Dirección"* y *"Fecha Recepción Administración Académica"* en blanco), imposibilitando el cumplimiento estricto del **Acuerdo N.º 124 del MINEDUCYT** y generando cuellos de botella en coordinaciones que llegan a recibir hasta **73 solicitudes por ciclo**. El estampado automático de fecha y hora al segundo (`23:06:02` y `23:09:08`) cierra definitivamente esta brecha de auditoría gubernamental e interna.

---

### 3.5 Fase 4: Validación Final, Cierre Inmutable y Publicación Automática
**Actores:** Administración Académica y Estudiante

#### Paso 4.1: Revisión final y aprobación por Administración Académica
**Administración Académica** accede al expediente electrónico con la certeza de que las instancias previas han sido validadas y documentadas (`Docente: ✔`, `Director: ✔`). El operador verifica la consistencia integral de la solicitud, establece el estado **`Aprobado`**, documenta el cierre operativo (*"Procesado en el expediente y en el portal."*) y ejecuta el guardado definitivo.

![Validación final en Administración Académica](graficos/Documentacion%20proceso%20de%20correcion%20de%20notas/Screenshot_10.png)
*Figura 12 (`Screenshot_10.png`): Cierre administrativo con visibilidad completa de la cadena de custodia, evidencias y marcas de tiempo previas.*

De manera instantánea (`23:12`), la matriz de seguimiento marca los tres eslabones completados (`✔` / `✔` / `✔`), el expediente adquiere el estatus final **`APROBADO NOTA CORREGIDA`** y se envía la notificación electrónica de conclusión a los involucrados.

![Confirmación de cierre y notificación final](graficos/Documentacion%20proceso%20de%20correcion%20de%20notas/Screenshot_11.png)
*Figura 13 (`Screenshot_11.png`): Solicitud finalizada (`APROBADO NOTA CORREGIDA`) con triple validación jerárquica completada y correo de confirmación definitiva.*

#### Paso 4.2: Publicación automática en el Portal Estudiantil y recálculo de promedios
En el instante mismo en que Administración Académica aprueba la solicitud —sin requerir redigitación manual en tablas secundarias—, el sistema actualiza transaccionalmente la calificación en el expediente académico oficial. Como se constata en el portal del estudiante, la nota de la **Evaluación 2** en *Prácticas Psicológicas II* (`PPS2N-H`) pasa automáticamente de `5.7` a **`7.5`**, recalculándose en tiempo real la **Nota Final acumulada (`NF`) de `4.3` a `4.6`**.

![Nota corregida y recalculada automáticamente en el portal del estudiante](graficos/Documentacion%20proceso%20de%20correcion%20de%20notas/Screenshot_12.png)
*Figura 14 (`Screenshot_12.png`): Reflejo inmediato de la calificación corregida (`Eval. 2: 7.5`) y recálculo automático del promedio (`NF: 4.6`) en el Portal Estudiantil.*

> **Fundamento empírico vinculado:**
> - **Eliminación de errores humanos de transcripción y cálculo:** La inyección directa en base de datos y el recálculo automático de `NF` suprimen en su etapa final el **43.8% de errores por digitación manual** y el **10.9% de errores en cálculo de promedios** diagnosticados en el Instrumento 2 ([`analisis_correccion_notas.ipynb`](analisis_correccion_notas.ipynb), Sección 6).
> - **Compresión radical de tiempos de ciclo:** Mientras que en el esquema anterior **Administración Académica y la cadena de firmas** eran percibidas como el principal cuello de botella institucional y el **44.6%** de los estudiantes sufría esperas mayores a 15 días (o **14.0%** sin solución), la prueba funcional evidencia que la ejecución técnica completa del circuito digital toma apenas **~13 minutos** efectivos (`22:58:45` a `23:12`), permitiendo cumplir holgadamente metas de servicio menores a 5 días hábiles.

![Triangulación de Causas de Error y Cuellos de Botella](graficos/grafico3_causas_error_triangulacion.png)

---

## 4. Puntos Clave de Valor Institucional y Correspondencia Empírica

El despliegue del sistema digitalizado aporta siete pilares estratégicos de gobernanza académica, cada uno respaldado directamente por las métricas obtenidas en la investigación:

1. **Modernización integral de un proceso fragmentado y lento:**  
   Sustituye el esquema híbrido de tres canales inconexos (detectado en el **100%** de los casos del Instrumento 4) por una plataforma transaccional unificada, reduciendo drásticamente los tiempos muertos que desplomaban la satisfacción estudiantil desde **3.92 hasta 2.60/5.00** ($F = 32.43$, $p < 0.0001$).
2. **Trazabilidad de extremo a extremo conforme al Acuerdo N.º 124 del MINEDUCYT:**  
   Cada cambio de estado registra automáticamente usuario responsable, comentario técnico, documentos probatorios y sello exacto de fecha y hora, subsanando la ausencia total de fechas intermedias detectada en los expedientes históricos auditados.
3. **Inmutabilidad del registro (imposibilidad de eliminar solicitudes):**  
   Una vez generada una solicitud (`codscornot`), su flujo no puede ser borrado ni omitido de la base de datos; toda petición concluye obligatoriamente en un dictamen trazable (*Aprobado* o *Denegado*), erradicando el crítico **14.0% ($n = 95$)** de trámites percibidos por el estudiantado como *"nunca solucionados"*.
4. **Ordenamiento operativo y eficiencia administrativa:**  
   Estandariza bandejas con filtros inteligentes y semáforos visuales de revisión (`✔` / `⏳`), reduciendo los **2.78 días hábiles promedio** que los docentes destinaban a conformar expedientes y facilitando la gestión en escuelas de alto volumen.
5. **Seguridad y auditoría estricta sobre alteraciones de notas:**  
   La segregación jerárquica de funciones (*Estudiante $\rightarrow$ Docente $\rightarrow$ Director $\rightarrow$ Administración Académica*), sumada a la obligatoriedad de adjuntar evidencia documental por parte del docente, garantiza que ninguna calificación pueda ser alterada unilateralmente fuera de los canales auditables del sistema.
6. **Monitoreo transparente en tiempo real para el estudiante:**  
   El alumno conoce en cualquier instante el código de su gestión y el eslabón exacto en que se encuentra (*En revisión por docente*, *En revisión por director*, *En revisión por administración* o *Aprobado nota corregida*), respaldado por notificaciones automáticas al correo institucional. Esto neutraliza directamente la penalización por incertidumbre y fricción ($\beta = -0.317$, $p < 0.001$).
7. **Procesamiento ágil y libre de reprocesos en Administración Académica:**  
   Al aprobarse la última instancia, la nota impacta automáticamente en el portal estudiantil y actualiza los promedios ponderados, eliminando cuellos de botella operativos y errores de transcripción manual (**43.8%**).

![Cuellos de Botella Percibidos y Consenso Docente hacia la Automatización](graficos/grafico5_cuellos_botella_docentes.png)

---

## 5. Recomendaciones Estratégicas Fundamentadas

Con sustento en el modelado econométrico de [`analisis_correccion_notas.ipynb`](analisis_correccion_notas.ipynb), los lineamientos de [`INFORME_EJECUTIVO_CORRECCION_NOTAS.md`](INFORME_EJECUTIVO_CORRECCION_NOTAS.md) y la validación funcional del software documentado, se formulan tres recomendaciones estratégicas complementarias para su adopción institucional:

### Recomendación 1: Implementación Oficial del Flujo Digitalizado Jerárquico como Canal Único Institucional
Se recomienda oficializar el uso obligatorio del **Sistema Digitalizado de Corrección de Notas** descrito en la Sección 3 para toda gestión amparada en el **Artículo 16 del Reglamento de Evaluación**, deshabilitando simultáneamente la recepción de solicitudes mediante hojas de cálculo compartidas o correos electrónicos aislados.
- **Justificación empírica:** Cuenta con una viabilidad organizacional inmediata respaldada por el **85.9%** del personal académico y directivo (0% de rechazo). Asimismo, se recomienda acompañar el sistema con un **Acuerdo de Nivel de Servicio (SLA) máximo de 5 días hábiles** y alertas automáticas de escalamiento si una bandeja supera las 48 horas sin actividad, asegurando que el **100%** de los casos se mantenga dentro del umbral óptimo de satisfacción (**3.92/5.00** o superior).

### Recomendación 2: Habilitación de una "Ventana de Rectificación Temprana Docente" Post-Evaluación con Trazabilidad Obligatoria
De manera complementaria al flujo jerárquico completo, se recomienda evaluar e implementar la apertura automática de un **margen de fechas prudente e inmediato posterior al cierre de cada evaluación ordinaria** (por ejemplo, una ventana controlada de 48 a 72 horas tras la publicación de notas) durante el cual el docente titular esté facultado para efectuar rectificaciones rápidas directamente en el sistema, **sin necesidad de activar las cuatro etapas del trámite formal de corrección de notas**.
- **Justificación empírica y referencial:**
  1. Los datos del Instrumento 2 demuestran que el **43.8%** de las correcciones se origina por simples **errores involuntarios de digitación o transcripción docente** y otro **10.9%** por ajustes de cálculo detectados apenas se publican las calificaciones. Obligar a que estas rectificaciones inmediatas recorran cuatro instancias administrativas congestiona innecesariamente a Directores de Escuela y a Administración Académica.
  2. El modelo econométrico prueba que la **Accesibilidad con el Docente** es el factor individual de mayor impacto positivo sobre la satisfacción del alumno ($\beta = +0.554$, $OR = 3.50$). Permitir que el catedrático resuelva de forma inmediata una omisión recién detectada reduce al mínimo el malestar estudiantil y alinea a la UTEC con las buenas prácticas operativas verificadas en otras instituciones de educación superior.
- **Salvaguarda de seguridad y auditoría (Cero brechas de control):**  
  Esta facilidad operativa **no genera ninguna vulnerabilidad ni pérdida de gobernanza** en el sistema, dado que toda modificación ejecutada dentro de dicha ventana temprana quedará registrada automáticamente en una **bitácora de auditoría inmutable** (identificador del docente, fecha y hora exacta, dirección IP, calificación anterior y calificación actualizada), exigiendo además un **campo de comentario justificativo de carácter obligatorio** (e incluso soporte adjunto según criterio normativo) susceptible de fiscalización posterior por parte de Dirección de Escuela y Administración Académica.

### Recomendación 3: Sinergia Operativa Centrada en la Experiencia del Usuario (UX) y la Calidad Académica
La articulación conjunta de la **Recomendación 1** (flujo formal digitalizado y trazable para gestiones dentro de los periodos del Artículo 16) y la **Recomendación 2** (ventana temprana auditada para correcciones inmediatas post-evaluación) establece un modelo de gestión académica de doble nivel altamente eficiente:
- **Impacto proyectado en la comunidad universitaria:** Al resolver las incidencias operativas inmediatas en origen con plena auditoría y canalizar los trámites formales mediante un workflow transparente con notificaciones automáticas, la institución ataca simultáneamente las dos variables que hoy castigan la percepción estudiantil —el **tiempo de espera** ($\beta = -0.186$ en usuarios afectados) y la **fricción burocrática del trámite** ($\beta = -0.317$)—, consolidando una experiencia de usuario ágil, confiable y plenamente alineada con los estándares de calidad y acreditación institucional.
