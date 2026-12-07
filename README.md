# SeatQuality · prototipo MVP

Prototipo web responsive en español para el control diario de calidad en una fábrica de asientos para autobuses y coches. No requiere instalación ni dependencias: abre `index.html` en un navegador moderno.

## Recorrido de muestra

- **Resumen:** KPIs, ritmo de inspecciones, estado por etapa, órdenes activas y alertas. El perfil del responsable es editable desde el avatar e incluye nombre, cargo, planta, línea y turno.
- **Órdenes y butacas:** órdenes demo, progreso, filtro por estado/búsqueda y trazabilidad unitaria.
- **Inspecciones:** gestiona criterios por modelo y etapa, incluidas las fases de soldadura y pintura, y usa ese checklist en las inspecciones. Los resultados por criterio quedan asociados al registro. Un punto “No conforme” bloquea la butaca y crea una incidencia asignada al revisor.
- **Incidencias:** severidad, estado, responsable y avance por análisis, acción correctiva, verificación y cierre. Cada incidencia permite preparar un correo seleccionando modelos; se abre como borrador revisable y no se envía automáticamente.
- **Trazabilidad:** consulta por ID de butaca, orden o lote, con etapas y eventos vinculados. Incluye catálogo editable de asientos para autobús, coche, furgoneta y camión, con código, familia, revisión y estado; los modelos añadidos quedan disponibles en las órdenes y requieren criterios propios antes de inspeccionarse.
- **Informes:** indicadores demo y exportación CSV.

Los cambios se guardan en `localStorage` del navegador. Para volver a los datos iniciales, borra los datos del sitio en el navegador (clave `seatquality-demo-v2`). No hay servidor ni sincronización entre dispositivos.

## Límites

La demo inicia con órdenes, butacas, inspecciones históricas y no conformidades ficticias para recorrer todas las secciones; no representan una fábrica real. Los checklists de soldadura, pintura y demás etapas, objetivos y métricas son ilustrativos y deben sustituirse por planos, tolerancias, plan de control y criterios aprobados por la organización. La app no realiza homologación, certificación ni ensayos reglamentarios. El QR se representa mediante búsqueda manual; no se activa la cámara. No se incluyen autenticación, permisos, auditoría inmutable, adjuntos fotográficos ni base de datos central.
