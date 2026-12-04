# Herramientas de Priorización de Filas de Atención

Catorce herramientas que convierten una lista de espera en una agenda auditable y optimizada: validar los datos, medir el daño de esperar, construir un índice de prioridad multicriterio, asignar cupos bajo restricciones de equidad, programar rutas de atención de múltiples pasos, simular y comparar disciplinas de fila, hacer backtesting contra el histórico, explorar los compromisos de la política y presentar el informe a la secretaría.

**Plan:** Pro o superior (feature `advanced_analysis`, categoría `queue_policy`). Cada herramienta recibe rutas de parquet más una configuración `policy_json` y devuelve un resultado JSON con estado, KPIs, un manifiesto de reproducibilidad y artefactos descargables.

**Privacidad por diseño (LGPD):** las herramientas rechazan identificadores directos — nombres, fechas de nacimiento, direcciones y CPF/CNS se rechazan por nombre de columna *o* por valor. Solo se aceptan ids de derivación seudonimizados.

**Ruta de rechazo:** una asignación que viola la tolerancia de equidad *y* empeora la situación de un grupo protegido respecto a la atención por orden de llegada se devuelve como `refused` con la auditoría adjunta — no debe desplegarse. La respuesta es revisar el presupuesto o la política, nunca relajar la tolerancia.

## Flujo de trabajo típico

```mermaid
flowchart LR
    A[validate_queue_data] --> B[estimate_waiting_hazard]
    B --> C[build_priority_index]
    C --> D[optimize_slot_allocation]
    D --> E[fairness_audit]
    E --> F[simulate_queue_policy / compare_policies]
    F --> G[backtest_policy]
    G --> H[build_policy_report]
    D -. pesos cuestionados .-> P[pareto_front]
```

1. `validate_queue_data` — el primer paso obligatorio; nada se ejecuta sobre datos inválidos
2. `estimate_waiting_hazard` — el daño de esperar, por derivación
3. `build_priority_index` — el puntaje MCDA, con análisis de sensibilidad a los pesos
4. `optimize_slot_allocation` — la agenda optimizada (con `fairness_audit` adjunta)
5. `simulate_queue_policy` / `compare_policies` — qué sucede bajo cada disciplina
6. `backtest_policy` — evaluación fuera de línea contra el registro histórico antes del despliegue
7. `build_policy_report` — el informe reproducible para la secretaría

Cuando las partes interesadas discrepan sobre los pesos, `pareto_front` muestra la superficie de compromiso en lugar de esconder una elección.

## Datos de entrada

Dos entradas, ambas en parquet:

- **Listado de derivaciones** — una fila por derivación pendiente: `referral_id` seudonimizado, `requested_procedure_code`, `municipality_code`, `clinician_priority_class` (1–5), `max_clinically_safe_wait_days`, atributos de cohorte (`age_band`, `sex`, `race_colour`, …), y opcionalmente `wait_so_far`, `severity_score`, `comorbidity_count`, `expected_health_gain`, `depends_on_referral_id` (precedencia de la ruta) y `harm_per_period` (riesgo proyectado por `estimate_waiting_hazard`).
- **Directorio de la red de servicios** — `facilities.parquet`, `eligibility.parquet`, `capacity.parquet` (cupos por establecimiento/procedimiento/período), `costs.parquet` opcional (costos unitarios SIGTAP) y `travel.parquet` (tiempos de traslado municipio→establecimiento).

Datos sintéticos tipo SUS (con semilla fija) para las tres líneas de atención (consultas, diagnósticos y tratamientos complejos) vienen incluidos con el toolkit, junto con notebooks ejecutables (`docs/examples/queue_policy/` en el repositorio de EpiDBot).

---

## validate_queue_data

Valida el listado de derivaciones y la red de servicios antes de cualquier priorización: contrato de datos (nombres/tipos de columnas), **tamizaje de privacidad**, calidad (duplicados, fechas imposibles, atributos de cohorte faltantes), cobertura de capacidad y deriva de las clases de prioridad frente a un período de referencia.

- Primer paso obligatorio — todas las demás herramientas se niegan a correr sobre datos inválidos.
- Reporta errores (bloqueantes), advertencias (informativas) y lo que imputó; el bloque de deriva de la distribución de clases es la salvaguarda contra la **inflación de prioridades** una vez que la clase empieza a determinar el acceso.

```
Valide /data/public/queue/referrals.parquet contra la red en /data/public/queue/network
```

## estimate_waiting_hazard

Estima el daño de esperar más tiempo con un modelo de supervivencia de **riesgos en competencia** por causa específica (Cox por evento, incidencia acumulada de Aalen–Johansen): para cada derivación pendiente, el daño sanitario esperado de un período adicional de espera y de superar su espera máxima segura.

- Se entrena sobre un registro histórico de listas de espera (`waitlist.parquet`); reporta concordancia por causa.
- `harm` alimenta el índice de prioridad y el objetivo de asignación.

## build_priority_index

Construye el puntaje de prioridad multicriterio (MCDA): criterios, pesos (iguales, ROC, swing, AHP con razón de consistencia, muestreo Dirichlet) y un método (suma ponderada, MAUT, TOPSIS, VIKOR, PROMETHEE).

- Cada puntaje viene con **análisis de sensibilidad a inversiones de ranking** (qué tan estable es el top-100 ante cambios plausibles de pesos) y **contribuciones de Shapley** exactas por criterio vía `explain_priority_decision`.
- Los conjuntos de pesos se registran con su procedencia (autor, método, parámetros) — cada ejecución de optimización referencia el id de su conjunto de pesos.

## explain_priority_decision

