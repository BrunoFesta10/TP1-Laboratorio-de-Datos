# Predicción de pasajeros de colectivo

Trabajo en grupo para la materia Laboratorio de Datos (Licenciatura en Ciencias de Datos, UBA, 2024).

Con datos de SUBE, miramos cómo se usa el transporte público en Argentina y armamos un modelo que estima cuántos pasajeros lleva por día la línea 9 a partir de los pasajeros de otras cinco líneas.

![Pasajeros reales y estimados de la línea 9](img/prediccion_linea_9.png)

## Qué hicimos

- **Limpieza y exploración:** uso por día, mes y medio de transporte entre 2020 y 2023, con el efecto de la pandemia, las vacaciones, los feriados y los paros.
- **Modelos:** regresión lineal con cinco líneas al azar, regresión lineal con líneas elegidas por su recorrido y regresión Ridge con interacciones. Los comparamos con validación cruzada.
- **Resultado:** ganó la regresión lineal con las líneas 20, 28, 67, 128 y 164. En los días que dejamos afuera para probarla, tuvo un R² de 0,96.

## Cómo correrlo

1. Descargá el repositorio y descomprimí `Datasets.rar` en la misma carpeta que el notebook.
2. Instalá las librerías: `pip install -r requirements.txt`
3. Abrí `TP1 Labo.ipynb` con Jupyter y corré todas las celdas.

## Datos

Los viajes salen de los [datos abiertos de SUBE](https://datos.gob.ar/dataset/transporte-sube---cantidad-transacciones-usos-por-fecha).

## Herramientas

Python, pandas, NumPy, seaborn, Matplotlib y scikit-learn.
