# 🚦 Detección de señales de tráfico circulares con YOLO11

Proyecto piloto de **visión artificial**: un modelo de detección de objetos entrenado con muy pocos datos (54 imágenes) que localiza señales de tráfico circulares en fotos y en vídeo real de conducción urbana por Madrid.

![Detección en calle](demo_calle.gif)

![Detección en túnel](demo_tunel.gif)

---

## 🎯 Objetivo

Comprobar si un modelo ligero, entrenado con un dataset pequeño y sin GPU, es capaz de detectar señales de tráfico en condiciones reales: calles con mucho contexto visual, distintos tamaños de señal y la iluminación artificial de los túneles.

**Posible aplicación:** automatizar el **inventario de señalización vertical** a partir de vídeo grabado desde un vehículo, una tarea habitual en los contratos de conservación y explotación de carreteras.

## 🛠️ Flujo de trabajo

| Paso | Herramienta | Descripción |
|------|-------------|-------------|
| 1. Anotación | [CVAT](https://www.cvat.ai/) | Etiquetado manual de las señales circulares (clase `senal`) en 54 fotografías |
| 2. Entrenamiento | [Ultralytics YOLO11](https://docs.ultralytics.com/) + Google Colab | Entrenamiento de un modelo de detección, solo con CPU |
| 3. Validación | Ultralytics | Inferencia con `best.pt` sobre fotos nuevas, no usadas en el entrenamiento |
| 4. Prueba en vídeo | Ultralytics | Inferencia sobre un vídeo de 1 minuto grabado con cámara GoPro en el centro de Madrid |

## 📊 Resultados

| Métrica | Valor |
|---------|-------|
| mAP50 | **[completar]** |
| mAP50-95 | **[completar]** |
| Precisión | **[completar]** |
| Recall | **[completar]** |
| Épocas | **[completar]** |

![Curvas de entrenamiento](results.png)

**En el vídeo:**
- Detecta señales en la calle con confianzas de **0,91 a 0,96**, incluso con varias señales en la misma imagen.
- Funciona bajo la luz amarilla de los túneles: el límite de velocidad de 30 se detecta con una confianza de **0,94**.

## 🔍 Limitaciones y lecciones aprendidas

- Con solo 54 imágenes, el modelo generaliza sorprendentemente bien, pero falla más con poca luz, a contraluz y con señales lejanas.
- Aparecen algunas detecciones con baja confianza (en torno a 0,3). Subir el umbral de confianza las elimina, a costa de perder alguna señal real.
- Los errores del modelo indican exactamente qué datos faltan en el dataset. Ese es el punto de partida para la siguiente versión.

## 🚀 Próximos pasos

- [ ] Ampliar el dataset a 150–300 imágenes, con más escenas nocturnas, de contraluz y de túneles
- [ ] Comparar la versión 1 con la versión 2 usando las mismas métricas
- [ ] Clasificar el tipo de señal (prohibición, obligación, límite de velocidad...), no solo detectarla
- [ ] Georreferenciar las detecciones con el GPS del vídeo para generar un inventario en SIG (ArcGIS Pro / QGIS)

## 📁 Contenido del repositorio

| Archivo | Descripción |
|---------|-------------|
| `entrenamiento.ipynb` | Notebook de Google Colab con el entrenamiento y la inferencia |
| `results.png` | Curvas de entrenamiento generadas por Ultralytics |
| `demo_calle.gif`, `demo_tunel.gif` | Fragmentos del vídeo con las detecciones |

## 👤 Autor

**Juan Camilo Baracaldo** · Ingeniero ambiental · Analista GIS
[LinkedIn](https://www.linkedin.com/in/juan-camilo-baracaldo/)
