# Diseño de Casos de Pruebas Funcionales

## Alcance y lineamientos
- Las **Historias de Usuario (HU)** del **Sprint 1** (HU-04, HU-05, HU-08, HU-09, HU-10) tienen **criterios de aceptación** y **casos de prueba (CP)** asociados en la herramienta de gestión (Jira/ClickUp/Trello).
- Cada **CP** referencia explícitamente su **HU** y el/los **criterios de aceptación** que valida.
- Los criterios de aceptación se redactan en formato **Given–When–Then**:
  > *Dada la situación X, cuando se produce el evento Y, debe ocurrir el resultado Z.*

---

## Criterios de aceptación (resumen formal)

**HU-04 – Captura de fotografía**
- **Given** la app instalada y permisos de cámara concedidos, **when** el usuario toma una foto desde la cámara integrada, **then** la imagen se captura con **resolución ≥ 800×600 px**.
- **Given** se intenta cargar una imagen con menor resolución, **then** la app debe impedir el envío y solicitar una nueva captura válida.

**HU-05 – Obtención automática de ubicación**
- **Given** permisos de ubicación activos, **when** se solicita la ubicación, **then** el sistema registra **precisión ±10 m**.
- **Given** no hay permisos o señal, **then** la app solicita permiso o permite **ingreso manual** de la ubicación.

**HU-08 – Envío del reporte**
- **Given** hay foto válida, ubicación y clasificación, **when** el usuario envía, **then** se confirma con **mensaje + código de reporte** y el backend recibe **todos los datos en un único payload**.
- **Then** el tiempo de **carga del reporte < 2 s** y **respuesta total < 5 s** (alineado a requisitos de performance del MVP).

**HU-09 – Visualizar reportes asignados**
- **Given** un usuario empresa autenticado, **when** abre el panel, **then** puede **filtrar por estado, prioridad y tipo**, y ver **foto, ubicación y clasificación** en mapa/lista.

**HU-10 – Actualizar estado de reporte**
- **Given** un reporte existente, **when** cambia el estado a **abierto / asignado / en curso / recogido**, **then** se guarda **fecha y usuario** del cambio y el ciudadano ve la actualización.

---

## Casos de prueba (CP)

> Convención de IDs: **CP-[HU]-[n]**.  
> Estado de ejecución: ☐ Pendiente / ☑ Ejecutado / ✖ Falló.

### HU-04 – Captura de fotografía

**CP-04-01 | Captura válida desde cámara (positivo)**  
- **Precondición:** App instalada (Android 8.0+), permisos de cámara otorgados.  
- **Pasos:** Abrir “Nuevo reporte” → Tocar “Capturar foto” → Tomar foto.  
- **Datos:** Foto en condiciones normales.  
- **Resultado esperado:** Imagen guardada **≥ 800×600 px**; vista previa visible; botón “Continuar” habilitado.  
- **Evidencia:** Screenshot de vista previa + metadatos de imagen.  
- **Estado:** ☐

**CP-04-02 | Rechazo por baja resolución (negativo)**  
- **Precondición:** Igual que CP-04-01.  
- **Pasos:** Forzar captura con resolución inferior (modo ahorro/zoom extremo).  
- **Resultado esperado:** Mensaje “Resolución insuficiente (mín. 800×600)”; no permite continuar.  
- **Evidencia:** Video corto o captura del mensaje.  
- **Estado:** ☐

**CP-04-03 | Permisos de cámara denegados (negativo)**  
- **Pasos:** Denegar permiso; intentar capturar.  
- **Resultado esperado:** Diálogo del sistema solicitando permiso; enlace a ajustes.  
- **Evidencia:** Screenshot del diálogo.  
- **Estado:** ☐

---

### HU-05 – Obtención automática de ubicación

**CP-05-01 | GPS con precisión adecuada (positivo)**  
- **Precondición:** Permisos de ubicación “Mientras se usa la app”.  
- **Pasos:** Abrir “Nuevo reporte” → Esperar adquisición de GPS.  
- **Resultado esperado:** Coordenadas con **precisión ≤ ±10 m**; indicador “Ubicación lista”.  
- **Evidencia:** Log de precisión + screenshot del chip de ubicación.  
- **Estado:** ☐

**CP-05-02 | Solicitud de permisos o modo manual (alterno)**  
- **Pasos:** Permisos desactivados → intentar ubicar.  
- **Resultado esperado:** Solicitud de permiso o habilitar **entrada manual** (mapa/pin o dirección).  
- **Evidencia:** Capturas del flujo.  
- **Estado:** ☐

**CP-05-03 | Falla de señal GPS (negativo-controlado)**  
- **Pasos:** Simular interior/sin señal; intentar.  
- **Resultado esperado:** Mensaje “No se pudo obtener ubicación” + opción **ingreso manual**.  
- **Evidencia:** Captura + logs.  
- **Estado:** ☐

---

### HU-08 – Envío del reporte

**CP-08-01 | Envío E2E exitoso (positivo)**  
- **Precondición:** Foto válida (HU-04), ubicación válida/manual (HU-05), clasificación autogenerada.  
- **Pasos:** Tocar “Enviar”.  
- **Resultado esperado:** **HTTP 200/201**; confirmación en la app con **código de reporte**; en backend (Firestore/API) un **único documento/payload** con {fotoURL, lat, lng, precisión, clasificación, timestamp, userId}.  
- **Performance:** **Carga < 2 s**, **respuesta total < 5 s**.  
- **Evidencia:** Snackbar/Toast con código; registro en Firestore; captura de la respuesta API.  
- **Estado:** ☐

**CP-08-02 | Validaciones faltantes (negativo)**  
- **Pasos:** Intentar enviar sin foto o sin ubicación.  
- **Resultado esperado:** Botón “Enviar” deshabilitado; mensajes de validación clara.  
- **Evidencia:** Capturas.  
- **Estado:** ☐

**CP-08-03 | Corte de red durante envío (resiliencia)**  
- **Pasos:** Desconectar red al enviar.  
- **Resultado esperado:** Reintento automático o cola offline; sincroniza al reconectar.  
- **Evidencia:** Logs + registro posterior en Firestore.  
- **Estado:** ☐

---

### HU-09 – Visualizar reportes asignados (panel empresa)

**CP-09-01 | Listado y mapa con filtros (positivo)**  
- **Precondición:** Empresa autenticada; base con ≥10 reportes.  
- **Pasos:** Abrir panel → Aplicar filtros por **estado/ prioridad/tipo**.  
- **Resultado esperado:** Lista y mapa reflejan filtros; cada reporte muestra **foto, ubicación, clasificación**.  
- **Evidencia:** Capturas de lista y mapa con filtros activos.  
- **Estado:** ☐

**CP-09-02 | Clustering en mapa (usabilidad)**  
- **Pasos:** Hacer zoom in/out.  
- **Resultado esperado:** **Clustering** correcto de incidencias; no solapa pines.  
- **Evidencia:** Capturas comparativas.  
- **Estado:** ☐

**CP-09-03 | Sin resultados para filtro (negativo-controlado)**  
- **Pasos:** Filtro sin coincidencias.  
- **Resultado esperado:** Estado vacío informativo (“Sin reportes para este filtro”).  
- **Evidencia:** Captura del estado vacío.  
- **Estado:** ☐

---

### HU-10 – Actualizar estado de reporte

**CP-10-01 | Cambio de estado con aud**
