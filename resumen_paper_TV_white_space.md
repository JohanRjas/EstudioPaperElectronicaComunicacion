# Resumen del paper: A 54–862-MHz CMOS Transceiver for TV-Band White-Space Device Applications

J. Kim, S. J. Lee, S. Kim, J. O. Ha, Y. S. Eo y H. Shin (Kwangwoon University, Seúl). IEEE Transactions on Microwave Theory and Techniques, vol. 59, no. 4, pp. 966–977, abril 2011. DOI: 10.1109/TMTT.2010.2103089

---

## 1. Título, autores y contexto

- La FCC ha permitido transmitir sin licencia en el "white space" de TV, es decir, los canales de TV que no se usan en una zona. La forma de aprovecharlos es la radio cognitiva.
- Como no hay un estándar propio, usan de referencia el IEEE 802.22: hay que cubrir de forma continua de 54 a 862 MHz, con OFDM de hasta 256-QAM, así que los requisitos de ruido y linealidad son parecidos a los de WiMAX.
- Motivación: según los autores, no se había publicado todavía un transceptor de TV en CMOS de un solo chip que incluyera el sintetizador.
- Hay dos retos de diseño: la detección de espectro, que se deja fuera del trabajo, y el camino de señal y la generación del LO en una banda tan ancha, que es de lo que trata el paper.

## 2. Problema de fondo y arquitectura (Fig. 1 y Fig. 2)

La banda es unas 16 veces más ancha de un extremo al otro (862/54), así que muchos armónicos del LO caen dentro de ella:

- En el receptor, la mezcla con armónicos baja a banda base señales que no son la deseada y empeora la sensibilidad.
- En el transmisor, se emiten armónicos en otros canales de la banda.

Antes de elegir solución, descartan las alternativas que ya existían:

| Solución previa | Por qué no sirve |
|---|---|
| Doble conversión arriba/abajo | Necesita un filtro SAW externo |
| Mezclador de doble cuadratura | Deja pasar el 5º armónico |
| Mezclador pasivo lineal | Da poca ganancia |
| Técnica polifásica multicamino | Camino del LO complejo y con mucho consumo |
| Filtro paso banda de seguimiento | Solo es de banda estrecha |

**Solución elegida:** zero-IF de conversión única, combinando un mezclador de rechazo de armónicos (HRM) con un filtro paso bajo de seguimiento (tracking filter). La banda se divide en dos mitades:

- **Mitad baja:** el HRM elimina los armónicos 3º, 5º, 11º y 13º, y el filtro de seguimiento quita el 7º y el 9º. La Fig. 2 muestra el peor caso, 54 MHz, en el que caen dentro de la banda armónicos hasta el 15º.
- **Mitad alta:** los armónicos caen fuera de la banda, así que basta un mezclador de rechazo de imagen (IRM) normal, que gasta menos corriente.

**Receptor:** LNA → conversor de una entrada a diferencial (S2D) → filtro RC sintonizable para el 7º y el 9º → VGA de 16 dB → dos caminos (HRM o IRM) → banda base (filtro Chebyshev-II de 6º orden + PGA de 7 bits). Un RSSI mide la señal a la salida del mezclador para ajustar la ganancia rápido, porque la potencia de entrada varía en un rango de 100 dB.

**Transmisor:** banda base I/Q → mezclador de doble camino → filtro de seguimiento después del HRM → driver del PA (−3 dBm, con OP1dB > +6 dBm, es decir, 9 dB de back-off para que la EVM sea buena; es un cascodo diferencial con degeneración resistiva) → balun externo → PA externo (+10 dBm).

Como el enlace es TDD, el transmisor y el receptor comparten la banda base.

## 3. Sintetizador y generador de LO (Fig. 3)

- Es un PLL ΔΣ fractional-N con un solo VCO LC, porque usar varios VCO, o uno multibanda, ocupa demasiada área y complica el circuito.
- El generador de LO (LOGEN) es multimódulo y divide por {2, 4, 8, 16} o, pasando por el divisor ÷1,5, por {3, 6, 12, 24}.
- **Para qué sirve el ÷1,5:** sin él, el VCO tendría que cubrir una octava entera (0,9–1,8 GHz), algo muy difícil para un solo LC con las variaciones de proceso, tensión y temperatura. Con él basta con 1,2–1,8 GHz, un 25 % menos de rango, y mejora el ruido de fase.
- **Cómo está hecho el ÷1,5:** es semidinámico, con un ÷2 estático en la realimentación de un mezclador de banda lateral única que trabaja con la banda lateral inferior. Las señales en cuadratura salen de un filtro polifásico RC de 3 etapas, que da más de 4 veces de ancho de banda sin necesidad de un VCO en cuadratura.
- **LO que genera:** para el IRM, un LO I/Q que sale del ÷2 estático. Para el HRM, un LO trifásico (0°/45°/90°) I/Q que sale de un ÷4 síncrono.
- **Calibración:** una calibración automática elige entre las 64 curvas del VCO mediante búsqueda binaria.

