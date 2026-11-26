# EP4 — Auditoría FinOps de la telemetría de AndysMotors

Cuarto y último hito de consultoría SRE para AndysMotors (ADY1103). Continúa
sobre la infraestructura de `../infra/` (EP2) y la observabilidad gestionada
en Amazon CloudWatch (EP3: Log Group `/andysmotors/plataformas`, alarma
`AndysMotors-Agenda-Silenciosa`, tópico SNS `andysmotors-alertas`, dashboards
`AndysMotors-Infraestructura` y `AndysMotors-Negocio`).

## Qué hay en cada carpeta

| Carpeta | Qué resuelve | Indicador de logro |
|---|---|---|
| `metrics/` | Script Node.js (AWS SDK v3) que publica 3 métricas de negocio en el namespace propio `AndysMotors/Negocio`, con batching y dimensiones de baja cardinalidad | IL 4.1 (ítem 1 de la pauta) |
| `tagging/` | Taxonomía de etiquetas (4 claves obligatorias + 1 propia), script de aplicación masiva, auditoría por CLI y política preventiva (Tag Policy/SCP) | IL 4.2 (ítem 2) |
| `costos/` | Gráfico AWS/Usage + Metric Math, equivalente de Cost Explorer, inventario de costos con precios de lista y 3 hallazgos cuantificados en USD | IL 4.1 (ítem 3) |
| `pricing-calculator/` | Guía para modelar los Escenarios A (propuesto) y B (optimizado) en calculator.aws, con tabla comparativa y % de ahorro | IL 4.1 · IL 4.3 (ítem 4) |
| `alarma-presupuesto/` | Alarma de costo sobre Metric Math + SNS, con el umbral derivado matemáticamente del Escenario B, y script para provocar el desvío de evidencia | IL 4.3 (ítem 5) |

## Orden de ejecución recomendado

1. `metrics/` → correr el script y capturar HTTP 200 + gráfico en CloudWatch.
2. `tagging/` → `aplicar-tags.sh`, validar en cada consola, `auditar-tags.sh`.
3. `costos/` → construir el gráfico de `metric-math-costo.md` y documentar el
   inventario (ya viene con los cálculos hechos; solo falta la captura).
4. `pricing-calculator/` → generar las estimaciones A y B en calculator.aws.
5. `alarma-presupuesto/` → `crear-alarma-sns.sh` (confirmar el correo),
   después `provocar-desvio.sh`, y capturar el estado `ALARM` + el correo.
6. Con las 5 carpetas con evidencia, completar el informe Word ya redactado
   en `informe/Informe_EP4_AndysMotors.docx` (9 secciones según el
   instrumento de evaluación): reemplazar cada bloque "Placeholder de
   evidencia" por la captura real correspondiente y completar el nombre del
   estudiante y la fecha de entrega en la portada.
7. Construir la presentación ejecutiva (≤ 8 láminas) a partir del informe.

## Informe ejecutivo (`informe/`)

`informe/Informe_EP4_AndysMotors.docx`: documento Word con las 9 secciones
exigidas (Introducción y Estado del Arte, Contexto de la Empresa,
Instrumentación, Etiquetado y Gobernanza, Análisis Financiero, Proyección y
Optimización, Monitoreo Activo de Costos, Conclusión, Bibliografía APA) más
la Declaración de uso de IA al inicio, redactado a partir del contenido de
las 5 carpetas anteriores. Contiene bloques explícitos de "Placeholder de
evidencia" en los puntos donde la pauta exige una captura real (HTTP 200,
gráficos de CloudWatch, Tag Editor, consola de cada servicio, salida de CLI,
estimaciones de Pricing Calculator, estado ALARM y correo SNS): estos son los
únicos pendientes para dejar el informe listo para entregar.

## Declaración de uso de IA (insumo para el informe)

Herramienta: Claude (Anthropic), modalidad conversacional. Propósito:
análisis del instrumento de evaluación EP4, comparación contra el repositorio
del curso (`asanchezo-duoc/ADY1103-Activities`), diseño y redacción del
script Node.js de métricas, de la taxonomía de etiquetado y sus scripts de
aplicación/auditoría, del análisis de costos (incluida la verificación de
precios de lista vigentes en aws.amazon.com/cloudwatch/pricing), de las
guías de AWS Pricing Calculator y de la alarma de presupuesto con su
derivación de umbral. La ejecución de los comandos contra la cuenta real de
AWS Academy, la confirmación de la suscripción SNS y la captura de toda la
evidencia fueron realizadas por el estudiante en su propia sesión.
