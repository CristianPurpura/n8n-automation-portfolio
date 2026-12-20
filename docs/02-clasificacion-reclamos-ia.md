# Workflow 02: Clasificación Inteligente de Reclamos Logísticos (IA)

## Objetivo operativo
Automatizar la recepción y el triage inicial de reclamos de clientes (roturas, faltantes, demoras o pedidos administrativos) para derivarlos al equipo correcto con un SLA definido, reduciendo la revisión manual en mesa de entradas logística.

- **Archivo:** `workflows/02-clasificacion-reclamos-ia.json`
- **Endpoint (modo prueba):** `POST http://localhost:5678/webhook-test/reclamo-nuevo`
- **Modelo LLM:** Google Gemini (`models/gemini-3.5-flash-lite`)

## Arquitectura del flujo
1. **Webhook (`POST`):** recibe el payload JSON con el mensaje crudo en `body.mensaje`.
2. **Basic LLM Chain:** procesa el texto entrante (`{{ $json.body.mensaje }}`) con instrucciones de análisis logístico.
3. **Google Gemini Chat Model:** ejecuta la inferencia sobre `models/gemini-3.5-flash-lite`.
4. **Structured Output Parser:** estructura la salida desde un ejemplo JSON con los campos `categoria`, `urgencia`, `numero_remito`, `resumen` y `requiere_intervencion_humana`.
5. **If (derivación por prioridad):** evalúa `{{ $json.output.urgencia.toLowerCase() }}` igual a `alta` para evitar fallos por diferencias de mayúsculas/minúsculas.
6. **Respond to Webhook (salidas diferenciadas):**
   - `Responder - Urgente` (`true`): `estado: "alerta_urgente"`, `cola_asignada: "supervision-logistica"`, `sla_horas: 2`.
   - `Responder - Estandar` (`false`): `estado: "ticket_estandar"`, `cola_asignada: "atencion-cliente"`, `sla_horas: 24`.

## Pruebas realizadas (Postman)

### Caso 1 — Reclamo urgente (rama `true`)
**Request:**
```json
{
  "mensaje": "Hola, recién recibimos el remito 0004-00018422 y vinieron 2 bultos rotos y falta mercadería. Necesitamos solución urgente."
}
```
**Response (`200 OK`):**
```json
{
  "estado": "alerta_urgente",
  "cola_asignada": "supervision-logistica",
  "sla_horas": 2,
  "clasificacion": {
    "categoria": "Rotura y faltante de mercadería",
    "urgencia": "Alta",
    "numero_remito": "0004-00018422",
    "resumen": "El cliente recibió el remito 0004-00018422 con 2 bultos rotos y faltante de mercadería, solicitando una solución urgente.",
    "requiere_intervencion_humana": true
  }
}
```

### Caso 2 — Solicitud administrativa (rama `false`)
**Request:**
```json
{
  "mensaje": "Hola, cuando puedan me pasan la copia de la factura del pedido de la semana pasada? No hay apuro, gracias."
}
```
**Response (`200 OK`):**
```json
{
  "estado": "ticket_estandar",
  "cola_asignada": "atencion-cliente",
  "sla_horas": 24,
  "clasificacion": {
    "categoria": "Solicitud de documentación",
    "urgencia": "Baja",
    "numero_remito": "",
    "resumen": "El cliente solicita la copia de la factura del pedido realizado la semana pasada.",
    "requiere_intervencion_humana": true
  }
}
```

## Decisiones técnicas y deuda conocida
- **Normalización defensiva:** al usar *Generate From JSON Example*, el modelo devolvió valores capitalizados (`"Alta"`) y categorías combinadas (`"Rotura y faltante de mercadería"`). Por eso el nodo `If` compara en minúsculas con `.toLowerCase()`.
- **Seguridad:** el JSON exportado no incluye API Keys (solo referencias a la credencial). Al importar el flujo en otra instancia de n8n se debe cargar una credencial propia de **Google Gemini(PaLM) Api** con acceso a `models/gemini-3.5-flash-lite`.
- **Próximas mejoras planificadas:** migrar a esquema JSON estricto con valores `enum` cerrados, agregar manejo global de fallos (*Error Workflow*) y conectar cada rama a notificación/registro real.