## 4. Circuito a circuito

### 4.1 HRM del transmisor (Fig. 4)
- La etapa de entrada se linealiza con gm-boosting mediante un amplificador operacional y una resistencia de degeneración.
- La relación de pesos 1:√2:1, que es lo que permite cancelar armónicos, se consigue con el ancho del transistor central. Con eso se logra un rechazo mejor que −40 dBc.
- La corriente pasa a la etapa de conmutación con una ganancia de 3, lo que mejora la linealidad.
- La carga es mixta, un transistor más una resistencia en paralelo, para tener menos caída de continua y más margen de tensión. Su ancho de banda llega a 500 MHz.
- El IRM tiene el mismo esquema con un solo núcleo, y carga sintonizada (bobina externa de 10 nH y condensador conmutado de 5 bits) para llegar a 900 MHz.
- **Calibración de la fuga de LO:** se ajusta de forma diferencial la corriente de polarización de la entrada.
- **Calibración de la imagen:** se ajusta la fase I/Q del LO con buffers interpoladores de fase, en un rango de 45° con pasos de 0,7°.

### 4.2 Filtro de seguimiento del transmisor (Fig. 5 y Fig. 6)
- Es una sola etapa Sallen-Key más un notch LC, en lugar de dos Sallen-Key en cascada, así que consume menos y es más lineal.
- El corte se sintoniza de 100 a 500 MHz en 5 pasos. El cero de transmisión del Sallen-Key se coloca cerca del 7º armónico y el notch LC cerca del 9º, conmutando el condensador de 3 a 8 pF.
- La transconductancia gm del seguidor de fuente es un compromiso: si se baja, aumenta la atenuación pero empeora el factor Q, y al revés. Con 16,8 mS se obtienen unos 22 dB de atenuación.

### 4.3 LNA y conversor a diferencial (Fig. 7)
- El LNA tiene cancelación de ruido, con una rama en puerta común y otra en fuente común, en estructura cascodo para tener más ganancia y ancho de banda con menos corriente. Lleva además shunt peaking con una bobina externa.
- La adaptación se hace con solo 3 componentes externos y da unas pérdidas de retorno de más de 10 dB en toda la banda.
- Tiene un modo bypass para cuando la señal de entrada es grande, y así mantener la linealidad.
- El S2D usa también una rama en puerta común y otra en fuente común, con 4–8 dB de ganancia en dos pasos. Su condensador de carga, ajustable con 3 bits, hace de filtro de seguimiento grueso del receptor para el 7º y el 9º armónico.
- El LNA consume 2,6 mA y el S2D 2,2 mA.

### 4.4 VGA y mezclador del receptor (Fig. 8)
- La VGA es un atenuador capacitivo de 4 pasos con varias etapas gm, de las que solo una está activa a la vez.
- Como no hay interruptores ni resistencias en el camino de la señal, tiene mejor figura de ruido, más ancho de banda y más rango de ganancia, y la impedancia que ve el LNA no cambia con la ganancia.
- Da 16 dB de control en pasos de 4 dB con un consumo de 1,5 mA.
- El mezclador es pasivo para reducir el ruido flicker. La relación 1:√2:1 se consigue en las etapas gm de antes de la conmutación, y a la salida hay un TIA.

### 4.5 Banda base
- Es un filtro Chebyshev-II de 6º orden con dos PGA, repartidos en 5 etapas intercaladas para tener la mejor linealidad y el menor ruido.
- El ancho de banda se ajusta de 3 a 4 MHz para cubrir canales de TV de 6, 7 y 8 MHz.
- Usa dos lazos de cancelación de offset de continua (DCOC) locales en vez de uno global, para evitar inestabilidad o saturación. Su corte inferior es ajustable de 0,8 a 12 kHz, para que se estabilice rápido sin perder subportadoras OFDM.
- Da 63 dB de ganancia en pasos de 0,5 dB y consume 9,8 mA.

