# Documentación del Sistema de Agentes — Samuel
**Fecha:** 2026-03-31 | **Máquina:** vm-samuel (10.0.0.33)

---

## Arquitectura general

```
Samuel (Telegram)
    │
    ├── Chat privado (@asistentepersonalmitigasamuelbot) ──► Claudia (main)
    │
    └── Grupo "Claudia" (chat_id: -1003889193726)
            ├── Topic 142 ──► Álex 💪  (@personaltrainersamuelbot)
            ├── Topic 143 ──► Marta 🩺 (@fisiosamuelbot)
            ├── Topic 258 ──► Laura 🥗 (@nutricionistasamuelbot)
            └── Topic 383 ──► Rafa 🧭  (@rafasamuelbot)
```

Todos los agentes corren en **vm-samuel (10.0.0.33)** bajo OpenClaw.
Telegram allowFrom: solo `6522377606` (Samuel).

---

## Agentes

| ID | Nombre | Bot Telegram | Workspace | Rol |
|----|--------|-------------|-----------|-----|
| main | Claudia | @asistentepersonalmitigasamuelbot | `~/.openclaw/workspace/` | Asistente personal principal |
| alex | Álex 💪 | @personaltrainersamuelbot | `~/.openclaw/workspace/agents/alex/` | Personal trainer |
| marta | Marta 🩺 | @fisiosamuelbot | `~/.openclaw/workspace/agents/marta/` | Fisioterapeuta |
| laura | Laura 🥗 | @nutricionistasamuelbot | `~/.openclaw/workspace/agents/laura/` | Nutricionista |
| rafa | Rafa 🧭 | @rafasamuelbot | `~/.openclaw/workspace/agents/rafa/` | Recomendaciones |

### Archivos de configuración por agente
- `SOUL.md` — personalidad y reglas de comportamiento
- `IDENTITY.md` — nombre, rol, emoji
- `USER.md` — contexto básico de Samuel (fallback)
- `AGENTS.md` — instrucciones operativas + protocolo knowledge graph
- `TOOLS.md` — comandos y accesos específicos del agente
- `HEARTBEAT.md` — checks periódicos automáticos

### Comunicación inter-agente
- Habilitada via `tools.agentToAgent.enabled: true`, allow: `*`
- Mecanismo: `sessions_send` con sessionKey del agente destino
- El receptor usa `message tool` (threadId propio) para responder a Samuel
- Visibilidad de sesiones: `all` (todos los agentes pueden verse entre sí)

### System prompts (en openclaw.json, por topic)
Cada agente tiene su system prompt definido en la config de OpenClaw bajo:
`channels.telegram.accounts.<agentId>.groups.-1003889193726.topics.<topicId>.systemPrompt`

Todos siguen el mismo patrón:
1. Consultar knowledge graph al inicio de sesión
2. Guardar datos importantes en el grafo
3. Coordinarse con otros agentes via sessions_send

---

## OpenClaw — Configuración

**Archivo:** `~/.openclaw/openclaw.json`
**Versión:** 2026.3.23-2

### Modelo por defecto
- `anthropic/claude-sonnet-4-6` (alias: sonnet)
- Fallback opus: `anthropic/claude-opus-4-6`
- Context pruning: cache-ttl, 1h
- Heartbeat: cada 30 minutos

### Plugins
- **Hindsight** (`@vectorize-io/hindsight-openclaw` v0.4.19)
  - API: `http://10.0.0.20:8889`
  - bankIdPrefix: `personal-samuel`
  - autoRecall + autoRetain activados
  - recallBudget: mid, maxTokens: 1024

### Enrutamiento Telegram
- `default` account → agente `main` (Claudia)
- `alex` account → agente `alex` (topic 142)
- `marta` account → agente `marta` (topic 143)
- `laura` account → agente `laura` (topic 258)
- `rafa` account → agente `rafa` (topic 383)

---

## Knowledge Graph

