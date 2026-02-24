# RSI Trend Flow – Optimizado para BTCUSD M5

**RSI Trend Flow** es un sistema de trading algorítmico de alta precisión diseñado para capitalizar tendencias fuertes mediante la identificación de retrocesos (pullbacks). Además, este EA utiliza un Stop Loss estricto y una gestión de riesgo dinámica por operación.

Aunque el algoritmo es lo suficientemente versátil para cualquier activo volátil (Oro, Nasdaq, Pares Mayores), sus parámetros predeterminados han sido ajustados y optimizados específicamente para Bitcoin (BTCUSD) en el gráfico de 5 minutos (M5), aprovechando la volatilidad cripto para capturar movimientos rápidos. Sin embargo, se puede optimizar para cualquier activo y para cualquier temporalidad.

---

## Cómo Funciona

* **Identificación de Tendencia:** Utiliza un cruce de dos EMAs (Medias Móviles Exponenciales) para determinar la dirección dominante. Si la EMA de corto plazo cruza de abajo hacia arriba a la EMA de largo plazo, es una señal de compra. Para el comportamiento contrario, es una señal de venta.
* **Entrada en Retroceso:** Espera a que el RSI alcance niveles de sobreventa (para compras) o sobrecompra (para ventas) dentro de la tendencia, asegurando un mejor precio de entrada.
* **Filtros Inteligentes:** Incluye filtros avanzados como evitar comprar cerca del ATH u operar en una zona lejana al último cruce de EMA para asegurar un mejor precio.
* **Salidas Dinámicas:** Asegura ganancias usando Trailing Stop y Break Even basados en la volatilidad (ATR).

---

## Características Principales

* **Sin Martingala / Sin Grid:** Cada operación tiene un Stop Loss único.
* **Gestión de Riesgo Automática:** Calcula el lotaje automáticamente basado en el porcentaje de riesgo que definas (ej. 1% por operación).
* **Adaptado a Volatilidad:** SL y TP son dinámicos, calculados usando el indicador ATR.

---

## Guía de Parámetros

### 1. Ajustes Generales

| Parámetro | Descripción |
| --- | --- |
| **Numero Mágico** | Identificador único de las operaciones. Cámbialo si usas el EA en varios gráficos del mismo par. |
| **Barras EMA Larga** | Periodo para definir la tendencia principal (Por defecto: 10). |
| **Barras EMA Corta** | Periodo rápido para los cruces (Por defecto: 5). |
| **Volumen por Defecto** | Lotaje de respaldo si el cálculo automático falla o el riesgo es 0. |

### 2. Ajustes de Compra (Long)

| Parámetro | Descripción |
| --- | --- |
| **Activación RSI Compra** | Valor del RSI bajo el cual el robot busca comprar (Zona de Sobreventa). |
| **Lejanía con ATH (%)** | Evita comprar si el precio está demasiado cerca del Máximo Histórico, previniendo compras en techos absolutos. |
| **Lejanía con Último Cruce EMA** | Distancia mínima requerida desde el último cambio de tendencia para confirmar su fuerza. |

### 3. Ajustes de Venta (Short)

| Parámetro | Descripción |
| --- | --- |
| **Activación RSI Venta** | Valor del RSI sobre el cual el robot busca vender (Zona de Sobrecompra). |
| **Lejanía con Último Cruce EMA** | Distancia mínima requerida desde el cruce bajista para validar la entrada. |

### 4. Gestión y Salida

| Parámetro | Descripción |
| --- | --- |
| **Activar Stop Loss** | Coloca un SL fijo basado en la estructura del mercado (Mínimos/Máximos recientes). |
| **Activar Trailing Stop** | Mueve el SL a favor de la tendencia para asegurar ganancias. |
| **Activar Break Even** | Mueve el SL al precio de entrada tras alcanzar cierto beneficio. |
| **Activar Take Profit** | Establece un objetivo de ganancia fijo. |
| **Activar Cruce EMA** | Cierra la operación inmediatamente si las EMAs se cruzan en contra (Cambio de tendencia). |
| **Multiplicador ATR desde Extremo** | Define qué tan lejos se coloca el SL inicial respecto al último Mínimo/Máximo reciente. |
| **Multiplicadores Trailing / Break Even** | Sensibilidad del seguimiento basada en ATR. |
| **Ratio RR** | Relación Riesgo/Beneficio para calcular el Take Profit. |
| **Riesgo por Operación (%)** | Porcentaje del saldo a arriesgar en una sola operación. Si pones 1.0, el EA calcula el lote para que solo pierdas el 1% si toca el SL. |

---

## Recomendaciones

1. Si quieres utilizar un riesgo bajo por operación (1%-2%), recomiendo tener mínimo 2000 USD en tu cuenta de trading. Si la operación es más riesgosa que lo señalado por el usuario, no se ejecutará.
2. Si quieres utilizar otro activo diferente y en otra temporalidad diferente, recomiendo realizar un backtesting optimizando los parámetros del robot antes mencionados.