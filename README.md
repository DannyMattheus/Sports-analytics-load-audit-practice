# Auditoría Semanal de Carga y Sprints (SQLite + Python)

> **Nota de transparencia:** Este es un ejercicio **guiado de práctica** desarrollado mientras fortalezco mis habilidades en análisis de datos deportivos (SQL y visualización). La estructura de las consultas y el borrador de la gráfica contaron con apoyo de IA como herramienta de aprendizaje.

## Objetivo
Auditar una semana simulada de entrenamiento (6 sesiones) para calcular la carga interna percibida (**sRPE**), la densidad de sprints por hora y detectar qué sesiones disparan alertas de fatiga o sobrecarga.

## Herramientas utilizadas
* **SQLite / Beekeeper Studio:** Creación de base de datos, carga de datos, consultas con CTE (`WITH`) y reglas de control con `CASE WHEN`.
* **Excel (`.xlsx`):** Exportación de resultados para visualización.
* **Python (`pandas` + `matplotlib`):** Generación de la gráfica resumen.

## Visualización de resultados
![Auditoría Semanal de Carga (sRPE) vs. Densidad de Sprints](Sport%20Data%20Grafico.png)

## Hallazgos clave
* **Carga total semanal (`sRPE`):** `2,585` (promedio por sesión: `430.83`).
* **Pico de carga total:** **Jueves (`Match_Sim`)** con `sRPE = 810` (`RPE 9`, `7.8 km`).
* **Pico neuromuscular (anomalía):** **Miércoles (`Strength_Speed`)** lidera la densidad con `21.6 sprints/h` pese a registrar la segunda menor distancia (`2.9 km`).
* **Regla de control (`ALERTA` si `RPE >= 8` o `sRPE > promedio`):**
  * **Thu (`Match_Sim`):** ALERTA por carga y RPE alto.
  * **Wed (`Strength_Speed`):** ALERTA por RPE alto (`8`) y densidad de sprints.
  * **Tue (`Tactical_Ball`):** ALERTA solo por superar el promedio de `sRPE` (`450` vs. `430.83`), no por fatiga extrema (`RPE 6`, `7.2 sprints/h`).

## Limitaciones del dataset y próximos pasos
* Al ser un ejercicio práctico, faltan variables fisiológicas y de contexto (frecuencia cardíaca máxima, calidad de sueño, historial de lesiones e individualización por jugador).
* Próxima mejora: separar la regla de alerta en `ALERTA_VOLUMEN` vs. `ALERTA_RPE` para evitar falsos positivos como el del martes, y rehacer la gráfica sin superposición de etiquetas.

## Archivos en este repositorio
* `README.md` — Documentación, nota de transparencia, hallazgos y consultas SQL.
* `Sport Data Grafico.png` — Gráfica resumen de carga (`sRPE`) y densidad de sprints.
* `Sport Data query_3-2026-12-26_82558.xlsx` — Exportación de carga y sprints por hora.
* `Sport Data query_4-2026-12-26_82621.xlsx` — Exportación con regla de control (`status_flag`).
  

## Consultas SQL utilizadas

### Query #3 — Carga subjetiva (sRPE) y densidad de sprints
```sql
-- Carga subjetiva total (sRPE) / Densidad de sprints --
SELECT
    day,
    sport_focus,
    (duration_min * rpe_1_10) AS srpe,
    ROUND(sprints / (duration_min / 60.0), 2) AS sprints_per_hour
FROM sessions_week
ORDER BY srpe DESC;
```

### Query #4 — Detección de anomalías / Regla de control
```sql
-- Detección de anomalías / Regla de control --
WITH calc AS (
    SELECT
        day,
        sport_focus,
        rpe_1_10,
        distance_km,
        (duration_min * rpe_1_10) AS srpe,
        ROUND(sprints / (duration_min / 60.0), 2) AS sprints_per_hour
    FROM sessions_week
)
SELECT
    *,
    CASE
        WHEN rpe_1_10 >= 8 OR srpe > (SELECT AVG(srpe) FROM calc) THEN 'ALERTA'
        ELSE 'OK'
    END AS status_flag
FROM calc
ORDER BY srpe DESC;