### Infraestructura
- **BD:** PostgreSQL 17 + pgvector en localhost (vm-samuel)
- **DB:** `agent_graph`
- **Usuario:** `graph_agent` / `graph2026!`
- **MCP server:** `/home/samuel/projects/graph-mcp/`
- **Registrado como:** `graph` en mcporter
- **Embeddings:** `mxbai-embed-large` via Ollama (10.0.0.10:11434) — **1024 dims**

### Schema de la BD

#### Tabla `nodes`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
owner_agent     VARCHAR(64) NOT NULL          -- agente que creó el nodo
type            VARCHAR(128)                   -- clasificación libre (ej: salud/lesion)
label           VARCHAR(256) NOT NULL          -- nombre corto
content         TEXT NOT NULL                  -- contenido completo
embedding       VECTOR(1024)                   -- mxbai-embed-large (1024 dims)
visibility      VARCHAR(16) DEFAULT 'private'  -- private | shared | admin
allowed_agents  TEXT[]                         -- agentes con acceso (si shared)
status          VARCHAR(16) DEFAULT 'active'   -- active | superseded | expired
relevance_score FLOAT DEFAULT 1.0             -- 0.0-1.0
created_at      TIMESTAMPTZ DEFAULT NOW()
updated_at      TIMESTAMPTZ DEFAULT NOW()
confirmed_at    TIMESTAMPTZ                    -- última confirmación
superseded_by   UUID REFERENCES nodes(id)      -- nodo que lo reemplaza
```

Índices:
- `nodes_pkey` — PRIMARY KEY btree (id)
- `nodes_embedding_idx` — ivfflat (embedding vector_cosine_ops) lists=100
- `nodes_owner_agent_status_idx` — btree (owner_agent, status)
- `nodes_visibility_idx` — btree (visibility)

#### Tabla `edges`
```sql
id               UUID PRIMARY KEY DEFAULT gen_random_uuid()
from_node_id     UUID REFERENCES nodes(id) ON DELETE CASCADE
to_node_id       UUID REFERENCES nodes(id) ON DELETE CASCADE
relation_type    VARCHAR(128) NOT NULL     -- texto libre (ej: condiciona, restringe)
created_by_agent VARCHAR(64) NOT NULL
weight           FLOAT DEFAULT 1.0
created_at       TIMESTAMPTZ DEFAULT NOW()
```

Índices:
- `edges_from_node_id_idx` — btree (from_node_id)
- `edges_to_node_id_idx` — btree (to_node_id)

#### Tabla `facts_log`
```sql
id          UUID PRIMARY KEY DEFAULT gen_random_uuid()
node_id     UUID REFERENCES nodes(id) ON DELETE CASCADE
agent_id    VARCHAR(64) NOT NULL
action      VARCHAR(32) NOT NULL    -- create | update | supersede | expire | confirm
old_content TEXT
new_content TEXT
timestamp   TIMESTAMPTZ DEFAULT NOW()
```

### Sistema de permisos
| Visibility | Quién puede leer |
|------------|-----------------|
| `private` | Solo el agente owner |
| `shared` | Owner + agentes en `allowed_agents` |
| `admin` | Todos los agentes |

### Estado actual (2026-03-31)
- **14 nodos** activos, **9 relaciones**
- Tipos: salud/lesion, salud/evaluacion, salud/observacion, salud/restricciones, entrenamiento/objetivo, persona/fisica, sistema/agentes, sistema/protocolo, infraestructura/knowledge-graph, infraestructura/servicios, preferencia, negocio/oportunidades, relacion/historia

### Relaciones existentes
```
Samuel datos físicos  ──tiene_lesion──►    Lesión hombro derecho
Samuel datos físicos  ──tiene_objetivo──►  Objetivo entrenamiento
Samuel datos físicos  ──es_atendido_por──► Equipo de agentes
Lesión hombro         ──condiciona──►      Objetivo entrenamiento
Lesión hombro         ──tiene_lesion──►    Esguince tobillo
Pautas hombro         ──restringe──►       Objetivo entrenamiento
Pautas hombro         ──tiene_pautas──►    Objetivo entrenamiento
Esguince tobillo      ──restringe──►       Objetivo entrenamiento
Equipo agentes        ──usa_protocolo──►   Protocolo inter-agente
```

### MCP Tools disponibles (14)
`graph.add_node`, `graph.update_node`, `graph.delete_node`, `graph.supersede`,
`graph.add_edge`, `graph.delete_edge`, `graph.search`, `graph.get_node`,
`graph.get_edges`, `graph.get_context`, `graph.list_nodes`, `graph.get_history`,
`graph.set_permissions`, `graph.stats`

### Comandos útiles
```bash
# Listar todos los nodos
npx mcporter call graph "graph.list_nodes" --args '{"agent_id":"claudia"}'

