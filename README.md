# Machine Learning · UTB 2026-II

Actividades del curso de Machine Learning de la Universidad Tecnológica de Bolívar (segundo semestre de 2026): laboratorios, quiz, parciales de laboratorio y el proyecto final.

Cada actividad está en su propia carpeta, numerada en orden cronológico. Dentro de cada una hay:

- un documento **Quarto (`.qmd`)** con el código en Python y el análisis;
- el **PDF** que genera ese `.qmd`;
- los **datos** que usa (el `.qmd` los busca en su misma carpeta);
- cuando lo hay, el **enunciado** del examen como imagen (`enunciado_*.png`).

## Contenido

| # | Carpeta | Tipo | Tema | Datos |
|---|---------|------|------|-------|
| 01 | [`01_Lab_SVM_Deteccion_Fraude`](01_Lab_SVM_Deteccion_Fraude) | Laboratorio | Máquinas de soporte vectorial: margen, vectores de soporte, kernel lineal vs. RBF y elección de `C` para detectar fraude en transacciones con tarjeta | `transacciones_curso.csv` (500 transacciones) |
| 02 | [`02_Quiz_KMeans_Segmentacion_Clientes`](02_Quiz_KMeans_Segmentacion_Clientes) | Quiz | K-means con k = 2, 3 y 4, WCSS, silueta y PCA para segmentar clientes | `clientes_grupos.csv` |
| 03 | [`03_Parcial1_KMeans_Centroides_PCA`](03_Parcial1_KMeans_Centroides_PCA) | Parcial de laboratorio | K-means con centroides dados, efecto de no escalar, número de grupos y PCA en los clientes de un almacén | `clientes_almacen.csv` |
| 04 | [`04_Parcial2_Clasificacion_KNN_Arbol_RF_SVM`](04_Parcial2_Clasificacion_KNN_Arbol_RF_SVM) | Parcial de laboratorio | Clasificación de reclamos con KNN (sobreajuste con k = 1), árbol de decisión (Gini), bosque aleatorio (OOB) y extensión con SVM | `ML-IXQKH.csv` |
| 05 | [`05_Parcial3_Integrado_PCA_KMeans_KNN_Logistica`](05_Parcial3_Integrado_PCA_KMeans_KNN_Logistica) | Parcial de laboratorio | Ejercicio integrado: PCA, K-means con centroides dados y clasificación con KNN y regresión logística sobre los puntajes | `clientes_acp_kmeans_knn.csv` |
| 06 | [`06_Proyecto_Final_Hospitalizacion_VIH`](06_Proyecto_Final_Hospitalizacion_VIH) | Proyecto final | Predicción de la hospitalización en la notificación de VIH con datos de vigilancia del SIVIGILA (Colombia, 2018–2025) | `BD_2008_2025_unido_850.csv.gz` |

### Cómo distinguir los parciales

Los tres parciales se llamaban casi igual ("Parcial de laboratorio de aprendizaje automático"), así que aquí se nombran por número y por lo que evalúa cada uno:

- **Parcial 1** → aprendizaje **no supervisado**: K-means y PCA.
- **Parcial 2** → aprendizaje **supervisado**: KNN, árbol, bosque aleatorio y SVM.
- **Parcial 3** → **integrado**: reduce con PCA, agrupa con K-means y clasifica con KNN y regresión logística.

## Proyecto final

Trabajo en grupo de Didier Agamez, Angel Vega, Germán de Armas y Karla Barraza, con la tutoría de Jorge Luis Villalba Acevedo. Usa los microdatos públicos del evento 850 (VIH/SIDA) del SIVIGILA, del Instituto Nacional de Salud, para predecir si un caso notificado termina hospitalizado.

| Archivo | Qué es |
|---------|--------|
| `articulo_hospitalizacion_vih.qmd` / `.pdf` | Artículo completo con el código: preparación de datos, validación cruzada anidada, modelos supervisados (incluido XGBoost), análisis no supervisado, umbral por costos, equidad y un apéndice con LSTM |
| `presentacion_hospitalizacion_vih.pdf` | Diapositivas de la sustentación |
| `poster_hospitalizacion_vih.pdf` | Póster del proyecto |
| `ficha_tecnica_sivigila_evento850.pdf` | Ficha técnica de las variables de la fuente |
| `BD_2008_2025_unido_850.csv.gz` | Base unida de los archivos anuales del evento 850 (comprimida) |
| `qr_github.jpeg` | Código QR que apunta al repositorio |

## Cómo reproducir

Requisitos: [Quarto](https://quarto.org), Python 3 con Jupyter y una distribución de LaTeX (por ejemplo TinyTeX, `quarto install tinytex`) para generar los PDF.

```bash
pip install numpy pandas scipy matplotlib scikit-learn jupyter
# solo para el proyecto final:
pip install xgboost torch joblib

cd 04_Parcial2_Clasificacion_KNN_Arbol_RF_SVM
quarto render parcial2_clasificacion_knn_arbol_rf_svm.qmd
```

Cada documento se renderiza desde su propia carpeta, porque lee los datos con ruta relativa.

> El `.qmd` del proyecto final declara `referencias.bib` y `apa.csl` para la bibliografía; esos dos archivos no están en este repositorio, así que hay que añadirlos para renderizarlo tal cual.

## Autor

German Eduardo De Armas Castaño (T00068765) · Universidad Tecnológica de Bolívar.
