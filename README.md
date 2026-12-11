# Estudio de paper: transceptor CMOS de 54–862 MHz para white space de TV

Trabajo de clase de la asignatura **Electrónica de Comunicaciones** (Universidad de Las Palmas de Gran Canaria).
Autor: **Johan Sebastián Rojas Menduiña**

El trabajo consiste en estudiar y explicar un artículo científico sobre un transceptor de RF. La explicación sigue este orden: título y autores, arquitectura general, cómo está hecho cada circuito, medidas y resultados, y conclusiones.

---

## Paper estudiado

J. Kim, S. J. Lee, S. Kim, J. O. Ha, Y. S. Eo y H. Shin, "A 54–862-MHz CMOS Transceiver for TV-Band White-Space Device Applications", *IEEE Transactions on Microwave Theory and Techniques*, vol. 59, no. 4, pp. 966–977, abril 2011.
DOI: [10.1109/TMTT.2010.2103089](https://doi.org/10.1109/TMTT.2010.2103089)

El PDF no se incluye en el repositorio porque es de IEEE y tiene copyright.

---

## De qué va

El "white space" son los canales de la banda de TV (54–862 MHz) que no se usan en una zona. La FCC permite usarlos sin licencia mediante radio cognitiva, y el estándar de referencia es el IEEE 802.22.

En el paper se diseña un **transceptor (emisor + receptor) en un solo chip CMOS de 0,18 µm** para esa banda, con el sintetizador de frecuencia incluido.

**El problema principal** es que la banda es unas 16 veces más ancha de un extremo al otro, así que los armónicos del oscilador local (LO) caen dentro de ella:
- En el receptor, se cuelan señales de otros canales (mezcla con armónicos).
- En el transmisor, se emite en canales que no tocan.

**Cómo lo resuelven:**
- **Arquitectura zero-IF** con la banda dividida en dos mitades:
  - **Banda baja:** un mezclador de rechazo de armónicos (HRM) combinado con un filtro paso bajo de seguimiento.
  - **Banda alta:** un mezclador de rechazo de imagen (IRM) normal, porque ahí los armónicos ya caen fuera de la banda.
- **Un solo VCO** para toda la banda, gracias a un divisor por 1,5 en el generador de LO.
- **Banco de condensadores pseudoexponencial** en el VCO, para que el PLL se mantenga estable en toda la banda.
- **Banda base compartida** entre el emisor y el receptor, porque el enlace es TDD.

**Resultados principales:**
- Armónicos del transmisor por debajo de −42 dBc sin filtros externos.
- EVM < 2 % con 64-QAM.
- Figura de ruido del receptor de 3,5–6,9 dB.
- Rechazo de la mezcla con el 3º y 5º armónico de −43,4 y −59,7 dBc.

---

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `resumen_corto_paper.md` | Resumen de una página: qué es, qué problema resuelve y qué consigue |
| `esquema_arquitectura_explicado.md` | La arquitectura del transceptor (Fig. 1) explicada bloque a bloque |
| `resumen_paper_TV_white_space.md` | Resumen completo del paper, circuito a circuito y con todas las medidas |
| `fig1_arquitectura.png` | Fig. 1 del paper (arquitectura), usada en la explicación del esquema |

---

## Conceptos útiles

- **LO (oscilador local):** la señal que se mete en los mezcladores para cambiar la frecuencia de la señal, y con ello seleccionar el canal.
- **Zero-IF:** el receptor baja la señal directamente a 0 Hz, sin frecuencia intermedia.
- **HRM:** mezclador que cancela ciertos armónicos del LO combinando varias fases del LO con pesos 1:√2:1.
- **PLL fractional-N:** el sintetizador que genera la frecuencia del LO a partir de un cristal de referencia.

---

*Trabajo con fines académicos. La figura incluida pertenece a sus autores y a IEEE.*
