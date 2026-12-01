# GP-S · Caso integrador Bebidas del Maipo S.A.

Repositorio del grupo 7 para el caso integrador del curso **Gestión de Producción de Bienes y Servicios** (Universidad de Santiago de Chile). Reúne los datos del caso, el código de cada entrega y los resultados que genera.

## Integrantes

Úrsula Urrutia · Camilo Ascencio · Álvaro Cortés · Juan José Ogaz

Profesores: Luis Rojo · Sebastián Dávila · Cristian Durán

## El caso

**Bebidas del Maipo S.A. (BdM)** es una embotelladora regional con planta en Cerrillos (Región Metropolitana). Produce tres familias de bebidas (néctar de durazno, cítrico de limón y funcional de berries), cada una en tres formatos (0,5, 1,5 y 3,0 L), para un total de 9 SKU activos. Abastece dos centros de distribución propios, dos cadenas de supermercados con contrato de nivel de servicio y un canal mayorista.

El proceso tiene dos etapas en serie: una única mezcladora de jarabe y dos líneas de envasado dedicadas por formato (L1 para 0,5 L y L2 para 1,5 y 3,0 L). Entre familias distintas hay limpiezas CIP cuyo tiempo depende de la secuencia.

El caso es un solo proyecto que se construye por capas: lo que se concluye en una entrega es dato de entrada de la siguiente. Los datos vienen de un ERP real y no están limpios, por lo que identificar y tratar sus anomalías es parte del trabajo.

## Entregas

| Entrega | Tema | Estado |
|---|---|---|
| 1 | Calidad y pronóstico | Entregada (21/10/2026); código corregido según la retroalimentación del 04/11/2026 |
| 2 | Planificación de producción e inventario | Terminada: cuaderno, resultados e informe |
| Final | Secuenciamiento e integración | Pendiente |

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `datos/` | Datos crudos del caso en CSV (no se modifican; toda transformación ocurre en el código). El diccionario de datos está en la sección 5 del enunciado |
| `Entrega1_BdM_v2.ipynb` | Cuaderno de la Entrega 1: calidad, limpieza de la demanda, pronóstico y traspasos a la Entrega 2 |
| `Entrega2_BdM.ipynb` | Cuaderno de la Entrega 2: puente con los traspasos de la E1, modelo de *lot-sizing* capacitado multiproducto (§7.1), resolución, verificador independiente, política de referencia, sensibilidad, cuadro de mando, pregunta de decisión (§7.2) y programa congelado de la semana 12 (§7.3) |
| `resultados/` | Salida de la Entrega 1: tablas, figuras y los traspasos `traspaso_C1` a `traspaso_C4b` que lee la Entrega 2 |
| `resultados_E2/` | Salida de la Entrega 2 (ver la tabla de abajo) |
| `requirements.txt` | Versiones fijadas de las librerías (Python 3.13, Google Colab) |
| `Enunciado.pdf` | Enunciado del caso |
| `Informe_Entrega1_BdM_Grupo_7.pdf` | Informe de la Entrega 1 |
| `Informe_Entrega2_BdM_Grupo_7.pdf` | Informe de la Entrega 2 |

### Archivos de `resultados_E2/`

| Archivo | Contenido | Sección del informe |
|---|---|---|
| `bitacora_datos_E2.csv`, `comprobaciones_puente.csv`, `config_puente.json` | Revisión de los datos y de los traspasos de la E1 (con su hash) | Introducción |
| `datos_sku.csv`, `datos_sku_semana.csv`, `datos_capacidad.csv`, `datos_preparaciones.csv`, `matriz_cip_envasado_*.csv`, `pedidos_firmes_semana12_detalle.csv` | Parámetros del modelo, tal como entran al solver | Parte A |
| `stock_seguridad.csv`, `horas_extra_parteA.csv`, `inventario_terminal.csv`, `comprobaciones_parteA.csv`, `plan_modelo_parteA.csv` | Elementos 4 a 8 y las comprobaciones de cada uno | Parte A, elementos 4 a 8 |
| `corridas_MIP.csv` | Cada corrida del solver: estado, objetivo, cota, brecha, tiempo, límite, semilla e hilos | Parte B.1 y reproducibilidad |
| `plan_MIP_cajas_envasadas.csv`, `plan_referencia_cajas_envasadas.csv`, `comparacion_MIP_vs_referencia.csv` | Plan del MIP, plan lote por lote y su comparación | Parte B.1 y B.2 (Tabla 6) |
| `sensibilidad.csv` | Ocho escenarios: costo total y desglose, inventario medio, atraso y horas extra | Parte B.3 (Tabla 7) |
| `cuadro_mando*.csv` | Indicadores, costo desglosado, utilización y horas extra por semana | Parte B.4 (Tabla 8 y Figura 1) |
| `decision_costos_marginales.csv`, `decision_precios_sombra.csv` | Costos marginales por caja y precios sombra de la capacidad | Parte B.5 (Tabla 9) |
| `programa_semana12_congelado.csv`, `preparacion_semana12_supuesta.csv` | Programa congelado de la semana 12 y horas de preparación supuestas | Parte C (Tabla 10) |
| `config_modelo_E2.json` | Decisiones del modelo, parámetros, versiones y resultado | Reproducibilidad |

