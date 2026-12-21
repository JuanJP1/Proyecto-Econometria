# Ficha de especificación: Conocimientos financieros y ahorro formal entre personas ocupadas en México

**Econometría I — Facultad de Ciencias, UNAM · Semestre 2027-I**

**Equipo:** Carlos Eduardo Mendoza Naveda, Juan Angel Jarquin Pineda

## 1. Pregunta empírica

Entre las personas adultas ocupadas, ¿difiere entre mujeres y hombres la relación entre conocimientos financieros y la probabilidad de haber ahorrado formalmente, al comparar personas con características socioeconómicas similares?

## 2. Datos

|  |  | 
| ----- | ----- | 
| Fuente | Encuesta Nacional de Inclusión Financiera (ENIF) 2024, Comisión Nacional Bancaria y de Valores (CNBV) e Instituto Nacional de Estadística y Geografía (INEGI) — `https://www.inegi.org.mx/programas/enif/2024/#datos_abiertos` | 
| Ubicación / Formato | Microdatos originales incluidos en `datos/originales/` (procesados con Python 3.14.2 en los cuadernos `01_preparacion_datos.ipynb` y `02_limpieza_datos.ipynb`) | 
| Unidad de observación | Persona ocupada mayor de edad | 
| N esperado | 13,502 observaciones totales (`df`) y 9,769 personas ocupadas (`df_filtro`, N efectivo después del filtro) | 
| Periodo | Levantamiento: 2024-06-24 a 2024-08-16 · Publicación de resultados: 2025-03-13 | 

| Variable | Significado | Unidades | 
| ----- | ----- | ----- | 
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

## 3. Modelo

Regresión logística binaria (Logit) con dos especificaciones:

### Modelo principal (con interacción)

$$
P(Y_i = 1 \mid CF_i, Mujer_i, X_i) = \Lambda\left(\beta_0 + \beta_1 CF_i + \beta_2 Mujer_i + \beta_3(CF_i \times Mujer_i) + \gamma^{\top} X_i\right)
$$

### Modelo secundario (sin interacción)

$$
P(Y_i = 1 \mid CF_i, Mujer_i, X_i) = \Lambda\left(\beta_0 + \beta_1 CF_i + \beta_2 Mujer_i + \gamma^{\top} X_i\right)
$$

* **Estimador:** Máxima verosimilitud para modelo Logit binario, dado que la variable dependiente `Y` solo toma valores `0` o `1`.

* **Errores estándar:** Errores estándar por conglomerado (*clustering*) a nivel de Unidad Primaria de Muestreo (UPM), los errores estándar clásicos asumen independencia (i.i.d.), lo cual no se cumple en una encuesta compleja como la ENIF donde se sortean áreas geográficas (UPM) y las personas dentro de la misma área comparten características no observadas que generan correlación intraclúster en los residuos.

* **Medida de magnitud (efectos marginales):** Efectos marginales promedio (**AME**), no en la media, al ser un modelo no lineal, los coeficientes $\beta$ están en escala *log-odds*, los AME traducen la relación a puntos porcentuales de probabilidad y permiten comparar directamente entre hombres y mujeres.

* **Estrategia de identificación:** Enfoque de asociación condicional fundamentado en un DAG, se controla por características socioeconómicas observadas (`Z`), pero se reconoce explícitamente que no se puede descartar causalidad inversa ($Y \to CF$) ni factores no observados (`U`) como patrimonio familiar, cargas de cuidados, redes de contacto o confianza institucional.

## 4. Qué se debe reportar

1. Cuadro de coeficientes estimados (modelos principal y secundario) con errores estándar por conglomerado (UPM), estadísticos de prueba y valores $p$.

2. **Efectos marginales promedio (AME)** en puntos porcentuales, incluyendo:

   * Diferencia de probabilidad asociada a residir en localidad rural frente a gran metrópolis.

   * Efecto de los distintos niveles de escolaridad (p. ej., licenciatura y posgrado) respecto al nivel base.

   * Diferencia por sexo en el efecto marginal de `puntaje_CF` sobre la probabilidad de ahorro formal.

3. Tamaño muestral efectivo `N` (en preparación, filtro de población ocupada y muestra de casos completos del modelo).

4. **Verificación explícita contra cifras oficiales:** Reproducción de las gráficas 2 y 6 del Reporte de resultados de la ENIF 2024 (población de 18 a 70 años usando el factor de expansión individual `fac_per`), verificando el porcentaje de ahorro formal (29.7692 % reconstruido frente a 29.8 % publicado, diferencia de 0.0308 pp), las cuatro formas de ahorro y la posesión de cuentas formales por sexo.

5. **Verificación numérica e identidad matemática:** Contraste de los coeficientes estimados entre dos implementaciones independientes (`sm.Logit` vs. `sm.GLM`) con una tolerancia estricta de $10^{-8}$, además de comprobar el acotamiento de probabilidades y la condición de primer orden sobre la media.

## 5. Qué NO hay que hacer

* No interpretar los coeficientes ni los AME como efectos causales, el diseño transversal de la ENIF 2024 no permite descartar causalidad inversa ni sesgo por variables omitidas.

* No utilizar errores estándar clásicos (i.i.d.) que ignoren la estructura de muestreo por conglomerados (UPM).

* No interpretar directamente los coeficientes $\beta$ en escala *log-odds* como cambios en probabilidad sin convertirlos a AME.

* No descartar observaciones faltantes en silencio, se deben diagnosticar y documentar las muestras de casos completos tal como ocurre en `02_limpieza_datos.ipynb`.

* No agregar controles, transformaciones ni archivos intermedios fuera de lo especificado en los cuadernos y el README.