<p align="center">
  <img src="docs/capturas/logo.svg" alt="Colorea" width="520">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude-Skill-8A63D2" alt="Claude Skill">
  <img src="https://img.shields.io/badge/Codex-compatible-111827" alt="Codex">
  <img src="https://img.shields.io/badge/Gemini_CLI-compatible-4285F4" alt="Gemini CLI">
  <img src="https://img.shields.io/badge/Cursor-compatible-000000" alt="Cursor">
  <img src="https://img.shields.io/badge/GitHub_Copilot-compatible-24292F" alt="GitHub Copilot">
  <img src="https://img.shields.io/badge/Claude_Code-compatible-D97757?logo=anthropic&logoColor=white" alt="Claude Code compatible">
  <img src="https://img.shields.io/badge/idioma-EN_%7C_ES-1E40AF" alt="English and Spanish">
  <img src="https://img.shields.io/badge/release-v1.3.0-111827" alt="v1.3.0">
  <img src="https://img.shields.io/badge/license-MIT-22C55E" alt="MIT license">
</p>

<p align="center"><a href="README.md">English</a></p>

**Una skill para Claude y otros agentes de IA que te deja elegir una paleta viéndola aplicada.** Escribe `/colorea`, o di simplemente «necesito colores para mi web».

<p align="center">
  <img src="docs/capturas/demo-es.webp" alt="La herramienta cambiando de color y de fórmula mientras cambia la tarjeta de muestra" width="615">
</p>

## Pruébala en la web

Sin instalar nada: abre **[piradev-py.github.io/colorea/](https://piradev-py.github.io/colorea/)**, elige tu paleta y pulsa **Copiar paleta y código**. Te llevas los HEX y las variables CSS, listos para tu proyecto o para cualquier chat de IA.

## Agentes compatibles

| Agente | Dónde muestra la herramienta | Instalación |
| --- | --- | --- |
| Claude (web y escritorio) | Dentro del chat | ZIP desde Releases |
| Claude Code | En tu navegador | Plugin, una línea |
| Codex CLI | En tu navegador | `~/.agents/skills/` |
| Gemini CLI | En tu navegador | `~/.agents/skills/` |
| Cursor | En tu navegador | `~/.agents/skills/` |
| GitHub Copilot | En tu navegador | `~/.agents/skills/` |

Usa el formato abierto `SKILL.md`, así que otros agentes que lean skills deberían funcionar también. Fuera de Claude todavía no se ha probado: si algo falla, abre una incidencia. Con cualquier otro chat de IA, usa la [versión web](https://piradev-py.github.io/colorea/) y pega la paleta.

## Instalación

**Claude Code**, una línea:

```
/plugin install colorea --marketplace piradev-py/colorea
```

**Claude (web y escritorio):** descarga `colorea.zip` desde [Releases](https://github.com/piradev-py/colorea/releases) y súbelo en **Customize > Skills** (o Plugins, según tu versión). Requiere tener activada la ejecución de código.

**A mano:** copia `skills/colorea` en `~/.claude/skills/`.

**Codex, Gemini CLI, Cursor, GitHub Copilot:** leen las skills de `~/.agents/skills/`.

```bash
git clone https://github.com/piradev-py/colorea
mkdir -p ~/.agents/skills && cp -r colorea/skills/colorea ~/.agents/skills/
```

## Uso

```
/colorea
```

O pídelo con tus palabras:

```
Búscame colores para el logo de una cafetería
```

```
Quiero colorear mi web y ya tengo este azul: #0F6F8C
```

## Qué incluye

| | |
| --- | --- |
| **Círculo cromático** | Elige a ojo o pega un HEX y ajusta saturación y brillo. |
| **De 3 a 6 colores** | Con la proporción de cada uno, a partir del 60/30/10. |
| **Fórmulas** | Un solo color, metal, vecinos, opuesto, vecinos del opuesto, triángulo, cuadrado, pentágono, suma, ángulo áureo, Fibonacci. |
| **Distribución Colorea** | La paleta de la marca, de 6 colores, que gira con tu color. |
| **63 ternas con nombre** | Míralas por familia o por categoría de contraste, con tu color o tal como están guardadas. |
| **Tarjeta de muestra** | Marca, titular, botones, gráfica, interruptores y formulario, pintados con tu paleta. |
| **Control de contraste** | ✓ en cada paleta, o un aviso rojo que explica qué se lee mal y por qué. |
| **Filtros** | Fondo claro u oscuro, y colores que no quieres ver. |

## Cómo funciona

1. La skill abre la herramienta dentro del chat. Los agentes sin widget la abren en tu navegador.
2. Pruebas paletas en la tarjeta de muestra.
3. Pulsas **Usar esta paleta**. En el navegador el botón la copia y la pegas en el chat.
4. Claude comprueba el contraste del texto y la aplica a tu logo, web, app o diseño.

## Letra pequeña

- Los repartos de 4, 5 y 6 colores son una propuesta propia, sin estudio que los respalde.
- Recolorear una imagen plana es un boceto. La versión final necesita el vector o las capas.
- Las tipografías se cargan desde jsDelivr. Sin conexión se usan las del sistema.

## Licencia

[MIT](LICENSE). Créditos de las tipografías en [CREDITS](CREDITS.md).
