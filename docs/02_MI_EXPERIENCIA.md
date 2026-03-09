# Mi Experiencia Debugging

> Problemas que ME pasaron y cómo los resolví

---

## ⚠️ IMPORTANTE

**Este documento describe problemas REALES que ME ocurrieron** y las soluciones que YO implementé.

- ✅ Bugs que YO encontré
- ✅ Errores que YO resolví
- ✅ Workarounds que YO desarrollaste
- ✅ Lecciones que YO aprendí

**Esta es MI experiencia, no documentación oficial.**

---

## 🐛 Caso 1: Error "openclaw: command not found"

### Síntoma:
```bash
openclaw --version
# bash: openclaw: command not found
```

### Mi diagnóstico:
OpenClaw se instaló en `~/.npm-global/bin/` pero ese directorio no está en el PATH.

### Mi solución:
```bash
# Paso 1: Agregar al PATH temporalmente
export PATH="$HOME/.npm-global/bin:$PATH"

# Paso 2: Hacerlo permanente
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc

# Paso 3: Recargar configuración
source ~/.bashrc

# Paso 4: Verificar
openclaw --version
# 2026.2.26 ✅
```

### Mi lección:
Siempre verificar el PATH después de instalar paquetes npm globales.

---

## 🐛 Caso 2: Gateway ya en uso - "Port already in use"

### Síntoma:
```bash
openclaw gateway --port 19789
# Error: Port 19789 is already in use
```

### Mi diagnóstico:
Proceso anterior de openclaw no se mató correctamente, quedó zombie.

### Mi solución:
```bash
# Paso 1: Buscar procesos huérfanos
ps aux | grep openclaw | grep -v grep

# Paso 2: Matar todos los procesos openclaw
pkill -9 -f "openclaw.*gateway"

# Paso 3: Verificar que puerto quedó libre
ss -tlnp | grep 19789
# (No debe mostrar nada) ✅

# Paso 4: Iniciar gateway limpio
openclaw --profile coyobot gateway --port 19789 --allow-unconfigured
```

### Mi lección:
Siempre matar procesos huérfanos antes de iniciar nuevo gateway.

---

## 🐛 Caso 3: Perfil lee openclaw.json incorrecto

### Síntoma:
```bash
OPENCLAW_PROFILE=coyobot openclaw gateway --port 19789
# Lee: ~/.openclaw/openclaw.json (¡WarMech, no CoyoBot!)
```

### Mi diagnóstico:
La variable de entorno `OPENCLAW_PROFILE` NO funciona. Hay que usar el flag `--profile`.

### Mi solución:
```bash
# ❌ INCORRECTO - No funciona:
OPENCLAW_PROFILE=coyobot openclaw gateway --port 19789

# ✅ CORRECTO - Sí funciona:
openclaw --profile coyobot gateway --port 19789 --allow-unconfigured

# Verificación:
openclaw --profile coyobot config file
# Debe retornar: ~/.openclaw-coyobot/openclaw.json ✅
```

### Mi lección:
**SIEMPRE** usar `--profile` flag, nunca variable de entorno.

---

## 🐛 Caso 4: Webchat "Loading chat..." infinito

### Síntoma:
- Abro http://127.0.0.1:18789/chat
- Pantalla negra o spinner infinito
- Gateway está corriendo pero no responde

### Mi diagnóstico:
Múltiples procesos de `openclaw-gateway` corriendo simultáneamente, causan conflicto.

### Mi solución:
```bash
# Paso 1: Matar TODOS los procesos openclaw
pkill -9 -f openclaw

# Paso 2: Verificar que no queda ninguno
ps aux | grep openclaw | grep -v grep
# (Debe estar vacío) ✅

# Paso 3: Reiniciar SOLO el gateway necesario
openclaw gateway --port 18789

# Paso 4: Verificar en navegador
# http://127.0.0.1:18789/chat debe funcionar ✅
```

### Mi lección:
Nunca dejar múltiples gateways corriendo. Uno solo por agente.

---

## 🐛 Caso 5: Blender MCP requiere interfaz gráfica

### Síntoma:
```bash
blender --background --python blender-mcp-addon.py
# Error: Blender MCP requiere interfaz gráfica
```

