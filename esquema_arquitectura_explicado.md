# Arquitectura del transceptor (Fig. 1) explicada bloque a bloque

![Fig. 1. Arquitectura del transceptor](fig1_arquitectura.png)

*(La imagen tiene que estar en la misma carpeta que este archivo, con el nombre `fig1_arquitectura.png`.)*

Todo lo que está dentro del recuadro "This Work" va dentro del chip, y lo que está fuera son componentes externos. Arriba está el **receptor**, abajo el **transmisor** y a la derecha la **banda base**, que comparten los dos. La línea gruesa gris es el **LO**, que sale del LOGEN y llega a todos los mezcladores.

---
---
## Fuera del chip (izquierda)

- **Antena y TRx SW:** conmutador que conecta la antena al receptor o al transmisor. Como el sistema es TDD, nunca se transmite y se recibe a la vez.
- **Matching (arriba):** red de adaptación del LNA, de solo 3 componentes externos (una L en paralelo y una LC en serie). Da pérdidas de retorno de más de 10 dB en toda la banda.
- **Matching (abajo) y PA:** un balun pasa la salida diferencial del chip a una sola señal, y un amplificador de potencia externo la sube a +10 dBm para la antena.

## Receptor (camino de arriba)

1. **LNA / S2D:** amplificador de bajo ruido de banda ancha con cancelación de ruido, con una rama en puerta común y otra en fuente común. Tiene modo bypass por si la señal llega muy fuerte. Detrás va el S2D, que pasa la señal de una entrada a diferencial.
2. **Tracking LPF:** filtro RC paso bajo cuyo corte se mueve con el canal (3 bits). Quita el 7º y el 9º armónico, que el HRM no puede eliminar. Es el filtro de seguimiento grueso del receptor.
3. **VGA:** amplificador de ganancia variable de 16 dB en pasos de 4 dB, hecho con un atenuador capacitivo para no empeorar el ruido.
4. **Dos caminos de mezcla:**
   - **HRM (arriba, con LO a 0°/45°/90° en I y Q):** se usa en la banda baja. Cancela los armónicos 3º, 5º, 11º y 13º del LO sumando tres mezcladores con pesos 1:√2:1. Es pasivo, para tener menos ruido flicker.
   - **IRM (I y Q):** se usa en la banda alta, donde los armónicos ya caen fuera de la banda. Es un mezclador I/Q normal que gasta menos corriente.
5. **RSSI:** mide la potencia a la salida del mezclador para ajustar rápido las ganancias, porque la señal de entrada puede variar en un rango de 100 dB.

## Banda base (derecha, compartida por TX y RX)

- Hay dos cadenas iguales, una para **I** y otra para **Q**. Cada una tiene **filtro → PGA → filtro → PGA**: en total es un filtro Chebyshev-II de 6º orden con amplificadores de ganancia programable (63 dB en pasos de 0,5 dB). El ancho de banda se ajusta de 3 a 4 MHz para canales de TV de 6, 7 y 8 MHz.
- **DCOC:** son dos lazos de cancelación del offset de continua por cadena, típico de zero-IF porque la señal llega centrada en 0 Hz. Se usan dos locales en vez de uno global para que no se vuelvan inestables.
- **Los conmutadores de entrada y salida** cambian el uso del bloque:
  - **En recepción:** entra la salida de los mezcladores y sale por **Rx_I / Rx_Q** hacia el módem.
  - **En transmisión:** entra **Tx_I / Tx_Q** desde el módem y sale hacia los mezcladores del transmisor.

## Transmisor (camino de abajo)

1. **HRM (con LO a 0°/45°/90°):** en la banda baja sube la señal I/Q a RF sin generar el 3º, 5º, 11º ni 13º armónico. El **⊕** suma las salidas I y Q.
2. **Tracking LPF:** filtro Sallen-Key con un notch LC que quita el 7º y el 9º armónico residual. Su corte se mueve de 100 a 500 MHz con el canal.
3. **IRM y su ⊕:** es el camino de la banda alta, con un mezclador I/Q normal.
4. **Conmutador:** elige el camino del HRM (banda baja) o el del IRM (banda alta).
5. **DA (driver amplifier):** da −3 dBm de salida, con 9 dB de margen hasta la compresión para que la EVM sea buena.

## Generación del LO y control (abajo a la derecha)

- **TCXO:** oscilador de cristal externo, que es la referencia de frecuencia del PLL.
- **Frac-N PLL + VCO (el símbolo ~):** sintetizador fractional-N con un solo VCO LC de 1,2 a 1,8 GHz.
- **LOGEN:** divide la frecuencia del VCO entre 2, 4, 8 o 16, o con el ÷1,5 entre 3, 6, 12 o 24, para cubrir de 54 a 862 MHz. Saca el LO I/Q para los IRM y el LO a 0°/45°/90° para los HRM.
- **LO/Image Leakage Calibration:** corrige la fuga del LO (ajustando la polarización de los mezcladores) y la imagen (ajustando la fase I/Q). Deja las dos por debajo de −41 dBc.
- **Digital Interface (SPI):** bus por el que se programa todo: el canal, las ganancias, los filtros y la calibración.
