# Datos de planta — noviembre de 2026

CSV ficticio de una fábrica de componentes mecatrónicos, preparado como fuente de datos para Looker Studio (antes Google Data Studio) y Google Sheets. Contiene 30 registros diarios, un registro por turno. Todos los datos son inventados.

## Conectar con Looker Studio

1. Descarga `datos_planta_noviembre_2026.csv` y súbelo a Google Drive.
2. Ábrelo con Google Sheets (o impórtalo en una hoja nueva).
3. En Looker Studio, crea un informe y añade el conector **Google Sheets**. Selecciona la hoja importada y marca la primera fila como encabezados.
4. Comprueba los tipos de campo: `fecha` como **Fecha (AAAAMMDD/ISO)**, nombres como **Texto**, cantidades/tiempos/energía como **Número**. Configura los campos de KPI como **Porcentaje**.
5. Usa `fecha` como dimensión temporal, y `producto`/`turno` para desglosar gráficos. No hay filas de totales ni fórmulas en el CSV: los registros son datos atómicos para que los filtros y agregaciones del informe funcionen correctamente.

## Campos calculados recomendados en Looker Studio

Crea estos campos en la fuente de datos. Usa tipo **Porcentaje** para disponibilidad, rendimiento, calidad, OEE y cumplimiento; y tipo **Número** para capacidad teórica, productividad e intensidad energética.

**Capacidad teórica (piezas)**
```text
((tiempo_planificado_min - parada_no_planificada_min) * ritmo_nominal_piezas_h) / 60
```

**Disponibilidad**
```text
SUM(tiempo_operativo_min) / SUM(tiempo_planificado_min)
```

**Rendimiento**
```text
SUM(piezas_producidas) / SUM(Capacidad teórica (piezas))
```

**Calidad**
```text
SUM(piezas_buenas) / SUM(piezas_producidas)
```

**OEE**
```text
Disponibilidad * Rendimiento * Calidad
```

**Cumplimiento de pedidos**
```text
SUM(pedidos_completados) / SUM(pedidos_previstos)
```

**Productividad (piezas buenas por hora-persona)**
```text
SUM(piezas_buenas) / SUM(horas_personal)
```

**Consumo por pieza buena (kWh/pieza)**
```text
SUM(energia_kWh) / SUM(piezas_buenas)
```

En agregaciones con filtros, estos cocientes usan totales del periodo filtrado, en vez de promediar porcentajes diarios. Para evitar errores por división entre cero, los datos de demostración tienen denominadores mayores que cero.

## Definiciones

- **Piezas producidas** = piezas buenas + piezas a retrabajar + piezas rechazadas.
- **Disponibilidad** = tiempo operativo / tiempo planificado.
- **Rendimiento** = producción total / capacidad teórica durante tiempo operativo.
- **Calidad** = piezas buenas / producción total.
- **OEE** = disponibilidad × rendimiento × calidad.
- **Productividad de personal** = piezas buenas / horas de personal.
- **Intensidad energética** = kWh / pieza buena.
- **Cumplimiento de pedidos** = pedidos completados / pedidos previstos.

Cada fecha se modela como un turno planificado de 480 minutos. Las piezas a retrabajar se muestran aparte y no se consideran piezas buenas en el conteo de calidad.
