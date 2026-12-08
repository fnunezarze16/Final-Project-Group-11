# Presentation script — Group 11 (10 minutes)

**Rules from the rubric:** both members present and both answer questions. State the target audience and keep every slide relevant to it. Show the relevant EDA and the modeling. The grade also covers answering questions about the analysis **and the code**.

**Format:** present from the deck (`Presentation_Group11.pdf`, 13 slides plus one appendix slide). Keep the notebook open in another window in case someone asks to see code. Slide 14 (appendix) is only for questions about the 65% line.

**Notas de estudio (cuadros azules "Para estudiar"):** están en español y explican cada punto para que lo entiendan bien. **No son parte de lo que se dice**; son respaldo para preguntas. El texto entre comillas es lo que decimos y no cambió.

**Timing:** the quoted text is about 1,080 words, or roughly 7.5 minutes at 140 words per minute. Each block's target time adds pauses to point at the slide, so the full talk is **10 minutes**. Santiago has 4:40 and Fernando 5:20. Rehearse with a timer; if you run over, cut the second sentence of a slide, not a whole slide.

## SANTIAGO — Problem, data and first findings (0:00 – 4:40)

**How to read this:** *Show* = what to point at on the slide. Then say the quoted lines. One idea per line.

### 1. Title (0:00 – 0:15)

**Show:** the title.

> "Good morning. We are Santiago and Fernando, and we play the credit-risk team of a Chilean car lender. Our question: how much will the car be worth when the loan ends?"

<div class="study" markdown="1">

**Para estudiar:**

- **Audiencia objetivo:** nos ponemos en el rol del equipo de riesgo de crédito de una financiera automotriz chilena. Todo el análisis tiene que ser relevante para ellos (la rúbrica lo exige).
- **Colateral (garantía):** el auto respalda el préstamo. Si el cliente deja de pagar, la financiera lo recupera (*repossession*) y lo vende.
- **La pregunta** es el *valor residual*: cuánto vale el auto cuando termina un crédito típico de 4 años (48 cuotas).

</div>

### 2. Audience and question (0:15 – 1:05)

**Show:** the title and the subtitle.

> "For every car loan, the car is the collateral. If the borrower stops paying, the lender repossesses and sells it, so the credit team needs the car's value at the end of a four-year loan. That number sets the loan-to-value limit, the down payment and the loss provisions."

<div class="study" markdown="1">

**Para estudiar:**

- **Loan-to-value (LTV)** = monto del préstamo ÷ valor del auto. Ejemplo: auto de 10 millones con crédito de 8 millones = LTV de 80% (pie de 20%).
- **Down payment** = el pie. **Provisiones** = plata que la financiera reserva para pérdidas esperadas.
- **Por qué importa:** si sabemos cuánto valdrá el auto en el futuro, sabemos cuánta cobertura tiene el préstamo y podemos fijar el LTV máximo, el pie y el plazo.

</div>

**Show:** the midterm rule of thumb.

> "Our midterm found that the median car keeps 73% of its value after four years. Is one number enough?"

<div class="study" markdown="1">

**Para estudiar:**

- En el midterm medimos cuánto del valor del año 1 queda en el año 5 (4 años después). La **mediana** fue **73%**, en pesos nominales (sin ajustar por inflación).
- **"¿Es suficiente un número?"** Usar 73% para todos los créditos puede fallar de dos maneras: según **qué auto** es y según **cuándo** se firma el crédito. Esas son las preguntas 1 y 2 del proyecto.

</div>

**Show:** the three questions.

> "We ask: which cars are risky collateral, how much depends on when the loan is written, and can we predict it and trust the prediction?"

<div class="study" markdown="1">

**Para estudiar:**

- Pregunta 1 (*¿qué autos son colateral riesgoso?*) se responde en la **slide 6**.
- Pregunta 2 (*¿cuánto depende de cuándo se firma el crédito?*) en las **slides 5 y 7**.
- Pregunta 3 (*¿podemos predecir, y confiar en la predicción?*) en las **slides 9, 10 y 11**.

</div>

### 3. Data (1:05 – 1:50)

**Show:** the table, first row.

> "Five sources. The anchor is the tax authority's yearly appraisal of every car sold in Chile, 2000 to 2026: 27 Excel files and 1.25 million rows, downloaded by our code. We add the exchange rate, inflation and oil from the Central Bank API."

<div class="study" markdown="1">

**Para estudiar:**

- **Tasación fiscal:** avalúo oficial anual de cada vehículo liviano, que fija el SII (la autoridad tributaria de Chile). Es la base del permiso de circulación y se fija cada enero a partir de precios de mercado. Sirve como un sustituto **gratis y completo** del valor de reventa.
- **Limitación:** es un valor *administrativo*, no un precio de transacción (por ejemplo, en 2021 el SII bajó todos los autos un 6.2% parejo).
- **27 archivos Excel (2000–2026), 1.25 millones de filas** (un auto por año). El formato cambió varias veces; el código encuentra los links con una expresión regular (*regex*), descarga y descomprime (*zipfile*).
- **API del Banco Central:** tipo de cambio (CLP por dólar), inflación y precio del petróleo WTI.

</div>

**Show:** the rows tagged *new*.