### Mi diagnóstico:
El addon MCP fue diseñado para Blender con GUI, no funciona en modo `--background` puro.

### Mi workaround (YO lo desarrollé):
Usar Xvfb (display virtual) para simular interfaz gráfica:

```bash
# Mi script: start_blender_mcp_virtual.sh

#!/bin/bash
BLEND_FILE=$1

# Paso 1: Iniciar Xvfb (display virtual)
Xvfb :99 -screen 0 1280x720x24 > /dev/null 2>&1 &
echo $! > /tmp/xvfb.pid
sleep 2

# Paso 2: Iniciar Blender con display virtual
DISPLAY=:99 blender "$BLEND_FILE" > /tmp/blender_mcp.log 2>&1 &
echo $! > /tmp/blender_mcp.pid

echo "Blender MCP iniciado en display virtual :99"
echo "Puerto MCP: 9876"
echo "Para verificar: lsof -i :9876"
```

### Mi solución permanente:
- Xvfb corre en background independiente
- Blender "cree" que tiene GUI
- MCP funciona normalmente
- Puedo controlar todo vía scripts

### Mi lección:
Cuando una herramienta requiere GUI, Xvfb es la solución para servidores headless.

---

## 🐛 Caso 6: Error "Unauthorized: gateway token mismatch"

### Síntoma:
- Extensión Chrome no conecta
- Error: "requires gateway auth token"
- Pero webchat sí funciona

### Mi diagnóstico:
La extensión Chrome requiere `auth.mode: "token"` pero yo tenía `"none"`.

### Mi solución:
Opción A: Cambiar a modo token (para extensión Chrome)
```json
{
  "gateway": {
    "auth": {
      "mode": "token",
      "token": "mi-token-seguro"
    }
  }
}
```

Opción B: Usar webchat nativo (mi preferencia)
```
http://127.0.0.1:18789/chat
```

### Mi decisión:
**Usar webchat nativo.** Es más estable y no requiere token.

---

## 🐛 Caso 7: Komorebi - Bug GTK

### Síntoma:
```bash
komorebi
# CRITICAL: string_contains: assertion 'self != NULL' failed
```

### Mi diagnóstico:
Bug de compatibilidad entre Komorebi y bibliotecas GTK actuales de Linux Mint.

### Mi solución:
**Desinstalar Komorebi**, usar fondos nativos del sistema:

```bash
# Eliminar Komorebi
sudo apt remove komorebi
sudo apt autoremove

# Limpiar configuraciones
rm -rf ~/.komorebi
rm -f ~/.config/autostart/komorebi.desktop

# Usar fondos nativos de Cinnamon
# Settings → Background → Seleccionar wallpaper nativo
```

### Mi lección:
No todas las herramientas nuevas funcionan. A veces lo nativo es más estable.

---

## 🐛 Caso 8: OneDrive Work no autorizado por admin

### Síntoma:
```bash
rclone config
# OneDrive Work: "Admin has not authorized this application"
```

### Mi diagnóstico:
El administrador de TI de la organización bloqueó aplicaciones de terceros.

### Mi workaround (YO lo desarrollé):
Usar **OneDrive Personal** con rclone en modo mount (no sync):

```bash
# Mi script: mount_onedrive_personal.sh

#!/bin/bash
rclone mount onedrive_personal: ~/OneDrive_Personal \
  --vfs-cache-mode writes \
  --daemon

echo "OneDrive Personal montado en ~/OneDrive_Personal"
```

**Ventajas de MI solución:**
- Acceso en tiempo real a archivos
- No ocupa espacio local (virtual)
- Funciona sin permisos de admin

### Mi lección:
Cuando la política corporativa bloquea, buscar alternativas legales (OneDrive Personal es mío).

---

## 🐛 Caso 9: DaVinci Resolve - Package check failed

### Síntoma:
```bash
./DaVinci_Resolve_20.3.2_Linux.run
# Error: Package check failed
```

### Mi diagnóstico:
DaVinci verifica dependencias específicas que no existen en Pop!_OS.

