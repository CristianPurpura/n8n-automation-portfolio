# 03 - Error Workflow Global

## Objetivo operativo
Centralizar la captura, normalización y notificación de fallos en ejecuciones productivas de n8n (por ejemplo: cortes de API de IA, timeouts contra ERP o excepciones en ingesta de remitos), evitando fallos silenciosos que comprometan mercadería en tránsito o vencimientos de SLA.

## Ficha técnica
- **Archivo del flujo:** `workflows/03-error-workflow-global.json`
- **Nombre en n8n:** `03 - Error Workflow Global`
- **ID de instancia local:** `LQJ0CnqSaBxCScEX`
- **Estado requerido:** `Published / Active` (`true`)
- **Configuración crítica:** `settings.errorWorkflow` debe permanecer vacío para evitar bucles infinitos de auto-notificación.

## Arquitectura del flujo
`Error Trigger` → `Normalizar Incidente` (Code JS) → bifurcación en paralelo hacia:
1. `Generar Reporte JSON` (`Convert to File` v1.2): artefacto binario auditable con nombre sanitizado `incidente-<workflow_id>-<ejecucion_id>.json`.
2. `Notificar Alerta Webhook` (`HTTP Request` v4.5): despacho `POST` estructurado hacia canal externo de alertas.

## Contrato de salida (payload de alerta)
```json
{
  "evento": "error_workflow_n8n",
  "severidad": "alta",
  "fecha_hora_ar": "26/12/26, 11:30:25 a. m.",
  "timestamp_iso": "2026-12-26T14:30:25.766Z",
  "workflow": {
    "id": "2U4QyUgTx3nrkcwX",
    "nombre": "TMP - Smoke Test Error"
  },
  "ejecucion": {
    "id": "20",
    "modo": "webhook",
    "url": "http://localhost:5678/workflow/2U4QyUgTx3nrkcwX/executions/20"
  },
  "error": {
    "nodo": "Forzar Error Controlado",
    "tipo": "NodeOperationError",
    "mensaje": "Fallo controlado smoke test - timeout al consultar ERP logístico"
  },
  "resumen_alerta": "[ALERTA OPERATIVA] Fallo en \"TMP - Smoke Test Error\" | Nodo: Forzar Error Controlado | Ejecución: #20 (webhook) | Error: Fallo controlado smoke test - timeout al consultar ERP logístico"
}
```

## Buenas prácticas aplicadas
- **Seguridad:** no se exponen credenciales, API keys ni el `stack` crudo de la excepción; el mensaje de error se limpia de saltos repetidos y se trunca a 500 caracteres.
- **Sanitización de artefacto:** el nombre de archivo aplica `replace(/[^a-zA-Z0-9_-]/g, '_')` sobre IDs para evitar barras `/` o caracteres inválidos en almacenamiento o scripts.
- **Resiliencia:** `timeout: 5000` ms, `retryOnFail: true` (`maxTries: 2`) y `onError: "continueRegularOutput"` en el webhook de alerta para que una caída del canal externo no bloquee el reporte JSON de auditoría.
- **Zona horaria operativa:** marca temporal formateada en `America/Argentina/Buenos_Aires` junto al `timestamp_iso` en UTC.

## Evidencia de pruebas
1. **Prueba unitaria (canvas):** evento simulado del `Error Trigger` validado en ambas ramas (`Generar Reporte JSON` generó `incidente-1-231.json`, `518 B`; `Notificar Alerta Webhook` devolvió `200 OK` en `httpbin.org/post`).
2. **Prueba end-to-end (producción):** ejecución `#20` disparada vía `GET /webhook/test-error-global` desde el workflow temporal aislado `TMP - Smoke Test Error` (`id: 2U4QyUgTx3nrkcwX`), forzando un `NodeOperationError` en `Forzar Error Controlado`. El payload llegó completo a `httpbin.org/post` con `fecha_hora_ar: "26/12/26, 11:30:25 a. m."` y el flujo temporal fue posteriormente archivado fuera del listado activo.

## Puesta en producción (checklist de adaptación)
- Reemplazar la URL temporal `https://httpbin.org/post` en `Notificar Alerta Webhook` por el webhook entrante del canal corporativo (Slack, Microsoft Teams, Discord o Google Chat) usando credenciales/variables de entorno.
- Vincular los workflows operativos (`01-ingesta-remito-webhook` y `02-clasificacion-reclamos-ia`) desde `⋯ → Settings → Error Workflow` apuntando a `03 - Error Workflow Global` y republicarlos.
- Persistir el binario generado en `Generar Reporte JSON` en un bucket o carpeta de auditoría (S3, Google Drive o almacenamiento interno) si la política de cumplimiento lo exige.