> "New since the midterm: consumer-loan rates, new-car sales, and a table that groups brands by country of origin."

<div class="study" markdown="1">

**Para estudiar:**

- **Tasa de crédito de consumo a más de 3 años** (Banco Central): el costo del crédito para quien compra un auto.
- **Ventas de autos nuevos** (ANAC, la asociación de la industria automotriz, vía API del Banco Central).
- **Tabla de origen de marca:** la armamos nosotros; agrupa 263 marcas en 7 grupos (japonesa, coreana, china, americana, europea masiva, europea premium y otra).
- Son los **datasets adicionales** que pide la rúbrica (más de uno).

</div>

**Show:** the right column.

> "All of it sits in a SQLite database. A SQL join of the main table with itself, the car at age one and at age five, gives 40,361 loans written between 2000 and 2022."

<div class="study" markdown="1">

**Para estudiar:**

- **SQLite** es una base de datos liviana que se usa desde Python. Armamos un **esquema estrella**: una tabla de hechos (`appraisals`, auto × año) y tres tablas de apoyo (`vehicles`, `brand_origin`, `macro_yearly`).
- **Self-join** = unir una tabla consigo misma: cada auto a **edad 1** (empieza el crédito) con el mismo auto a **edad 5** (termina).
- **Edad 1** = primer avalúo completo (año del avalúo − año modelo). **4 años = 48 meses.**
- **40,361 préstamos, 2000–2022.** 2022 es el último año de origen porque necesitamos el avalúo a edad 5, que ocurre en 2026. Excluimos motos, cuatrimotos y motorhomes, y 26 autos con re-tasaciones raras (retención fuera de 30–120%).

</div>

### 4. Data quality (1:50 – 2:45)

**Show:** the chart on the left.

> "We checked the data before modeling. Some appraisals repeat for thousands of cars in a year, which a market price wouldn't do. They belong to cars over 20 years old, where the tax authority applies a minimum value, so we keep cars aged one to twenty. This rule comes from how values are set, not from cutting percentiles."

<div class="study" markdown="1">

**Para estudiar:**

- **Valores administrativos:** algunos avalúos son idénticos para miles de autos el mismo año; un precio de mercado no haría eso. Ocurre en autos de **más de 20 años**: el SII les asigna un valor mínimo y los mueve todos en el mismo porcentaje. (SQL Query 2: 24% de los avalúos de autos de más de 30 años.)
- **Por eso usamos autos de 1 a 20 años.** La rúbrica advierte contra recortar percentiles sin una buena razón; acá la regla sale de **cómo se fijan los valores**, no de cortar por percentiles.
- **Gráfico de la derecha** (valor por tipo de carrocería, escala logarítmica): sirve de chequeo de sentido común. Motos más baratas, SUV y pickups más caros, y los puntos altos son autos exóticos reales.

</div>

**Show:** the checklist.

> "We found no missing values or duplicates, unified labels that changed over the years, and isolated one outlier: a Koenigsegg worth 2.6 billion pesos. Also, SQL and pandas gave the same year-over-year change, and the SQL joins neither added nor lost a row."

<div class="study" markdown="1">

**Para estudiar:**

- **Faltantes:** las columnas que necesitamos están completas los 27 años. `version` solo existe desde 2019 y `permit` desde 2005.
- **Duplicados:** 0 filas repetidas de auto-año.
- **Cambio de códigos en 2019:** el SII pasó de códigos tipo `A005010` a `SD0010001`. Armamos un *crosswalk* de 21,474 pares uno-a-uno para que cada auto tenga un solo código.
- **Etiquetas:** `BENC` → Bencina, `DIES` → Diésel, con diccionarios y `.map`. Si no, un `groupby` separaría un mismo grupo en varios.
- **Outlier:** Koenigsegg Jesko Absolut 2024, CLP 2,648 millones (≈ USD 2.8 M). Es un auto real, pero vale 5 veces el siguiente y no tiene que ver con créditos; lo sacamos con una regla explícita (avalúo > CLP 1,000 millones).
- **Dos verificaciones (*trust but verify*):** el cambio año a año calculado con SQL (`LAG`) y con pandas (`merge`) da **0 diferencias**; y la tabla de préstamos tiene 40,361 filas antes y después de unir las otras tablas, es decir, **no hay *fan-out*** (un join mal hecho puede multiplicar filas sin avisar).

</div>

### 5. Finding 1 — timing (2:45 – 3:40)

**Show:** the box plot. Point at the orange dotted line.

> "Finding one. Each box is the loans written in one year, and how much value those cars kept four years later. The dotted line is our weak-collateral line, 65%."

<div class="study" markdown="1">

**Para estudiar:**

- **Cómo leer un boxplot:** la caja es el 50% central de los préstamos (percentil 25 a 75), la línea dentro de la caja es la **mediana**, y los bigotes muestran el resto (sin los outliers).
- **Eje X:** el año en que se firma el crédito (con el auto de 1 año). **Eje Y:** qué % del valor inicial conserva a los 4 años (avalúo a edad 5 ÷ avalúo a edad 1).
- **Línea naranja punteada:** 65%, el supuesto de colateral débil. **Línea gris:** la mediana de todos los préstamos (73%).

</div>

**Show:** the 57% number, then the 93% number.

