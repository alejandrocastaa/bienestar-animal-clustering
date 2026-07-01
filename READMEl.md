# Evaluación del bienestar animal y desempeño productivo mediante Machine Learning

Un enfoque de aprendizaje híbrido por granjas — Ingeniería de Ciencia de Datos

## Descripción

Análisis de indicadores de bienestar animal (BA) y parámetros productivos en dos granjas porcinas (Uniporc y Trenque), con el objetivo de identificar y caracterizar perfiles de cerdas según su condición de bienestar y su desempeño biológico, para detectar grupos críticos o de alta eficiencia que orienten decisiones de manejo.

El análisis se hizo por separado para cada granja, ya que sus lecturas y contextos son distintos: Uniporc se abordó desde un enfoque multidimensional (bienestar + producción), y Trenque desde un enfoque más estructural (bienestar + ambiente/infraestructura).

## Estructura del repositorio

```
bienestar-animal-clustering/
├── README.md
└── semillero.ipynb
```

El notebook contiene el análisis completo de ambas granjas.

## Datos

Los datos provienen de registros de bienestar animal y producción de dos granjas porcinas. **No se incluyen en este repositorio por ser información confidencial.** El notebook está documentado de forma que el flujo de trabajo (limpieza, reducción de dimensionalidad, clustering, validación) se puede seguir y replicar con datos propios de estructura similar.

## Tratamiento de datos

- Variables ordinales/nominales de bienestar animal: imputación por moda.
- Variables cuantitativas productivas: imputación por mediana.
- Reducción de dimensionalidad para datos mixtos:
  - **MCA** sobre variables cualitativas y ordinales de bienestar, para extraer patrones sin asumir linealidad.
  - **PCA** sobre las 14 variables productivas continuas de Uniporc.

## Clustering y validación

Se evaluó de forma conjunta el método del codo (inercia SSW), el coeficiente de Silueta, Davies-Bouldin y Calinski-Harabasz para determinar el número óptimo de clústeres en cada granja.

- **Uniporc (k=3):** coeficiente de Silueta de 0.4289. Agrupación basada en balance bio-productivo.
- **Trenque (k=2):** coeficiente de Silueta de 0.6087. Fronteras muy bien definidas, ligadas a la infraestructura de la granja.

Para validar visualmente los clústeres se usó t-SNE en 3D, proyectando los componentes de alta dimensionalidad en un espacio interpretable. Los grupos resultantes muestran alta cohesión y prácticamente ninguna superposición.

## Perfiles de clúster — Uniporc (k=3)

- **Clúster 0 — "Línea base en jaula" (87 cerdas):** alta eficiencia, lechones pesados al destete, menor mortalidad (7.37%). El contacto continuo con la jaula individual genera presencia leve de llagas en los hombros.
- **Clúster 1 — "Crítico en corral" (20 cerdas):** cerdas en corral colectivo, gestación temprana. Productividad colapsada, heridas corporales severas (1.00) y cojeras (0.25). Conflicto social agudo entre animales.
- **Clúster 2 — "Premium hiperprolífico" (17 cerdas):** máximo de nacidos totales (17.99) y destetados (15.11), en corrales/maternidad avanzada.

## Perfiles de clúster — Trenque (k=2)

- **Clúster 0 — "Gestación general" (30 cerdas):** cerdas en jaulas (Galpón 3 / Sala 5). Buen estado de aplomos (0 cojeras) pero con algo de suciedad corporal.
- **Clúster 1 — "Maternidad activa" (10 cerdas):** 100% ubicadas en Sala 1 (lactancia temprana). Ambiente fresco (17.8°C), pero con severidad notable en llagas de hombros (0.50) y cojeras (0.20) por decúbito prolongado sobre piso duro.

## Validación supervisada

Para comprobar la consistencia de las fronteras encontradas por el clustering, se entrenó un `DecisionTreeClassifier` (profundidad=3) para predecir la etiqueta de clúster a partir de las variables originales. El modelo alcanzó precisión, recall y F1-score de 1.00 en train, validation y test para ambas granjas — lo que confirma que los perfiles son matemáticamente consistentes y perfectamente separables en el espacio original.

A partir de la importancia de variables (Gini importance) del árbol se identificaron los indicadores de bienestar y producción que más influyen en la separación de los grupos.

## Conclusiones

La separación por granja evitó sesgos: Uniporc discrimina principalmente por éxito biológico y salud, mientras que Trenque lo hace por logística, etapa fisiológica y confort del animal.

- **Uniporc:** se recomienda intervenir con urgencia los corrales colectivos en gestación temprana, para mitigar las interacciones agresivas que anulan la productividad (Clúster 1).
- **Trenque:** se recomienda mejorar el confort o acolchamiento del piso en las parideras de la Sala 1 de Maternidad, para reducir la severidad de llagas en hombros observada en las cerdas lactantes.

## Herramientas

Python, Pandas, Scikit-learn (PCA, t-SNE, DecisionTreeClassifier), MCA. Métricas de validación: coeficiente de Silueta, Davies-Bouldin, Calinski-Harabasz, Gini importance.

## Autor

Henry Alejandro Castañeda Pereira — Ingeniería de Ciencia de Datos
