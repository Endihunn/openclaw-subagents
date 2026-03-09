# OpenClaw SubAgents - Mi Arquitectura de Agentes AI

> *Documentación de mi ecosistema personal de agentes AI construido con OpenClaw.*  
> *Este repositorio contiene MI configuración, scripts y workflows. No incluye software de terceros.*

[![Patreon](https://img.shields.io/badge/Patreon-Suscríbete-orange)](https://patreon.com/openclaw-subagents)
[![YouTube](https://img.shields.io/badge/YouTube-Tutoriales-red)](https://youtube.com/@openclaw-subagents)

---

## ⚠️ DISCLAIMER IMPORTANTE

**Este repositorio NO incluye software de terceros.**

Lo que encontrarás aquí:
- ✅ **Mi arquitectura de sistema** - Diseño A2A que desarrollé
- ✅ **Mis scripts de automatización** - Código que escribí
- ✅ **Mis configuraciones** - Archivos .json/.md que creé
- ✅ **Mis workflows** - Procesos que diseñé para mi uso
- ✅ **Mi experiencia** - Debugging de problemas que resolví

Lo que NO encontrarás aquí (y necesitas obtener por tu cuenta):
- ❌ **OpenClaw** - Framework de agentes AI ([oficial](https://docs.openclaw.ai))
- ❌ **Skills** - Integraciones de terceros (ver docs oficiales)
- ❌ **Blender MCP Addon** - Producto de pago de [Superhive](https://superhivemarket.com)
- ❌ **Kimi API** - Servicio de Moonshot AI ([plataforma](https://platform.moonshot.cn/))

---

## 🤔 ¿Qué es esto?

Este repositorio documenta **MI ecosistema personal de agentes AI** construido con OpenClaw:

- **WarMech** (Manager) - Orquesta todo el sistema
- **CoyoBot** (Ventas) - Procesa leads y cotizaciones
- **Gilgamesh** (3D/IA) - Automatización Blender y generación 3D
- **Minerva** (Personal) - Gestión calendario y recordatorios
- **Mercurio** (Marketing) - Contenido y análisis

**No es una guía genérica.** Es documentación de MI setup específico, con MIS configuraciones y MIS soluciones a problemas reales.

---

## 🏗️ Mi Arquitectura A2A

```
Richie (Usuario)
    ↓
WarMech (Manager Agent) ← Puerto 18789
    ├─ CoyoBot (Ventas) ← Puerto 19789
    ├─ Gilgamesh (3D/IA) ← Puerto 20789
    ├─ Minerva (Calendario) ← Puerto 21789
    └─ Mercurio (Marketing) ← Puerto 22789
```

**Características de MI diseño:**
- Cada agente tiene puerto independiente (aislamiento completo)
- Comunicación bidireccional Manager ↔ Agentes
- Persistencia de memoria entre sesiones
- Framework de seguridad de 4 capas (implementación propia)

---

## 📚 Contenido del Repositorio

### Gratis (Este Repo)

| Documento | Descripción | Qué incluye |
|-----------|-------------|-------------|
| [docs/00_MI_ARQUITECTURA.md](docs/00_MI_ARQUITECTURA.md) | Cómo diseñé el sistema | Mi diagrama, mis decisiones |
| [docs/01_MI_SETUP.md](docs/01_MI_SETUP.md) | Cómo configuré todo | Mis archivos, mis rutas |
| [docs/02_MI_EXPERIENCIA.md](docs/02_MI_EXPERIENCIA.md) | Problemas que resolví | Mis debugging logs |
| [examples/](examples/) | Templates que uso | Mis archivos base |

### Lo que necesitas obtener por tu cuenta:

| Software | Dónde obtener | Notas |
|----------|---------------|-------|
| **OpenClaw** | [docs.openclaw.ai](https://docs.openclaw.ai) | Framework base (gratis) |
| **Blender MCP Addon** | [Superhive Market](https://superhivemarket.com) | **Producto de pago** - requiere compra |
| **Kimi API** | [platform.moonshot.cn](https://platform.moonshot.cn/) | Necesitas API key propia |
| **Skills** | [ClawHub](https://clawhub.com) | Ver documentación oficial |

---

## 💰 Contenido de Pago (Patreon)

En Patreon comparto:

- **Mis scripts de automatización** - Código Python/Bash que escribí
- **Mis workflows de producción** - Procesos que diseñé para mi trabajo diario
- **Mis configuraciones completas** - Archivos .json/.md funcionales
- **Mi experiencia debugging** - Cómo resolví problemas específicos
- **Tutoriales de mi implementación** - Cómo YO lo hice, paso a paso

**NO incluyo:**
- Software de terceros (eso lo obtienes de sus fuentes oficiales)
- Claves API (necesitas las tuyas propias)
- Addons de pago (debes comprarlos legalmente)

👉 **[Suscríbete en Patreon](https://patreon.com/openclaw-subagents)** para acceder a mi contenido original.

---

## 🚀 Quick Start (Requisitos Previos)

Antes de usar mi documentación, necesitas:

1. **Instalar OpenClaw** - Seguir [documentación oficial](https://docs.openclaw.ai)
2. **Obtener API Key de Kimi** - Registrarte en [platform.moonshot.cn](https://platform.moonshot.cn/)
3. **Comprar Blender MCP Addon** (si lo usarás) - En [Superhive Market](https://superhivemarket.com)
4. **Instalar skills necesarias** - Según [documentación oficial](https://docs.openclaw.ai)

Después de eso, mi documentación te muestra **cómo YO lo configuré todo**.

---

## 🛠️ Mi Stack Técnico

**Software que USO (obtenido de fuentes oficiales):**
- OpenClaw framework
- Blender 5.0.1
- Blender MCP Addon (comprado en Superhive)
- Skills: Desktop Control, Agent Browser, Frontend Design, etc.

**Software que YO CREÉ:**
- Scripts de automatización Python/Bash
- Configuraciones .json personalizadas
- Workflows de producción
- Framework de seguridad 4 capas

---

## 📜 Licencia

**Mi contenido (scripts, configuraciones, workflows):**
MIT License - Ver [LICENSE](LICENSE)

**Software de terceros:**
- Ver licencias oficiales de cada proyecto
- Blender MCP Addon: Producto comercial de Superhive
- OpenClaw: Ver [licencia oficial](https://github.com/openclaw/openclaw)

---

## 🙏 Agradecimientos

- **OpenClaw** - Por el framework base ([docs](https://docs.openclaw.ai))
- **Superhive/ahujasid** - Por el addon Blender MCP ([comprar](https://superhivemarket.com))
- **Moonshot AI** - Por la API de Kimi ([registrarse](https://platform.moonshot.cn/))
- Comunidad OpenClaw - Por el conocimiento compartido en foros

---

## 📬 Contacto

- **Patreon:** [patreon.com/openclaw-subagents](https://patreon.com/openclaw-subagents)
- **YouTube:** [youtube.com/@openclaw-subagents](https://youtube.com)

---

> *"Documento mi experiencia construyendo con herramientas existentes. No vendo las herramientas, vendo el conocimiento de cómo usarlas."*  
> — Richie

**[⭐ Star este repo](https://github.com/richie/openclaw-subagents)** si mi documentación te resultó útil!