Explica la decisión de prioridad de una derivación: contribuciones de Shapley exactas por criterio, el contrafactual de capacidad ("¿cuándo sería atendida esta derivación con N cupos extra?") y las versiones de política/conjunto de pesos detrás de la decisión. Pensado para el punto de atención y para las apelaciones.

## optimize_slot_allocation

Optimiza la asignación de derivaciones a cupos (establecimiento, período) — una MILP indexada en el tiempo sobre HiGHS (modelo exacto por derivación, modelo agrupado/agregado para filas grandes, alternativa heurística de respaldo) que minimiza un objetivo ponderado: tiempo de espera, espera ponderada por urgencia, daño de esperar, traslado, costo, productividad.

- Las restricciones de equidad (razón máx/mín de espera entre grupos protegidos) se imponen **dentro del modelo** con restricciones lazy y una reparación por intercambios neutra en capacidad; el resultado trae una `fairness_audit` automática y la **ruta de rechazo**.
- Se admiten un tope de presupuesto (costos SIGTAP) y cadenas de dependencia (precedencias con tiempos de anticipación).
- Reporta KPIs por clase de prioridad (espera media/p90, cumplimiento de metas), brecha de optimalidad y un manifiesto de reproducibilidad.

## fairness_audit

Audita la equidad de cualquier asignación entre grupos protegidos: razón máx–mín de espera, Gini, razón de cumplimiento de metas (impacto dispar), tablas por grupo y cruzadas por clase, con las tolerancias configuradas. Se ejecuta automáticamente dentro de `optimize_slot_allocation`; también puede usarse de forma independiente sobre cualquier asignación.

## robust_allocation

Asignación robusta/estocástica bajo incertidumbre de demanda y ausencias: programación estocástica de dos etapas y una variante robusta mín–máx, reportando el **precio de la robustez** — cuánta espera esperada cuesta la cobertura.

## capacity_requirement

El problema inverso: los cupos mínimos por establecimiento/procedimiento/período que cumplen las metas de espera por clase a un nivel de servicio dado (estimación de colas en estado estacionario + confirmación por despeje del backlog). Úselo para convertir "necesitamos atender a los pacientes más rápido" en un número de cupos por semana.

## optimize_pathway

Programa rutas de atención de múltiples pasos (imagen → procesamiento del resultado → consulta → procedimiento) con precedencias y tiempos de anticipación: MILP exacta, horizonte móvil o la heurística de prioridad multi-etapa. **Cero violaciones de precedencia por construcción** — el resultado diagnóstico siempre está disponible antes de la consulta que lo requiere — verificado en 10 000 instancias aleatorias. Los pasos opcionales se omiten definitivamente; un paso con sustitutos es una elección, nunca una omisión.

## simulate_queue_policy

Simula la fila bajo una disciplina nominal (`fcfs`, `static_class`, `accumulating`, `mcda`, `optimised`, `hybrid`) con llegadas estocásticas (estimadas a partir de la instantánea, con un multiplicador de choque de demanda), ausencias, cancelaciones, desplazamiento por emergencias e indisponibilidades de capacidad.

- Reporta **esperas controlables por la política** por clase, cumplimiento de metas, utilización, horas extra, trayectoria del backlog e inanición — y lee el régimen de carga (ρ incluyendo el backlog) antes de recomendar una disciplina.
- Bajo sobrecarga sostenida, las prioridades fuertemente acumulativas inflan la espera de *todas* las clases; las disciplinas estática/híbrida protegen a la clase más alta.

## compare_policies

Compara las seis disciplinas frente a frente sobre demanda idéntica con semilla fija (replicaciones): una tabla de esperas media/mediana/p90 y cumplimiento por clase, utilización, brecha entre clases, proporción de meses con inanición y backlog — más **verificaciones de aceptación**: la optimizada supera a FCFS en las dos clases más altas y la política dinámica no presenta inanición en ≥ 95 % de los meses.

## backtest_policy

Evaluación fuera de línea contra el registro histórico de la lista de espera **antes** del despliegue: repetición (replay) de la política registrada, estimaciones doblemente robustas / IPW con intervalos de confianza bootstrap cuando el registro trae propensiones de asignación, o de lo contrario un contrafactual basado en simulación, debidamente documentado. Nunca una estimación puntual sin intervalo.

## pareto_front

Explora los pesos de los objetivos de la política con NSGA-II y devuelve el conjunto no dominado sobre cuatro objetivos (espera media, costo total, brecha de equidad, daño esperado), el hipervolumen y los candidatos a punto de rodilla — rodillas confirmadas con el solver exacto sobre la fila completa. Elija un punto por **preferencia explícita** (filtros y ordenamiento con `preference_json`); los pesos elegidos realimentan `optimize_slot_allocation`.

## build_policy_report

El informe reproducible para una secretaría de salud, en una sola ejecución: estado y régimen actuales, la comparación de las seis disciplinas, una disciplina recomendada a partir de los datos, las ganancias esperadas de la asignación optimizada frente a FCFS, la auditoría de equidad, la envolvente de sensibilidad y los riesgos de implementación — en markdown con figuras.

## Prerrequisitos de gobernanza

La [lista de verificación de preparación para la implementación](https://github.com/Deeplearn-PeD/EpiDBot/blob/main/docs/queue-policy-readiness-checklist.md) en el repositorio de EpiDBot enumera los prerrequisitos organizacionales (pesos aprobados por comité con procedencia, monitoreo de la inflación de prioridades, ruta de apelación, piloto en modo sombra y revisión mensual de equidad) que el software no puede verificar. Cada ejecución registra huellas de las entradas, versión de la política, id del conjunto de pesos, semilla y estado del solver, de modo que cada decisión es reproducible a partir de (entradas, configuración, semilla).
