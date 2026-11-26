# Comparación A vs. B y porcentaje de ahorro

Tabla por componente exigida por la pauta (sección 6 del informe). Cifras de
referencia (precios de lista); **reemplazar por los totales exactos que
entregue AWS Pricing Calculator** una vez generadas ambas estimaciones
(`escenario-A.md`, `escenario-B.md`).

| Componente | Escenario A (USD/mes) | Escenario B (USD/mes) | Ahorro (USD/mes) | Ahorro (%) |
|---|---|---|---|---|
| Métricas personalizadas | 177,00 | 5,10 | 171,90 | 97,1 % |
| Solicitudes a la API | 1.545,20 | 2,96 | 1.542,24 | 99,8 % |
| Ingesta de logs | 672,50 | 132,50 | 540,00 | 80,3 % |
| Almacenamiento de logs | 486,00 (mes 12, creciente) | 3,78 (constante) | 482,22 (y creciendo) | ≈ 99,2 % (mes 12) |
| Dashboards | 15,00 | 0,00 | 15,00 | 100 % |
| Alarmas | 3,00 | 0,00 | 3,00 | 100 % |
| **Total** | **≈ 2.898,70** | **≈ 144,34** | **≈ 2.754,36** | **≈ 95,0 %** |

## Lectura para la gerencia

- El Escenario A, tal como lo propuso desarrollo, costaría a AndysMotors
  **cerca de USD 2.900 al mes** solo en observabilidad — y ese número
  **sigue subiendo cada mes** porque los logs nunca expiran.
- El Escenario B optimizado llega a una observabilidad **igual de efectiva**
  (misma capacidad de detectar `agenda_silenciosa`, `gateway_lento` u otras
  fallas de negocio, ver tabla de justificación en `escenario-B.md`) por
  **cerca de USD 144 al mes, de forma estable** — sin crecer con el tiempo.
- El ahorro de ≈ 95 % no es "hacer menos observabilidad": es eliminar
  cardinalidad, frecuencia y retención que no aportaban señal, manteniendo
  intactos los SLO definidos en la EP1.

## Checklist de evidencia para el informe (sección 6)

- [ ] Enlace público o PDF de la estimación A
- [ ] Enlace público o PDF de la estimación B
- [ ] Esta tabla comparativa, con los totales **exactos** de ambas estimaciones (no solo la aproximación de este archivo)
- [ ] Párrafo de justificación citando la tabla de `escenario-B.md` (SLO/Error Budget de la EP1)