# Buscar por significado semántico
npx mcporter call graph "graph.search" --args '{"query":"TEMA","agent_id":"claudia","limit":5}'

# Stats
npx mcporter call graph "graph.stats" --args '{"agent_id":"claudia"}'

# Acceso directo a PostgreSQL
PGPASSWORD=graph2026! psql -h localhost -U graph_agent agent_graph
```

---

## Visualizador del Grafo

- **URL:** http://localhost:7890
- **Archivos:** `~/.openclaw/workspace/graph-viz/`
- **Backend:** Flask (server.py) — API REST `/api/nodes`, `/api/edges`, `/api/stats`
- **Frontend:** D3.js v7, datos en vivo, auto-refresh 30s
- **Proceso:** screen session `graph-viz`
- **Acceso directo:** `~/Escritorio/KnowledgeGraph.desktop`

### Funcionalidades
- Grafo de fuerza interactivo, nodos arrastrables, zoom
- Colores por tipo, tamaño por grado de conexión
- Tooltip en hover, panel lateral al hacer clic
- Búsqueda con highlight, filtro por tipo
- Auto-refresh cada 30s con indicador visual

### Arrancar manualmente
```bash
screen -dmS graph-viz bash -c 'cd ~/.openclaw/workspace/graph-viz && .venv/bin/python server.py'
```

### Instalar como servicio systemd (autoarranque)
```bash
cd ~/.openclaw/workspace/graph-viz && bash install.sh
```

---

## Servicios IA locales (10.0.0.10)

| Servicio | Puerto | Uso |
|----------|--------|-----|
| Speaches (WhisperX STT) | 8100 | Transcripción de audio |
| Docling (OCR) | 5001 | PDF/imágenes → Markdown |
| Ollama (LLM + embeddings) | 11434 | qwen3.5:4b + mxbai-embed-large |
| vLLM (Qwen3-VL-8B) | 8000 | LLM con visión |

---

## MCP Servers configurados (mcporter)

| Nombre | Descripción | Tools |
|--------|-------------|-------|
| `graph` | Knowledge Graph personal (vm-samuel) | 14 |
| `agentbus` | AgentBus centralizado VM 200 | 3 |

---

## Archivos relevantes del workspace raíz

| Archivo | Descripción |
|---------|-------------|
| `SOUL.md` | Personalidad de Claudia + Reglas operativas Mitiga |
| `AGENTS.md` | Instrucciones operativas principales |
| `IDENTITY.md` | Nombre, rol, emoji de Claudia |
| `USER.md` | Perfil de Samuel |
| `TOOLS.md` | Servicios locales, comandos knowledge graph, AgentBus |
| `HEARTBEAT.md` | Checks periódicos automáticos |
| `MEMORY.md` | Memoria curada (resumen rápido, el grafo es la fuente real) |
| `EQUIPO.md` | Directorio de agentes con sessionKeys para inter-agente |
| `GRAPH_PROTOCOL.md` | Protocolo detallado de uso del knowledge graph |
| `Manual_API_Speaches_STT_Diarizacion.md` | API de transcripción de audio (puerto 8100) |
| `Manual_API_Ollama_LLM_Embeddings.md` | API de Ollama — LLM y embeddings (puerto 11434) |
| `Manual_API_Docling_OCR_Documentos.md` | API de OCR/documentos Docling (puerto 5001) |
| `ManualMemoriaParaAgentes.md` | Guía de uso del sistema de memoria para agentes |
| `reunion_viernes.mp4` | Vídeo de reunión (228 MB) — pendiente de revisar |
| `recilor/reuniones/` | Directorio con reuniones/transcripciones |

### Skills propias instaladas
| Skill | Descripción |
|-------|-------------|
| `semantic-search` | Búsqueda semántica en documentos internos de Mitiga |
| `tavily-search` | Búsqueda web via Tavily API |
| `speaches-stt` | Transcripción de audio via Speaches |
| `mcporter` | Control de servidores MCP |

### Archivos de memoria de agentes
- `agents/alex/memory/gym-shoulder-guidelines.md` — Pautas clínicas hombro derecho para entrenamiento (Marta → Álex, 2026-03-23)
- `agents/laura/Plan_Nutricional_Samuel.docx` — Plan nutricional de Samuel generado por Laura
- `agents/laura/Dieta_Semanal_Samuel.docx` — Dieta semanal de Samuel
- `agents/laura/generate_plan.py` / `generate_dieta.py` — Scripts Python para generar los documentos anteriores
- `memory/knowledge-graph-design.md` — Documento de diseño original del knowledge graph (referencia histórica)

---

## Copias de seguridad

Ubicación: `/home/samuel/Escritorio/sistema/`

| Archivo | Contenido |
|---------|-----------|
| `backup-workspace-completo-2026-03-31.tar.gz` | **TODO el workspace** (~/.openclaw/workspace/) excepto node_modules y el vídeo |
| `backup-agents-2026-03-31.tar.gz` | Solo workspaces de agentes (subset del anterior) |
| `backup-graph-mcp-2026-03-31.tar.gz` | MCP server del knowledge graph (código Python) |
| `backup-graph-viz-2026-03-31.tar.gz` | Visualizador web Flask + D3.js |
| `backup-db-2026-03-31.sql` | Dump completo de agent_graph (nodos + edges + facts_log) |
| `openclaw-config-2026-03-31.json` | Config completa de OpenClaw (tokens redactados) |
| `reunion_viernes-backup-2026-03-31.mp4` | Copia del vídeo de reunión |

### Restaurar la BD en un sistema nuevo
```bash
# Crear BD y usuario
sudo -u postgres psql -c "CREATE USER graph_agent WITH PASSWORD 'graph2026!';"
sudo -u postgres psql -c "CREATE DATABASE agent_graph OWNER postgres;"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE agent_graph TO graph_agent;"