> "Loans written in 2003 to 2005 kept about 57%, and most ended below the weak line. Loans written in 2020 kept 93%, because they ended in the 2022–24 used-car boom."

<div class="study" markdown="1">

**Para estudiar:**

- Los créditos de 2003–05 terminaron en 2007–09; su mediana fue ~57% y entre 78% y 94% de ellos terminó bajo el 65%.
- Los de 2020 terminaron en 2024, en pleno **boom de autos usados** 2021–24 (escasez de chips, peso débil, inflación alta). Mediana de 93%.
- Ojo: el contexto histórico es una explicación razonable, pero no probamos las causas.

</div>

**Show:** the ±10 points number.

> "Within any single year, 80% of cars stay within about ten points of the median. So when the loan is written matters more than which car."

<div class="study" markdown="1">

**Para estudiar:**

- **±10 pp:** el 80% de los autos de un mismo año (entre el percentil 10 y el 90) queda a unos 10 **puntos porcentuales (pp)** de la mediana.
- **La comparación que importa:** entre años la mediana va de 57% a 93% (36 pp de diferencia); dentro de un año, el rango es de ±10 pp. Por eso **el cuándo pesa más que el qué auto**.
- Este es el hallazgo central del proyecto y motiva todo lo que sigue.

</div>

### 6. Finding 2 — the car still matters (3:40 – 4:40)

**Show:** the three charts.

> "Still, the car matters. Here each car is compared with the typical car financed the same year, so timing is removed. Blue keeps more value, orange keeps less."

<div class="study" markdown="1">

**Para estudiar:**

- **`retained_vs_cohort`** = retención del auto − mediana de los autos financiados el mismo año. Elimina el efecto del año y deja solo el efecto del auto.
- **Azul** = conserva más que el auto típico de ese año. **Naranja** = conserva menos. La unidad son pp.

</div>

**Show:** the price card.

> "Price is the strongest signal: the cheapest fifth keeps three points more, and the priciest fifth almost four points less."

<div class="study" markdown="1">

**Para estudiar:**

- **`price_vs_cohort`** = log(precio al año 1 ÷ precio mediano de los autos financiados ese año). Permite comparar precios entre años sin que la inflación distorsione.
- Se divide en quintiles (5 grupos de 20%): el 20% más barato conserva **+3.0 pp** más que el típico y el 20% más caro **−3.8 pp** menos; una brecha de casi 7 pp.
- **Por qué:** los autos caros tienen menos compradores de segunda mano (explicación razonable, no testeada).

</div>

**Show:** the origin and body-type charts.

> "Korean and Japanese brands do better, and hatchbacks beat coupés and convertibles."

<div class="study" markdown="1">

**Para estudiar:**

- **Origen:** coreanas +2.6 pp, japonesas +1.3 pp. Las europeas premium están en −2.6 pp, pero en buena parte porque son caras: el modelo separa ambos efectos (a igual precio, una premium pierde menos). Las chinas quedan cerca del promedio.
- **Carrocería:** hatchback +2.4 pp; coupés y convertibles pierden entre 1.6 y 2.7 pp; SUV, sedán, van y pickup quedan dentro de ±0.3 pp.

</div>

**Show:** the best and worst brand cards.

> "In our SQL ranking, the best brands are Suzuki, Kia and Daihatsu, and the worst are Jaguar, Chrysler, Volvo and BMW. Fernando will now show what drives the timing."

<div class="study" markdown="1">

**Para estudiar:**

- Viene de la **SQL Query 11**: marcas con al menos 150 préstamos, ordenadas por su brecha promedio contra su cohorte, usando la *window function* `RANK()`.
- **Mejores:** Suzuki +5.5, Kia +4.6, Daihatsu +3.8. **Peores:** Jaguar −6.2, Chrysler −4.9, Volvo −4.3, BMW −3.8 (en pp).
- **Por qué haircuts por marca son más precisos que por origen:** dentro de un mismo origen hay mucha variación (entre las japonesas, Suzuki +5.5 vs. Lexus −3.2).
- **Haircut** = descuento que se aplica al valor esperado del auto al fijar el LTV.
- Pequeña diferencia: el SQL usa promedios (SQLite no tiene mediana) y los gráficos de Python usan medianas; difieren por décimas.

</div>

## FERNANDO — Drivers, models and recommendations (4:40 – 10:00)

### 7. Finding 3 — what drives the timing (4:40 – 5:25)

**Show:** the four panels, then the reading guide under them (one card per panel, same order).

> "Each dot is the loans written in one year, against conditions the lender can see on day one. The cards under the chart give the correlation for each panel: zero means no link, and the further from zero, the stronger."

<div class="study" markdown="1">

**Para estudiar:**

- **Cada punto = una cohorte** = todos los préstamos firmados el mismo año. Su altura es el % mediano que conservaron a los 4 años.
- **Eje X:** una condición que el prestamista ve el día que firma. Los datos macro se toman del **año anterior** al avalúo (el SII fija el avalúo en enero con precios del año previo).
- **r (correlación):** de −1 a +1. 0 = sin relación; ±0.5 = moderada; ±0.3 = débil. Signo negativo = la línea baja.
- **n** distinto en cada panel (19, 21, 23, 12 cohortes) porque cada serie parte en un año distinto.

