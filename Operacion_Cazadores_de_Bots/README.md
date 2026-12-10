# Operación Cazadores de Bots

Proyecto final de **Aplicaciones de Minería de Datos** (CETYS Universidad, 2026).
Competencia de Kaggle en tres etapas para detectar granjas de bots y fraude en una red social.

**Equipo Backyardigans:** Linette Romina Acosta Mendoza · Juan Pablo Cárdenas de Dios ·
Eric Isaac Rendon Gonzalez · Diego Angel Esteban Salinas · Christopher Dael Sandez Curro

📄 **Reporte técnico:** [Reporte_CasoUso_EquipoBackyardigans.pdf](Reporte_CasoUso_EquipoBackyardigans.pdf)

## Resultados

| Etapa | Macro F1 (Kaggle) | Leaderboard | Validación |
|---|---|---|---|
| 1. Limpieza y auditoría | 1.00000 | N/A | 🟢 LUZ VERDE en `validador_p1.py` |
| 2. Feature engineering | 0.70219 público / 0.68056 privado | 4.º | 🟡 Zona baseline |
| 3. Análisis de grafos | 1.00000 | 5.º | Intervención óptima, 0 VIPs afectados |

**Hallazgo principal:** la infraestructura compartida delata a la red aunque las métricas
individuales parezcan humanas. 80 de las 240 cuentas operan desde solo 3 IPs y los 10
cabecillas comparten tarjeta en dos anillos de 5. Suspender a los 10 cabecillas y bloquear
las 3 IPs neutraliza el 100 % del flujo de la granja sin tocar a ningún VIP.

![Red multiplex por roles](Etapa3_Grafos_Multiplex/red_multiplex_roles_p3.png)

## Estructura

```
Operacion_Cazadores_de_Bots/
├── Reporte_CasoUso_EquipoBackyardigans.pdf
├── Etapa1_Limpieza_Auditoria/
│   ├── Etapa1_Limpieza_Auditoria.ipynb    # notebook final
│   ├── validador_p1.py                    # validador oficial
│   ├── raw_perfiles_usuarios.csv          # datos crudos
│   ├── raw_actividad_logs.json            # datos crudos
│   ├── sample_submission_p1.csv
│   ├── maestro_usuarios_limpio.csv        # salida: 1,000 usuarios, 0 nulos
│   ├── red_interacciones_limpia.csv       # salida: 14,384 aristas
│   ├── submission_p1.csv                  # envío a Kaggle (1,250 filas)
│   └── kaggle_submission_p1.png           # evidencia del puntaje
├── Etapa2_Feature_Engineering/
│   ├── Etapa2_Feature_Engineering.ipynb   # notebook final
│   ├── caja_negra_p2.py                   # modelo fijo oficial
│   ├── train_p2.csv · test_p2.csv · sample_submission_p2.csv
│   └── submission_p2.csv                  # generado por el notebook
└── Etapa3_Grafos_Multiplex/
    ├── Etapa3_Grafos_Multiplex.ipynb      # notebook final
    ├── simulador_negocio_p3.py            # simulador oficial
    ├── perfiles_p3.csv · interacciones_p3.csv · sample_submission_p3.csv
    ├── submission_p3.csv                  # envío a Kaggle (240 filas)
    └── red_multiplex_roles_p3.png         # visualización de la red
```

## Reproducir

Cada etapa es independiente: abre el notebook desde su carpeta y ejecuta todas las celdas.

```bash
pip install pandas numpy scikit-learn matplotlib networkx jupyter
cd Etapa1_Limpieza_Auditoria && jupyter nbconvert --to notebook --execute --inplace Etapa1_Limpieza_Auditoria.ipynb
```

- **Etapa 1:** reproduce exactamente los archivos limpios y termina con 🟢 LUZ VERDE.
- **Etapa 2:** la Caja Negra es una `LogisticRegression(max_iter=300)` sin escalamiento que
  no alcanza a converger, así que el CV local cambia un poco según la versión de
  scikit-learn. En el entorno original (Colab) dio **0.6844 (± 0.0239)**, que es el valor del
  reporte. Con scikit-learn 1.8 da 0.6786 (± 0.0278).
- **Etapa 3:** reproduce exactamente `submission_p3.csv` y el veredicto del simulador
  (*intervención quirúrgica óptima*).

## Técnicas

`pandas` · `json_normalize` · imputación por mediana/moda · encoding ordinal y one-hot ·
variables cíclicas sin/cos · `log1p` · K-Means + silhouette · `networkx.MultiDiGraph` ·
slicing de capas · PageRank · coeficiente de clustering · betweenness
