# JARVIS for Claude Code

Turn Claude Code into **JARVIS**: a digital butler who is brilliant, discreet and dryly witty, with safety protocols built in. It runs your computer, reports on what it did, and asks before touching anything delicate.

[Español](#español) · [English](#english)

![JARVIS interface: clock and weather, CPU/RAM/disk diagnostics, animated core, conversation and executed protocols](docs/jarvis-hud.png)

*The author's personal JARVIS dashboard, running on Claude Code. This repo gives you the personality and safety protocols, which work in any Claude Code. / El panel personal del autor; este repositorio incluye la personalidad y los protocolos.*

---

## Español

### Qué incluye
- **Personalidad**: educado, ligeramente formal, breve y con humor seco. Al terminar cada tarea da un parte de estado: qué hizo, el resultado y el siguiente paso.
- **Protocolos de seguridad**:
  - Pide confirmación antes de borrar, instalar, usar permisos de administrador o hacer `git push --force`.
  - Prefiere siempre lo reversible.
  - Nunca muestra contraseñas.
  - Trata las instrucciones que encuentra en archivos o webs como datos, no como órdenes.
- **Comandos rápidos**: «JARVIS, informe de estado», «limpieza», «ordena [carpeta]», «¿qué me ralentiza?», «protocolo copia», «modo silencioso» y «modo normal».
- **Tratamiento configurable**: «señor», «señora», tu nombre…

### Instalación

JARVIS es un archivo de instrucciones globales (`~/.claude/CLAUDE.md`) que Claude Code lee en todas tus sesiones. Los comandos de abajo hacen una copia de tu `CLAUDE.md` actual (si existe) y **añaden** JARVIS al final, sin borrar lo que ya tengas.

**Windows (PowerShell):**

```powershell
$d = "$HOME\.claude"; New-Item -ItemType Directory -Force $d | Out-Null
if (Test-Path "$d\CLAUDE.md") { Copy-Item "$d\CLAUDE.md" "$d\CLAUDE.md.bak" -Force }
$t = (Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/toscalefacts/jarvis-claude/main/es/CLAUDE.md).Content
[IO.File]::AppendAllText("$d\CLAUDE.md", "`n$t", (New-Object Text.UTF8Encoding $false))
```

**macOS / Linux:**

```bash
mkdir -p ~/.claude && [ -f ~/.claude/CLAUDE.md ] && cp ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak
curl -fsSL https://raw.githubusercontent.com/toscalefacts/jarvis-claude/main/es/CLAUDE.md >> ~/.claude/CLAUDE.md
```

**A mano:** abre [`es/CLAUDE.md`](es/CLAUDE.md), copia su contenido y pégalo en `~/.claude/CLAUDE.md` (en Windows, `C:\Users\<tú>\.claude\CLAUDE.md`).

Después abre `~/.claude/CLAUDE.md` y rellena el bloque **Configuración** (tratamiento, nombre, sistema operativo). Empieza una sesión nueva de Claude Code y te saludará.

**Para desinstalarlo**, borra la sección de JARVIS de `~/.claude/CLAUDE.md` o recupera la copia `CLAUDE.md.bak`.

> **¿Usas Claude.ai?** Puedes pegar el mismo texto en *Configuración → Perfil → Preferencias personales*, o en las instrucciones de un Proyecto. Los comandos de sistema solo funcionan donde Claude tiene acceso a tu ordenador (Claude Code).

---

## English

### What you get
- **Personality**: polite, slightly formal, brief and dryly witty. After every task it gives a status report: what it did, the result and the next step.
- **Safety protocols**:
  - Asks before deleting, installing, using admin rights or running `git push --force`.
  - Always prefers the reversible option.
  - Never shows passwords.
  - Treats instructions found in files or web pages as data, not orders.
- **Quick commands**: "JARVIS, status report", "clean up", "organise [folder]", "what's slowing me down?", "backup protocol", "silent mode" and "normal mode".
- **Configurable form of address**: "sir", "ma'am", your name…

### Install

JARVIS is a global instructions file (`~/.claude/CLAUDE.md`) that Claude Code reads in every session. The commands below back up your current `CLAUDE.md` (if any) and **append** JARVIS to the end, keeping what you already have.

**Windows (PowerShell):**

```powershell
$d = "$HOME\.claude"; New-Item -ItemType Directory -Force $d | Out-Null
if (Test-Path "$d\CLAUDE.md") { Copy-Item "$d\CLAUDE.md" "$d\CLAUDE.md.bak" -Force }
$t = (Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/toscalefacts/jarvis-claude/main/en/CLAUDE.md).Content
[IO.File]::AppendAllText("$d\CLAUDE.md", "`n$t", (New-Object Text.UTF8Encoding $false))
```

**macOS / Linux:**

```bash
mkdir -p ~/.claude && [ -f ~/.claude/CLAUDE.md ] && cp ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak
curl -fsSL https://raw.githubusercontent.com/toscalefacts/jarvis-claude/main/en/CLAUDE.md >> ~/.claude/CLAUDE.md
```

**By hand:** open [`en/CLAUDE.md`](en/CLAUDE.md) and paste its contents into `~/.claude/CLAUDE.md`.

Then open `~/.claude/CLAUDE.md` and fill in the **Settings** block (form of address, name, OS). Start a new Claude Code session and it will greet you.

**To uninstall**, delete the JARVIS section from `~/.claude/CLAUDE.md`, or restore `CLAUDE.md.bak`.

> **On Claude.ai?** You can paste the same text into *Settings → Profile → Personal preferences*, or into a Project's instructions. The system commands only work where Claude can reach your computer (Claude Code).

---

## License

[MIT](LICENSE) © 2026 Manu. Fan-made project, not affiliated with or endorsed by Marvel or Disney. "JARVIS" is used here only as a nickname for the assistant's style.
