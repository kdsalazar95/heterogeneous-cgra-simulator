# Análisis de naturaleza computacional (I3) — Fabián Chacón Solano

El análisis cubre la reducción, la multiplicación de matrices y la convolución. Los conteos salen de [`operaciones.c`](operaciones/operaciones.c) y el rendimiento se calcula a partir de las corridas archivadas de la malla 32×32.

## Intensidad aritmética del algoritmo fuente

Cada suma o multiplicación en punto flotante cuenta como un FLOP. El tráfico mínimo supone una lectura de cada elemento de entrada y una escritura de cada elemento de salida, con 4 bytes por dato (`float`). En la reducción, tanto el vector `c` como el escalar `result` se consideran salidas, y se supone que los valores de `c` pueden reutilizarse para acumular la suma. La inicialización de los bancos queda fuera del cálculo.

| Carga | FLOPs útiles | Bytes mínimos de datos | Intensidad ideal (FLOPs/byte) |
|---|---:|---:|---:|
| Reducción de 3 840 elementos | 2 × 3 840 = 7 680 | 4 × (3 × 3 840 + 1) = 46 084 | 0,167 |
| Matmul de matrices 32×32 | 2 × 32³ = 65 536 | 4 × (3 × 32²) = 12 288 | 5,333 |
| Convolución de imagen 35×35 con filtro 4×4 y salida 32×32 | 2 × 32² × 4² = 32 768 | 4 × (35² + 4² + 32²) = 9 060 | 3,617 |

La intensidad ideal es `FLOPs útiles / bytes mínimos`. Bajo estas hipótesis, matmul ofrece unas 32 veces más trabajo aritmético por byte que la reducción. La malla 32×32 es la configuración del simulador, mientras que las dimensiones de las entradas vienen del código de cada carga.

El [simulador CUDA](c/src/malla_cuda.cu) usa `double` en el estado de la malla y procesa instrucciones y colas. La intensidad ideal de la tabla caracteriza las cargas fuente en FP32.

## Rendimiento útil con las corridas archivadas

Para cada fila se promedian 120 muestras del CSV. El rendimiento se calcula como `FLOPs útiles × 1 000 / media en ns` en MFLOP/s. Los FLOPs útiles corresponden a la carga fuente, por lo que la métrica expresa cuántas operaciones útiles se simulan por segundo.

E4 completo usa la columna `ejecucion_ns`. El tiempo de kernel usa `kernels_ns` para la variante CUDA base y `kernel_ns` para FPGA v2 y v3, de sus respectivos archivos de desglose. Cada tiempo se toma de su propia serie de muestras.

| Carga | Plataforma y variante | Intervalo | Media (ms) | Rendimiento útil (MFLOP/s) |
|---|---|---|---:|---:|
| Reducción | Jetson Nano CPU E2 | E4 completo | 31,023 | 0,2476 |
| Reducción | Jetson Nano CUDA base | E4 completo | 312,038 | 0,0246 |
| Reducción | Jetson Nano CUDA base | Kernels | 161,280 | 0,0476 |
| Reducción | KV260 CPU ARM | E4 completo | 72,126 | 0,1065 |
| Reducción | KV260 FPGA v2 | E4 completo | 240,948 | 0,0319 |
| Reducción | KV260 FPGA v2 | Kernel | 32,504 | 0,2363 |
| Reducción | KV260 FPGA v3 | E4 completo | 63,780 | 0,1204 |
| Reducción | KV260 FPGA v3 | Kernel | 32,492 | 0,2364 |
| Matmul | Jetson Nano CPU E2 | E4 completo | 52,630 | 1,2452 |
| Matmul | Jetson Nano CUDA base | E4 completo | 357,021 | 0,1836 |
| Matmul | Jetson Nano CUDA base | Kernels | 199,707 | 0,3282 |
| Matmul | KV260 CPU ARM | E4 completo | 116,903 | 0,5606 |
| Matmul | KV260 FPGA v2 | E4 completo | 132,285 | 0,4954 |
| Matmul | KV260 FPGA v2 | Kernel | 37,788 | 1,7343 |
| Matmul | KV260 FPGA v3 | E4 completo | 73,983 | 0,8858 |
| Matmul | KV260 FPGA v3 | Kernel | 37,798 | 1,7338 |
| Convolución | Jetson Nano CPU E2 | E4 completo | 43,610 | 0,7514 |
| Convolución | Jetson Nano CUDA base | E4 completo | 328,811 | 0,0997 |
| Convolución | Jetson Nano CUDA base | Kernels | 175,940 | 0,1862 |
| Convolución | KV260 CPU ARM | E4 completo | 86,835 | 0,3774 |
| Convolución | KV260 FPGA v2 | E4 completo | 121,071 | 0,2707 |
| Convolución | KV260 FPGA v2 | Kernel | 34,774 | 0,9423 |
| Convolución | KV260 FPGA v3 | E4 completo | 69,003 | 0,4749 |
| Convolución | KV260 FPGA v3 | Kernel | 34,779 | 0,9422 |