</div>

**Show:** the loan-rate panel (second from the left).

> "The clearest link is the consumer-loan rate: when rates were high, loans kept less value, with a correlation of minus 0.50 across 21 years."

<div class="study" markdown="1">

**Para estudiar:**

- **Dato:** los créditos firmados con tasas bajas (17–20%) se concentran arriba (86–95% conservado, salvo 2002 y 2022); con tasas de 25% o más, casi todos quedaron entre 55% y 76%, y los más bajos (2003–05) tenían tasas de 23–27%. r = −0.50 con 21 cohortes.
- **Lógica posible (no testeada):** las tasas tienden a mantenerse altas o bajas por años; si el crédito era caro al firmar, probablemente sigue caro 4 años después, cuando se revende. Menos compradores pueden financiar un usado, y los precios son más débiles. Los años de tasa baja antes del COVID fueron seguidos por el boom 2021–24.
- **Cuidado:** las tasas bajaron con el tiempo, así que parte del vínculo es el contraste entre los 2000 y fines de los 2010. Entre 2002 y 2012 la correlación es +0.12 (sin relación, 11 años); entre 2013 y 2022 es −0.58 (10 años).
- **Cómo decirlo:** es una *señal de advertencia* del mercado en que se venderá el auto, no necesariamente la causa. (Respuesta completa en las preguntas frecuentes, más abajo.)

</div>

**Show:** the new-car-sales panel (far right).

> "Growth in new-car sales also goes with weaker collateral, minus 0.57, but we only have 12 years of it."

<div class="study" markdown="1">

**Para estudiar:**

- **Dato:** r = −0.57, la correlación más alta de las cuatro, pero con solo **12 cohortes** (la serie de ventas parte en 2009), así que es frágil.
- **Hipótesis (no testeada):** si se venden muchos autos nuevos, hay más competencia para los usados, y su valor cae.
- **Por eso no entra al modelo:** usarla nos obligaría a descartar todos los años anteriores a 2009.

</div>

**Show:** the dollar panel (far left), then the inflation panel (third from the left).

> "A weak peso goes slightly the other way, and inflation at the start shows no link. With about twenty years of data, these are associations, not causes."

<div class="study" markdown="1">

**Para estudiar:**

- **Dólar vs. su promedio de 5 años:** un valor sobre 1 significa **peso débil** (el dólar está caro). Como los autos son importados, se encarecen en pesos. r = +0.30 es débil: peso débil, retención un poco mejor.
- **Inflación al inicio:** r = +0.06, no hay relación. Lo que sí podría importar es la inflación *durante* el crédito, pero el prestamista no la conoce el día que firma.
- **Con unos 20 años de datos** son asociaciones, no causas. Es la razón por la que probamos los modelos con años futuros (slide 11).

</div>

### 8. From findings to models (5:25 – 6:05)

**Show:** the three boxes, left to right.

> "We only use what the lender knows on the day the loan is written. About the car: its price compared with that year's market, body type, brand origin, and fuel and transmission. About the economy: the loan rate, the dollar against its five-year average, and inflation."

<div class="study" markdown="1">

**Para estudiar:**

- **Idea clave:** el modelo solo usa información que existe **el día que se firma el crédito**. Si usáramos algo del futuro (por ejemplo la inflación durante el crédito), el modelo parecería bueno pero no se podría usar en la vida real.
- **Del auto:** `price_vs_cohort` (ratio), y variables 0/1 (*dummies*) de transmisión automática, diésel y electrificado. **Carrocería y origen de marca** se codifican con *one-hot encoding* (una columna 0/1 por categoría; se omite una categoría base: sedán y japonesa).
- **De la economía:** tasa de crédito, dólar ÷ su promedio de 5 años (otro *ratio*) e inflación.
- **También hay dos interacciones** en el modelo (no aparecen en la slide): premium × precio y diésel × pickup.
- **Tamaño del motor** se dejó fuera: tiene correlación de 0.72 con el precio, y juntas hacen difícil leer los coeficientes.
- **`StandardScaler`:** deja todas las variables en la misma escala (promedio 0, desviación 1). Se ajusta solo con el set de entrenamiento para no filtrar información del test.

</div>

**Show:** the right box and the small line.

> "Model 1 predicts the percentage of value kept after four years. Model 2 predicts whether the loan ends with weak collateral. Both are tested on car models they have never seen."

<div class="study" markdown="1">

**Para estudiar:**

- **Model 1 (regresión lineal):** predice `retained_pct` = valor a edad 5 ÷ valor a edad 1 × 100.
- **Model 2 (regresión logística):** predice `weak_collateral` = 1 si el auto conserva **menos de 65%**.
- **Split 70/30 por código de auto (`sii_code`), no por fila:** un mismo modelo aparece una vez por año modelo (Yaris 2015, 2016, 2017…). Con un split aleatorio por fila, autos casi idénticos caerían en train y en test e inflarían el puntaje.
- **Muestra:** préstamos desde 2004, el primer año con las tres variables macro: 36,013 préstamos (25,298 train y 10,715 test).

</div>

### 9. Model 1 — linear regression (6:05 – 7:10)

**Show:** the three number tiles, left to right.

