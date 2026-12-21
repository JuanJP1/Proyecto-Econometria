# Conocimientos financieros y ahorro formal entre personas ocupadas en México: diferencias entre mujeres y hombres. 

**Econometría I — Facultad de Ciencias, UNAM · Semestre 2027-I**

**Equipo:** Carlos Eduardo Mendoza Naveda, Juan Angel Jarquin Pineda 

---

## Pregunta empírica

> Entre las personas adultas ocupadas, ¿difiere entre mujeres y hombres la relación entre conocimientos financieros y la probabilidad de haber ahorrado formalmente, al comparar personas con características socioeconómicas similares?

## Datos

| | |
|---|---|
| Fuente | [Encuesta Nacional de Inclusión Financiera (ENIF) 2024, Comisión Nacional Bancaria y de Valores (CNBV) y el Instituto Nacional de Estadística y Geografía (INEGI) , https://www.inegi.org.mx/programas/enif/2024/#datos_abiertos] |
| Archivo | `(https://www.inegi.org.mx/programas/enif/2024/#datos_abiertos)` |
| Unidad de observación | [Persona ocupada mayor de edad / INEGI y CNBV / ] |
| N | | N | 13,502 observaciones originales; 9,769 personas adultas ocupadas elegibles; 8,936 observaciones utilizadas en ambos modelos logit. | |
| Periodo |2024-06-24 a 2024-08-16 Levantamiento y 2025-03-13 Publicación de resultados |


| Variable | Significado | Unidades |
|---|---|---|
| `Y` | Ahorro formal desde junio de 2023 hasta la entrevista | 0 = No, 1 = Sí |
| `mujer` | Sexo de la persona entrevistada | 0 = Hombre, 1 = Mujer |
| `puntaje_CF` | Puntaje de conocimientos financieros | Número de respuestas correctas (0–5) |
| `conoce_inflacion` | Conocimiento del concepto de inflación | 0 = Incorrecto, 1 = Correcto |
| `conoce_riesgo` | Conocimiento de la relación riesgo-rendimiento | 0 = Incorrecto, 1 = Correcto |
| `conoce_diversificacion` | Conocimiento del principio de diversificación | 0 = Incorrecto, 1 = Correcto |
| `interes_sin_calculo` | Comprensión del concepto de interés | 0 = Incorrecto, 1 = Correcto |
| `interes_con_calculo` | Capacidad de calcular el interés simple | 0 = Incorrecto, 1 = Correcto |
| `compra_responsable` | Consideración de la capacidad de pago antes de realizar una compra | Ordinal: 0 = Nunca, 1 = Algunas veces, 2 = Siempre |
| `orientacion_futuro` | Actitud hacia la planificación futura | Ordinal: 0 = Baja, 1 = Intermedia, 2 = Alta |
| `edad` | Edad de la persona entrevistada | Años cumplidos |
| `edad2` | Edad elevada al cuadrado | Años² |
| `escolaridad` | Nivel de escolaridad | Categórica (12 niveles) |
| `posicion_ocupacional` | Posición de la persona dentro de su actividad económica | Categórica (6 categorías) |
| `ingreso_mensual` | Ingreso laboral mensual | Pesos mexicanos |
| `ingreso_miles` | Ingreso laboral mensual expresado en miles de pesos | Miles de pesos mexicanos |
| `log_ingreso` | Logaritmo natural de uno más el ingreso laboral mensual | Escala logarítmica |
| `localidad` | Tamaño poblacional de la localidad de residencia | Categórica (4 categorías) |
| `region_geografica` | Región geográfica de residencia | Categórica (6 regiones) |


## Modelo y estimador

Se implementa una regresión logística binaria de acuerdo a las características que presenta la variable respuesta establecida Y, sólo puede tomar los valores de 0 y 1 de acuerdo a la forma en que es respondida (Si, NO), así como la forma en que se construyen en el documento las variables explicativas, para esto, se implementan dos propuestas de modelos:
### Modelo principal (con interacción)

```math
P(Y_i = 1 \mid CF_i, Mujer_i, X_i) = \Lambda\left(\beta_0 + \beta_1 CF_i + \beta_2 Mujer_i + \beta_3(CF_i \times Mujer_i) + \gamma^{\top} X_i\right)
```

### Modelo secundario (sin interacción)

```math
P(Y_i = 1 \mid CF_i, Mujer_i, X_i) = \Lambda\left(\beta_0 + \beta_1 CF_i + \beta_2 Mujer_i + \gamma^{\top} X_i\right)
```


Se implementa el uso de errores estandar por conglomerado (clustering), los errores estándar clásicos asumen que todas las observaciones son independientes e idénticamente distribuidas (i.i.d.), en una encuesta compleja de INEGI como la ENIF, eso es falso: primero se sortean áreas geográficas (UPM) y luego se entrevista a varios hogares/personas dentro de esa misma área, las personas que viven en la misma UPM comparten características no observadas generando correlación intraclúster en los residuos. Finalmente se implementa el uso de efectos marginales promedio (AME) pues al ser un modelo Logit los coeficientes $\beta$ están en una escala difícil de interpretar (log-odds), mientras que los AME como la medida principal de magnitud traducen la no linealidad del Logit a puntos porcentuales de probabilidad permitiendo la comparación entre hombres y mujeres.

## Estrategia de identificación

El proyecto tiene un enfoque de asociación condicional mediante modelos
de respuesta binaria. Se busca comparar la relación entre los conocimientos
financieros y la probabilidad de ahorro formal entre hombres y mujeres,
controlando por características socioeconómicas observadas.

La selección de variables explicativas se fundamenta en mecanismos
económicos y sociales representados mediante un grafo acíclico
dirigido (DAG). Se evaluará la robustez de los resultados mediante
distintas especificaciones y la comparación de efectos marginales.

Dada la información de la ENIF no es posible 
descartar satisfactoriamente la causalidad inversa, la presencia
de factores no observados ni establecer precedencia temporal entre
los conocimientos financieros y el ahorro.

Para construir el DAG, renombraremos las variables y analizaremos los posibles efectos 
causales. 

| Símbolo | Variable | Función |
|---|---|---|
| CF | Conocimientos financieros | Explicativa principal |
| Y | Ahorro formal | Dependiente |
| M | Sexo | Variable Interés |
| Z | Características socioeconómicas | Posibles confusores |
| U | Factores no observados | Posibles fuentes de endogeneidad |

Nuestra hipótesis inicial es:  CF -> Y 

Y la interacción entre variables es la siguiente:

| Ruta propuesta | Interpretación |
|---|---|
| CF <-Z-> Y | Las características socioeconómicas pueden explicar tanto el conocimiento como el ahorro. Por ejemplo, en el caso del ingreso, un nivel mayor de ingreso puede afectar CF al tener una mayor exposición a productos y decisiones financieras y a Y al tener una mayor capacidad económica para ahorrar. Si hablamos de escolaridad, aumenta la obtención de conocimientos, por ejemplo matemáticos que son indispensables en preguntas puntuales como cálculo de intereses que afectan en la variable CF y al mismo tiempo la escolaridad está asociada con oportunidades económicas. |
| CF <- M -> Y | Pueden existir diferencias en oportunidades financieras entre hombres y mujeres como diferencias en ingresos y autonomía económica. |
| CF <- U -> Y| Existen posibles factores de confusión no observados. Por mencionar algunas que no se consideran en el modelo: Patrimonio familiar, cargas familiares y de cuidados que afecta tanto al tiempo disponible para adquirir conocimientos y la disponibilidad de ingresos para ahorrar. El networking que impacta tanto en el acceso a información y recomendaciones financieras	como en la familiaridad con mecanismos de ahorro. La confianza en las instituciones financieras	que afecta en l motivación para conocer sus productos	 y la disposición a utilizar instrumentos formales de ahorro. Entre muchas otras que no se consideran en el modelo. |
| CF -> Y | Hipótesis económica que motiva el proyecto |
| Y -> CF | La experiencia de ahorro podría contribuir a adquirir conocimientos financieros. Una posible fuente de endogeneidad es la causalidad inversa derivada del aprendizaje mediante la experiencia financiera. Las personas que utilizan instrumentos de ahorro formal pueden adquirir conocimientos sobre intereses, rendimientos y diversificación como consecuencia de su participación en el sistema financiero. Dado que la ENIF 2024 mide los conocimientos financieros al momento de la entrevista y el ahorro durante un periodo anterior, no es posible establecer convincentemente la dirección causal de la relación. |

### Grafo acíclico dirigido (DAG)

```mermaid
flowchart TD
    M["Sexo"] --> CF0
    M --> Y

    Z["Edad, escolaridad, localidad y región"] --> CF0
    Z --> Y

    L["Condiciones económicas previas"] --> CF0
    L --> Y
    L --> L1["Ingreso y ocupación observados"]

    U["Factores no observados"] --> CF0
    U --> Y

    CF0["Conocimientos financieros previos"] --> Y["Ahorro formal"]
    CF0 --> CF1["Conocimientos financieros observados"]
    Y -.-> CF1

    classDef observado fill:#dbeafe,color:#172554,stroke:#2563eb
    classDef noObservado fill:#fef3c7,color:#78350f,stroke:#d97706
    class M,Z,Y,CF1,L1 observado
    class U,CF0,L noObservado
```



## Resultados principales
### Afirmaciones Empíricas Clave (Magnitud, Unidades y Consistencia)

A partir de los efectos marginales estimados en los modelos de regresión logística, se desprenden las siguientes conclusiones empíricas directas:

1. **Brecha de Infraestructura y Acceso Rural:**
   - **Afirmación:** Vivir en una comunidad rural reduce la probabilidad de ahorrar formalmente en **7.81 puntos porcentuales** en comparación con vivir en una gran metrópolis. Margen de error y significancia: Este efecto es altamente significativo desde el punto de vista estadístico ($p$-valor = 0.000), con errores estándar del modelo consistentemente inferiores a 1, lo que denota una alta precisión en la estimación de esta desventaja geográfica.

2. **Impacto de la Educación Formal en la Inclusión Financiera:**
   - **Afirmación:** La educación formal es el predictor con mayor impacto positivo en la probabilidad de ahorro. Alcanzar el nivel de **Licenciatura** incrementa la probabilidad de ahorrar formalmente en **32.35 puntos porcentuales** (y hasta **33.16 puntos porcentuales** para posgrado) en comparación con el nivel educativo base. **Margen de error y significancia:** Ambas estimaciones poseen un nivel de confianza extremo ($p$-valor = 0.000) y baja incertidumbre asociada gracias a los bajos errores estándar observados en el modelo.

3. **Ausencia de Brecha de Género en el Efecto de la Educación Financiera:**
   - **Afirmación:** El impacto de un punto adicional de conocimientos financieros sobre el ahorro formal es prácticamente idéntico entre géneros, siendo apenas **0.15 puntos porcentuales** mayor en mujeres que en hombres. **Margen de error y significancia:** Este resultado carece de significancia estadística ($p$-valor = 0.881), lo que permite concluir con un alto grado de certeza que no existe evidencia empírica de una brecha de género diferenciada en cómo el conocimiento financiero se traslada al ahorro formal.

## Verificación

Se reprodujeron los resultados publicados por el INEGI en las gráficas 2 y 6 del Reporte de resultados de la ENIF 2024. Para garantizar la comparabilidad, se utilizó la población de 18 a 70 años y el factor de expansión individual (`fac_per`).

El porcentaje reconstruido de personas con algún tipo de ahorro formal fue de 29.7692 %, frente al 29.8 % derivado de las cifras publicadas por el INEGI. La diferencia fue de 0.0308 puntos porcentuales.

Adicionalmente, se reprodujeron las proporciones de las cuatro formas de ahorro y la posesión de cuentas formales por sexo. Los ocho indicadores coincidieron dentro de la precisión de redondeo de las cifras oficiales.

Se usaron dos verificaciones (dos implementaciones independientes, identidad matemática comprobada), se contrastó sm.Logit vs sm.GLM, este contraste asegura que la estimación de los coeficientes sea numéricamente estable y no dependa del optimizador, con una tolerancia estricta de $10^{-8}$ y logrando la convergencia de coincidencia. Para el caso de la identidad matemática se verificó el acotamiento de probabilidades, la condicion de primer orden sobre la media así como su diferencia, cumpliendo con las identidades y llegando a una diferencia de 0.

## Cómo reproducir

El proyecto fue ejecutado con Python 3.13.18.
Las versiones exactas de las dependencias utilizadas
se especifican en `requirements.txt`.

```bash
git clone https://github.com/JuanJP1/Proyecto-Econometria.git
cd Proyecto-Econometria
pip install -r requirements.txt
```

Después, ejecutar los cuadernos en el siguiente orden, desde la raíz
del repositorio:

1. `codigo/01_preparacion_datos.ipynb` — Importa los microdatos
   originales de la ENIF 2024, selecciona las 39 variables de interés
   y construye sus tablas de descripción y catálogos. Produce el
   DataFrame `df` con 13,502 observaciones.

2. `codigo/02_limpieza_datos.ipynb` — Selecciona la población adulta
   ocupada, construye las variables econométricas y realiza el
   diagnóstico de datos faltantes. Produce el DataFrame `df_filtro`
   con 9,769 observaciones e identifica las muestras de casos completos.

Los cuadernos también pueden ejecutarse desde la terminal:

```bash
ipython -c "%run ./codigo/01_preparacion_datos.ipynb"
ipython -c "%run ./codigo/02_limpieza_datos.ipynb"
```

Los datos originales se encuentran incluidos en `datos/originales/`.
No es necesario descargarlos ni descomprimirlos manualmente.
Los cuadernos de preparación y limpieza no generan archivos intermedios.

**Semilla aleatoria:** No aplica, dado que los procedimientos
de preparación, limpieza, estimación y verificación son
deterministas.

## Declaración del uso de inteligencia artificial

Se utilizaron ChatGPT y Gemini como herramientas de apoyo para
la escritura y depuración de código, limpieza de datos, construcción
de variables, implementación de los modelos econométricos y
verificación de resultados. 

Los resultados numéricos se obtuvieron mediante la ejecución del
código sobre los microdatos originales de la ENIF 2024.

La selección de variables, las decisiones metodológicas y la
interpretación de los resultados son responsabilidad de los
integrantes del equipo.


> Confirmación de que toda referencia bibliográfica fue verificada contra la fuente
> real, y que ningún resultado numérico proviene de un modelo generativo.]

Lista de verificación de `05_Reproducibilidad/lista_de_verificacion.md`: **recorrida y
adjunta**.

## Contribuciones

| Integrante | Qué hizo |
|---|---|
| Carlos Eduardo Mendoza Naveda | Limpieza de datos y construcción de variables, justificación de variables, revisión de modelo |
| Juan Angel Jarquin Pineda | Implemenentacion de modelos, Análisis de resultados, Verificación | |

## Referencias

> - INEGI. (2025). [Encuesta Nacional de Inclusión Financiera 2024](https://www.inegi.org.mx/programas/enif/2024/).

> - INEGI. (2025). [ENIF 2024. Documento conceptual](https://www.inegi.org.mx/contenidos/programas/enif/2024/doc/889463923121.pdf).

> - INEGI. (2025). [ENIF 2024. Cuestionario](https://www.inegi.org.mx/contenidos/programas/enif/2024/doc/enif_2024_cuestionario.pdf).

> - INEGI. (2025). [ENIF 2024. Reporte de resultados](https://www.inegi.org.mx/contenidos/saladeprensa/boletines/2025/enif/ENIF2024_RR.pdf).