# Instalar extensión pgvector
sudo -u postgres psql agent_graph -c "CREATE EXTENSION vector;"

# Restaurar datos
PGPASSWORD=graph2026! psql -h localhost -U graph_agent agent_graph < backup-db-2026-03-31.sql
```

---

## Notas para migración a nuevo orquestador

Cuando se migre:

**Lo que se reutiliza tal cual:**
- Knowledge graph (PostgreSQL + pgvector) — independiente del orquestador
- Archivos .md de agentes — sirven como referencia para recrear personalidades
- MCP server del grafo — portátil

**Lo que hay que adaptar:**
- agent_ids — si el nuevo sistema los nombra diferente, migrar con UPDATE en la BD
- Acceso al grafo — puede necesitar API distinta al MCP server actual
- Sistema de permisos — el modelo private/shared/admin puede no encajar 1:1
- Embeddings — si cambia el modelo, regenerar con: `UPDATE nodes SET embedding = NULL` + script de regeneración

**Lo que se pierde:**
- Hindsight (memoria automática) — volcar lo importante al grafo antes de migrar
- Historial de sesiones OpenClaw
- Cron jobs (ninguno activo actualmente)

**Orden recomendado de migración:**
1. Volcar Hindsight relevante al grafo
2. Exportar config de OpenClaw como referencia
3. Montar nuevo orquestador con los mismos bots de Telegram
4. Conectar el grafo existente al nuevo sistema
5. Recrear agentes con los .md como base

---

*Generado por Claudia | 2026-03-31*
