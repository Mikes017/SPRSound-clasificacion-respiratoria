# Clasificación de sonidos respiratorios en niños (SPRSound)

Clasificamos cada **evento respiratorio** de la base SPRSound en tres clases: **Normal**, **Continuo** (Wheeze, Rhonchi,
Stridor) y **Discontinuo** (Fine y Coarse Crackle). La evaluación es siempre **por paciente**: un niño nunca está a la
vez en entrenamiento y prueba.

## Qué hay aquí

| Archivo | Qué es |
|---|---|
| `SPRSound_proyecto.ipynb` | el notebook completo, ya ejecutado: EDA, fuga de datos, modelos simples, ensambles, ajuste anidado, interpretación, subgrupos, prueba oficial y conclusiones |
| `SPRSound_proyecto.html` | el mismo notebook como página web: se abre en cualquier navegador, sin instalar nada (incluye figuras y audios) |
| `figuras/` | todas las figuras en PNG |

## Cómo correrlo

1. Descargar el dataset de https://github.com/SJTU-YONGFU-RESEARCH-GRP/SPRSound y dejarlo, descomprimido, como
   `SPRSound-main/` junto al notebook.
2. Python 3 con `numpy`, `pandas`, `scipy`, `matplotlib`, `scikit-learn`, `xgboost` y `shap`.
3. Correr el notebook completo (alrededor de una hora). Las partes lentas guardan su avance en `_cache/`; si se
   interrumpe, al volver a correrlo sigue donde se quedó.

## Datos

Zhang et al. (2022), *SPRSound: Open-Source SJTU Paediatric Respiratory Sound Database*, IEEE TBioCAS 16(5): 867–881.
Licencia CC BY 4.0.
