# Análisis de naturaleza computacional (I3)

El análisis cubre la reducción, la multiplicación de matrices y la convolución. Los conteos salen de [`operaciones.c`](operaciones/operaciones.c) y el rendimiento se calcula a partir de las corridas archivadas de la malla 32×32.

## Intensidad aritmética del algoritmo fuente

Cada suma o multiplicación en punto flotante cuenta como un FLOP. El tráfico mínimo supone una lectura de cada elemento de entrada y una escritura de cada elemento de salida, con 4 bytes por dato (`float`). En la reducción, tanto el vector `c` como el escalar `result` se consideran salidas, y se supone que los valores de `c` pueden reutilizarse para acumular la suma. La inicialización de los bancos queda fuera del cálculo.

| Carga | FLOPs útiles | Bytes mínimos de datos | Intensidad ideal (FLOPs/byte) |
|---|---:|---:|---:|
| Reducción de 3 840 elementos | 2 × 3 840 = 7 680 | 4 × (3 × 3 840 + 1) = 46 084 | 0,167 |
| Matmul de matrices 32×32 | 2 × 32³ = 65 536 | 4 × (3 × 32²) = 12 288 | 5,333 |
| Convolución de imagen 35×35 con filtro 4×4 y salida 32×32 | 2 × 32² × 4² = 32 768 | 4 × (35² + 4² + 32²) = 9 060 | 3,617 |

La intensidad ideal es `FLOPs útiles / bytes mínimos`. Bajo estas hipótesis, matmul ofrece unas 32 veces más trabajo aritmético por byte que la reducción. La malla 32×32 es la configuración del simulador, mientras que las dimensiones de las entradas vienen del código de cada carga.

Para ubicar E4 en un roofline hay que calcular la intensidad con el tráfico en el nivel de memoria de interés. El [simulador CUDA](c/src/malla_cuda.cu) usa `double` en el estado de la malla y maneja también instrucciones y colas. La tabla anterior caracteriza el algoritmo fuente en FP32. El tráfico del simulador y el techo de cómputo deben corresponder a la implementación y precisión que se perfilen.

## Rendimiento útil con las corridas archivadas

Para cada fila se promedian 120 muestras del CSV. El rendimiento se calcula como `FLOPs útiles × 1 000 / media en ns` en MFLOP/s. Los FLOPs útiles corresponden a la carga fuente, por lo que la métrica expresa cuántas operaciones útiles se simulan por segundo.

E4 completo usa la columna `ejecucion_ns`. El tiempo de kernel usa `kernels_ns` para la variante CUDA base y `kernel_ns` para FPGA v3, de sus respectivos archivos de desglose. Cada tiempo se toma de su propia serie de muestras.

| Carga | Plataforma y variante | Intervalo | Media (ms) | Rendimiento útil (MFLOP/s) |
|---|---|---|---:|---:|
| Reducción | Jetson Nano CPU E2 | E4 completo | 31,023 | 0,2476 |
| Reducción | Jetson Nano CUDA base | E4 completo | 312,038 | 0,0246 |
| Reducción | Jetson Nano CUDA base | Kernels | 161,280 | 0,0476 |
| Reducción | KV260 CPU ARM | E4 completo | 72,126 | 0,1065 |
| Reducción | KV260 FPGA v3 | E4 completo | 63,780 | 0,1204 |
| Reducción | KV260 FPGA v3 | Kernel | 32,492 | 0,2364 |
| Matmul | Jetson Nano CPU E2 | E4 completo | 52,630 | 1,2452 |
| Matmul | Jetson Nano CUDA base | E4 completo | 357,021 | 0,1836 |
| Matmul | Jetson Nano CUDA base | Kernels | 199,707 | 0,3282 |
| Matmul | KV260 CPU ARM | E4 completo | 116,903 | 0,5606 |
| Matmul | KV260 FPGA v3 | E4 completo | 73,983 | 0,8858 |
| Matmul | KV260 FPGA v3 | Kernel | 37,798 | 1,7338 |
| Convolución | Jetson Nano CPU E2 | E4 completo | 43,610 | 0,7514 |
| Convolución | Jetson Nano CUDA base | E4 completo | 328,811 | 0,0997 |
| Convolución | Jetson Nano CUDA base | Kernels | 175,940 | 0,1862 |
| Convolución | KV260 CPU ARM | E4 completo | 86,835 | 0,3774 |
| Convolución | KV260 FPGA v3 | E4 completo | 69,003 | 0,4749 |
| Convolución | KV260 FPGA v3 | Kernel | 34,779 | 0,9422 |

Fuentes de las mediciones: [CSV de Jetson](c/resultados_jetson/) (`*_32x32_CPU_E2.csv`, `*_32x32_GPU.csv` y `*_32x32_GPU_desglose.csv`) y [CSV de KV260](fpga/perfilado/) (`*_32x32_ARM.csv`, `*_32x32_FPGA_v3.csv` y `*_32x32_FPGA_v3_desglose.csv`).

En matmul sobre la KV260, la FPGA v3 acelera E4 en 1,58× frente al ARM (116,903 / 73,983). En esas corridas, E4 ocupa aproximadamente el 2,15 % del tiempo total en ARM. La media total pasa de 5 432,150 ms en ARM a 5 451,564 ms en FPGA v3, un aumento descriptivo del 0,36 %.

## Datos para completar el roofline

Para cada plataforma, el límite del modelo es `min(pico de cómputo, ancho de banda sostenido × intensidad aritmética)`. Con el pico en GFLOP/s y el ancho de banda en GB/s, el producto da GFLOP/s. El punto de cruce queda en `pico de cómputo / ancho de banda sostenido`, en FLOPs/byte.

- Usar los tiempos de E4 por número de hilos de I1 para los puntos de CPU.
- Incorporar los techos de cómputo y las mediciones de ancho de banda de I2 para las plataformas y precisiones de las corridas.
- Medir los bytes leídos y escritos por E4 en el nivel de memoria elegido y usar el mismo intervalo para contar el trabajo y medir el tiempo. Comparar el punto obtenido con ambos techos para evaluar si domina el límite de memoria o el de cómputo.
