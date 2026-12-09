# SeatQuality · prototipo MVP

Prototipo web responsive en español para apoyar el control diario de calidad en una fábrica de asientos. Permite recorrer órdenes, inspecciones, incidencias, trazabilidad e informes con datos ficticios.

## Desarrollo

Requisitos: Node.js 20.19+ o 22.12+ y npm.

```bash
npm install
npm run dev
```

Para generar y previsualizar la versión de producción: `npm run build` y después `npm run preview`.

## Recorrido de muestra

- **Resumen:** indicadores ilustrativos, estado por etapa y alertas.
- **Órdenes y butacas:** datos de muestra, filtros y trazabilidad unitaria.
- **Inspecciones:** criterios editables por modelo y etapa, con registro del resultado por criterio.
- **Incidencias:** severidad, estado, responsable y preparación de un borrador de correo que el usuario revisa y envía manualmente.
- **Trazabilidad:** consulta por ID de butaca, orden o lote.
- **Informes:** indicadores demo y exportación CSV.

Los cambios se guardan en `localStorage` del navegador. La demo no tiene servidor ni sincronización entre dispositivos.

## Límites de la demo

Los registros, criterios, objetivos y métricas iniciales son ficticios e ilustrativos. La organización debe sustituir los checklists por planos, tolerancias y planes de control aprobados. SeatQuality no realiza homologación, certificación ni ensayos reglamentarios. El QR se representa mediante búsqueda manual; no se activa la cámara. No se incluyen autenticación, permisos, auditoría inmutable, adjuntos fotográficos ni base de datos central.
