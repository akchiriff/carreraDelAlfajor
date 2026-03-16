# 🍫 Carrera al Alfajor — Configuración Google Sheets

Seguí estos pasos una sola vez. Tarda unos 5 minutos.

---

## Paso 1 — Crear la Google Sheet

1. Andá a [sheets.google.com](https://sheets.google.com) y creá una hoja nueva
2. Nombrala como quieras, por ejemplo: **"Alfajor Puntos"**
3. En la celda **A1** escribí: `data`  
4. Dejá la hoja así, el script va a guardar todo automáticamente en A2

---

## Paso 2 — Crear el Apps Script

1. En tu Google Sheet, hacé clic en el menú: **Extensiones → Apps Script**
2. Borrá todo el código que aparece por defecto
3. Pegá este código completo:

```javascript
const SHEET_NAME = 'Hoja 1'; // cambiá si tu hoja tiene otro nombre

function doGet(e) {
  const action = e.parameter.action;
  if (action === 'load') {
    return loadData();
  }
  return ContentService
    .createTextOutput(JSON.stringify({ error: 'accion no reconocida' }))
    .setMimeType(ContentService.MimeType.JSON);
}

function doPost(e) {
  try {
    const body = JSON.parse(e.postData.contents);
    if (body.action === 'save') {
      saveData(body.data);
    }
  } catch(err) {}
  return ContentService
    .createTextOutput(JSON.stringify({ ok: true }))
    .setMimeType(ContentService.MimeType.JSON);
}

function saveData(data) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(SHEET_NAME);
  sheet.getRange('A2').setValue(JSON.stringify(data));
}

function loadData() {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(SHEET_NAME);
  const raw = sheet.getRange('A2').getValue();
  let data = {};
  try { data = JSON.parse(raw); } catch(e) {}
  return ContentService
    .createTextOutput(JSON.stringify(data))
    .setMimeType(ContentService.MimeType.JSON);
}
```

4. Hacé clic en 💾 **Guardar** (o Ctrl+S)
5. Poné un nombre al proyecto, por ejemplo: **"AlfajorAPI"**

---

## Paso 3 — Publicar el script como API web

1. Hacé clic en **Implementar → Nueva implementación**
2. En "Tipo", elegí: **Aplicación web**
3. Configurá así:
   - **Descripción**: AlfajorAPI (o lo que quieras)
   - **Ejecutar como**: Yo (tu cuenta de Google)
   - **Quién tiene acceso**: **Cualquier persona**
4. Hacé clic en **Implementar**
5. Google te va a pedir que autorices la app → hacé clic en **Autorizar acceso**
   - Si aparece "Google no verificó esta app", hacé clic en **Configuración avanzada → Ir a AlfajorAPI**
6. Se va a mostrar una **URL** que termina en `.../exec` — **copiala**

---

## Paso 4 — Pegar la URL en el HTML

1. Abrí el archivo `alfajor.html` con cualquier editor de texto (bloc de notas, VS Code, etc.)
2. Buscá esta línea cerca del inicio del `<script>`:

```javascript
const SHEET_URL = 'TU_URL_AQUI';
```

3. Reemplazá `TU_URL_AQUI` con la URL que copiaste, por ejemplo:

```javascript
const SHEET_URL = 'https://script.google.com/macros/s/AKfycbxXXXXXXXXXXXXX/exec';
```

4. Guardá el archivo

---

## Paso 5 — Probar

1. Abrí `alfajor.html` en el navegador
2. Debería aparecer **"✅ Sincronizado"** arriba
3. Agregá un jugador y sumale puntos
4. Abrí el HTML en otro navegador o computadora — los datos deberían aparecer

> **Tip:** Si cambiás el código del Apps Script en el futuro, tenés que crear una **nueva implementación** (no editar la existente) para que los cambios tengan efecto.

---

## ¿Algo no funciona?

esta es la URL donde esta
//https://docs.google.com/spreadsheets/d/1P3wjZHXqiYIjwOMZnrenfz4JCJeFJz8sKPqe19UM6zo/edit?usp=sharing

- **Error al guardar**: verificá que la URL esté bien pegada y que el acceso sea "Cualquier persona"
- **Carga vacío**: revisá que el nombre de la hoja en el script (`SHEET_NAME`) coincida exactamente con el nombre de tu pestaña en Google Sheets
- **Sin conexión**: el HTML funciona igual pero guarda solo en el navegador local hasta que haya conexión

