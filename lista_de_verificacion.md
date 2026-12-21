# Lista de verificación antes de entregar

Esta lista es parte de la rúbrica del proyecto final de econometría. 

Recorrer esta lista antes de cada entrega. No es burocracia: cada punto corresponde a
un error que efectivamente ocurre y que las actividades de esta carpeta reproducen.

---

## 1. El cuaderno corre

- [ ] **Reiniciar el kernel y ejecutar todo de principio a fin.** Un cuaderno que
      depende del orden en que se ejecutaron las celdas no es reproducible, aunque en
      pantalla se vea bien. En Jupyter: *Kernel → Restart & Run All*.
- [ ] Ninguna celda depende de una variable que se definió y luego se borró de una
      celda que ya no existe.
- [ ] Las rutas de datos son **relativas** (`../Clase_04_DatosPanel/wage_panel.csv`),
      nunca absolutas (`/Users/mi-nombre/Escritorio/...`).
- [ ] Los datos que el cuaderno necesita están en el repositorio, o el cuaderno los
      descarga con código.

## 2. El ambiente está declarado

- [x] `requirements.txt` incluye las bibliotecas utilizadas,
      con sus versiones exactas.
- [x] La versión de Python está anotada en el README
      (Python 3.13.18).
- [x] Semilla aleatoria: no aplica. No se utilizan
      procedimientos estocásticos.

## 3. Los datos son los que se cree

- [x] El N reportado coincide con el N utilizado en el modelo:
      8,936 observaciones.
- [x] Los faltantes están contados y reportados en el cuaderno 02.
- [x] Las variables categóricas están explícitamente codificadas
      y se identifican sus categorías de referencia.
- [x] Ambos modelos se estiman sobre exactamente la misma muestra.

## 4. El estimador es el que se quería

- [ ] Ninguna variable dummy está incluida junto con todas sus categorías y la
      constante. Revisar el **número de condición** de la matriz de regresores: si es
      del orden de 10¹⁶, hay colinealidad perfecta (BUG 01).
- [ ] Los errores estándar están al **nivel de agrupamiento** correcto, que es el
      nivel al que se asignó el tratamiento o al que se repite la observación.
- [ ] Los efectos marginales de un modelo no lineal están **promediados (AME)** si es
      eso lo que se reporta, y el texto dice cuál de los dos es (CASO 2).
- [ ] Los coeficientes de un modelo con dependiente en logaritmos se interpretan con
      `exp(b) − 1` cuando el regresor es discreto (CASO 4).
- [ ] No se comparan `R²` entre modelos con **distinta variable dependiente** (CASO 3).

## 5. Hay al menos una verificación independiente

- [x] Contraste contra un número publicado:
      INEGI, 29.8 % de ahorro formal, frente a 29.7692 %
      reconstruido con los microdatos. Diferencia de 0.0308 pp.

- [x] Dos implementaciones independientes:
      sm.Logit y sm.GLM binomial coinciden, con una
      diferencia máxima de coeficientes de 4.80e-12,
      inferior a la tolerancia de 1e-8.

- [x] Identidad matemática:
      Las probabilidades ajustadas pertenecen a (0,1)
      y la media observada coincide con la media predicha.

## 6. Los signos y las magnitudes tienen sentido

- [ ] **Antes de estimar** se anotó qué signo espera la teoría para cada coeficiente
      de interés. Los signos estimados se comparan contra esa lista.
- [ ] Las magnitudes son plausibles en las unidades de los datos. Una elasticidad de
      47 o una probabilidad de 1.3 son señales de error, no hallazgos.
- [ ] Si un resultado contradice la literatura, el trabajo lo dice explícitamente y
      ofrece una explicación, en lugar de presentarlo sin comentario.

## 7. El uso de IA está documentado

- [x] Se declara explícitamente el uso de ChatGPT y Gemini
      y las tareas en las que se utilizaron.

- [x] Las referencias bibliográficas fueron verificadas
      contra las fuentes originales.

- [ ] Todos los resultados numéricos del documento coinciden
      con las salidas del código definitivo.

- [ ] Los integrantes pueden explicar el código entregado.

---


