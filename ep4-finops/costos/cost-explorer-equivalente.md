# Cost Explorer: configuración equivalente (no disponible en Learner Lab)

AWS Academy Learner Lab **deshabilita la consola de Billing y Cost Explorer**
para las cuentas de estudiante (restricción documentada explícitamente en el
enunciado de la EP4). Esta sección documenta la configuración que se usaría
en una **cuenta real** para aislar el gasto de observabilidad de AndysMotors,
como pide la sección 5 del informe.

## Evidencia de la restricción en Learner Lab

Captura a incluir en el informe: la consola de **Billing and Cost Management**
mostrando el mensaje de acceso restringido / la opción deshabilitada para el
rol del estudiante (o, si la cuenta ni siquiera muestra el enlace, un
screenshot del panel principal de AWS Academy donde no aparece "Billing"
entre los servicios accesibles).

## Configuración que se usaría en una cuenta real

| Parámetro de Cost Explorer | Valor propuesto | Por qué |
|---|---|---|
| **Granularidad** | Diaria (no mensual) | Permite correlacionar un pico de costo con un cambio puntual (por ejemplo, un despliegue que subió la frecuencia de métricas) |
| **Agrupar por (Group by)** | Etiqueta `CentroDeCostos` (dimensión principal), luego `Plataforma` | Responde directamente la pregunta de la gerencia: "qué parte corresponde a observabilidad" (`CC-OBSERVABILIDAD`) vs. al resto del negocio |
| **Filtro de servicio** | `Amazon CloudWatch` únicamente | Aísla el costo de la telemetría del resto del gasto de AndysMotors (EC2, RDS, etc.) |
| **Filtro de etiqueta** | `Proyecto = andys-motors` | Excluye cualquier otro proyecto que comparta la cuenta |
| **Tipo de gráfico** | Barras apiladas por `CentroDeCostos`, con una línea de tendencia de 7 días | Para distinguir un costo puntual de una tendencia sostenida (que es justamente el síntoma que reportó la gerencia de Finanzas) |
| **Informe guardado (Saved report)** | `AndysMotors - Costo de Observabilidad` | Para que la revisión mensual (ver sección 8.3 del informe) sea un informe reutilizable, no una consulta manual cada vez |
| **Cost Allocation Tags requeridas** | `Entorno`, `Responsable`, `CentroDeCostos`, `Proyecto`, `Plataforma` (activadas según `../tagging/tag-policy.json`, sección C) | Sin activarlas, Cost Explorer no puede agrupar por ninguna de ellas |

## Qué reemplaza esto en el Learner Lab

Como no hay Cost Explorer, el "costo observado" de esta auditoría se
construye con **AWS/Usage + Metric Math** (ver `metric-math-costo.md`), que
sí está disponible en cualquier cuenta, incluida la del laboratorio. La
diferencia conceptual: Metric Math aquí aproxima el costo de **una sola
dimensión** (las llamadas a `PutMetricData`), mientras que Cost Explorer en
una cuenta real agregaría **todas** las dimensiones de costo de CloudWatch
(métricas, logs, dashboards, alarmas) ya facturadas, por etiqueta.
