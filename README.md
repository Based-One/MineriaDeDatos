# Minería de Datos — Portafolio

**Diego Angel Esteban Salinas** · Aplicaciones de Minería de Datos · CETYS Universidad, Ensenada · 2026

Trabajos de clase, tareas y proyecto final del curso, ordenados por unidad
(misma estructura que el repositorio del curso, [mricardo89/data-mining](https://github.com/mricardo89/data-mining)).

## Proyecto final destacado

### [Operación Cazadores de Bots](Operacion_Cazadores_de_Bots/)
Competencia de Kaggle en 3 etapas para detectar granjas de bots y fraude en una red social:

| Etapa | Tema | Resultado |
|---|---|---|
| 1 | Limpieza, auditoría e integración de datos | Macro F1 = **1.00000** · 🟢 LUZ VERDE en el validador |
| 2 | Feature engineering para un modelo Caja Negra | Macro F1 = **0.70219** (público) · 4.º lugar |
| 3 | Grafo multiplex (social, IP, tarjeta) y plan de intervención | Macro F1 = **1.00000** · 5.º lugar · 0 VIPs afectados |

Incluye el [reporte técnico en PDF](Operacion_Cazadores_de_Bots/Reporte_CasoUso_EquipoBackyardigans.pdf).

## Contenido por unidad

### [Unit-II](Unit-II/) — Exploración, limpieza y geometría de datos
| # | Notebook | Tema |
|---|---|---|
| 01 | [DirtyWork](Unit-II/01-DirtyWork.ipynb) | Primer contacto con datos sucios |
| 02 | [Test_Entorno](Unit-II/02-Test_Entorno.ipynb) | Verificación del entorno |
| 03 | [Titanic_Interrogatorio](Unit-II/03-Titanic_Interrogatorio.ipynb) | Estadística descriptiva y dispersión |
| 04 | [Titanic_Sumarizacion](Unit-II/04-Titanic_Sumarizacion.ipynb) | Asimetría, curtosis y otras técnicas de sumarización |
| 05 | [PlayStore](Unit-II/05-PlayStore.ipynb) | Quirófano de datos: nulos y tipos |
| 06 | [PlayStore_Parser](Unit-II/06-PlayStore_Parser.ipynb) | Parser y purga de registros |
| 07 | [PlayStore_Ingenieria](Unit-II/07-PlayStore_Ingenieria.ipynb) | Unidades mezcladas e ingeniería de columnas |
| 08 | [DataGeometry_1](Unit-II/08-DataGeometry_1.ipynb) | El problema de la escala |
| 09 | [DataGeometry_2](Unit-II/09-DataGeometry_2.ipynb) | Transformación logarítmica |
| 10 | [DataGeometry_3](Unit-II/10-DataGeometry_3.ipynb) | Transformaciones no lineales y reducción de dimensión |
| 11 | [Homework_DataGeometry_2](Unit-II/11-Homework_DataGeometry_2.ipynb) | Tarea: escalamiento y discretización |

### [Unit-III](Unit-III/) — Modelo multidimensional, OLAP y feature engineering
| # | Archivo | Tema |
|---|---|---|
| 01 | [MultidimensionalModel](Unit-III/01-MultidimensionalModel.ipynb) | Construcción del espacio multidimensional |
| 02 | [MultidimensionalModel_2](Unit-III/02-MultidimensionalModel_2.ipynb) | Distancias entre usuarios |
| 03 | [EsquemaEstrella_SegmentacionesDentales](Unit-III/03-EsquemaEstrella_SegmentacionesDentales.ipynb) | Diseño de esquema estrella |
| 04 | [OLAP_operations_exercise](Unit-III/04-OLAP_operations_exercise.ipynb) | Operaciones OLAP sobre Spotify 2024 |
| 05 | [Investigación datos complejos](Unit-III/05-Investigacion_Datos_Complejos_Modelo_Multidimensional.md) | Imágenes, texto y grafos como vectores |
| 06 | [Scouting_Geometrico](Unit-III/06-Scouting_Geometrico.ipynb) | Feature engineering con datos de futbolistas |

### [Unit-IV](Unit-IV/) — Reglas de asociación
| # | Notebook | Tema |
|---|---|---|
| 01 | [Assoc_rules_classwork](Unit-IV/01-Assoc_rules_classwork.ipynb) | Combos para una cafetería (soporte, confianza, lift) |
| 02 | [Assoc_rules_direction_classwork](Unit-IV/02-Assoc_rules_direction_classwork.ipynb) | Dirección de las reglas: motor de recomendación |
| 03 | [Constraints_workclass](Unit-IV/03-Constraints_workclass.ipynb) | Minería sujeta a restricciones logísticas |

### [Unit-V](Unit-V/) — Clustering
| # | Archivo | Tema |
|---|---|---|
| 01 | [Logistica_Baja_California](Unit-V/01-Logistica_Baja_California.ipynb) | Clustering geoespacial |
| 02 | [Metodos_Clusterizacion](Unit-V/02-Metodos_Clusterizacion.ipynb) | Exposición: Agglomerative Clustering |
| 03 | [Exposicion_Metodos_Clusterizacion](Unit-V/03-Exposicion_Metodos_Clusterizacion.png) | Lámina de la exposición |

### [Unit-VI](Unit-VI/) — Grafos y redes
| # | Notebook | Tema |
|---|---|---|
| 01 | [Analista_de_Vuelos_y_Choque_de_Memoria](Unit-VI/01-Analista_de_Vuelos_y_Choque_de_Memoria.ipynb) | Matriz vs lista de adyacencia |
| 02 | [Graph_Extraction](Unit-VI/02-Graph_Extraction.ipynb) | Red de co-ocurrencia de productos |
| 03 | [Deteccion_Fraude_Influencers](Unit-VI/03-Deteccion_Fraude_Influencers.ipynb) | Detección de fraude en influencers |
| 04 | [Granja_de_Trolls](Unit-VI/04-Granja_de_Trolls.ipynb) | Grafo multiplex |

### [Extras](Extras/)
- [iRSA.py](Extras/iRSA.py) — Factorización de Fermat para romper RSA con primos cercanos (reto de CTF).

## Cómo ejecutar

```bash
pip install pandas numpy scikit-learn matplotlib seaborn networkx mlxtend jupyter
jupyter lab
```

Cada notebook lee sus datos con rutas relativas a su carpeta (`datasets/…`) o desde el
repositorio del curso por URL.