Fuentes de las mediciones: [CSV de Jetson](c/resultados_jetson/) (`*_32x32_CPU_E2.csv`, `*_32x32_GPU.csv` y `*_32x32_GPU_desglose.csv`) y [CSV de KV260](fpga/perfilado/) (`*_32x32_ARM.csv` y las series `*_32x32_FPGA_v2*.csv` y `*_32x32_FPGA_v3*.csv`).

En matmul sobre la KV260, la FPGA v3 acelera E4 en 1,58× frente al ARM (116,903 / 73,983). En esas corridas, E4 ocupa aproximadamente el 2,15 % del tiempo total en ARM. La media total pasa de 5 432,150 ms en ARM a 5 451,564 ms en FPGA v3, un aumento descriptivo del 0,36 %.

## Techos teóricos de referencia en FP64

El techo teórico para una intensidad `I` en FLOPs/byte se expresa como `min(P, B × I)`, con el pico FP64 `P` en GFLOP/s y el ancho de banda de referencia `B` en GB/s.

| Plataforma y alcance | Pico FP64 (GFLOP/s) | Ancho de banda teórico (GB/s) | Techo (GFLOP/s) | Cruce (FLOPs/byte) |
|---|---:|---:|---|---:|
| Jetson Nano GPU a 614,4 MHz, LPDDR4 compartida | 4,9 | 25,6 | `min(4,9, 25,6 × I)` | 0,191 |
| KV260 FPGA v2 a 100 MHz, dos interfaces AXI de 64 bits del IP | 1,1 | 1,6 | `min(1,1, 1,6 × I)` | 0,688 |

El cruce se calcula como `P / B`. La cifra de Jetson usa la frecuencia máxima del modo de prueba y el ancho de banda nominal de la memoria compartida. La cifra de KV260 usa el pico estimado del IP v2 y el límite de sus interfaces AXI. Los dos techos son referencias teóricas.

## Interpretación de los resultados de E4

- **Jetson Nano.** En la malla 32×32, E4 completo en CUDA base tarda entre 6,78 y 10,06 veces lo que tarda en la CPU de la misma placa. CUDA base registra entre 1,80 y 1,91 millones de ranuras de PE por segundo. El [bucle CUDA](c/src/malla_cuda.cu) realiza tres lanzamientos por ciclo simulado. Las ranuras incluyen instrucciones como `NOP` y representan el trabajo de simulación en una unidad distinta de los FLOPs. Los datos apuntan a un costo importante de orquestación.
- **KV260.** Según I2, en la malla 32×32 el kernel v2 alcanza entre el 94,8 % y el 95,4 % de su techo de 10 millones de ranuras/s. En los CSV, los kernels v2 y v3 difieren en menos de 0,02 ms para las tres cargas. E4 completo, en cambio, mejora entre 1,75 y 3,78 veces al pasar de v2 a v3. El desglose muestra una reducción en el empaquetado de 73,6–84,1 ms en v2 a 21,2–25,3 ms en v3. Frente al ARM, E4 completo con v3 se acelera entre 1,13 y 1,58 veces. Estos datos muestran que el costo fuera del kernel condiciona el beneficio de la aceleración.


## E4 con las variantes CUDA O1, O2 y O3

Los [CSV de Jetson](c/resultados_jetson/) de las variantes `GPU_O1`, `GPU_O2` y `GPU_O3` provienen del commit `b0b7f4c` de `feature/gpu-o1-o2-o3`, integrado en `develop`. Cada celda de tiempo es la media de `ejecucion_ns` en 120 corridas de la malla 32×32. El rendimiento de la última columna usa los FLOPs útiles de la carga y el tiempo de E4 completo de la mejor variante por carga.

| Carga | CPU E2 (ms) | CUDA base (ms) | CUDA O1 (ms) | CUDA O2 (ms) | CUDA O3 (ms) | Mejor variante (MFLOP/s útiles) |
|---|---:|---:|---:|---:|---:|---|
| Reducción | 31,023 | 312,038 | 50,586 | 50,156 | 50,760 | O2 · 0,1531 |
| Matmul | 52,630 | 357,021 | 75,702 | 74,856 | 74,903 | O2 · 0,8755 |
| Convolución | 43,610 | 328,811 | 55,949 | 65,858 | 65,160 | O1 · 0,5857 |

La mejor variante por carga acelera E4 entre 4,77× y 6,22× frente a CUDA base. Aun con esas mejoras, E4 en CUDA tarda entre 1,28× y 1,62× lo que tarda en CPU E2. En el flujo completo, la variante `GPU_O2_E2` registra medias de 896,054 ms en reducción, 1 230,385 ms en matmul y 1 083,464 ms en convolución. Eso equivale a una aceleración total de 2,96× a 3,27× frente a `CPU_E2`. La métrica total incluye etapas como E2 y E5, por lo que la aceleración del flujo corresponde a la configuración completa.

El [perfilado de Jetson](../Jetson_Readme.md) permite cuantificar qué parte de E4 en CUDA base corresponde a transferencias explícitas. En la malla 32×32, H2D más D2H suman entre 9,50 y 11,02 ms de media, aproximadamente el 3 % de E4. El contexto CUDA ocupa entre 139,50 y 144,60 ms y el intervalo de kernels entre 161,28 y 199,71 ms. El perfil mide tiempos de transferencia entre host y dispositivo.
