# Gestión de Facturas y Boletas — Especificación funcional

> Módulo de la **Management Suite**. Extensión de navegador (Chrome) para registrar facturas/boletas,
> guardarlas ordenadas en Google Drive y llevar el control en una planilla maestra de Google Sheets.
>
> Estado: **definición aprobada — pendiente de iniciar desarrollo.**
> Fecha de definición: 2026-07-14

---

## 1. Objetivo

Reemplazar el proceso manual actual (descargar factura del correo → renombrar a mano → guardar en la
carpeta correcta de Drive → anotar en un Excel) por un **flujo de un solo paso**: subir el archivo,
llenar un formulario corto y que la extensión:

1. Renombre el archivo con el estándar de la empresa.
2. Lo guarde en la carpeta correcta de Drive (Año / Mes).
3. Registre la línea correspondiente en la planilla maestra de Google Sheets.

---

## 2. Decisiones tomadas

| Tema | Decisión |
|------|----------|
| **Navegador** | Google Chrome (Manifest V3). Compatible con Edge/Brave sin cambios. |
| **Dependencia de Gmail** | **Independiente.** La extensión funciona con cualquier archivo, venga o no de Gmail. |
| **Origen del archivo** | (a) Subir desde el PC · (b) Arrastrar y soltar · (c) *Opcional:* botón dentro de Gmail para tomar el adjunto. |
| **Datos del nombre** | Ingresados por el usuario en un formulario (no auto-extracción por ahora). |
| **Registro** | Google Sheets (planilla maestra única) alojada en Drive. |
| **Estructura Drive** | Todo junto por `Año / Mes` (facturas y boletas en la misma carpeta del mes, distinguidas por el nombre). |
| **Fecha de carpeta** | *Pendiente de afinar.* Por defecto: fecha de hoy, editable en el formulario. |
| **Formato de nombre** | Mayúsculas / estándar (ver sección 4). |
| **Organización del Sheet** | Una sola planilla maestra, todo acumulado, con columnas Año/Mes para filtrar. |
| **Conexión con Google** | **Opción B — OAuth directo en la extensión** (`chrome.identity` + APIs Drive/Sheets, proyecto Google Cloud). Ver sección 7. |
| **Botón en Gmail** | **Incluido desde la v1.** |
| **Carpeta raíz / planilla** | IDs configurables; se definen más adelante en la pantalla de configuración. |

---

## 3. Flujo de uso (paso a paso)

1. El usuario hace clic en el ícono de la extensión → se abre el panel.
2. Carga el archivo (botón "Seleccionar archivo" o arrastrando el PDF).
3. Llena el formulario:
   - **Tipo:** Factura (F) o Boleta de honorarios (BH).
   - **Número:** ej. `123`.
   - **Empresa:** ej. `EMPRESAXX`.
   - **RUT:** de la empresa emisora.
   - **Glosa:** descripción corta, ej. `GLOSAYY`.
   - **Neto / IVA / Total** (montos).
   - **Fecha del documento** (por defecto hoy, editable).
   - **Estado de pago:** Pendiente / Pagada · (Fecha de pago opcional).
4. Clic en **"Guardar"**.
5. La extensión:
   - Construye el nombre estándar del archivo.
   - Sube el archivo a `RAÍZ / Año / Mes /`.
   - Agrega una fila a la planilla maestra con todos los datos + link al archivo.
6. Muestra confirmación con el nombre final y un enlace directo al archivo en Drive.

---

## 4. Regla del nombre de archivo

Formato: `PREFIJO NÚMERO EMPRESA GLOSA.ext` (todo en MAYÚSCULAS, separado por espacios).

- **Factura:** prefijo `F` → `F123 EMPRESAXX GLOSAYY.pdf`
- **Boleta de honorarios:** prefijo `BH` → `BH123 EMPRESAXX GLOSAYY.pdf`

Reglas de saneamiento:
- Se convierte a mayúsculas.
- Se eliminan caracteres no válidos para nombres de archivo (`/ \ : * ? " < > |`).
- Se conserva la extensión original del archivo subido (`.pdf`, `.jpg`, etc.).

---

## 5. Estructura en Google Drive

```
📁 RAÍZ (carpeta elegida una vez en la configuración, ej. "Facturas Empresa")
   └── 📁 2026
        ├── 📁 01-Enero
        ├── 📁 07-Julio
        │      ├── F123 EMPRESAXX GLOSAYY.pdf
        │      └── BH045 PROVEEDORZZ SERVICIOWW.pdf
        └── ...
```

