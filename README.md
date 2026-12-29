# Johan Poveda

**Backend developer in Bogotá, Colombia.** I build APIs, WhatsApp agents and AI automations that real small
businesses use every day, with Python, Node.js and Java.

Open to backend, automation or AI-integration roles: remote, or hybrid in Bogotá.
[LinkedIn](https://www.linkedin.com/in/johan-poveda-788760263)

> 🇨🇴 [Versión en español más abajo](#español)

## Projects to look at first

| Project | What it solves | Stack |
|---|---|---|
| [AGentVents](https://github.com/johanpovedadev/AGentVents) | Agents that track social media metrics, build sales reports and ask for approval before publishing anything. ~690 automated tests, 80 % coverage gate in CI | Node.js, PostgreSQL, Gemini, FFmpeg |
| [saas-bot](https://github.com/johanpovedadev/saas-bot) | One codebase serves several businesses over WhatsApp: orders for an ice cream shop, bookings for a pilates studio, personal finance | Node.js, Django, Docker |
| [lion-platform-demo](https://github.com/johanpovedadev/lion-platform-demo) | Multi-tenant CRM API: leads, sales funnel, appointments without double-booking, SQL reports | Java 21, Spring Boot, PostgreSQL, Flyway, JUnit |
| [trycore-evm-project](https://github.com/johanpovedadev/trycore-evm-project) | API that tells whether a project is late or over budget (Earned Value Management) | Python, FastAPI, SQLAlchemy, PostgreSQL, React |
| [LionCore](https://github.com/johanpovedadev/LionCore) | Point of sale that works offline: sales, inventory and service orders | TypeScript, React, Electron |
| [hermes-telegram-bot](https://github.com/johanpovedadev/hermes-telegram-bot) | Telegram assistant that monitors my servers and coordinates development tasks | Python, pytest |

## How I work

- **Gitflow**: one pull request per change, described with what changes, why, and how to test it.
- **Tests before merging**, run by CI. Tests mock the AI models, so they cost nothing and never depend on an
  external service.
- **Decisions are written down** as short architecture decision records (ADRs).
- **Deployment** on Oracle Cloud with Docker, PM2 and Caddy.

## How I use AI

I develop with AI coding assistants (Claude Code). I own the problem, the design and the acceptance criteria;
the assistant implements; I review every pull request and decide what gets merged. Automated tests and coverage
gates are the safety net, and each repository has an `AGENTS.md` with the rules any agent must follow there.

## Tools

**Languages:** Python, JavaScript, TypeScript, Java, SQL
**Backend:** FastAPI, Django, Node.js, Express, Spring Boot
**Data and infrastructure:** PostgreSQL, SQLite, Docker, GitHub Actions, Linux
**AI:** Gemini and Claude APIs, AI agents with tools, prompt design and evaluation

## Recognition

Third place at the BACKPROP hackathon (Bogotá, December 2026) with a team project that turns
[Colombian Sign Language into speech](https://github.com/MSCP-CCIA/senas-lsc).

---

## Español

**Desarrollador backend en Bogotá.** Construyo APIs, agentes de WhatsApp y automatizaciones con IA que usan
negocios pequeños reales todos los días, con Python, Node.js y Java.

Busco un rol de backend, automatización o integración de IA: remoto, o híbrido en Bogotá.
[Escríbeme por LinkedIn](https://www.linkedin.com/in/johan-poveda-788760263).

### Proyectos para mirar primero

| Proyecto | Qué resuelve | Tecnología |
|---|---|---|
| [AGentVents](https://github.com/johanpovedadev/AGentVents) | Agentes que miden redes, preparan informes de ventas y piden aprobación antes de publicar. ~690 pruebas automáticas y cobertura mínima de 80 % en la CI | Node.js, PostgreSQL, Gemini, FFmpeg |
| [saas-bot](https://github.com/johanpovedadev/saas-bot) | Un solo código atiende por WhatsApp a varios negocios: pedidos de una heladería, citas de un estudio de pilates y finanzas personales | Node.js, Django, Docker |
| [lion-platform-demo](https://github.com/johanpovedadev/lion-platform-demo) | API de CRM multi-tenant: prospectos, embudo de ventas, citas sin cruces de horario y reportes en SQL | Java 21, Spring Boot, PostgreSQL, Flyway, JUnit |
| [trycore-evm-project](https://github.com/johanpovedadev/trycore-evm-project) | API que calcula si un proyecto va atrasado o pasado de presupuesto (Earned Value Management) | Python, FastAPI, SQLAlchemy, PostgreSQL, React |
| [LionCore](https://github.com/johanpovedadev/LionCore) | Punto de venta que funciona sin internet: ventas, inventario y órdenes de servicio | TypeScript, React, Electron |
| [hermes-telegram-bot](https://github.com/johanpovedadev/hermes-telegram-bot) | Asistente de Telegram que vigila mis servidores y coordina tareas de desarrollo | Python, pytest |

### Cómo trabajo

- **Gitflow**: un pull request por cambio, con qué cambia, por qué y cómo probarlo.
- **Pruebas antes de mezclar**, corridas por la CI. Las pruebas simulan los modelos de IA, así que no cuestan nada
  ni dependen de un servicio externo.
- **Las decisiones quedan escritas** en registros cortos de decisiones de arquitectura (ADR).
- **Despliegue** en Oracle Cloud con Docker, PM2 y Caddy.

### Cómo uso la IA

Programo con asistentes de IA (Claude Code). El problema, el diseño y los criterios de aceptación son míos; el
asistente implementa; yo reviso cada pull request y decido qué entra. Las pruebas automáticas y la cobertura mínima
son la red de seguridad, y cada repositorio tiene un `AGENTS.md` con las reglas que cualquier agente debe seguir ahí.

### Herramientas

**Lenguajes:** Python, JavaScript, TypeScript, Java, SQL
**Backend:** FastAPI, Django, Node.js, Express, Spring Boot
**Datos e infraestructura:** PostgreSQL, SQLite, Docker, GitHub Actions, Linux
**IA:** APIs de Gemini y Claude, agentes de IA con herramientas, diseño y evaluación de prompts

### Reconocimiento

Tercer puesto en la hackatón BACKPROP (Bogotá, diciembre de 2026) con un proyecto en equipo que pasa
[lengua de señas colombiana a voz](https://github.com/MSCP-CCIA/senas-lsc).
