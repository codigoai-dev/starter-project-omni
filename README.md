# Free AI Coding Project Structure Guide for Any Stack

A free, stack-neutral project structure guide for building with an AI coding agent. Tell your agent what you want; it chooses a suitable stack and organizes core, optional features and app wiring. This is a guide, not a runnable template: no runtime code, theme or features are included.

[Free AI coding project structure guide: purpose and structure](https://codigoai.dev/library/stacks/omni).

Related: [Next.js + PostgreSQL](https://github.com/codigoai-dev/starter-project-nextjs-postgres) · [React + FastAPI](https://github.com/codigoai-dev/starter-project-react-fastapi-postgres) · [React + Go + PostgreSQL](https://github.com/codigoai-dev/starter-project-react-go-postgres) · [All starter templates](https://codigoai.dev/library/stacks).

It guides where things go. It doesn't check that the code works or is secure, so review what gets built.

## Start

1. Use this GitHub template, download the ZIP, or clone this repository.
2. Open it in your AI coding agent.
3. Say what you want to build. Skip what you don't know.

```sh
git clone https://github.com/codigoai-dev/starter-project-omni.git
cd starter-project-omni
```

Open `welcome.html` in a browser for a short tour. No install needed.

## Structure

Your agent creates these as it builds:

```
app/                wiring only
core/               what the product can't work without, plus shared plumbing
features/<name>/    optional extras, one folder each
```

- **Core** works on its own. **Features** use core and can be added, removed, turned off or swapped; core never uses them.
- For a shop: products and checkout are core; each payment method and reviews are features.
- Why: files have assigned places, changes stay in one folder, and parts can be removed safely.

Agents: read `AGENTS.md`.

## License

MIT, see `LICENSE`. Made by Aileen Suarez. See more at [codigoai.dev](https://codigoai.dev).
