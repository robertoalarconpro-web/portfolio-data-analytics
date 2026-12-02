# portfolio-data-analytics
Mi primer repositorio Google Data Analytics
# Portfolio de Análisis de Datos

Bienvenido a mi portfolio de análisis de datos. Aquí reúno proyectos prácticos centrados en la auditoría, limpieza, análisis exploratorio, visualización y toma de decisiones basada en datos.

## Proyectos

| # | Proyecto | Herramientas | Enfoque principal | Carpeta |
| :--- | :--- | :--- | :--- | :--- |
| 01 | **Bellabeat Leaf — Hábitos de Actividad y Sueño** | Microsoft Excel | Limpieza de datos, estadísticas descriptivas, tablas dinámicas, correlación y recomendaciones de producto | [01-bellabeat-leaf-excel](./01-bellabeat-leaf-excel) |

## Metodología de trabajo
En cada estudio sigo un flujo ordenado:
- **Entender el negocio:** definir la pregunta clave y el objetivo de decisión.
- **Auditar y limpiar:** detectar errores de formato, duplicados, valores atípicos o días sin registro antes de calcular métricas.
- **Analizar y visualizar:** contrastar promedios, patrones temporales y relaciones con gráficos claros.
- **Recomendar con rigor:** traducir los números en acciones concretas y declarar explícitamente las limitaciones de los datos.
# Caso de Estudio: Estrategia de Producto y Marketing para Bellabeat Leaf

**Producto foco:** Bellabeat Leaf  
**Herramienta:** Microsoft Excel  
**Dataset:** *FitBit Fitness Tracker Data* (Mobius / Kaggle, bloque `4.12.16-5.12.16`)

## 1. Objetivo de negocio
Analizar patrones de actividad física, sedentarismo y sueño en usuarios de *wearables* para proponer recomendaciones de producto y comunicación enfocadas en **Bellabeat Leaf**.

## 2. Limpieza y auditoría de datos
- **Formato regional:** Corrección de separadores decimales y fechas en importación desde entorno en español.
- **`dailyActivity_merged`:** 0 duplicados, 0 celdas en blanco, **33 usuarios únicos** y exclusión de **77 filas con `TotalSteps = 0`** para analizar días de uso activo (**863 registros válidos**).
- **`sleepDay_merged`:** Eliminación de **3 filas duplicadas**, 0 celdas en blanco, **24 usuarios únicos** y **410 registros limpios**.
- **Variables creadas:** `DiaSemana`, `TotalMinutosActivos` y `MinutosDespiertoEnCama`.

## 3. Hallazgos principales
- **Actividad y sedentarismo:** Promedio de **8.319,39 pasos**, **2.361,30 calorías**, **955,75 min sedentarios** (~15,9 h) y **23,02 min muy activos**. Los picos de pasos se dan el **martes** (`8.949`) y **sábado** (`8.947`), el mínimo de pasos el **domingo** (`7.627`) y el mayor sedentarismo el **lunes** (`990,48` min).
- **Sueño:** Promedio de **419,17 min dormidos** (~6,99 h), **458,48 min en cama** y **39,31 min despierto en cama**. El **jueves** registra menos sueño (`401,30` min) y el **domingo** concentra más tiempo despierto en cama (`50,76` min).
- **Correlación:** Correlación positiva moderada entre pasos diarios y calorías quemadas (**`r = 0,535`**).

## 4. Visualizaciones
*(Asegúrate de que las imágenes estén en esta misma carpeta o ajusta la ruta si las guardas en una subcarpeta como `imagenes/`)*

- ![Promedio de pasos diarios por día de la semana](./pasos-por-dia.png)
- ![Duración del sueño vs minutos despierto en la cama](./sueno-vs-despierto.png)
- ![Correlación positiva: Pasos diarios vs Calorías quemadas](./correlacion-pasos-calorias.png)

## 5. Recomendaciones para Bellabeat Leaf
1. **Recordatorios de movimiento** enfocados en **lunes** y **domingos** para romper el sedentarismo y levantar el volumen de pasos.
2. **Rutinas de desconexión el domingo por la noche** en la app de Leaf para reducir los ~51 minutos de vigilia en cama antes de empezar la semana.
3. **Metas semanales flexibles** centradas en constancia y progreso real frente a objetivos rígidos.

## 6. Limitaciones
- Muestra reducida (33 usuarios en actividad y 24 en sueño) durante 31 días, sin datos demográficos.
- Datos procedentes de dispositivos Fitbit (no directamente de Bellabeat Leaf) y sujetos a estimación de sensores y hábitos de uso.
- Exclusión de 77 días con 0 pasos para no sesgar los días activos.