> "Model 1 is a linear regression. Guessing the average for every car misses by 11.6 points of value kept. With car features only, the model explains 10% of the differences between loans. Adding the economy at the time of the loan raises that to 42% and cuts the typical miss to 8.9 points."

<div class="study" markdown="1">

**Para estudiar:**

- **Regresión lineal:** busca la mejor relación en línea recta entre las variables de entrada y el número que queremos predecir.
- **Baseline** (dar el promedio a todos): error típico de 11.6 pp. Sirve de vara: un modelo útil tiene que superarlo.
- **R² ("explica 10% / 42%"):** qué parte de las diferencias entre préstamos logra dar cuenta el modelo. 0% = no mejor que el promedio; 100% = perfecto. Modelo 1a (solo auto) = 0.095; modelo 1b (auto + economía) = 0.417.
- **RMSE ("error típico"):** cuánto se equivoca en promedio, en pp de valor conservado. 11.1 pp (solo auto) → 8.9 pp (auto + economía).
- Todo se mide en el set de test: **modelos de auto que el modelo nunca vio**.

</div>

**Show:** the bullets.

> "Value kept falls with a high consumer-loan rate, which is the biggest effect, with an expensive car compared with its year, and with Chinese or European mass-market brands compared with Japanese ones."

<div class="study" markdown="1">

**Para estudiar:**

- Los coeficientes están en **unidades estándar**: cada uno es el efecto de subir una desviación estándar esa variable. Tasa de crédito alta: **−6.7 pp**; precio alto vs. su año: **−4.6 pp**; marcas chinas: −1.3 pp y europeas masivas: −0.7 pp (frente a las japonesas).
- Peso débil, transmisión automática y diésel suman entre +0.5 y +0.7 pp.
- **Interacción premium × precio = +1.4 pp:** entre autos caros, los premium europeos pierden *menos* que autos igual de caros de otras marcas. Por eso las premium se ven mal en la slide 6 (son caras), pero a igual precio lo hacen mejor.
- En el notebook, el gráfico de predicho vs. real muestra que el modelo comprime los extremos: predice bien el medio pero no los créditos de boom que conservaron más de 90%.

</div>

**Show:** the blue box.

> "The economy at the start of the loan explains much more than the car does."

<div class="study" markdown="1">

**Para estudiar:**

- Pasar de R² = 0.10 a 0.42 al agregar las tres variables macro es la respuesta numérica a la pregunta 2.
- **No se evalúa que el R² sea alto**, sino que las variables y el planteamiento tengan sentido (la rúbrica lo dice).
- **Ojo:** esto no prueba causalidad, y en la slide 11 se ve que el modelo falla fuera de tiempo.

</div>

### 10. Model 2 — logistic regression (7:10 – 8:10)

**Show:** the subtitle.

> "Model 2 is a logistic regression. Weak collateral means keeping less than 65% of the value. That line is our own assumption, and the appendix shows that other lines give the same conclusions."

<div class="study" markdown="1">

**Para estudiar:**

- **Regresión logística:** igual que la lineal, pero el resultado es una **probabilidad** de "sí / no" (¿terminará débil este crédito?). Marcamos el préstamo cuando esa probabilidad supera una línea de corte (*cut-off*).
- **El 65% es un supuesto nuestro**, no un estándar de mercado. Lo usamos como *línea de alerta temprana*: un auto bajo ese nivel tiene poco colchón si el cliente deja de pagar.
- **Apéndice (slide 14):** repetimos el modelo con líneas de 55% a 75% y las conclusiones se mantienen.

</div>

**Show:** the three number tiles.

> "20% of the test loans are weak. The model flags 24% of loans and catches 65% of the weak ones."

<div class="study" markdown="1">

**Para estudiar:**

- **20%** (19.9%): proporción de préstamos de test que realmente terminaron débiles.
- **24%** (23.7%): proporción que el modelo marca con un corte de 0.3.
- **65%** (64.7%) = *recall*: de los préstamos realmente débiles, cuántos atrapó. Además, **54%** de los marcados eran realmente débiles (*precision*).

</div>

**Show:** the bullets.

> "Accuracy is a poor score, because flagging nobody is already 80% accurate. A missed weak loan costs a loss at repossession, while a false alarm only costs a bigger down payment. So we prefer to flag more."

<div class="study" markdown="1">

**Para estudiar:**

- **Accuracy** = % de aciertos. Como solo 20% de los préstamos es débil, **marcar a nadie ya acierta 80.1%**: por eso la accuracy engaña.
- Con un corte de 0.5 el modelo tiene accuracy 83.4%, pero marca solo 11% de los préstamos y atrapa **37%** de los débiles. Con 0.3 la accuracy baja a 82.1%, pero atrapa **65%**.
- **Matriz de confusión** (en el notebook): 4 casillas: débil bien marcado, débil sin marcar (el error caro), sano marcado (falsa alarma) y sano sin marcar.
- **Lógica de negocio:** un débil no detectado cuesta una pérdida al recuperar el auto; una falsa alarma solo cuesta pedir un pie mayor. Por eso conviene marcar más.

</div>

### 11. Trust but verify (8:10 – 8:55)

**Show:** the chart.

