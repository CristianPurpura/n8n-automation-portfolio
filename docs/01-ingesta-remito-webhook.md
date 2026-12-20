# Workflow 01: Ingesta y Validación de Remitos (Webhook)

## Objetivo operativo
Exponer un endpoint de entrada para la recepción de remitos logísticos, validar los datos críticos antes de cualquier procesamiento posterior y devolver una respuesta HTTP clara según el resultado (`200 OK` o `400 Bad Request`).

- **Archivo:** `workflows/01-ingesta-remito-webhook.json`
- **Endpoint (modo prueba):** `POST http://localhost:5678/webhook-test/remito-nuevo`
- **Lógica de validación:** JavaScript en nodo `Code`

## Arquitectura del flujo
1. **Webhook (`POST`):** recibe el payload JSON con los campos `numero_remito`, `cliente`, `cuit`, `bultos` y `total`.
2. **Code (validación JS):** verifica que `numero_remito` y `cuit` no estén vacíos y que `total` sea un número positivo; acumula los errores detectados y expone el resultado booleano para el enrutamiento.
3. **If (derivación booleana):** separa los remitos válidos de los que tienen errores de carga.
4. **Respond to Webhook (salidas diferenciadas):**
   - Rama `true` (`200 OK`): devuelve `status: "ok"`, el `numero_remito` y un mensaje de confirmación.
   - Rama `false` (`400 Bad Request`): devuelve `status: "error"` junto con la lista de errores de validación.

## Pruebas realizadas (Postman)

### Caso 1 — Remito válido (rama `true`)
**Request (`POST`):**
```json
{
  "numero_remito": "0004-00018422",
  "cliente": "Distribuidora Ejemplo S.A.",
  "cuit": "30-71234567-9",
  "bultos": 12,
  "total": 145000
}
```
**Response (`200 OK`):**
```json
{
  "status": "ok",
  "numero_remito": "0004-00018422",
  "mensaje": "Remito recibido y validado correctamente"
}
```

### Caso 2 — Datos inválidos (rama `false`)
**Request (`POST`):**
```json
{
  "numero_remito": "",
  "cliente": "Distribuidora Ejemplo S.A.",
  "cuit": "",
  "bultos": 12,
  "total": -500
}
```
**Response (`400 Bad Request`):**
```json
{
  "status": "error",
  "errores": [
    "numero_remito es obligatorio",
    "cuit es obligatorio",
    "total debe ser un número positivo"
  ]
}
```

## Decisiones técnicas y deuda conocida
- **Validación temprana (*fail fast*):** rechazar payloads incompletos o importes inválidos en el borde evita propagar datos sucios hacia bases de datos, ERPs o modelos de IA.
- **Seguridad y portabilidad:** el flujo no utiliza credenciales externas ni expone secretos en el JSON exportado.
- **Próximas mejoras planificadas:** validar formato y dígito verificador de CUIT, exigir autenticación por header en el `Webhook` y vincular el flujo a un *Error Workflow* global.