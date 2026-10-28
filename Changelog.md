# Changelog

Historial de versiones de NiwaMirî.

---

## v1.6.0 — 28 de octubre de 2026

### Documentación

- F038: secuencia de modales documentada en M1 y backlog, implementada y en revisión. Regla de aprobación del texto de novedades antes de publicar incorporada a AGENTS y al procedimiento de versiones.
- F037: visibilidad de árboles fallecidos implementada y documentada en M2 y backlog, pendiente de validación del usuario.
- Regla explícita de reutilización y consistencia de componentes en AGENTS.md, con referencia en la guía de desarrollo.
- Ajustes de Cuidados registrados en B027–B029, M015 y F036; solución aprobada e incluida en esta versión; pendiente de validación del usuario.

### Cuidados — ajustes en revisión

- **B027:** cada paso masivo comienza arriba y conserva el borrador.
- **B028 / M015:** selectores visibles de unidades, dosis opcional y volumen adicional desplegable. Se puede guardar solo el producto por árbol. Detalles y Recordatorio comparten la tarjeta/título del recordatorio individual; ambos formularios reutilizan el mismo componente de seguimiento.
- **B029:** fecha de tamaño estable y «Quitar recordatorio» para limpiar fecha y descripción. Bloqueo de seguimientos incompletos y protección frente a respuestas tardías de IA.
- **F036:** sugerencia común editable para todos los árboles, mediante una sola consulta explícita. Mismo comportamiento en individual y masivo, con Gemini/OpenAI/Claude y traducciones es/en.

### Colección — F037 en revisión

- Fallecidos ocultos por defecto en grilla y lista. Check «Mostrar árboles fallecidos» en el panel de filtros, sincronizado con el estado Fallecido y combinado con los demás criterios.
- El botón de filtros siempre abre el panel, incluso con filtros activos; limpiar restablece la exclusión inicial. Se conserva la colección y los historiales, y el check reutiliza el mismo componente que la carga masiva.

### Bienvenida — F038 en revisión

- Modal de novedades por versión previo a la bienvenida habitual, con cuatro bullets en español proporcionados y aprobados por el usuario, y traducción al inglés. Estructura visual compartida, foco de teclado y desplazamiento en pantallas pequeñas.
- «Continuar» recuerda localmente la versión vista y abre la bienvenida; las novedades no se cierran automáticamente ni se repiten en esa versión. El temporizador de bienvenida comienza en su propio paso.
- Versión obtenida de `package.json` para bienvenida, novedades y Ajustes. El registro de lectura no modifica la colección ni los backups. Publicada con versión 1.6.0.

### Validación de código

- 130 tests pasan y build correcto. Lint queda en 13 errores y 6 advertencias previos; se retiran dos errores y una advertencia de la bienvenida al implementar la secuencia, sin problemas nuevos. Sin pruebas del agente usando la app ni proveedores reales; pendientes de confirmación del usuario.

---

## v1.5.0 — 27 de octubre de 2026

### Documentación

- Diseño aprobado de F033–F035 integrado en M4 de la especificación funcional; implementación y decisiones técnicas documentadas en SPEC.

- Guía compartida de desarrollo y mantenimiento, con reglas para agentes y entrada para Claude Code.
- README y especificaciones actualizados al versión 1.5.0, distinguiendo funciones disponibles y requisitos previstos.
- Verificaciones y publicación documentadas. Se conserva el seguimiento existente de bugs, sin cambios de estructura ni de estado.

### Cuidados — funcionalidades en revisión

- **F033:** registro en varios árboles desde Colección, con estado y observaciones comunes o por árbol, revisión previa y guardado transaccional de cuidados/eventos. Ante errores se conserva el borrador y se revierte la carga completa.
- **F034:** filtros del historial por tipos, fechas locales y fotos vinculadas, combinados con búsqueda de producto y detalles; se conservan al editar y volver.
- **F035:** detalles opcionales para los 14 tipos, con productos usados anteriormente, dosis y unidades, varios calibres de alambre, resúmenes y edición. Se conserva la compatibilidad de registros y backups anteriores.
- Incluidas en v1.5.0; probadas y confirmadas por el usuario el 2026-10-28. Las comprobaciones del agente se limitan a código.

### Validación de código

- 84 tests unitarios y de integración pasan; incluye comprobaciones de fechas con cambio de horario. Build de producción correcto, con advertencias previas de bundle/imports/Browserslist.
- Lint conserva 15 errores y 7 advertencias preexistentes; sin problemas nuevos.
- El usuario confirmó B026 y F029–F035 el 2026-10-28; los ocho ítems están `resuelto` en el backlog.

### Correcciones

- **B026 — Historial de cuidados:** «Ver todos» abre una pantalla con todos los cuidados, búsqueda, edición, eliminación con confirmación y alta desde el botón «+». El acceso también está disponible con cinco cuidados o menos.
- Editar conserva el ID del cuidado, sus fotos y notas vinculadas, y actualiza los eventos de calendario. Eliminar quita los eventos vinculados y conserva fotos y notas del árbol sin referencias huérfanas.
- Revisados los accesos a galería, notas de clase, ficha técnica y eventos del día: sus vistas completas muestran los elementos que no aparecen en el resumen.

---

## v1.4.0 — 14 de abril de 2026

### Galería
- **Zoom con botones**: botones `+` y `−` flotantes sobre la imagen en el lightbox. Rango 1× a 4× en pasos de 0.5×. Se resetea al cambiar de foto o cerrar.
- **Paneo al hacer zoom**: con el dedo (o mouse) podés arrastrar la imagen ampliada para ver cualquier detalle.
- **Botones siempre visibles** (fix): en fotos de relación de aspecto muy alta (retrato extremo), los botones "Portada" y "Eliminar" ahora están anclados al fondo de la pantalla y no se pierden fuera del viewport.
- **Confirmación al eliminar**: tocar "Eliminar" muestra un paso intermedio con "Cancelar" / "¿Eliminar?". Evita borrados accidentales.

