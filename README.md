# Telecom X: análisis de evasión de clientes - Parte 2
3er Challenge de ONE Oracle

## Informe Analítico: Factores Clave en la Cancelación de Clientes

### Hallazgos Principales

#### Factores Críticos Identificados
1. **Variables con Mayor Impacto**:
   - *Tiempo de contrato*: Clientess con menor antigüedad muestran mayor propensión a cancelar
   - *Servicios adicionales*: Clientes sin servicios complementarios (como seguridad online) tienen mayor tasa de bajas
   - *Método de pago*: Ciertas formas de pago se asocian con mayor retención

2. **Patrones Detectados**:
   - Relación inversa entre valor mensual y cancelación
   - Efecto significativo de variables técnicas (velocidad de internet, tipo de conexión)

#### Rendimiento de Modelos
| Modelo               | Recall | Precisión | AUC  |
|----------------------|--------|-----------|------|
| RandomForest         | 85%    | 86%       | 0.88 |
| Regresión Logística  | 82%    | 79%       | 0.83 |
| XGBoost              | 84%    | 83%       | 0.86 |

### Estrategias de Retención Propuestas

1. **Para clientes nuevos** (<6 meses):
   - Programas de onboarding mejorado
   - Ofertas exclusivas para primeros 3 meses

2. **Optimización de servicios**:
   - Paquetes integrados con servicios de seguridad online
   - Incentivos para adopción de factura electrónica

3. **Mejora operacional**:
   - Revisión de procesos para métodos de pago problemáticos
   - Monitoreo proactivo de clientes con perfil de riesgo (según modelo)

### Consideraciones Finales

**RandomForest** demostró ser el modelo más efectivo (85% de precisión promedio), siendo valioso para:
- Identificación temprana de clientes en riesgo
- Priorización de esfuerzos de retención

**Hallazgo inesperado**:
La eliminación de variables por multicolinearidad no mejoró los resultados, sugiriendo que:
1. Los algoritmos basados en árboles manejan bien la correlación entre variables
2. Las variables eliminadas podrían contener información predictiva valiosa
3. Se requiere investigación adicional sobre técnicas de selección de características óptimas para estos modelos

**Próximos pasos recomendados**:
1. Implementar sistema de scoring basado en el modelo RandomForest
2. Diseñar pruebas A/B para las estrategias propuestas
3. Profundizar en el análisis de las relaciones no lineales entre variables
