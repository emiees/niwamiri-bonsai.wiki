# Guía de usuario

Esta guía te acompaña desde que abrís la app por primera vez hasta que estás registrando cuidados y consultando a la IA como un pro.

---

## 1. Primer ingreso — Configuración inicial

La primera vez que abrís NiwaMirî, un asistente de configuración te guía en 4 pasos:

### Paso 1 · Bienvenida
Breve presentación de la app. Presioná **Continuar**.

### Paso 2 · Proveedor de IA
Elegí con qué servicio de inteligencia artificial querés trabajar.

| Proveedor | Costo | Recomendado |
|---|---|---|
| **Gemini** (Google) | Gratuito | ✅ Sí |
| OpenAI (ChatGPT) | De pago | — |
| Claude (Anthropic) | De pago | — |

> 💡 **Recomendamos Gemini**: es gratuito y funciona muy bien para todas las funciones de la app.

### Paso 3 · Instrucciones
La app te explica cómo obtener tu clave de API del proveedor elegido.

Para obtener una clave de Gemini gratuita:
1. Ingresá a [aistudio.google.com](https://aistudio.google.com)
2. Iniciá sesión con tu cuenta de Google
3. Hacé clic en **Get API key** → **Create API key**
4. Copiá la clave generada

### Paso 4 · Clave de API
Pegá tu clave de API y presioná **Verificar**. Si es válida, ya estás listo.

> 🔒 Tu clave se guarda cifrada en tu dispositivo y nunca se envía a nuestros servidores.

---

### Novedades y bienvenida

Cuando cambia la versión instalada, aparece primero un modal con las novedades. Pulsá **Continuar** para reconocer esa versión y abrir la bienvenida habitual. Las novedades esperan tu acción; no se cierran automáticamente ni vuelven a aparecer en esa versión en el mismo dispositivo/navegador. Si borrás sus datos o abrís la app en otro dispositivo, se muestran nuevamente una vez.

La bienvenida conserva el resumen de colección, pendientes y aviso de backup. Su temporizador empieza en ese paso y se suspende si hay aviso de backup.

## 2. Agregar tu primer árbol

1. En la pantalla de inicio (Inventario), presioná el botón **＋** (esquina inferior derecha)
2. Completá los datos básicos:
   - **Nombre** — el nombre que le querés dar a tu árbol
   - **Especie** — ej: *Ficus retusa*, *Juniperus*, *Carmona*
   - **Estilo** — ej: Moyogi, Chokkan, Slanting…
   - **Estado** — En desarrollo, En refinamiento, En exhibición
3. Opcionalmente agregá una **foto principal**
4. Guardá — tu árbol ya aparece en el inventario

### Mostrar árboles fallecidos

**Mi Colección** oculta los árboles con estado Fallecido por defecto, tanto en grilla como en lista. Abrí los filtros avanzados, marcá **Mostrar árboles fallecidos** y aplicá. La opción se combina con los demás filtros; elegir el estado Fallecido también la activa. Al desmarcarla o limpiar los filtros vuelven a ocultarse. Los registros y sus historiales se conservan.

> 📷 *Captura: pantalla de inventario con un árbol agregado — próximamente*

---

## 3. Ver el detalle de un árbol

Tocá cualquier árbol en el inventario para ver su ficha completa. Desde ahí podés acceder a:

- **Cuidados** — historial y nuevo registro
- **Galería** — todas las fotos del árbol
- **Notas de clase** — apuntes vinculados a ese ejemplar
- **Ficha de especie** — información técnica de la especie
- **Asistente IA** — chat contextualizado

---

## 4. Registrar y consultar cuidados

### Un árbol

Desde el detalle de un árbol, abrí **Registrar cuidado** o el botón **+** de su historial:

1. Elegí el **tipo** y la **fecha**. Hay 14 tipos: Riego, Fertilización, Poda de mantenimiento, Poda estructural, Alambrado, Retiro de alambre, Trasplante, Poda de raíces, Defoliación, Tratamiento de plagas, Jin / Shari, Reubicación, Observación y Otro.
2. Completá los **Detalles del cuidado** que quieras conservar. Son opcionales y cambian según el tipo: producto, dosis/unidad, método, varios calibres y zonas de alambre, entre otros. Podés elegir nombres de productos usados anteriormente; la dosis se carga para esta intervención.
3. Elegí la **condición** del árbol (Bien / Regular / Con problemas) y escribí observaciones si corresponde.
4. Agregá fotos desde cámara o galería si querés.
5. Opcionalmente creá un recordatorio con fecha y descripción. En el registro individual, **Sugerir con IA** ofrece una propuesta editable si configuraste una clave. En alambrado podés usar la fecha prevista de revisión para crear un único seguimiento.
6. Guardá.

En fertilización podés guardar solo el producto: la dosis y la cantidad aplicada son opcionales. Si ingresás una dosis, elegí su unidad en el selector; **Otra unidad** permite escribir una propia. Se acepta coma decimal. Una concentración como ml/L o g/L puede acompañarse de la cantidad de preparado aplicada por árbol, también opcional. La aplicación registra la intervención y no calcula dosis. Los cuidados antiguos pueden seguir sin detalles.

**Quitar recordatorio** limpia fecha y descripción sin alterar el cuidado. Si completás un seguimiento, debe tener ambos campos antes de guardar.

### Varios árboles al mismo tiempo

En **Colección → + → Registrar cuidados**:

1. **Seleccioná árboles.** Buscá por nombre/especie o filtrá por especies y etiquetas. «Seleccionar visibles» agrega los resultados mostrados; el contador permite ver toda la selección. Cambiar filtros conserva los seleccionados. Podés incluir donados y muertos si necesitás registrar cuidados históricos.
2. **Completá el cuidado común.** Tipo, fecha, producto/dosis y demás detalles se aplican a todos. Para condición y observaciones elegí **Iguales para todos** o **Por árbol**. En este último modo podés **Aplicar a todos** y ajustar excepciones. Cada árbol necesita una condición explícita.
3. **Revisá y guardá.** Verificá datos y destinatarios y presioná **Guardar en N árboles**. Podés volver a editar antes de confirmar.

El seguimiento masivo admite carga manual o **Sugerir con IA** si tenés una clave configurada. Se hace una consulta por acción considerando todos los árboles seleccionados; la propuesta común es editable y cada árbol recibe su propio recordatorio al guardar. También podés usar **Quitar recordatorio** para limpiar fecha y descripción. Las fotos se agregan después desde cada cuidado. Cada árbol recibe un registro independiente: al editar o eliminar uno no se modifican los demás. Si falla el guardado, se revierte toda la carga y se conserva el borrador mientras permanezcas en ese flujo.

### Historial, filtros, edición y eliminación

**Ver todos** en Cuidados abre el historial completo del árbol. Desde ahí podés buscar por tipo, condición, observaciones o detalles (por ejemplo, producto o calibre), agregar, editar o eliminar con confirmación.

El botón de filtros permite combinar **varios tipos**, **últimos 7/30/90 días o rango de fechas**, y **con/sin fotos vinculadas al cuidado**. Las fechas incluyen ambos días completos. El listado indica cuántos cuidados coinciden y conserva búsqueda/filtros al editar y volver. **Limpiar filtros** conserva la búsqueda; **Limpiar búsqueda** borra solo el texto.

Editar conserva las fotos y notas vinculadas y actualiza el calendario. Eliminar quita el cuidado y sus eventos asociados; las fotos y notas permanecen en el árbol sin el vínculo al cuidado eliminado.

El historial completo, los filtros, los detalles por tipo y la carga masiva de **v1.5.0** fueron confirmados por el usuario. Los ajustes de **v1.6.0** siguen en revisión hasta su prueba y confirmación.

---

## 5. Galería de fotos

Desde la sección **Galería** de cada árbol podés:

- Ver todas las fotos organizadas por mes
- Tocar una foto para verla en pantalla completa (lightbox)
- Establecer cualquier foto como **foto de portada** del árbol
- Eliminar fotos

---

## 6. Notas de clase

Guardá las enseñanzas del maestro vinculadas a una especie o árbol específico:

1. Entrá a **Notas de clase** desde el detalle del árbol (o desde el menú)
2. Presioná **＋** para agregar una nota
3. Asignale una **especie** (obligatorio) y opcionalmente vinculala a un árbol o cuidado
4. Escribí el contenido de la nota
5. Guardá

Las notas se pueden buscar por texto y están etiquetadas por especie, lo que las hace fáciles de encontrar más adelante.

---

## 7. Asistente IA

El asistente IA sabe sobre el árbol que estás mirando: su especie, historial de cuidados y notas. Podés consultarle cualquier cosa relacionada.

**Ejemplos de preguntas:**
- *"¿Cuándo debería hacer el próximo trasplante?"*
- *"¿Qué fertilizante recomendás para esta época del año?"*
- *"Noto que las hojas están amarillas, ¿qué puede ser?"*

También podés **adjuntar una foto** para que la IA la analice.

> El historial de la conversación queda guardado para cada árbol.

---

## 8. Identificar una especie

¿Encontraste un árbol que no sabés qué es?

1. Ir a **Identificar** en el menú principal
2. Sacá una foto o cargá una imagen desde tu galería
3. La IA analiza la foto y devuelve:
   - **Especie probable** con nombre científico
   - **Nivel de confianza**
   - Información básica de la especie
4. Si el resultado es correcto, podés aceptarlo para crear un árbol nuevo con esa especie prellenada

---

## 9. Calendario

El calendario muestra todos tus cuidados registrados y recordatorios en una vista mensual o de lista (próximos 30 días).

- Los eventos tienen **colores por tipo** de cuidado
- Podés agregar **recordatorios manuales** desde el botón ＋
- En cuidados individuales y masivos podés pedir una propuesta editable con **Sugerir con IA**; en masivos es común para los árboles seleccionados y se guarda como un recordatorio independiente en cada uno

---

## 10. Ajustes

Desde el menú **Ajustes** podés:

- Cambiar el **tema** (oscuro / claro)
- Cambiar el **idioma** (español / inglés)
- Ajustar el **tamaño de texto**
- Cambiar el **hemisferio** (norte / sur) para que las sugerencias estacionales sean correctas
- Cambiar el **proveedor de IA** o actualizar tu clave de API

---

## 11. Backup de tus datos

Tus datos se guardan en tu dispositivo. Para no perderlos si cambiás de celular o navegador, exportá un respaldo periódicamente.

👉 Ver la guía completa en **[Backup y datos](Backup-y-Datos)**