### Inventario — Filtros
- **Nombre común en filtros rápidos**: los chips de especie muestran el nombre común si está cargado (ej. "Olmo chino" en lugar de "Ulmus parvifolia").
- **Panel de filtros avanzados**: nuevo botón junto a la barra de búsqueda que abre un sheet con cinco filtros:
  - Estado (multi-selección por chips)
  - Estilo bonsái (multi-selección por chips)
  - Tamaño (multi-selección por chips)
  - Edad del árbol — slider de rango dual (mínimo/máximo), calculado sobre los datos de la colección
  - Antigüedad desde adquisición — slider de rango dual, calculado sobre los datos de la colección
- Los filtros avanzados actúan primero; búsqueda de texto y filtros rápidos de especie/labels se aplican sobre el subconjunto resultante.
- El botón se convierte en `✕` con badge numérico cuando hay filtros activos. Un toque limpia todo.

---

## v1.3.0 — 6 de abril de 2026

### Header global
- Emoji de estación del año visible en todas las pantallas (excepto Ajustes).
- Chip de pendientes en el header: rojo pulsante si hay eventos vencidos, naranja si hay eventos de hoy, gris si son todos futuros. Al tocarlo muestra un mini-sheet con la lista y permite navegar al Calendario.

### Pantalla de bienvenida
- Logo + saludo estacional como titular con tagline.
- Alerta de backup más visible: texto en negrita con animación pulsante si nunca se realizó un backup.

### Inventario
- Filtros de etiquetas en segunda fila separada (solo si el usuario tiene labels definidos).

### Ajustes
- Sección "Acerca de" reorganizada: link a repositorio GitHub, datos de desarrollador consolidados.

### Fixes
- Android Chrome: inputs de foto separados para cámara y galería cuando se usan múltiples archivos.

---

## v1.2.0 — 5 de abril de 2026

### Galería
- Orden de fotos dentro de grupos mensuales corregido (desempate por fecha de creación).
- Hora EXIF visible bajo la fecha en el lightbox.
- Edición de fecha y hora directamente desde el lightbox.
- Navegación entre fotos con flechas y contador de posición.
- Descripción editable por foto.

### Asistente IA
- Respuestas del asistente renderizadas en Markdown (negrita, listas, código, etc.).

### Cuidados
- Registro de cuidado vinculado a evento de calendario: tocar el evento en el Calendario lleva al detalle del cuidado.

### Fixes de fecha (timezone UTC vs UTC-3)
- Fechas de toda la app corregidas para evitar el desfase de un día en Argentina y zonas UTC−.
- Backup: nombre de archivo con fecha local correcta.
- Antigüedad del árbol: cálculo corregido.

### Backup
- Fix en Android: MIME type corregido para que el sheet nativo de compartir lo acepte.

### Notas de clase
- Contador en ficha de árbol incluye correctamente notas de la misma especie de otros ejemplares.
- Badge "este árbol" / "otro ejemplar" corregido al ver notas desde distintos árboles.

---

## v1.1.0 — 4 de abril de 2026

### Calendario
- Vista lista con sección "Vencidos" diferenciada (borde rojo + badge).
- Fix de eventos de recordatorio duplicados al editar un cuidado.
- Nuevo recordatorio toma la fecha del día seleccionado en el calendario como valor por defecto.
- Eventos de tipo "followup-reminder" ahora son editables desde el calendario.
- Sheet de nuevo evento ya no quedaba detrás del BottomNav.

### Galería
- Subida de múltiples fotos simultáneas desde la galería del dispositivo.
- Lectura de fecha EXIF al subir: el campo de fecha se pre-rellena automáticamente.

### Registro de cuidados
- Fix: fecha registrada correspondía a un día antes del seleccionado (problema timezone).

### UI global — fixes iOS
- Botón de cerrar lightbox de Galería ya no queda detrás del Dynamic Island.
- Inputs de fecha con ancho correcto en iOS Safari.
- Zoom automático al enfocar campos de texto desactivado en iOS Safari.
- Mensajes de error largos ya no desbordan su contenedor.
- Sheet de agregar árbol ya no quedaba oculto detrás del BottomNav.

---

## v1.0.0 — 26 de marzo de 2026

Primera versión pública con todos los módulos completos:

| Módulo | Descripción |
|---|---|
| M1 Onboarding | Wizard de configuración inicial (proveedor IA + API key) |
| M2 Inventario | Grilla/lista de árboles con búsqueda y filtros |
| M3 Detalle | Ficha completa del árbol, edición inline |
| M4 Cuidados | 14 tipos de cuidado, fotos, sugerencia IA, recordatorio |
| M5 Galería | Timeline por mes, lightbox, portada |
| M6 Notas de clase | Notas vinculadas a especie/árbol, búsqueda |
| M7 Ficha de especie | Ficha técnica generada por IA o manual |
| M8 Asistente IA | Chat por árbol con contexto de cuidados |
| M9 Calendario | Vista mes + lista, eventos por color |
| M10 Identificar | Cámara/foto → IA → especie + confianza |
| M11 Backup | Export/import ZIP (JSON + fotos) |
| M12 Ajustes | Tema, idioma, hemisferio, proveedor IA |
| M13 Bitácora | Notas libres con fotos y tags |
| M14 Asistente General | Chat IA con contexto de toda la colección |
