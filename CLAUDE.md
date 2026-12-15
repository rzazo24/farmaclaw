# Farmaclaw

Agente de research para consejo farmacéutico que funciona dentro de Claude Code. Consulta fuentes fiables mediante servidores MCP propios (stdio, Python + FastMCP):

- **cima** (`mcp/cima/server.py`): API REST de CIMA (AEMPS). Medicamentos autorizados en España (por nombre, principio activo o CN), presentaciones con su CN, fichas técnicas, prospectos, problemas de suministro, notas de seguridad y materiales informativos.
- **pubmed** (`mcp/pubmed/server.py`): NCBI E-utilities. Búsqueda de artículos, abstracts y texto completo de copias abiertas: PMC/Europe PMC (`mcp/pubmed/pmc.py`) y PDF vía Unpaywall (`mcp/pubmed/pdf.py`). Incluye LactMed (`mcp/pubmed/lactmed.py`) desde un índice local en `data/lactmed.json.gz`.
- **elactancia** (`mcp/elactancia/server.py`): e-lactancia.org (APILAM), compatibilidad con la lactancia en español. Sin API: buscador `/megasearch/` (JSON) + ficha HTML. CC BY-NC-SA 4.0: no comercial, con atribución; solo consultas bajo demanda (1 req/s, caché 24 h), nunca descargas masivas.
- **calculos** (`mcp/calculos/server.py`): calculadora determinista sin red ni IA (`dosis_pediatrica`, `convertir`), con `Decimal`. Solo hace cuentas; los datos de partida salen de la ficha técnica. Errores claros, nunca un número inventado.

Todos se registran en `.mcp.json` y Claude Code los arranca solo.

Web privada (`web/`): página para consultar desde cualquier navegador; lanza `claude -p` limitado al agente y a estos MCP (`--tools Agent`, `--strict-mcp-config`). Sale a internet por Tailscale Funnel (puerto 8443) con contraseña + TOTP. La contraseña y el secreto viven en `~/.config/farmaclaw/web.json`: nunca los pidas ni los muestres en el chat; se cambian con `web/configurar.py` en una terminal.

## Consultas clínicas
Para cualquier pregunta farmacéutica, delega en el agente **research** (`.claude/agents/research.md`) pasándole la pregunta del usuario tal cual (sin añadir indicaciones, pistas ni lo que esperas que responda) y **devuelve su respuesta tal cual**: sin resumirla, sin reformularla ("el agente dice…") y sin añadir información propia, que no tendría cita. Si quieres comentar algo (p. ej. una mejora del proyecto), sepáralo claramente después de la respuesta. Reglas del agente:
- Solo información obtenida de las herramientas en la conversación; si no la hay: "No he encontrado evidencia".
- Cada afirmación clínica con cita y enlace: [CIMA: nombre, sección X] o [PMID: 12345678]. Nada de mecanismos o datos sin fuente; los consejos prácticos van marcados como "Consejo práctico (no procede de las fuentes)".
- Prioridad: ficha técnica CIMA > guías de práctica clínica, metaanálisis y revisiones sistemáticas > ensayos > casos clínicos (solo apoyo).
- Dudas de diagnóstico: no diagnostica; aporta, con fuentes, si un síntoma puede ser un efecto adverso (4.8), cuándo derivar (ficha/prospecto) y qué dicen las guías (PubMed, tipos Practice Guideline/Guideline).
- Síntomas menores (¿tratar o derivar?): medicamentos sin receta (`buscar_medicamento(solo_sin_receta=True)`, filtro `receta=0` de la API) y sus prospectos (secciones 2 y 3): criterios de derivación tal cual, por producto, sin generalizar ni elegir tratamiento.
- Interacciones: leer la 4.5 de ambos fármacos; mecanismo, relevancia y manejo; aviso de contrastar con Bot PLUS.
- Formato móvil: respuesta breve (2-4 frases), detalle y referencias.
- Nunca pedir ni guardar datos identificativos de pacientes.

## Reglas para los servidores MCP
- Respuestas compactas: nunca documentos enteros, solo lo pedido. Secciones de más de 8.000 caracteres se sirven por partes (`parte=N`). Siempre un campo `fuente` con URL pública.
- Errores con `ToolError`, claros y en español.
- Timeout de 15 s y un reintento. Caché en memoria con TTL de 1 h.
- Logs solo a stderr (stdout es el canal MCP).
- `mcp<2` fijado en `pyproject.toml`: la v2 del SDK renombra FastMCP a MCPServer.

