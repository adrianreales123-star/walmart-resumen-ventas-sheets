# Walmart 2012 sales executive summary (Google Sheets)

**EN:** Executive summary of Walmart 2012 sales in Google Sheets: sales per square meter and share of total by department, with pivot tables, a dashboard and QA checks.

**ES:** Proyecto del bootcamp Data Analyst de TripleTen. El informe completo, en español, está abajo.

---


Copiado de la hoja de entrega (TripleTen). Tabla en `datos/ventas_por_departamento_2012.csv` (ventas en USD, tamaño en m²). Total 2012: $558,411,520.58.

## Descripción del análisis
Calcular el porcentaje de participación y las ventas por metro cuadrado de cada departamento de la tienda, con las ventas de 2012 como año base.

## Hojas de la entrega
- raw_ventas, raw_departamento, raw_tiendas: datos originales y catálogos.
- clean_ventas: datos depurados con uniones de catálogos (departamento y tienda), semana estandarizada y nombre del departamento.
- Pivot: dos tablas dinámicas (ventas totales, participación, ventas por m², tamaño promedio), filtradas a 2012.
- Dashboard: gráficos de la tabla Pivot.
- Resumen: preguntas, KPI, contexto, insight e implicación.

## KPIs
- **Ventas por m²** = Ventas totales / tamaño. Interpretación: no hay relación entre los metros cuadrados y las ventas por departamento.
- **Porcentaje de participación** = Ventas totales del departamento / Ventas totales. Los departamentos que más aportan superan el 5%.

## Resumen ejecutivo
**¿Qué categorías fueron más eficientes para generar ventas en 2012?**
- Insight: "Despensa y Básicos" vendió más por m² ($652.81); "Jardín y Vida al Aire Libre" vendió menos ($42.86).
- Implicación: aumentar el espacio de los departamentos con más ventas por m² y reducir el de los que menos venden.

**¿Qué departamentos aportaron más y cuáles estuvieron por debajo de su potencial?**
- Insight: aportan más los que superan el 5% de participación; menos, los que están por debajo.
- Implicación: redistribuir espacio (m²) de los departamentos con menos de 5% hacia los que superan el 5%.

## QA / validaciones
- Registros sin departamento asignado: 6435, marcados como "Desconocido" (`=CONTAR.SI(Clean_Ventas!I:I,"Desconocido")`).
- Ventas nulas: ninguna. Ventas negativas: 27 (`=CONTAR.SI(Clean_Ventas!D:D,"<0")`).
- Tamaños en m² con valor 0 o vacío: ninguno.
