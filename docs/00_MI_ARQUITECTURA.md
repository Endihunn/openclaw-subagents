# Mi Arquitectura de Sistema A2A

> Cómo diseñé mi ecosistema de agentes AI

---

## ⚠️ IMPORTANTE

**Este documento describe MI diseño personal.**

- ✅ Mi arquitectura específica (WarMech → Agentes)
- ✅ Mi esquema de puertos (18789, 19789, 20789, etc.)
- ✅ Mi protocolo de comunicación (A2A entre agentes)
- ✅ Mi framework de seguridad de 4 capas

**Requisitos previos (obtenidos de fuentes oficiales):**
- OpenClaw framework ([docs.openclaw.ai](https://docs.openclaw.ai))
- API Key de Kimi ([platform.moonshot.cn](https://platform.moonshot.cn/))
- Skills específicas (ver [documentación OpenClaw](https://docs.openclaw.ai))
- Blender MCP Addon ([Superhive](https://superhivemarket.com) - producto de pago)

---

## 🏗️ Mi Diagrama de Arquitectura

```
Richie (Usuario Humano)
    ↓
WarMech (Manager Agent) ← Puerto 18789
    ├─ CoyoBot (Ventas) ← Puerto 19789
    ├─ Gilgamesh (3D/IA) ← Puerto 20789
    ├─ Minerva (Calendario) ← Puerto 21789
    └─ Mercurio (Marketing) ← Puerto 22789
```

**Mi decisión de diseño:** Cada agente tiene puerto independiente para aislamiento completo. Si uno falla, los demás siguen funcionando.

---

## 📡 Mi Protocolo de Comunicación

### Flujo de Trabajo que diseñé:

```
1. Richie solicita tarea a WarMech (Manager)
   ↓
2. WarMech analiza y delega al agente especializado
   ↓
3. Agente ejecuta tarea usando sus skills
   ↓
4. Agente entrega resultado en ubicación acordada
   ↓
5. Agente reporta a WarMech
   ↓
6. WarMech confirma a Richie
```

**¿Por qué esta estructura?**
- WarMech centraliza la orquestación (un punto de control)
- Agentes son especialistas (no generalistas)
- Comunicación estructurada previene errores

### Métodos de comunicación que implementé:

| Método | Uso | Implementación |
|--------|-----|----------------|
| **sessions_spawn** | Delegar tarea compleja | Uso interno de OpenClaw |
| **sessions_send** | Mensaje directo rápido | Uso interno de OpenClaw |
| **Archivos .md** | Reportes estructurados | **Formato que diseñé** |
| **API REST** | WebUI Flask | **Código que escribí** |

---

## 🗂️ Mi Estructura de Archivos

**Diseño que creé para cada agente:**

```
~/{nombre-agente}-workspace/
├── memory/
│   ├── 2026-03-08.md              # Notas diarias (formato que uso)
│   └── MEMORY.md                  # Memoria persistente (mi template)
├── logs/
│   └── {agente}_webui.log         # Logs operación
├── IDENTITY.md                    # **Mi template de identidad**
├── SOUL.md                        # **Mi template de principios**
├── USER.md                        # **Mi template de contexto**
├── AGENTS.md                      # **Mi guía de operación**
├── MEMORY.md                      # **Mi documentación operativa**
└── webui.py                       # **Mi código Flask**
```

**Mi convención de nombres:**
- `WarMech_a_{Agente}_*.md` - Instrucciones de Manager a Agente
- `{Agente}_a_WarMech_*.md` - Reportes de Agente a Manager
- `TAREAS_*.json` - Tareas estructuradas (mi formato)

---

## 🔐 Mi Framework de Seguridad (4 Capas)

**Implementación propia que desarrollé:**

```
┌────────────────────────────────────────────┐
│  CAPA 1: SIGIL (Identidad)                 │
│  └─ Verificación identidad agente          │
│     **Scripts que escribí**                │
├────────────────────────────────────────────┤
│  CAPA 2: MayGuard (Scanning)               │
│  └─ Análisis código/configuraciones        │
│     **Scripts que escribí**                │
├────────────────────────────────────────────┤
│  CAPA 3: HK47 (Corrigibility)              │
│  └─ Capacidad de corrección ante errores   │
│     **Lógica que diseñé**                  │
├────────────────────────────────────────────┤
│  CAPA 4: AgentSteer (Monitoring)           │
│  └─ Monitoreo continuo del sistema         │
│     **Scripts de logging que escribí**     │
└────────────────────────────────────────────┘
```

---

## ⚙️ Componentes Técnicos de MI Sistema

### 1. Gateway OpenClaw (Software de terceros)

**Qué es:** Servidor WebSocket del framework OpenClaw  
**Dónde lo obtuve:** [docs.openclaw.ai](https://docs.openclaw.ai) (documentación oficial)  
**Cómo lo configuré:** Puerto único por agente (mi decisión)

**Mi esquema de puertos:**
| Agente | Puerto | URL Acceso |
|--------|--------|------------|
| WarMech | 18789 | http://localhost:18789/chat |
| CoyoBot | 19789 | http://localhost:19789/chat |
| Gilgamesh | 20789 | http://localhost:20789/chat |
| Minerva | 21789 | http://localhost:21789/chat |
| Mercurio | 22789 | http://localhost:22789/chat |

**Mi script de inicio:**
```bash
# Código que escribí para iniciar cada agente
openclaw --profile {agente} gateway --port {puerto} --allow-unconfigured
```

### 2. WebUI Flask (MI código)

**Qué es:** Dashboard de mensajes + API REST  
**Quién lo hizo:** **YO** (código Python que escribí)  
**Para qué:** Que WarMech pueda delegar tareas vía API

**Mi implementación:**
- Puerto 3001 para CoyoBot
- Puerto 3003 para Gilgamesh
- Endpoints: `/api/status`, `/api/delegar`, `/api/completar`

**Código:** Ver `examples/webui_template.py` (mi template)

### 3. Directorio de Comunicación (MI estructura)

**Diseño de carpetas que creé:**
```
~/Drive/War_Station/COMUNICACION/
├── WarMech_a_{Agente}_*.md       # **Mi formato de mensajes**
├── {Agente}_a_WarMech_*.md       # **Mi formato de reportes**
└── TAREAS_*.json                 # **Mi estructura de tareas**
```

---

## 🔄 Workflows que diseñé

### Workflow 1: Generación 3D Automatizada

**Proceso que diseñé:**
```
Richie: "Necesito modelo 3D"
    ↓
WarMech → Gilgamesh (sessions_spawn)
    ↓
Gilgamesh:
  1. Usa Hunyuan3D (software externo) para generar base
  2. Abre Blender MCP (**addon comprado en Superhive**) puerto 9876
  3. Refina con MIS scripts de automatización
  4. Exporta a .blend + .stl
    ↓
Gilgamesh → WarMech (reporte en MI formato)
    ↓
WarMech → Richie (resultado en Drive/)
```

**Mi contribución:**
- Scripts de automatización Python
- Workflow de integración Herramienta A → Herramienta B
- Formato de reporte estandarizado

### Workflow 2: Procesamiento Ventas

**Sistema que diseñé:**
```
Lead nuevo llega (WhatsApp Business - integración externa)
    ↓
CoyoBot (MI agente) recibe mensaje
    ↓
CoyoBot → WarMech (MI formato de notificación)
    ↓
WarMech evalúa y delega según tipo
    ↓
Reporte actualizado en MI estructura de Drive/
```

---

## 📊 Recursos de MI Sistema

**Hardware que USO:**
| Recurso | Especificación | Software que corre |
|---------|---------------|-------------------|
| GPU | RTX 4080 16GB | WarMech, Gilgamesh |
| RAM | 61GB | Sistema completo |
| Storage | SSD 2TB+ | Proyectos 3D, logs, backups |

**Software EXTERNO que integro:**
- OpenClaw framework
- Blender 5.0.1 + MCP Addon (comprado en Superhive)
- ComfyUI, FramePack, Hunyuan3D, AudioCraft
- Skills: Desktop Control, Agent Browser, etc.

**Software que YO CREÉ:**
- Scripts de automatización Python/Bash
- Configuraciones .json personalizadas
- Workflows de producción
- Sistema de backups automatizado

---

## 🎯 Principios de MI Diseño

### 1. **Aislamiento** (Mi decisión)
- Cada agente en puerto independiente
- Error en uno ≠ caída total

### 2. **Especialización** (Mi filosofía)
- Un agente = Una función principal
- No duplicar responsabilidades

### 3. **Comunicación Estructurada** (Mi formato)
- Mensajes en .md con frontmatter
- APIs REST para programación
- Archivos en Drive para persistencia

### 4. **Recuperación** (Mi sistema)
- Backups automatizados (scripts que escribí)
- Scripts de recovery post-fallo
- Documentación de troubleshooting (mi experiencia)

### 5. **Escalabilidad** (Mi arquitectura)
- Agregar agente = Crear perfil + workspace
- No tocar agentes existentes
- Jerarquía clara: Manager → Agentes

---

## 🚀 Próximos Pasos

Para replicar MI arquitectura:

1. **Obtener software base:**
   - OpenClaw ([docs.openclaw.ai](https://docs.openclaw.ai))
   - API Key Kimi ([platform.moonshot.cn](https://platform.moonshot.cn/))

2. **Ver MI documentación:**
   - [docs/01_MI_SETUP.md](01_MI_SETUP.md) - Cómo YO lo configuré
   - [docs/02_MI_EXPERIENCIA.md](02_MI_EXPERIENCIA.md) - Problemas que YO resolví

3. **Adaptar a tu caso:**
   - Usar mis templates como base
   - Modificar según tus necesidades
   - Documentar tus propios workflows

---

## 📚 Recursos

- **OpenClaw:** [docs.openclaw.ai](https://docs.openclaw.ai) (Framework base)
- **Blender MCP:** [Superhive Market](https://superhivemarket.com) (Addon de pago)
- **Kimi API:** [platform.moonshot.cn](https://platform.moonshot.cn/) (Necesitas API key)

---

*Arquitectura documentada por Richie*  
*Esta es MI implementación personal, no una guía oficial*
