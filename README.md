# Flujos de clase de n8n

Colección de workflows de [n8n](https://n8n.io/) para aprender automatización paso a paso: desde un primer trigger manual hasta agentes de IA conectados a Telegram, Google Calendar, Search Console y GA4 mediante MCP.

Cada archivo JSON es un workflow independiente que puedes importar en tu instancia. Los correos, dominios e identificadores son marcadores: tienes que sustituirlos por los tuyos.

## Inicio rápido

1. Arranca n8n en local y abre <http://localhost:5678>:

   ```bash
   npx n8n
   ```

2. Clona este repositorio:

   ```bash
   git clone https://github.com/pichu2707/n8n-repositorios.git
   ```

3. Crea un workflow vacío en n8n, abre el menú **⋯** y elige **Import from File**.
4. Selecciona `flujos-clase/01-iniciacion.json`.
5. Asigna tu credencial de Google Sheets y sustituye `TU_ID_DE_DOCUMENTO`.
6. Pulsa **Execute workflow**. Verás las filas de tu hoja en la salida del nodo.

## Flujos

### Fundamentos

| Archivo | Qué hace | Servicios |
| --- | --- | --- |
| `01-iniciacion` | Lee las filas de una hoja al ejecutarlo manualmente | Google Sheets |
| `02-seguimiento-tienda (1)` | Genera cada día un informe HTML con ventas de ejemplo y lo envía por correo | Gemini, Gmail |
| `02.1-seguimiento-tienda-importada` | El mismo informe que el 02, con trigger manual | Gemini, Gmail |
| `03-credeciales-gsheet` | Crea una pestaña en una hoja de cálculo para comprobar la credencial | Google Sheets |
| `04-variables` | Inserta en un documento el nombre del workflow y variables globales (`$vars`) | Google Docs |
| `05-If` | Recoge nombre y edad en un formulario y guarda los datos por una rama u otra según si la edad es mayor que 18 | Google Sheets |
| `06-Switch` | Clasifica las filas de una hoja según el dominio del correo | Google Sheets |
| `07-formulario` | Guarda en una hoja los envíos de un formulario de contacto | Google Sheets |
| `Form-clase` | Formulario mínimo con HTML propio y un campo de fecha | Ninguno |
| `Ejer-clase-cluster` | Ejercicio: segmenta usuarios por edad y color de pelo con If y Switch | Google Sheets |

### Gestión de errores

Los tres parten de un **Error Trigger**, que se ejecuta cuando falla otro workflow que lo tenga configurado como *Error Workflow*.

| Archivo | Qué hace |
| --- | --- |
| `10-EditFields - errores` | Extrae los datos del workflow que ha fallado y su error |
| `11-EditFields - comprobar formato` | Convierte los tipos de los campos y comprueba con If si existe el error |
| `13-EditFields - funcion` | Usa una expresión condicional para indicar si la ejecución fue manual o automática |

### IA y chatbots

| Archivo | Qué hace | Servicios |
| --- | --- | --- |
| `06-ChatBot` | Agente con memoria en el chat de n8n | OpenAI |
| `08-Conexion-Telegram` | Bot de Telegram que responde con IA | Telegram, Gemini |
| `09-resumen-docs` | Resume cada documento nuevo de una carpeta y añade el resultado a una hoja | Google Drive, Docs y Sheets, OpenAI, Wikipedia |
| `Chat-clase` | Punto de partida de un agente en Telegram, sin nodo de respuesta | Telegram, OpenAI |
| `Chat with the news` | Agente que consulta las noticias de BBC, The Verge y Hacker News por RSS | OpenAI |

### MCP (Model Context Protocol)

Un **servidor** MCP publica herramientas y un **cliente** MCP permite que un agente las use. Importa y publica primero el servidor y después el cliente.

| Servidor | Herramienta que publica | Cliente que lo usa |
| --- | --- | --- |
| `14-MCP` | Consultar eventos de Google Calendar | `15-AsistenteVirtual` |
| `MCP-Calendar` | Consultar y crear eventos de Google Calendar | `Jarvis` |
| `MCP-GA4-sites` | Consultar sesiones de Google Analytics 4 | `Jarvis` |
| `MCP-GSC` | Consultar datos de Search Console | `Jarvis` |
| `mcp-gsc` (raíz) | Consultar datos de Search Console por fechas | `agente-seo-ollama` (raíz) |
| `Ejem-MCP` | Listar los sitios verificados en Search Console | Ninguno |

| Cliente | Qué hace | Servicios |
| --- | --- | --- |
| `15-AsistenteVirtual` | Asistente que consulta tu calendario desde el chat de n8n. Usa `$vars` | OpenAI |
| `Jarvis` | Asistente SEO en Telegram que gestiona el calendario por MCP y avisa por Slack | OpenAI, Telegram, Slack |
| `agente-seo-ollama` (raíz) | Versión de Jarvis con un modelo local. Incluye instrucciones dentro del workflow | Ollama, Telegram, Google Calendar, Slack |

## Configuración

### Credenciales

Los JSON no incluyen credenciales. Créalas en n8n y asígnalas en cada nodo que las pida. No las escribas en los nodos ni las subas al repositorio.

### Nodo de la comunidad

Los flujos de Search Console (`Ejem-MCP`, `MCP-GSC` y `mcp-gsc`) necesitan el nodo de la comunidad `n8n-nodes-google-search-console`. Instálalo en **Settings > Community nodes** antes de importarlos.

### Marcadores

| Marcador | Sustitúyelo por |
| --- | --- |
| `TU_ID_DE_DOCUMENTO` | ID de tu hoja, documento o carpeta de Google |
| `TU_EMAIL@gmail.com` | Tu calendario de Google |
| `destinatario@ejemplo.com` | Correo que recibirá el informe |
| `TU_PROPERTY_ID` | ID de tu propiedad de GA4 |
| `https://www.tu-dominio.com/` | Tu propiedad verificada en Search Console |
| `TU_SLACK_ID`, `SLACK_ID_COMPANERO` | IDs de usuario de Slack |
| `tu-instancia.app.n8n.cloud`, `tu-dominio-fijo.ngrok-free.dev` | URL pública de tu instancia de n8n |

### Variables

`04-variables` y `15-AsistenteVirtual` usan las variables `saludo`, `despedida` y `NombreCurso`. La función de variables de n8n depende del plan; si no la tienes, sustituye las expresiones `$vars` por texto.

### Seguridad de los servidores MCP

> [!WARNING]
> Los servidores MCP de este repositorio no tienen autenticación y sus rutas son públicas. Antes de exponerlos a internet, cambia la ruta y activa la autenticación en el nodo **MCP Server Trigger**. Configura después la misma ruta y credencial en el cliente.

## Contribuir

1. Haz un fork y crea una rama: `git checkout -b feature/nombre-del-flujo`.
2. Descarga el workflow desde el menú **⋯ > Download** y guárdalo en `flujos-clase/`.
3. Sustituye los correos, IDs, dominios y tokens por marcadores.
4. Añade el flujo a la tabla correspondiente de este README.
5. Abre una pull request que explique qué enseña el flujo.

## Licencia

[MIT](LICENSE) © 2026 [Javi Lázaro](https://github.com/pichu2707)
