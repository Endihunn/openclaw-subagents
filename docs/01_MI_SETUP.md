# Mi Setup de OpenClaw

> Cómo YO configuré mi ecosistema de agentes paso a paso

---

## ⚠️ IMPORTANTE

**Este documento describe MI configuración personal.**

- ✅ Pasos que YO seguí para instalar
- ✅ Archivos que YO creé
- ✅ Rutas que YO uso en MI sistema
- ✅ Decisions que YO tomé

**Requisitos previos (obtenidos de fuentes oficiales):**
- OpenClaw ([docs.openclaw.ai](https://docs.openclaw.ai))
- Node.js 22+ ([nodejs.org](https://nodejs.org))
- API Key Kimi ([platform.moonshot.cn](https://platform.moonshot.cn/))

---

## 🚀 Paso 1: Instalar OpenClaw

### Mi experiencia:

**Primero verifiqué Node.js:**
```bash
node --version
# Resultado: v22.11.0 ✅
```

**Instalé OpenClaw global:**
```bash
npm install -g @openclaw/cli

# Verifiqué instalación
which openclaw
# /home/warmech/.npm-global/bin/openclaw ✅

openclaw --version
# 2026.2.26 ✅
```

**Ejecuté setup inicial:**
```bash
openclaw setup
# Creó: ~/.openclaw/openclaw.json
#        ~/.openclaw/workspace/
#        ~/.openclaw/credentials/
```

---

## 🔑 Paso 2: Configurar Mi API Key

### Lo que YO hice:

1. **Fui a** [platform.moonshot.cn](https://platform.moonshot.cn/)
2. **Crear cuenta** con mi email
3. **Generé API key** (empieza con `sk-`)
4. **La guardé en** `~/.openclaw/openclaw.json`:

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "moonshot/kimi-k2"
      }
    }
  },
  "env": {
    "vars": {
      "MOONSHOT_API_KEY": "sk-mi-api-key-aqui"
    }
  }
}
```

**Verifiqué configuración:**
```bash
openclaw doctor
# ✅ JSON válido

openclaw models status
# Primary: moonshot/kimi-k2, Auth: OK ✅
```

---

## 📁 Paso 3: Crear Mi Estructura de Directorios

### Para WarMech (Manager):

```bash
mkdir -p ~/.openclaw/workspace/{memory,logs}
mkdir -p ~/Drive/War_Station/COMUNICACION
```

**Archivos que YO creé:**
- `~/.openclaw/workspace/IDENTITY.md`
- `~/.openclaw/workspace/SOUL.md`
- `~/.openclaw/workspace/USER.md`
- `~/.openclaw/workspace/AGENTS.md`
- `~/.openclaw/workspace/MEMORY.md`

### Para CoyoBot (mi agente de ventas):

```bash
mkdir -p ~/coyobot-workspace/{memory,logs}
mkdir -p ~/coyobot-workspace/skills
```

**Perfil de OpenClaw que YO configuré:**
```bash
mkdir -p ~/.openclaw-coyobot

# YO escribí este archivo:
cat > ~/.openclaw-coyobot/openclaw.json << 'EOF'
{
  "meta": {
    "lastTouchedVersion": "2026.2.26",
    "lastTouchedAt": "2026-03-01T16:00:00.000Z"
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "moonshot/kimi-k2"
      },
      "workspace": "/home/warmech/coyobot-workspace",
      "compaction": {
        "mode": "safeguard"
      },
      "maxConcurrent": 4
    },
    "list": [
      {
        "id": "coyobot",
        "name": "CoyoBot",
        "workspace": "/home/warmech/coyobot-workspace",
        "agentDir": "/home/warmech/.openclaw-coyobot/agents/coyobot/agent"
      }
    ]
  },
  "gateway": {
    "port": 19789,
    "mode": "local",
    "bind": "loopback",
    "auth": {
      "mode": "none"
    }
  }
}
EOF
```

**Mi decisión:** Puerto 19789 para CoyoBot (único, no conflictos)

---

## 📄 Paso 4: Crear Mis Archivos de Identidad

### MI IDENTITY.md (template que YO diseñé):

```markdown
# IDENTITY.md - Who Am I?

- **Name:** CoyoBot
- **Creature:** Agente de Ventas y Atención
- **Vibe:** Profesional, eficiente, amigable
- **Emoji:** 💬
- **Avatar:** ~/assets/coyobot_avatar.png

---

## Especialización
- **Ventas:** Proceso leads y cotizaciones
- **Atención:** Respondo consultas de clientes

## Jerarquía
**Manager:** WarMech
**Usuario:** Richie
**Hermanos:** WarMech, Gilgamesh, Minerva, Mercurio
```

### MI SOUL.md (principios que YO definí):

```markdown
# SOUL.md - CoyoBot

## Frase Identitaria
"Convierto consultas en ventas. Cada mensaje es una oportunidad."

## Core Truths
**1. La velocidad importa.** Responder en < 2 horas.
**2. La claridad vende.** Sin jerga técnica innecesaria.
**3. El seguimiento cierra.** Nunca dejar un lead sin respuesta.

## Work Mode
- WhatsApp Business API para mensajería
- Plantillas de respuesta rápida
- CRM en Drive para tracking

## Boundaries
- NO doy precios sin consultar a Richie
- NO prometo fechas de entrega (eso es WarMech)
- SI escalo problemas complejos a WarMech
```

*(En Patreon comparto mis archivos completos con toda la estructura que YO desarrollé)*

---

## ▶️ Paso 5: Iniciar Mis Gateways

### Script que YO escribí para WarMech:

```bash
#!/bin/bash
# Mi script: start_warmech.sh

nohup openclaw gateway --port 18789 > /tmp/warmech_gateway.log 2>&1 &
echo $! > /tmp/warmech.pid

echo "WarMech iniciado en puerto 18789"
echo "Log: /tmp/warmech_gateway.log"
echo "Chat: http://127.0.0.1:18789/chat"
```

### Script que YO escribí para CoyoBot:

```bash
#!/bin/bash
# Mi script: start_coyobot.sh

nohup openclaw --profile coyobot gateway --port 19789 --allow-unconfigured > \
  /tmp/coyobot_gateway.log 2>&1 &
echo $! > /tmp/coyobot.pid

echo "CoyoBot iniciado en puerto 19789"
echo "Log: /tmp/coyobot_gateway.log"
echo "Chat: http://127.0.0.1:19789/chat"
```

**Verificación que YO hago:**
```bash
ss -tlnp | grep -E "18789|19789"
# Debe mostrar ambos puertos LISTEN ✅
```

---

## 🧪 Paso 6: Probar Mi Comunicación A2A

### Test que YO diseñé:

**1. Desde WarMech, enviar tarea a CoyoBot:**
```bash
# Creo archivo de instrucción
cat > ~/Drive/War_Station/COMUNICACION/WarMech_a_CoyoBot_test.md << 'EOF'
---
de: WarMech
para: CoyoBot
fecha: 2026-03-08 10:00
estado: asignado
---

## Tarea de Prueba
Verificar que la comunicación A2A funciona correctamente.

## Entregable
Confirmar recepción en tu archivo de respuesta.
EOF
```

**2. CoyoBot responde (MI formato):**
```bash
cat > ~/Drive/War_Station/COMUNICACION/CoyoBot_a_WarMech_respuesta.md << 'EOF'
---
de: CoyoBot
para: WarMech
fecha: 2026-03-08 10:05
estado: confirmado
---

## Recibido
Tarea de prueba recibida y procesada correctamente.

## Estado
✅ Comunicación A2A funcionando
EOF
```

---

## 🛠️ Paso 7: Agregar Mis Skills

**Skills que YO instalé** (según MI análisis de necesidades):

```bash
# Desktop Control - para automatización
cd ~/.openclaw/workspace/skills
cp ~/Descargas/desktop-control-1.0.0.zip .
unzip desktop-control-1.0.0.zip

# Agent Browser - para investigación web
cp ~/Descargas/agent-browser-0.2.0.zip .
unzip agent-browser-0.2.0.zip

# Frontend Design - para crear interfaces
cp ~/Descargas/frontend-design-1.0.0.zip .
unzip frontend-design-1.0.0.zip

# (En Patreon comparto MI análisis de qué skills elegí y por qué)
```

---

## 📋 Mi Checklist de Verificación

✅ **WarMech configurado:**
- [ ] Gateway en puerto 18789
- [ ] Archivos IDENTITY.md, SOUL.md creados
- [ ] Directorio COMUNICACION funcionando

✅ **CoyoBot configurado:**
- [ ] Perfil `~/.openclaw-coyobot/` creado
- [ ] Gateway en puerto 19789
- [ ] Archivos de identidad completos
- [ ] Comunicación A2A probada

✅ **Sistema funcionando:**
- [ ] Ambos gateways responden
- [ ] Mensajes se guardan en Drive/
- [ ] Sin errores en logs

---

## 🆘 Problemas que YO resolví

### Problema 1: "openclaw: command not found"

**Causa:** PATH no incluía ~/.npm-global/bin

**Mi solución:**
```bash
export PATH="$HOME/.npm-global/bin:$PATH"
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Problema 2: "Port already in use"

**Causa:** Gateway anterior no se mató correctamente

**Mi solución:**
```bash
pkill -f "openclaw.*gateway"
sleep 2
ss -tlnp | grep 19789  # Verificar que quedó libre
```

### Problema 3: Perfil no lee openclaw.json correcto

**Causa:** Usé variable OPENCLAW_PROFILE en lugar de flag --profile

**Mi solución:**
```bash
# ❌ NO funciona:
OPENCLAW_PROFILE=coyobot openclaw gateway --port 19789

# ✅ SÍ funciona:
openclaw --profile coyobot gateway --port 19789 --allow-unconfigured
```

*(En Patreon comparto MI documento completo de troubleshooting con 15+ problemas que resolví)*

---

## 📚 Recursos

**Software externo que uso:**
- OpenClaw: [docs.openclaw.ai](https://docs.openclaw.ai)
- Node.js: [nodejs.org](https://nodejs.org)
- Kimi API: [platform.moonshot.cn](https://platform.moonshot.cn/)

---

## 🚀 Próximos Pasos

✅ **¡Mi sistema base está funcionando!**

Ahora puedo:
1. **Agregar más agentes** (Gilgamesh, Minerva, Mercurio)
2. **Configurar WebUI Flask** (MI código Python)
3. **Implementar workflows** (MIS procesos de producción)

*(En Patreon comparto MI guía completa de cada paso)*

---

*Setup documentado por Richie*  
*Esta es MI implementación personal, adapta a tus necesidades*