> "Trust but verify. We trained only on loans written from 2004 to 2016 and tested on 2017 to 2022."

<div class="study" markdown="1">

**Para estudiar:**

- **Prueba fuera de tiempo (*out-of-time*):** entrenamos solo con créditos firmados 2004–2016 y probamos con 2017–2022, cuyos resultados se conocen recién entre 2021 y 2026. Es la prueba honesta para un prestamista: aprender del pasado y predecir el futuro.
- **Por qué hacerla:** la variable macro tiene un solo valor por año, así que en un split aleatorio el modelo puede "reconocer" el año y copiar su resultado (una forma leve de *data leakage*). Esa prueba lo favorecía.

</div>

**Show:** the bullets.

> "The typical miss grows from 8.9 to 15.3 points. The model misses 2018 to 2021, loans that ended in the used-car boom."

<div class="study" markdown="1">

**Para estudiar:**

- **Error típico:** de 8.9 a **15.3 pp**. El promedio antiguo (2004–16) tiene un error de 17.5 pp, así que el modelo solo lo mejora un poco.
- **Cómo leer el gráfico:** la línea azul es lo real (mediana por año de origen) y la naranja lo predicho con datos 2004–16. La naranja queda casi plana (71–75%), mientras lo real sube de ~79% a ~93% y baja a ~87%.
- **R² negativo (−1.16, en el notebook):** el modelo está peor que conocer el promedio de 2017–22, algo que no podía saber.
- Acierta 2017 y 2022, pero falla 2018–2021, créditos que terminaron en el boom.

</div>

**Show:** the orange box.

> "Nothing known at the time pointed to the boom. So the models rank cars well, but the overall level depends on the next four years."

<div class="study" markdown="1">

**Para estudiar:**

- **Idea:** al firmar esos créditos, nada de lo que se sabía (tasas, dólar, inflación) anunciaba el boom de autos usados; ningún modelo con esos datos lo habría predicho.
- **Conclusión práctica:** los modelos sirven para **ordenar autos** (cuál es más riesgoso que otro en un mismo período), pero el **nivel** de los valores depende de la economía de los próximos 4 años y se maneja con **escenarios**, no con un solo pronóstico.

</div>

### 12. Recommendations (8:55 – 10:00)

**Show:** the left column.

> "Our recommendations. Use about 73% as the base value after 48 months, with haircuts of three to five points for the priciest cars and for Chinese and European mass-market brands, and credit for cheap cars and Korean and Japanese brands. Brand-level haircuts from our SQL ranking are even better."

<div class="study" markdown="1">

**Para estudiar:**

- **73%:** la mediana de retención a 48 meses (el SQL da 72.9% en promedio). Es el punto de partida para un auto típico.
- **Haircuts de 3 a 5 pp:** salen de las brechas de la slide 6 (el quintil más caro pierde ~3.8 pp y el más barato gana ~3 pp; chinas y europeas masivas pierden entre 0.7 y 1.3 pp a igual precio).
- **Ejemplo ilustrativo:** si un auto vale 10 millones hoy y esperamos que conserve 73%, valdría ~7.3 millones al final; con un haircut de 4 pp, ~6.9 millones. Con ese valor se calcula cuánto prestar.
- **Haircut por marca (SQL Query 11):** la diferencia entre Suzuki o Kia y Jaguar, Volvo o BMW es de 8 a 11 pp, mayor que la diferencia por origen.

</div>

**Show:** the right column.

> "Use scenarios, not one forecast: a stress case like 2003 to 2005, when cars kept 57%, and a high-rate case. Flag the loans the model marks as weak and ask for a larger down payment. Update the models every year."

<div class="study" markdown="1">

**Para estudiar:**

- **Escenario de estrés:** los créditos de 2003–05 conservaron ~57%; sirve para probar qué pasa con los límites de LTV en el peor caso. Un segundo escenario es el de **tasas altas**.
- **No asumir que vuelven los valores 2020–22:** la cohorte 2022 ya volvió a ~73%.
- **Marcar los préstamos débiles** (corte de 0.3) y pedir un pie mayor.
- **Actualizar los modelos cada año** y probarlos con los años más recientes antes de usarlos.

</div>

**Show:** the blue box.

> "In short: use the models to rank cars and set relative haircuts, and handle the market level with scenarios. With more time we would add the lender's own loan book and used-car listing prices. Thank you; we're happy to take questions."

<div class="study" markdown="1">

**Para estudiar:**

- **Ranking vs. nivel:** el modelo dice qué autos son más riesgosos que otros (relativo); el nivel de mercado se maneja con escenarios.
- **Próximos pasos mencionados:** (1) la cartera propia de la financiera (recuperaciones, precios de venta, incumplimientos) para medir pérdidas reales y no avalúos; (2) precios de transacción de avisos (Chileautos, Yapo) para validar los avalúos del SII. Otros pasos, si preguntan: ventas ANAC por marca y modelo, y pronósticos del Banco Central como insumo.
- **Límites a conocer:** el avalúo es administrativo; solo ~20 observaciones anuales de macro; seguimos autos desde el año 1, así que no incluimos la caída del primer año.

</div>

### 13. Questions (10:00 –)

Leave the "Questions?" slide up. The appendix (slide 14) is only for questions about the 65% line.