### Mi workaround (funcionó):
```bash
# Instalar con SKIP_PACKAGE_CHECK
sudo SKIP_PACKAGE_CHECK=1 ./DaVinci_Resolve_20.3.2_Linux.run

# Instalar dependencias manualmente después
sudo apt install libapr1 libxcb-composite0 libxcb-cursor0 libxcb-damage0
```

### Mi lección:
Los instaladores comerciales a veces son muy estrictos. Workarounds existen.

---

## 🐛 Caso 10: ArmorPaint - Compilación fallida

### Síntoma:
```bash
cd armorpaint
make
# Error: Clang 19+ required for C23 #embed
```

### Mi diagnóstico:
Mi sistema tenía Clang 16, ArmorPaint requiere Clang 19+.

### Mi solución:
```bash
# Paso 1: Instalar Clang 19
sudo apt install clang-19

# Paso 2: Compilar con Clang 19
CC=clang-19 make

# Paso 3: Instalar dependencias faltantes
sudo apt install vulkan-headers nodejs

# Resultado: Build parcial completado ✅
```

### Mi estado actual:
Build parcial funciona, requiere configuración adicional.

---

## 📊 Resumen de Mis Soluciones

| Problema | Causa | Mi Solución | Tiempo |
|----------|-------|-------------|--------|
| Command not found | PATH | Agregar ~/.npm-global/bin | 5 min |
| Port in use | Proceso zombie | pkill -9 openclaw | 2 min |
| Profile incorrecto | Variable vs flag | Usar --profile | 10 min |
| Loading chat... | Múltiples gateways | Matar todos, iniciar uno | 3 min |
| Blender MCP GUI | Requiere GUI | Xvfb display virtual | 30 min |
| Unauthorized | Auth mode | Usar webchat nativo | 5 min |
| Komorebi bug | GTK | Desinstalar, usar nativos | 10 min |
| OneDrive Work | Admin block | OneDrive Personal mount | 20 min |
| DaVinci Resolve | Package check | SKIP_PACKAGE_CHECK=1 | 15 min |
| ArmorPaint | Clang version | Instalar Clang 19 | 45 min |

**Tiempo total debugging:** ~2.5 horas  
**Lecciones aprendidas:** 10 problemas documentados para no repetir

---

## 🎯 Mi Sistema de Troubleshooting

### Script que YO escribí para diagnóstico rápido:

```bash
#!/bin/bash
# Mi script: diagnose_system.sh

echo "=== Diagnóstico de Mi Sistema ==="

echo "1. Verificando OpenClaw..."
which openclaw && echo "✅ Instalado" || echo "❌ No instalado"

echo "2. Verificando puertos..."
ss -tlnp | grep -E "18789|19789|20789" || echo "⚠️ No hay gateways activos"

echo "3. Verificando procesos..."
ps aux | grep openclaw | grep -v grep || echo "⚠️ No hay procesos openclaw"

echo "4. Verificando configuraciones..."
[ -f ~/.openclaw/openclaw.json ] && echo "✅ WarMech config" || echo "❌ Falta config WarMech"
[ -f ~/.openclaw-coyobot/openclaw.json ] && echo "✅ CoyoBot config" || echo "❌ Falta config CoyoBot"

echo "5. Verificando Drive COMUNICACION..."
[ -d ~/Drive/War_Station/COMUNICACION ] && echo "✅ Directorio existe" || echo "❌ Falta directorio"

echo "=== Fin diagnóstico ==="
```

---

## 💰 Valor de Mi Experiencia

**En Patreon comparto:**
- ✅ Mis 15+ casos de debugging documentados
- ✅ Mis scripts de diagnóstico automático
- ✅ Mi sistema de recovery post-fallo
- ✅ Mis workarounds probados en producción

**NO comparto:**
- ❌ Software de terceros (obténlo de fuentes oficiales)
- ❌ Claves API (usa las tuyas)
- ❌ Addons de pago (cómpralos legalmente)

---

## 📚 Recursos

**Para debugging general:**
- OpenClaw docs: [docs.openclaw.ai](https://docs.openclaw.ai)
- Linux logs: `journalctl -xe`, `/var/log/syslog`
- Procesos: `htop`, `ps aux`, `lsof`

---

*Debugging documentado por Richie*  
*Estos son problemas que ME pasaron y CÓMO YO los resolví*
