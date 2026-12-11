# Resumen corto: transceptor CMOS de 54–862 MHz para white space de TV

**Paper:** J. Kim, S. J. Lee, S. Kim, J. O. Ha, Y. S. Eo y H. Shin, IEEE TMTT, abril 2011 (Kwangwoon University).

## Qué es
Un transceptor (emisor + receptor) en un solo chip CMOS de 0,18 µm, alimentado a 1,8 V, que usa los canales de TV libres (white space) de 54 a 862 MHz, siguiendo el estándar IEEE 802.22 de radio cognitiva.

## Qué problema resuelve
La banda es unas 16 veces más ancha de un extremo al otro, así que los armónicos del LO caen dentro de ella. En el receptor se cuelan señales de otros canales y en el transmisor se emite en canales que no tocan.

## Cómo lo resuelve
- **Arquitectura zero-IF** (conversión directa) con la banda partida en dos:
  - **Banda baja:** un mezclador de rechazo de armónicos (HRM) quita el 3º, 5º, 11º y 13º armónico, y un filtro paso bajo de seguimiento quita el 7º y el 9º.
  - **Banda alta:** los armónicos ya caen fuera de la banda, así que se usa un mezclador de rechazo de imagen (IRM) normal, que gasta menos.
- **Un solo VCO** (1,2–1,8 GHz) para toda la banda, gracias a un divisor por 1,5 que reduce un 25 % el rango que necesita el VCO.
- **Banco de condensadores pseudoexponencial** en el VCO, para que su ganancia no varíe tanto y el PLL se mantenga estable en toda la banda.
- **Banda base compartida** entre el emisor y el receptor, porque el enlace es TDD y así se ahorra área.

## Qué consiguen
- **Transmisor:** −3 dBm de salida, armónicos por debajo de −42 dBc sin filtros externos y EVM < 2 % con 64-QAM.
- **Receptor:** 100 dB de control de ganancia, figura de ruido de 3,5–6,9 dB y rechazo de la mezcla con el 3º y 5º armónico de −43,4 y −59,7 dBc.
- **PLL:** ruido de fase integrado de 0,1–0,8° rms.
- Probaron un enlace real por aire entre dos chips.

## Conclusión
Es el primer transceptor de TV en un solo chip CMOS que incluye el sintetizador y cubre toda la banda de 54 a 862 MHz. Cumple lo que pide IEEE 802.22.
