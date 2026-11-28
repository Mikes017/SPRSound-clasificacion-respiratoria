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

## Resultados principales (F1 macro, %)

| Modelo | Validación cruzada por paciente | Prueba oficial intra (niños ya vistos) | Prueba oficial inter (niños nuevos) |
|---|---|---|---|
| Gradient Boosting (ajuste anidado) | 78.0 | 74.8 | **69.3** |
| XGBoost (ajuste anidado) | 74.2 | 74.0 | 63.9 |
| Regresión logística (ajuste anidado) | 75.9 | 72.7 | 61.6 |

- **Fuga de datos:** con ventanas de 250 ms traslapadas y repartidas al azar, un random forest sube de 57 % a 66 % sin
  aprender nada nuevo. En la prueba oficial, conocer al niño vale de 5 a 12 puntos.
- **Las sibilancias se reconocen bien con niños nuevos (F1 ≈ 75 %); los crepitantes no (F1 30–40 %).** Ése es el reto
  principal.
- **Toda la energía útil del audio está por debajo de ~1 kHz**, aunque está muestreado a 8 kHz.
- La regresión logística con una regla de decisión elegida en el bucle interno llega a 78.9 % en validación, a la par
  del mejor ensamble, y es interpretable.

El detalle, las figuras y la discusión están en el notebook (sección 11, Conclusiones).

## Cómo correrlo

1. Descargar el dataset de https://github.com/SJTU-YONGFU-RESEARCH-GRP/SPRSound y dejarlo, descomprimido, como
   `SPRSound-main/` junto al notebook.
2. Python 3 con `numpy`, `pandas`, `scipy`, `matplotlib`, `scikit-learn`, `xgboost` y `shap`.
3. Correr el notebook completo (alrededor de una hora). Las partes lentas guardan su avance en `_cache/`; si se
   interrumpe, al volver a correrlo sigue donde se quedó.

## Datos

Zhang et al. (2022), *SPRSound: Open-Source SJTU Paediatric Respiratory Sound Database*, IEEE TBioCAS 16(5): 867–881.
Licencia CC BY 4.0.
