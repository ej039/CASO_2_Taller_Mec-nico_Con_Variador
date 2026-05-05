# Power Quality - Caso 2: Taller mecánico con variador

Proyecto de laboratorio sobre **calidad del suministro eléctrico**, centrado en el análisis de **cargas no lineales**, armónicos y distorsión de corriente en un entorno de tipo industrial.

## Caso estudiado

El caso asignado corresponde a un **taller mecánico con variador de frecuencia**.  
El problema planteado era el siguiente:

- aparición de **parpadeo en lámparas LED**
- funcionamiento errático de una **balanza electrónica**
- posible influencia de **armónicos** e interferencias debidas a cargas no lineales

## Objetivo

Analizar experimentalmente cómo distintas cargas del banco modifican la forma de onda y el contenido armónico de la corriente y de la tensión, y relacionar esos resultados con un caso real de calidad de red.

## Instrumentación utilizada

- **Trainer Lucas-Nülle CO3209-8L**
- **PicoScope**
- **MyeBox**
- **Sonda diferencial**
- **Pinza de corriente**
- **Bombillas / cargas del banco**
- **MATLAB** como apoyo al análisis

## Primera sesión

En la primera sesión se realizó una medida base de la instalación y se trabajó con cargas de carácter más lineal.

Se llevó a cabo:

- medida de **tensión fase-neutro**
- observación de la forma de onda a la salida del transformador
- montaje y comprobación del funcionamiento de las **bombillas del banco**
- primer intento de análisis espectral con el **PicoScope**

### Resultados principales de la primera sesión

- La tensión observada no aparecía como una senoide perfecta, sino con cierta deformación en los picos.
- Esta medida se tomó como **referencia inicial** del sistema.
- El intento de identificar armónicos altos únicamente con la vista *Spectrum* del PicoScope no fue suficiente, por lo que se decidió complementar el análisis con **MyeBox**.

### Imágenes de la primera sesión

