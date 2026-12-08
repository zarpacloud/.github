<p align="center">
  <img src="zarpa-icon.png" alt="Zarpa" width="96" height="96">
</p>

<h1 align="center">Zarpa</h1>

<p align="center">
  <b>The backend and hosting your coding agent can run on its own.</b><br>
  Database, sign-in, files, functions and sites in one place. Your agent builds and deploys them through MCP or the CLI.
</p>

<p align="center">
  <a href="https://zarpa.run">zarpa.run</a> ·
  <a href="#español">Español</a>
</p>

---

> **Early access.** Zarpa is launching now: the website, the console and the public packages are opening in stages. Watch this organization to hear when each one is ready.

## What you get

- **A Postgres database per project**: tables, queries, permissions per row and realtime updates.
- **Sign-in for your users**: email and password, OAuth providers, teams and sessions.
- **File storage** with antivirus scanning and signed links.
- **Functions and sites**: static sites, server-rendered apps (Next.js, SvelteKit, Nuxt, Astro…) and functions. Each one runs isolated in its own sandbox.
- **Deploy from GitHub**: push to your main branch and it builds and publishes. Every pull request gets a preview.
- **Your own domains**, including a wildcard domain for SaaS apps where every customer gets an address.
- **Email** through your own SMTP or Resend account, with templates and bounce handling.

## Built for agents

- **MCP server and CLI**: Claude Code, Cursor and Codex can create projects, change schemas and deploy without leaving the editor.
- **Agent keys you can revoke**: anything risky an agent asks for waits for a person to approve it.
- **Errors that say how to fix them**: every error carries a fix your agent can follow.

## Moving in

- **From Appwrite**: Zarpa speaks the Appwrite API, so your app keeps its SDK and you change the endpoint.
- **From PocketBase**: `zarpa import pocketbase` brings collections, records, users (their passwords keep working) and files.

## Secure by default

Customer code runs in gVisor sandboxes on rootless Podman, with a separate user namespace per container, AppArmor and seccomp profiles, and firewall rules per user. None of the code that runs customer apps runs as root.

## Pricing

A free plan for static sites and data, and paid plans from US$19/month with a 14-day trial. There is no charge per team member. Details at [zarpa.run](https://zarpa.run).

---

<h2 id="español">Español</h2>

**El backend y hosting que tu agente de IA puede manejar solo.** Base de datos, inicio de sesión, archivos, funciones y sitios en un solo lugar. Tu agente los crea y despliega por MCP o la CLI.

> **Acceso anticipado.** Zarpa está saliendo ahora: la web, la consola y los paquetes públicos se abren por etapas.

- **Base de datos Postgres por proyecto**, con permisos por fila y tiempo real.
- **Inicio de sesión para tus usuarios**: correo, OAuth y equipos.
- **Archivos** con antivirus y enlaces firmados.
- **Funciones y sitios**: sitios estáticos y apps con renderizado en el servidor, cada uno en su propio entorno aislado.
- **Deploy desde GitHub**: cada push publica, y cada pull request tiene su vista previa.
- **Tus propios dominios**, también con comodín para apps SaaS.
- **Hecho para agentes**: MCP, CLI y llaves de agente revocables, con tu aprobación en lo delicado.
- **Migra fácil**: compatible con la API de Appwrite e importador de PocketBase.

Desde **US$19/mes**, con 14 días de prueba y sin cobro por miembro del equipo. Más en [zarpa.run](https://zarpa.run).

<p align="center"><sub>Hecho por <a href="https://omenius.com">Omenius</a> · Ecuador</sub></p>