## Particularidades de las APIs (comprobadas)
- CIMA: `/psuministro?nregistro=` ignora el parámetro; hay que ir por presentación: `/psuministro/{cn}`.
- CIMA: una sección inexistente devuelve 200 con `{"error": ...}`.
- CIMA: la búsqueda por nombre es por subcadena ("omeprazol" trae "esomeprazol"). Por nombre no salen las marcas (Depakine): se busca siempre por nombre Y por principio activo (`practiv1`, que entiende "valproato" = "valproico").
- CIMA: `/medicamentos` pagina de 200 en 200 (`pagina`, `totalFilas`; ignora `tamanioPagina`). Se leen páginas hasta 400 resultados por campo (nombre y principio activo) y `buscar_medicamento` avisa si hay más de los 15 mostrados o se llega al límite. Los filtros (`comerc=1`, `receta=0`) se pasan a la API para que quepan más resultados útiles en ese límite.
- CIMA: las fechas son medianoche de Madrid en ms; convertir con `Europe/Madrid`, no UTC (saldría el día anterior).
- PubMed: artículos recientes pueden no tener MeSH todavía.
- PMC (texto completo): PMID → PMC con `esummary` de PubMed (`articleids`, `idtype=pmc`); `elink` con `linkname=pubmed_pmc` dejó de devolver enlaces en diciembre de 2026 y el conversor `idconv` se ha movido a pmc.ncbi.nlm.nih.gov y no encuentra muchos artículos. `efetch db=pmc` da JATS XML; algunas editoriales (p. ej. Cochrane) no permiten el XML completo: viene sin `<body>` y con un comentario "does not allow downloading of the full text".
- Europe PMC: `fullTextXML` da 500 a ratos con el mismo artículo (se reintenta y se informa como fallo del servicio, no como «no existe»); las páginas `?pdf=render` responden 403 a programas: no se usan.
- Unpaywall: exige `email` en cada consulta (variable `UNPAYWALL_EMAIL`, nunca en el repo). Los PDF se descargan solo de URLs cuyas IP sean todas `is_global` (fuera red local y 100.64.0.0/10 de Tailscale), con redirecciones seguidas a mano (máx. 5, cada destino validado) y máx. 25 MB contados durante la descarga.
- `claude -p` (web, evaluación, anclaje): lanzar siempre con `--strict-mcp-config --mcp-config .mcp.json`; sin ello arranca con los MCP en «pending» y el subagente research puede nacer sin herramientas. La VM tiene 1 CPU y los 4 servidores tardan ~30 s en conectar: se lanza con `MCP_TIMEOUT=60000` (comprobado que controla esa espera). La web avisa en el progreso si algún servidor no ha conectado.
- LactMed: la web tiene reCAPTCHA y `efetch` no da el texto de Bookshelf; se usa el tar.gz oficial de `ftp.ncbi.nlm.nih.gov/pub/litarch/` (NBK501922). Títulos en inglés USAN (acetaminophen, albuterol, dipyrone): ver `SINONIMOS`.

## Cómo probar
```bash
uv sync                          # dependencias (incluye pytest)
uv run python mcp/pubmed/lactmed.py   # crear/actualizar índice de LactMed
uv run pytest                    # todas las pruebas (tests/)
uv run pytest -m "not red"       # solo las que no llaman a APIs externas
claude mcp list                  # los cuatro deben salir "✔ Connected"
```
Al tocar un servidor, añade su prueba en `tests/`: las de parseo con datos de ejemplo (sin red) y las de API marcadas con `@pytest.mark.red`.
Al cambiar el prompt del agente, un comando o un servidor, ejecuta la evaluación (`evaluacion/README.md`): `--rapido` (5 casos) o la categoría afectada. Con la suscripción Pro, 5 casos consumen ~15-18 % de la ventana de 5 h y la evaluación completa ~70-80 %: no la lances sin que el usuario lo pida. Los criterios de `evaluacion/casos.yaml` los valida un farmacéutico (`revisado: true`): no los cambies ni los marques como revisados por tu cuenta.

Consulta de ejemplo en Claude Code: "¿Interacción entre omeprazol y clopidogrel?"
