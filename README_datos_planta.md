# Datos de planta — noviembre de 2026

CSV ficticio de una fábrica de componentes mecatrónicos, preparado para importar en Google Sheets. Contiene 30 registros diarios de un turno y una fila **TOTAL MES** con fórmulas.

## Importación

1. Descarga `datos_planta_noviembre_2026.csv` desde este repositorio.
2. En Google Sheets, crea una hoja nueva y selecciona **Archivo → Importar → Subir**.
3. Elige el CSV y usa la coma como separador. Si la configuración regional de tu hoja usa otro formato, selecciona explícitamente el separador coma.
4. Da formato de porcentaje a las columnas **M:P** y **W**. Las fórmulas generan disponibilidad, rendimiento, calidad, OEE y cumplimiento de pedidos; las demás columnas incluyen producción, retrabajo, rechazo, energía, productividad e incidentes.

## Definiciones

- **Piezas buenas**: piezas conformes producidas.
- **Piezas a retrabajar**: unidades que requieren una operación correctiva; no se cuentan como buenas.
- **Piezas rechazadas**: unidades descartadas.
- **Piezas producidas**: buenas + retrabajo + rechazadas.
- **Disponibilidad**: tiempo operativo / tiempo planificado.
- **Rendimiento**: producción total / capacidad teórica durante el tiempo operativo.
- **Calidad**: piezas buenas / producción total.
- **OEE**: disponibilidad × rendimiento × calidad.
- **Productividad de personal**: piezas buenas / horas de personal.
- **Intensidad energética**: kWh / pieza buena.
- **Cumplimiento de pedidos**: pedidos completados / pedidos previstos.

Todos los valores y nombres de productos son inventados con fines demostrativos. Cada fecha se modela como un turno planificado de 480 minutos; por eso el registro incluye todos los días del mes. Los KPI porcentuales de la fila TOTAL MES se calculan a partir de los totales, no como promedio simple de los porcentajes diarios.