**End at ~10:00.**

### Preparación para la slide 13 (Questions)

<div class="study" markdown="1">

**Para estudiar:**

- La slide 13 no tiene texto que decir. Si preguntan por el uso de IA, está declarado en esa slide y en el notebook: usamos Claude (Claude Code) como asistente de código y revisamos todos los resultados nosotros (ver la pregunta frecuente al final).
- Las preguntas pueden ir a cualquiera de los dos y sobre cualquier slide o sobre el código. Revisen las preguntas frecuentes de abajo.
</div>

### Apéndice (slide 14) — solo si preguntan por el 65%

<div class="study" markdown="1">

**Para estudiar** (esta slide no se presenta; se usa si preguntan de dónde sale el 65%):

- **Qué muestra la tabla:** repetimos el modelo logístico con la misma muestra, las mismas variables y el mismo split, y solo cambiamos la línea de "débil" de 55% a 75%.
- **Columnas:** (1) % de préstamos de test que son débiles con esa línea (5% a 57%); (2) **de los préstamos que el modelo marca como más riesgosos** (tantos como créditos débiles hay), cuántos son realmente débiles: 39%, 44%, 58%, 69% y 78%. Si el modelo no fuera mejor que el azar, ese número sería igual al de la columna (1) (5%, 11%, 20%, 34% y 57%); (3) y (4) si una tasa de crédito más alta y un auto más caro suben el riesgo de ser débil: **sí en todas**; (5) cuál es la variable más fuerte: precio hasta 65%, tasa de crédito desde 70%.
- **Cómo leer el 58% (en 65%):** si marcamos tantos créditos como débiles hay, el 58% de los marcados lo son de verdad, frente al 20% que acertaríamos por azar. Con líneas más estrictas la cifra baja (39% en 55%), pero eso no significa que el modelo empeore: casi no hay créditos débiles que encontrar (5%), así que hay que mirarla siempre junto a la columna de azar.
- **Conclusión:** la línea solo cambia **cuántos** préstamos se marcan, no **cuáles** autos o condiciones son riesgosos. Las conclusiones son las mismas con 55% que con 75%.
- **Por qué 65% (la razón simple):** definimos colateral débil como el **peor quinto** de los créditos: el 1 de cada 5 que conservó menos valor a los 4 años. Ese corte cae en 65%, mientras el auto típico conserva 73% (desde 2004 el corte exacto es 65.2%). Es un supuesto nuestro, no un estándar, y una línea de alerta temprana que marca ~1 de cada 5 préstamos. No hay estándar de mercado ni regulatorio. Una guía chilena de crédito automotriz dice que un pie de ~20% es lo habitual (rango 10–30%), pero son blogs, no datos del regulador.
- **No decir** que bajo 65% el prestamista pierde plata: en un crédito que amortiza, el saldo cae más rápido que el valor del auto (con LTV de 70–90%, el auto casi nunca vale menos que el saldo). Por eso es un filtro de riesgo, no un umbral de pérdida. La prueba fue simplificada y no incluye costos de recuperación.
</div>

## Checklist before presenting

- [ ] Open `Presentation_Group11.pdf` full-screen and the notebooks in another window (`01_Final…`, `02_SQL…`).
- [ ] Each person rehearses their half with a timer: Santiago ≤ 4:40, Fernando ≤ 5:20.
- [ ] Both read the **plain-language cheat sheet** and the **likely questions** below. Questions can go to either of you, on any slide.
- [ ] Both understand the parts not covered in class: `zipfile`, `pd.read_excel`, `CREATE INDEX`, and the `LAG` trap in SQL.
- [ ] Don't read numbers off the slide word for word. Point at them and say what they mean.

## Plain-language cheat sheet (models)

- **Linear regression:** draws the best straight-line relationship between the inputs (price, brand, loan rate…) and a number we want to predict (% of value kept after 4 years).
- **Logistic regression:** same idea, but the answer is a probability of "yes / no" (will this loan end with weak collateral?). We flag a loan when that probability is above a chosen line.
- **R² ("explains 42%"):** the share of the differences between loans that the model accounts for. 0% = no better than guessing the average; 100% = perfect. We don't need a high R²; what matters is that the inputs make sense and that adding the economy helps (10% → 42%).
- **RMSE ("typical miss", 8.9 points):** how far off the predictions are on average, in percentage points of value kept. Smaller is better.
- **"Caught 65% of weak loans":** of all the loans that really ended weak, the model flagged 65%. "Flagged 24% of loans" is how many loans we would ask for a bigger down payment.
- **Train and test:** we fit the model on 70% of the car models and check it on the other 30% it has never seen, so the score is honest.
- **Test on the future:** train on older years, predict newer years. The honest test for a lender, and the model failed it for the boom years.
- **Why we are not worried about a low R²:** the course grades the setup and the logic, not the score, and the future test shows we are honest about the limits.

## Likely questions (analysis and code)

**Why use the *tasación fiscal* instead of real prices?** It is free, official, complete (every car, every year since 2000) and set from market prices each January. Its limitation is that it is administrative (e.g. the flat 6.2% cut in 2021). Listing prices are our first next step.

**Why age 1 to age 5?** Age 1 is the first full appraisal (the year after the model year), and 4 years matches a typical 48-month car loan.