## Cómo reproducir los resultados

### En Google Colab

1. Abrir el cuaderno de la entrega (`Entrega1_BdM_v2.ipynb` o `Entrega2_BdM.ipynb`).
2. Ir a **Entorno de ejecución → Desconectar y borrar entorno de ejecución** y luego a **Entorno de ejecución → Ejecutar todo**. Reiniciar no basta: la carpeta `GP-S` de una ejecución anterior queda en la sesión y el cuaderno no vuelve a clonar el repositorio.
3. El cuaderno clona este repositorio, lee los datos de `GP-S/datos` (y, en la Entrega 2, los traspasos de `GP-S/resultados`) y escribe su carpeta de resultados.

### En local, con un solo comando

El cuaderno busca los datos en `GP-S/datos`, relativo a la carpeta desde la que se ejecuta. Por eso se ejecuta desde la carpeta que **contiene** al repositorio, no desde dentro de él:

```bash
git clone https://github.com/camiloascencio-hash/GP-S.git
pip install -r GP-S/requirements.txt nbconvert ipykernel
cp GP-S/Entrega2_BdM.ipynb .
jupyter nbconvert --to notebook --execute Entrega2_BdM.ipynb --output Entrega2_BdM_ejecutado.ipynb --ExecutePreprocessor.timeout=-1
```

El último comando ejecuta el cuaderno completo y deja los resultados en `resultados_E2/`, junto al cuaderno ejecutado.

### Tiempo de ejecución

El cuaderno de la Entrega 2 tarda cerca de una hora en Colab. Resuelve el modelo diez veces:

- el modelo completo, con un límite de 600 s; en Colab cerró en unos 6 minutos;
- la detección del fin de horizonte, en segundos;
- ocho escenarios de sensibilidad, con un límite de 300 s cada uno.

### Determinismo

- **Entrega 1:** determinista, con semilla `20260923`. Los parámetros y versiones de la ejecución quedan en `resultados/config_ejecucion.json`.
- **Entrega 2:** solver HiGHS 1.15.1 a través de PuLP 2.9.0, con semilla `2026`, un hilo y tolerancia de brecha de 150.000 CLP.
  - **Modelo completo y detección del fin de horizonte:** se detienen al alcanzar la tolerancia, así que dan el mismo plan en cualquier equipo.
  - **Escenarios de sensibilidad:** se detienen por tiempo (300 s). En un equipo más rápido o más lento su costo puede variar, dentro de la brecha que registra `corridas_MIP.csv` (entre 0,05 % y 0,36 % del costo total).

### Comprobaciones automáticas

El cuaderno verifica los datos de entrada, los traspasos de la E1 (con su hash) y cada elemento del modelo. Si una comprobación falla, la ejecución se detiene con un mensaje `FALLÓ: …`.

El verificador independiente recalcula cada plan desde cero, sin leer variables del solver, y detiene la ejecución si el plan no cumple alguna restricción.

## Criterios del proyecto

- **Trazabilidad.** Cada cifra, tabla y figura de los informes se puede rastrear hasta un archivo de `resultados/` o `resultados_E2/`.
- **Sin fuga de datos.** Los datos de prueba no se usan para ajustar ni para elegir modelos.
- **Verificación independiente.** En la Entrega 2, cada plan se recalcula desde cero, sin el solver, y se comprueban todas sus restricciones antes de usarlo.
- **Parámetros en un solo lugar.** Los costos, capacidades, horizonte y decisiones del modelo están en el diccionario `CONFIG` y en las celdas de parámetros de cada elemento, y se guardan en `config_modelo_E2.json`.

## Uso de Inteligencia Artificial

Se usó un asistente de IA (Claude, de Anthropic) como apoyo en la programación, la estructura del código y la redacción. Las decisiones de modelado, los supuestos y las conclusiones son del grupo, que ejecutó el código y responde por todo lo entregado. El detalle está en la declaración de cada informe.