### 4.6 VCO de banda ancha (Fig. 9, Fig. 10 y Fig. 11)
- **El problema:** en un VCO LC de banda ancha, la ganancia del VCO (KVCO) y el salto en frecuencia entre curvas (fstep) varían muchísimo. Eso cambia el ancho de banda del PLL, el tiempo de enganche y el ruido de fase, y además empeora la calibración.
- **La solución:** un banco de condensadores pseudoexponencial, formado por un banco lineal binario, un banco de subsección y un banco de varactores. Divide el rango en 4 subsecciones con pendientes distintas, que imitan una relación exponencial para compensar que f ∝ 1/√C. Además, el tamaño del varactor cambia en 8 pasos.
- **Lo medido:** cubre de 990 a 1830 MHz con 64 curvas repartidas de forma uniforme.
  - La variación de KVCO baja de 38–180 MHz/V a 34–90 MHz/V.
  - La variación de fstep baja de 5,6–31 MHz por código a 6–18 MHz por código.

## 5. Medidas y resultados

**Chip**
- CMOS de 0,18 µm, 3,4 × 3,6 mm², encapsulado LPCC de 48 pines, alimentación de 1,8 V y programación por SPI.
- Componentes externos: 2 bobinas de carga del mezclador del transmisor, y 1 bobina más 3 componentes de adaptación del LNA.
- La banda base ocupa casi un cuarto del área, y por eso compensa compartirla entre transmisor y receptor.
- Consumo:
  - Receptor: 46 mA en la banda alta y 62 mA en la baja.
  - Transmisor: 73 mA en la banda alta y 95 mA en la baja.
  - PLL y LOGEN: de 22 a 46 mA.
  - En la banda baja se consume más por los tres núcleos del HRM y por el filtro de seguimiento.

**Transmisor**
- Potencia de salida de −3 dBm en toda la banda.
- A 54 MHz, al activar el filtro de seguimiento, la peor distorsión pasa de −17,5 dBc a −44,4 dBc (Fig. 13). En toda la banda queda por debajo de −42 dBc sin filtros externos (Fig. 14).
- OP1dB de +6,4 a +8,8 dBm y OIP3 de +15,9 a +21,7 dBm (Fig. 15). Con el PA externo (+10 dBm) suben a +18,2–19,8 dBm y +28,4–34,6 dBm.
- EVM < 2 % con 64-QAM OFDM a 54 Mb/s. A 793 MHz da 1,83 %, es decir, −34,7 dB (Fig. 16).
- Fugas de portadora y de imagen por debajo de −41 dBc.

**Receptor**
- 100 dB de control de ganancia en pasos de 0,5 dB, de los que 60 dB los da la banda base.
- Pérdidas de retorno de más de 11 dB y figura de ruido de 3,5 a 6,9 dB, típica de 4 dB (Fig. 17). La figura de ruido sube en alta frecuencia por una pérdida de ganancia inesperada del front-end.
- IIP3 a máxima ganancia: −29,6, −19,9 y −9,9 dBm a 100, 400 y 860 MHz. En modo bypass llega a valores de −11 a +3 dBm (Fig. 18).
- Rechazo de la mezcla con el 3º armónico de −43,4 dBc y con el 5º de −59,7 dBc.
- EVM < −29 dB, cuando el requisito es −25 dB. A 862 MHz con 64-QAM da 3,0 %, es decir, −30,4 dB (Fig. 19).

**PLL y LOGEN**
- Ruido de fase a 862 MHz: −93,8, −102,7 y −122,1 dBc/Hz a 10 kHz, 100 kHz y 1 MHz (Fig. 20).
- Espurios fraccionales y de referencia por debajo de −60 dBc.
- Ruido de fase integrado de 0,1° a 0,8° rms (Fig. 21), suficiente para demodular 64-QAM OFDM.

Además, probaron un enlace real por aire entre dos chips con un módem de banda base. La Tabla I resume todas las prestaciones.

## 6. Conclusiones

- Consiguen un transceptor de conversión directa en un solo chip CMOS de 0,18 µm para toda la banda de 54 a 862 MHz.
- La combinación HRM + filtro de seguimiento suprime los armónicos en el transmisor y la mezcla con armónicos en el receptor.
- Un solo VCO cubre toda la banda gracias al LOGEN multimódulo con el divisor ÷1,5, que reduce un 25 % el rango que necesita el VCO.
- El banco pseudoexponencial reduce las variaciones de KVCO y fstep.
- Las prestaciones medidas son suficientes para white space e IEEE 802.22.

---

### Figuras clave para la presentación
- **Fig. 1:** arquitectura general, la figura central.
- **Fig. 2:** cómo actúan el HRM y el filtro de seguimiento sobre los armónicos.
- **Fig. 3:** PLL y LOGEN.
- **Fig. 4, Fig. 5, Fig. 7 y Fig. 8:** circuitos del transmisor y del receptor.
- **Fig. 9 y Fig. 10:** VCO y banco pseudoexponencial.
- **Fig. 13 a Fig. 21 y Tabla I:** resultados.
