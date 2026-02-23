# 📡 Análisis de Evasión de Clientes (Churn) - Telecom X LATAM

Este proyecto forma parte de un desafío de Data Science enfocado en la retención de clientes para una empresa de telecomunicaciones en Latinoamérica. El objetivo es identificar por qué los clientes abandonan el servicio y proponer estrategias basadas en datos.

## 🚀 Resumen del Proyecto
El análisis se centra en el fenómeno del **Churn** (evasión), procesando un dataset complejo en formato JSON para extraer insights valiosos sobre el comportamiento del consumidor, sus contratos y el uso de servicios técnicos.

## 🛠️ Tecnologías Utilizadas
* **Python**
* **Pandas**: Para la manipulación y normalización de datos JSON.
* **Seaborn & Matplotlib**: Para la visualización de patrones y correlaciones.
* **Google Colab**: Entorno de desarrollo.

## 📊 Proceso de Análisis

### 1. Tratamiento de Datos
* **Aplanamiento de Datos:** Se transformó una estructura JSON anidada (`customer`, `phone`, `internet`, `account`) en un DataFrame tabular mediante `json_normalize`.
* **Limpieza:** Eliminación de registros nulos y corrección de tipos de datos (especialmente en cargos financieros).
* **Ingeniería de Variables:** Creación de la métrica `Cuentas_Diarias` para analizar el impacto del costo diario en la deserción.

### 2. Hallazgos Principales (Insights)
* **El "Efecto Contrato":** Los clientes con contratos mensuales tienen una tasa de abandono significativamente mayor que los de contrato anual.
* **Valor Añadido:** Los servicios de `Seguridad Online` y `Soporte Técnico` actúan como fuertes retenedores de clientes.
* **Periodo Crítico:** Los primeros 6 meses de antigüedad son los más propensos a la fuga, lo que requiere una atención especial en el "onboarding".

## 📈 Visualizaciones Clave
En el notebook encontrarás gráficos que demuestran:
1. La relación entre **Cargos Mensuales** elevados y la probabilidad de Churn.
2. El impacto positivo de tener **Dependientes o Pareja** en la estabilidad del cliente.
3. La diferencia de lealtad entre usuarios de **Fibra Óptica** vs **DSL**.

## 💡 Recomendaciones Estratégicas
* **Incentivos de Permanencia:** Migrar clientes de planes mensuales a anuales mediante descuentos progresivos.
* **Paquetes de Seguridad:** Promover servicios de valor agregado para aumentar el costo de oportunidad del cliente al intentar irse.
* **Automatización:** Reducir la fricción en el pago fomentando métodos automáticos frente al cheque electrónico.

---
**Desarrollado como parte del Challenge de Data Science Alura Latam.**
