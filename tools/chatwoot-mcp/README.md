# chatwoot-mcp

Servidor MCP mínimo para conectar Claude Code, Claude (web/desktop) o ChatGPT a nuestra instancia de Chatwoot (`https://crm.grupodines.com`). Usa la API de agente de Chatwoot con un token de acceso.

## Herramientas

| Herramienta | Qué hace | Visible para el cliente |
| --- | --- | --- |
| `chatwoot_list_inboxes` | Lista las bandejas (canales) | No |
| `chatwoot_list_conversations` | Lista conversaciones por estado, asignación, bandeja, etiquetas o texto (`q`) | No |
| `chatwoot_get_conversation` | Trae una conversación con sus últimos 20 mensajes (paginable con `before_message_id`) | No |
| `chatwoot_get_attachment` | Descarga un adjunto desde el servidor y devuelve su contenido (ver abajo) | No |
| `chatwoot_add_private_note` | Agrega una nota privada interna | No |
| `chatwoot_list_agents` / `chatwoot_list_teams` | Lista agentes y equipos (para obtener sus id) | No |
| `chatwoot_set_status` | Resuelve, deja pendiente, pospone (`snoozed_until` opcional) o reabre | No* |
| `chatwoot_assign` | Asigna o quita agente y/o equipo | No |
| `chatwoot_set_labels` | Reemplaza las etiquetas de la conversación | No |
| `chatwoot_set_priority` | Cambia o quita la prioridad | No |
| `chatwoot_search_contacts` | Busca contactos por nombre, email, teléfono o identificador; muestra en qué bandejas está cada uno | No |
| `chatwoot_list_contacts` / `chatwoot_filter_contacts` | Lista contactos (orden y etiquetas) o los filtra por condiciones (atributo, operador, valor) | No |
| `chatwoot_get_contact` | Trae un contacto completo: datos, atributos, bandejas con su `source_id`, etiquetas, notas y últimas 20 conversaciones | No |
| `chatwoot_create_contact` | Crea un contacto (opcional: identificador y bandeja) | No |
| `chatwoot_update_contact` | Edita nombre, email, teléfono, identificador, bloqueo y atributos. Pide `confirm=true` | No |
| `chatwoot_merge_contacts` | Une dos contactos duplicados: el absorbido se borra y sus conversaciones, mensajes, bandejas y notas pasan al que queda. **No se puede deshacer.** Pide `confirm=true` | No |
| `chatwoot_delete_contact` | Borra un contacto con todas sus conversaciones. **No se puede deshacer**; solo administradores. Pide `confirm=true` | No |
| `chatwoot_set_contact_labels` | Reemplaza las etiquetas del contacto | No |
| `chatwoot_add_contact_note` / `chatwoot_update_contact_note` / `chatwoot_delete_contact_note` | Notas privadas del contacto (editar y borrar piden `confirm=true`) | No |
| `chatwoot_list_contactable_inboxes` / `chatwoot_add_contact_to_inbox` | Bandejas donde se le puede abrir conversación al contacto, y vincularlo a una | No |
| `chatwoot_create_conversation` | Abre una conversación nueva para un contacto; opcionalmente guarda el mensaje original del cliente como nota privada | No |
| `chatwoot_send_reply` | Envía una respuesta al cliente por su canal | **Sí** |

\* Al resolver, las automatizaciones o bots de la bandeja pueden reaccionar (por ejemplo la encuesta de satisfacción o una respuesta automática) si están configurados.

### Contactos

Las herramientas que cambian o borran datos (`chatwoot_update_contact`, `chatwoot_merge_contacts`, `chatwoot_delete_contact`, editar y borrar notas) sin `confirm=true` solo devuelven una vista previa de lo que harían y no tocan nada. Se usan con `confirm=true` únicamente después del OK explícito de la persona.

Para unir duplicados (por ejemplo, el id privado de WhatsApp `@lid` y el contacto con el teléfono), el contacto que queda conserva su nombre, email, teléfono y atributos; los campos que le falten se completan con los del absorbido. Las conversaciones no se juntan en una: cada una sigue con su historial, ahora bajo el mismo contacto. La vista previa muestra los dos contactos, sus conversaciones, el resultado y los valores que se pierden.

### Adjuntos

`chatwoot_get_conversation` lista los adjuntos de cada mensaje con su `id`, nombre y tamaño. `chatwoot_get_attachment` (con `conversation_id`, `message_id` y opcionalmente `attachment_id`) los descarga del lado del servidor, así se pueden leer aunque el cliente no tenga acceso a `crm.grupodines.com`:

- Imágenes: se devuelven como imagen. Las de más de 1600 px o más de 1 MB se achican y pasan a JPEG.
- PDF: se devuelve el texto de cada página, armado por renglón y con las columnas separadas por `|` para que las tablas (cantidad, descripción, precio) no se mezclen. Si el PDF es escaneado (sin texto), se devuelven las primeras 5 páginas como imágenes. Con `pdf_as_images: true` se agregan las imágenes aunque tenga texto (útil para sellos, firmas o tablas).
- Texto (txt, csv, json, xml): se devuelve el texto.
- Audio, notas de voz y video: se transcribe la voz a texto con Whisper de Cloudflare Workers AI (de los videos solo el sonido). Necesita `CF_ACCOUNT_ID` y `CF_AI_TOKEN`; sin ellas devuelve solo los datos del archivo.
- Otros formatos (Word, Excel): solo los datos del archivo.

Leer conversaciones o adjuntos no marca nada como visto: el servidor nunca llama a `update_last_seen`.

Límite: 20 MB por adjunto. Solo se descargan archivos alojados en el mismo dominio que `CHATWOOT_URL`, y la URL sale de la API de Chatwoot, nunca del pedido.

`chatwoot_send_reply` solo existe si se define `CHATWOOT_ALLOW_SEND=true` (exactamente `true`). Por defecto el servidor no puede escribirle a ningún cliente.

## Uso remoto (recomendado)

El servidor corre en Easypanel (proyecto `chatwoot`, servicio `chatwoot-mcp`) y se publica en `https://crm.grupodines.com/mcp`. Nadie tiene que instalar nada en su PC.

Variables del servicio:

| Variable | Valor |
| --- | --- |
| `CHATWOOT_URL` | `https://crm.grupodines.com` |
| `CHATWOOT_ACCOUNT_ID` | `1` |
| `CHATWOOT_API_TOKEN` | Token del agente dedicado (ver abajo) |
| `MCP_SECRET` | Clave larga aleatoria (32+ caracteres) que protege el acceso |
| `CHATWOOT_ALLOW_SEND` | Dejar vacío. Solo `true` si se quiere permitir responder a clientes |
| `CF_ACCOUNT_ID` | Id de la cuenta de Cloudflare (Dines Group), para transcribir audios |
| `CF_AI_TOKEN` | Token de API de Cloudflare con permisos **Workers AI - Read** y **Workers AI - Edit** (plantilla "Workers AI") |
| `CHATWOOT_AI_DAILY_NEURONS` | Opcional. Tope diario de transcripción, por defecto `3000` (unos 60 minutos de audio), para no salir de lo gratis |

El token de Chatwoot conviene que sea de un agente dedicado (por ejemplo "Asistente Claude"), sumado solo a las bandejas que necesite: así lo que haga queda firmado con ese agente y solo ve esas bandejas. Se copia desde **Perfil → Token de acceso** de ese agente.

### Claude Code

```bash
claude mcp add --transport http --scope user chatwoot https://crm.grupodines.com/mcp --header "Authorization: Bearer <MCP_SECRET>"
```

### ChatGPT o Claude web/desktop

Agregá un conector personalizado con esta URL y sin autenticación:

```
https://crm.grupodines.com/mcp/<MCP_SECRET>
```

- ChatGPT: Configuración → Aplicaciones y conectores → modo desarrollador → Crear (o "Agregar servidor MCP personalizado").
- Claude: Configuración → Conectores → Agregar conector personalizado.

La URL con la clave da acceso a las conversaciones: no la compartas. Si se filtra, cambiá `MCP_SECRET` en Easypanel y volvé a desplegar; la URL vieja deja de funcionar.

## Uso local (alternativo)

Requiere Node.js 18 o superior y el token del agente.

### Instalación

```bash
cd tools/chatwoot-mcp
npm install
```

### Claude Code

```bash
claude mcp add chatwoot --scope user \
  -e CHATWOOT_URL=https://crm.grupodines.com \
  -e CHATWOOT_ACCOUNT_ID=1 \
  -e CHATWOOT_API_TOKEN=<token> \
  -- node /ruta/a/tools/chatwoot-mcp/server.mjs
```

En Windows usá la ruta completa, por ejemplo `node C:\\ruta\\tools\\chatwoot-mcp\\server.mjs`. El token queda en la configuración local de Claude Code (`~/.claude.json`), no en el repositorio.

Si habilitás `CHATWOOT_ALLOW_SEND=true`, forzá la confirmación antes de cada envío agregando esto a `~/.claude/settings.json`:

```json
{
  "permissions": {
    "ask": ["mcp__chatwoot__chatwoot_send_reply"]
  }
}
```

### Claude Desktop

En `claude_desktop_config.json` (Configuración → Desarrollador → Editar configuración):

```json
{
  "mcpServers": {
    "chatwoot": {
      "command": "node",
      "args": ["C:\\ruta\\tools\\chatwoot-mcp\\server.mjs"],
      "env": {
        "CHATWOOT_URL": "https://crm.grupodines.com",
        "CHATWOOT_ACCOUNT_ID": "1",
        "CHATWOOT_API_TOKEN": "<token>"
      }
    }
  }
}
```

Claude Desktop pide permiso la primera vez que se usa cada herramienta. Para `chatwoot_send_reply` elegí "Permitir una vez", nunca "Permitir siempre".
