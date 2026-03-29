# Backup y datos

---

## ¿Dónde se guardan tus datos?

NiwaMirî no tiene servidor propio. **Todos tus datos se guardan en tu dispositivo**, dentro del navegador (en una base de datos local llamada IndexedDB).

Esto significa que:

- ✅ Tus datos son completamente privados — nadie más puede verlos
- ✅ La app funciona sin conexión a internet
- ⚠️ Si borrás los datos del navegador o usás un dispositivo diferente, los datos no se transfieren automáticamente

Por eso es importante hacer respaldos manuales periódicamente.

---

## Exportar un backup

1. Ir a **Ajustes** → **Backup**
2. Presioná **Exportar datos**
3. Se descarga un archivo `.zip` con todos tus datos

> 📷 *Captura: pantalla de backup — próximamente*

Te recomendamos guardar el archivo en Google Drive, Dropbox o donde tengas tus backups personales.

---

## ¿Qué contiene el archivo ZIP?

El archivo exportado tiene esta estructura:

```
niwamiri-backup-YYYY-MM-DD.zip
├── bonsais.json          → todos tus árboles
├── cares.json            → historial de cuidados
├── classNotes.json       → notas de clase
├── speciesSheets.json    → fichas de especie
├── events.json           → eventos del calendario
├── conversations.json    → historial del chat IA
├── config.json           → preferencias de la app
└── photos/
    ├── foto-1.jpg
    ├── foto-2.jpg
    └── ...               → todas las fotos
```

---

## Importar un backup

1. Ir a **Ajustes** → **Backup**
2. Presioná **Importar datos**
3. Seleccioná el archivo `.zip` que exportaste anteriormente
4. Confirmá la importación

> ⚠️ **Atención:** la importación reemplaza todos los datos actuales con los del archivo. Si tenés datos nuevos que no están en el backup, se perderán. Hacé un export antes de importar si tenés dudas.

---

## Recomendaciones

| Situación | Qué hacer |
|---|---|
| Cambiás de celular | Exportá en el celular viejo → Importá en el nuevo |
| Cambiás de navegador | Exportá en el navegador actual → Importá en el nuevo |
| Antes de limpiar el navegador | Exportá primero |
| Uso habitual | Exportá una vez por mes como mínimo |

---

## Preguntas frecuentes

**¿Las fotos se incluyen en el backup?**
Sí, todas las fotos se exportan dentro de la carpeta `/photos/` del ZIP.

**¿Puedo abrir el archivo ZIP manualmente?**
Sí. Es un ZIP estándar con archivos JSON y JPG que podés abrir con cualquier descompresor.

**¿Se exporta la clave de API?**
No. La clave de API no se incluye en el backup por seguridad. Al restaurar en un dispositivo nuevo, vas a tener que volver a ingresarla en Ajustes.

**¿Los datos se sincronizan entre dispositivos automáticamente?**
No. La sincronización automática no está disponible. Por ahora la única forma de transferir datos es con el backup manual.