![Medida base de tensión](https://github.com/ej039/CASO_2_Taller_Mec-nico_Con_Variador/blob/cd11f82fd03b742dfe00141e8d705cb5ab84f69a/images/images/images/PHOTO-2026-04-29-11-09-26%20(12).jpg)

![Montaje con bombillas](https://github.com/ej039/CASO_2_Taller_Mec-nico_Con_Variador/blob/cd11f82fd03b742dfe00141e8d705cb5ab84f69a/images/images/images/PHOTO-2026-04-29-11-09-26%20(2).jpg)

![Primer intento de análisis espectral](https://github.com/ej039/CASO_2_Taller_Mec-nico_Con_Variador/blob/cd11f82fd03b742dfe00141e8d705cb5ab84f69a/images/images/images/PHOTO-2026-04-29-11-09-26%20(3).jpg)

---

## Segunda sesión

En la segunda sesión se analizaron tres cargas no lineales del banco:

- **Rectificador de media onda**
- **Rectificador en puente completo**
- **Fuente conmutada (SMPS)**

El objetivo fue comparar sus formas de corriente, su comportamiento temporal y su distorsión armónica.

### 1. Rectificador de media onda

En este montaje la corriente deja de seguir una forma sinusoidal, ya que la conducción solo se produce durante una parte del ciclo. Esto da lugar a una señal claramente asimétrica, característica de una carga no lineal.

**Resultados observados:**

- Corriente RMS aproximada: **23,15 mA**
- THD aproximada: **8,09 %**

**Interpretación:**

El rectificador de media onda constituye una firma muy representativa de no linealidad, precisamente por su marcada asimetría y por la forma característica de su corriente.

![Rectificador de media onda - forma de onda](https://github.com/ej039/CASO_2_Taller_Mec-nico_Con_Variador/blob/cd11f82fd03b742dfe00141e8d705cb5ab84f69a/images/images/images/PHOTO-2026-04-29-11-09-26.jpg)

![Rectificador de media onda - montaje](https://github.com/ej039/CASO_2_Taller_Mec-nico_Con_Variador/blob/cd11f82fd03b742dfe00141e8d705cb5ab84f69a/images/images/images/PHOTO-2026-04-29-11-09-26%20(7).jpg)

---

### 2. Rectificador en puente completo

El rectificador en puente completo aprovecha ambos semiciclos de la señal, por lo que la corriente resulta más simétrica que en el caso de media onda. Aun así, la forma temporal sigue estando claramente deformada, con picos de conducción repetitivos que evidencian su comportamiento no lineal.

**Resultados observados:**

- Corriente RMS aproximada: **36,17 mA**
- THD aproximada: **9,51 %**

**Interpretación:**

El paso a puente completo no elimina la distorsión, sino que modifica la forma en la que esta aparece, manteniéndose el carácter no lineal de la carga.

![Rectificador en puente completo - forma de onda](https://github.com/ej039/CASO_2_Taller_Mec-nico_Con_Variador/blob/cd11f82fd03b742dfe00141e8d705cb5ab84f69a/images/images/images/PHOTO-2026-04-29-11-09-26%20(11).jpg)
---

### 3. Fuente conmutada (SMPS)

La fuente conmutada es probablemente el ejemplo más cercano a una situación real, porque este tipo de carga está presente en muchísimos equipos electrónicos actuales, como cargadores, ordenadores o drivers LED.

En la forma temporal, la corriente medida es muy pequeña y a simple vista puede parecer casi plana, pero al mirar el espectro se ve que la distorsión es muy elevada.

**Resultados observados:**

- Corriente RMS aproximada: **2,822 mA**
- THD aproximada: **116,63 %**

**Interpretación:**

Esto se debe a que la fuente conmutada no absorbe corriente de forma senoidal ni repartida a lo largo de todo el ciclo, sino en impulsos muy concentrados. Como consecuencia, la componente fundamental resulta pequeña en comparación con los armónicos, y por eso la distorsión relativa es tan alta.

Es decir, no es la carga que más corriente consume en nuestra prueba, pero sí la que más deforma su corriente con respecto a la fundamental.

![Fuente conmutada - forma de onda](https://github.com/ej039/CASO_2_Taller_Mec-nico_Con_Variador/blob/cd11f82fd03b742dfe00141e8d705cb5ab84f69a/images/images/images/PHOTO-2026-04-29-11-09-26%20(1).jpg)

---

## Validación con MyeBox

El **MyeBox** nos permitió visualizar de forma más clara y estable tanto las tensiones trifásicas como el contenido armónico de la señal.

En la pantalla de ondas se aprecian tensiones fase-neutro bastante similares entre sí, situadas aproximadamente entre **255 y 256 V** en las fases medidas.

En la pantalla de armónicos destaca especialmente el **tercer armónico**, con un valor cercano al **50 %**, y también se observan otros armónicos relevantes, como el **5.º, 7.º y 9.º**.

Desde el punto de vista técnico, esto nos indica que la **corriente está mucho más distorsionada que la tensión**, algo totalmente coherente cuando se trabaja con **cargas no lineales**.

![MyeBox - equipo](https://github.com/ej039/CASO_2_Taller_Mec-nico_Con_Variador/blob/cd11f82fd03b742dfe00141e8d705cb5ab84f69a/images/images/images/PHOTO-2026-04-29-11-09-26%20(9).jpg)

![MyeBox - ondas](https://github.com/ej039/CASO_2_Taller_Mec-nico_Con_Variador/blob/cd11f82fd03b742dfe00141e8d705cb5ab84f69a/images/images/images/PHOTO-2026-04-29-11-09-26%20(8).jpg)

![MyeBox - armónicos](https://github.com/ej039/CASO_2_Taller_Mec-nico_Con_Variador/blob/cd11f82fd03b742dfe00141e8d705cb5ab84f69a/images/images/images/PHOTO-2026-04-29-11-09-26%20(10).jpg)

![MyeBox - fasores](https://github.com/ej039/CASO_2_Taller_Mec-nico_Con_Variador/blob/cd11f82fd03b742dfe00141e8d705cb5ab84f69a/images/images/images/PHOTO-2026-04-29-11-09-26%20(4).jpg)

---

## Conclusiones

A partir de las medidas realizadas, se puede concluir que:

- las **cargas no lineales** deforman claramente la corriente absorbida
- la **corriente** resulta mucho más afectada que la **tensión**
- el **rectificador de media onda** presenta una señal más asimétrica
- el **puente completo** produce una corriente más simétrica, pero también pulsante y distorsionada
- la **fuente conmutada** presenta la **mayor distorsión relativa**
- el **MyeBox** confirmó la presencia de armónicos relevantes y una THD de corriente elevada

En conjunto, el trabajo confirma que este tipo de cargas puede empeorar la calidad del suministro y contribuir a problemas como **parpadeo en iluminación LED** o mal funcionamiento de **electrónica sensible**.

## Posibles medidas correctoras

Como propuestas de mejora para el caso estudiado:

- instalar un **filtro** o una **reactancia de línea** en la entrada del variador
- separar la alimentación del variador de las cargas sensibles, como la iluminación LED y la balanza
- revisar el **neutro** y el reparto de cargas entre fases
- utilizar luminarias LED con mejor inmunidad y alimentar la electrónica sensible desde una línea más limpia o protegida

## Estructura recomendada del repositorio

```text
CASO_2_Taller_Mecanico_Con_Variador/
│
├── README.md
├── .gitignore
├── docs/
│   ├── Resumen_Power_Quality.pdf
│   ├── Presentacion_Power_Quality_Mejorada_C2.pdf
│   └── Presentacion_Power_Quality_C2.pptx
│
├── images/
│   ├── PHOTO-2026-04-29-11-09-26 (12).jpg
│   ├── PHOTO-2026-04-29-11-09-26 (11).jpg
│   ├── PHOTO-2026-04-29-11-09-26 (10).jpg
│   ├── PHOTO-2026-04-29-11-09-26 (9).jpg
│   ├── PHOTO-2026-04-29-11-09-26 (8).jpg
│   ├── PHOTO-2026-04-29-11-09-26 (7).jpg
│   ├── PHOTO-2026-04-29-11-09-26 (6).jpg
│   ├── PHOTO-2026-04-29-11-09-26 (4).jpg
│   ├── PHOTO-2026-04-29-11-09-26 (3).jpg
│   ├── PHOTO-2026-04-29-11-09-26 (1).jpg
│   └── PHOTO-2026-04-29-11-09-26.jpg
│
├── data/
│   └── csv_picoscope/
│
└── src/
    └── matlab_o_python/
