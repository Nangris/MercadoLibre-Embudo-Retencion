# Embudo de conversión y retención para MercadoLibre

**Pregunta de negocio:** ¿en qué etapa del proceso de compra perdemos más usuarios y qué tan bien los retenemos con el tiempo en los 10 países de la región?

## Datos
- `mercadolibre_funnel`: eventos del proceso de compra (selección de producto, carrito, inicio de pago, envío, pago y compra).
- `mercadolibre_retention`: actividad diaria de los usuarios después de registrarse.
- Periodo: 1 de enero al 31 de agosto de 2025 · 10 países.

## Herramientas
SQL (BigQuery) con CTEs por etapa · Google Sheets para el informe ejecutivo

## Proceso
1. Exploración del esquema y de la secuencia de eventos.
2. Construcción del embudo de 6 etapas con una CTE por etapa, general y por país.
3. Cálculo de la conversión acumulada y paso a paso, e identificación del cuello de botella.
4. Cohortes mensuales de registro y retención D7, D14, D21 y D28, por cohorte y por país.

## Hallazgos
- **Hecho:** de cada 100 usuarios nuevos, 76.9 seleccionan un producto, 11.0 lo agregan al carrito y solo 1.25 compran.
- **Hecho:** la mayor caída está entre seleccionar y agregar al carrito (−85.7%) y se repite en todos los países, de −72% en Uruguay a −88% en Argentina, Perú y Bolivia.
- **Hecho:** la retención casi no cambia entre cohortes: D7 entre 86% y 88%, y D28 entre 2% y 3%. La mayor pérdida ocurre entre D21 y D28.
- **Interpretación:** los 10 países siguen la misma curva de retención, así que la pérdida responde más a la experiencia del producto que a diferencias entre países.
- **Hipótesis (por validar):** ver el precio final o el costo de envío frena la decisión de agregar al carrito. Parte de la caída D21 → D28 podría deberse al límite del seguimiento (se puede revisar con `MAX(day_after_signup)`).

## Recomendaciones
1. **Mejorar la ficha de producto como prioridad regional:** mostrar el precio final y el envío antes del carrito, y probar con A/B un botón de compra más visible. Subir la conversión al carrito de 14.3% a 20% aumentaría las compras cerca de 40%.
2. **Recuperar carritos abandonados** con recordatorios por notificación o correo.
3. **Retener entre los días 14 y 28** con recomendaciones personalizadas y una recompensa por segunda compra, usando a México y Brasil como referencia.

## Archivos
- `datos/embudo_general.csv`: conversión acumulada por etapa.
- `datos/embudo_por_pais.csv`: embudo por país.
- `datos/retencion_por_cohorte.csv` y `datos/retencion_por_pais.csv`: retención D7–D28.

---
Proyecto del Bootcamp de Análisis de Datos de TripleTen · Autora: Nancy García Ortega