**Why split by `sii_code` instead of random rows?** The same code appears once per model year (e.g. 2015, 2016, 2017 Yaris). A random row split would put almost identical cars in train and test and inflate the score.

**Why fit the `StandardScaler` only on the training set?** Fitting it on all the data uses test-set means and standard deviations: information leakage (Week 9, case 5).

**What did the future test show?** Trained on 2004–16, the model's typical miss on 2017–22 loans grows from 8.9 to 15.3 points. It misses the 2018–21 loans, which ended in the used-car boom, and nothing known when those loans were written pointed to it. (In the notebook R² is negative: the model is worse than knowing the 2017–22 average, which it could not have known.)

**Why 65% for weak collateral? Is it a market benchmark?** No. The simple reason: we define weak collateral as the **worst fifth of loans**, the 1 in 5 that kept the least value, and that cut falls at 65% (the typical car keeps 73%). It is our assumption, and there is no regulatory or market standard for "weak collateral". We use it as an **early-warning line**, not as the point where the lender loses money: a car below it has little cushion left if the borrower stops paying. About 1 loan in 5 falls below it (20% since 2004). A lender would set its own line from its loan-to-value policy and loss data. Chilean lender guides say a down payment of about 20% is usual (range 10–30%), but those are blogs, not regulator data. **Our results don't depend on the line:** appendix slide 14 (report section 9.3) refits the model at 55%, 60%, 65%, 70% and 75%. At every threshold the model finds weak loans far better than chance (58% of the loans it flags are truly weak vs. 20% by chance at 65%), a high loan rate and an expensive car raise weak risk every time, and only the share of loans flagged changes (5% to 57%).

**Is a car below 65% really a loss for the lender?** Not necessarily. We tested a standard 48-month amortizing loan against the average depreciation curve: with a 70–90% loan-to-value ratio, the balance falls faster than the car loses value, so the car is almost never worth less than the balance. That is why we call 65% a screening line and not a loss threshold. The real risk is a default partway through the loan, when the balance is still high. This is a simplified check that ignores repossession costs.

**Why do higher interest rates go with lower collateral retention? Is it really the interest rate?** We can't say it is the cause. It is an association across about 20 years. A plausible logic, which we did not test: rates tend to stay high or low for years, so if credit is expensive when the loan is written, it is probably still expensive when the car is resold four years later. Fewer buyers can finance a used car, and resale prices are weaker. The low-rate years before COVID were followed by the 2021–24 boom, helped by the chip shortage and a weak peso. So the rate on day one is a useful **warning sign** of the market the car will be sold into. **Caveat to know:** loan rates fell over time, so part of the link is the contrast between the 2000s and the late 2010s. For loans written 2002–2012 the correlation is +0.12 (no link, 11 years), and for 2013–2022 it is −0.58 (10 years). Say it plainly: "Inside the 2000s alone we see no link, so part of it is the contrast between eras. That's why we use the rate as a warning sign and test the model on future years."

**How does `LAG` work in query 5, and what is the trap?** `LAG(appraisal_clp) OVER (PARTITION BY sii_code, model_year ORDER BY appraisal_year)` returns the previous row of the same car. If a year is missing, the previous row is two years back, so we also fetch `LAG(appraisal_year)` and keep only consecutive years.

**Why does query 3 use a subquery in `FROM` instead of `WHERE`?** The correlated version recomputes the yearly maximum for each of the 1.25 M rows and took more than 10 minutes. The `FROM` version computes 27 maximums once and joins them back.

**Why no `ROLLUP`/`CUBE`?** SQLite doesn't support them. The rubric accepts `GROUP BY`, which several queries use.

**How did you build `usd_vs_5y_avg`?** A dictionary comprehension: for each year, the average dollar ÷ the mean of the five previous yearly averages (`usd_avg.loc[year - 5:year - 1].mean()`), then shifted one year because the SII sets January appraisals from the previous year's prices.

**What is `price_vs_cohort`?** log(car's price at age 1 ÷ median price of all cars financed the same year). It compares price levels across years without inflation getting in the way.

**Why is the premium-brand interaction positive while premium brands rank low in the bar chart?** The bar chart doesn't control for price. Premium cars are expensive, and expensive cars lose more. At the *same* price, a premium badge loses less.

**What did you try that didn't work?** See the appendix notebook: a model of retention relative to the cohort (effects drift over time) and a yearly stress-test model (too few years of macro data).

**What are the limitations and next steps?** The *tasación* is an administrative value, not a sale price. The macro data has only about 20 yearly observations, so the effects are associations, not causes. We follow cars from age 1, so the first-year drop is not included. With more time: the lender's own loan book (repossessions, sale prices, defaults), transaction prices from listings (Chileautos, Yapo), ANAC sales by brand and model, and Central Bank scenario forecasts as model inputs.

**Code outside class?** `zipfile` and `pd.read_excel` (SII files), `CREATE INDEX` (speeds up the self-joins), `UNION ALL` in the row-count check, and a local `credentials.py` imported so the password never goes to GitHub.

**Did you use generative AI?** Yes: Claude (through Claude Code) as a coding assistant. We checked every result ourselves, chose the audience and questions, and wrote the interpretation.