- Las subcarpetas `Año` y `Mes` se crean automáticamente si no existen.
- Facturas y boletas conviven en la misma carpeta del mes; se distinguen por el prefijo del nombre.

---

## 6. Planilla maestra (Google Sheets)

Una sola hoja acumulada. Columnas propuestas:

| # | Columna | Ejemplo | Notas |
|---|---------|---------|-------|
| 1 | Fecha documento | 2026-07-14 | Fecha del formulario |
| 2 | Año | 2026 | Para filtrar |
| 3 | Mes | 07 | Para filtrar |
| 4 | Tipo | Factura / Boleta | |
| 5 | Número | 123 | |
| 6 | Empresa | EMPRESAXX | |
| 7 | RUT | 76.123.456-7 | |
| 8 | Glosa | GLOSAYY | |
| 9 | Neto | 100.000 | |
| 10 | IVA | 19.000 | |
| 11 | Total | 119.000 | |
| 12 | Estado de pago | Pendiente / Pagada | |
| 13 | Fecha de pago | 2026-07-20 | Opcional |
| 14 | Nombre de archivo | F123 EMPRESAXX GLOSAYY.pdf | Generado |
| 15 | Link Drive | https://drive.google.com/... | Enlace directo |
| 16 | Registrado el | 2026-07-14 20:45 | Timestamp automático |

---

## 7. Conexión con Google — Opción B (elegida): OAuth directo en la extensión

La extensión es **100% autónoma**, sin backend intermedio. Usa `chrome.identity.getAuthToken` para
obtener un token OAuth y llama directamente a las APIs de Google Drive y Google Sheets.

**Scopes OAuth necesarios:**
- `https://www.googleapis.com/auth/drive.file` — crear/subir archivos y carpetas creados por la app.
- `https://www.googleapis.com/auth/spreadsheets` — escribir en la planilla maestra.
- `https://www.googleapis.com/auth/gmail.readonly` — leer el adjunto del correo abierto (botón Gmail).

**Configuración inicial (una sola vez, con guía paso a paso):**
1. Crear un proyecto gratuito en **Google Cloud Console**.
2. Habilitar las APIs: Drive API, Sheets API y Gmail API.
3. Configurar la **pantalla de consentimiento OAuth** (modo "External" / uso personal).
4. Crear una credencial **OAuth Client ID** de tipo *Chrome Extension* con el ID de la extensión.
5. Pegar el `client_id` en el `manifest.json` (sección `oauth2`).

> Se entregará una guía detallada (`SETUP_EXTENSION.md`) al momento de construir.

---

## 8. Componentes a construir

Extensión Chrome MV3 (`extension/`):

- `manifest.json` — permisos, `oauth2` (client_id + scopes), content script de Gmail.
- **Popup / panel** (`popup.html` + `popup.js` + `styles.css`) — formulario, carga de archivo y drag&drop.
- **Módulo de autenticación** (`auth.js`) — `chrome.identity.getAuthToken`.
- **Módulo Drive** (`drive.js`) — buscar/crear carpetas Año/Mes, subir archivo renombrado, devolver link.
- **Módulo Sheets** (`sheets.js`) — append de la fila a la planilla maestra.
- **Pantalla de configuración** (`options.html` + `options.js`) — IDs de carpeta raíz y planilla,
  y datos que se definan más adelante.
- **Content script de Gmail** (`gmail.js`) — inyecta un botón "Registrar factura" al abrir un correo,
  toma el adjunto vía Gmail API y lo pasa al formulario.
- `SETUP_EXTENSION.md` — guía paso a paso de Google Cloud + OAuth + instalación de la extensión.

---

## 9. Pendientes por definir (no bloquean el desarrollo)

- [ ] **Fecha que define la carpeta** (hoy vs. fecha del documento) — aplazado. Por defecto: hoy editable.
- [ ] ID/enlace de la **carpeta raíz** en Drive y de la **planilla maestra** — se cargan en la
      pantalla de configuración cuando estén listos.

## 10. Decisiones cerradas

- [x] Navegador: Chrome MV3.
- [x] Independiente de Gmail, con botón de Gmail incluido en v1.
- [x] Datos por formulario (sin auto-extracción en v1).
- [x] Nombre de archivo en mayúsculas: `F123 EMPRESAXX GLOSAYY` / `BH123 EMPRESAXX GLOSAYY`.
- [x] Drive: todo junto por Año/Mes.
- [x] Sheet: planilla maestra única acumulada.
- [x] Conexión: **Opción B — OAuth directo en la extensión.**
