# Free AI Coding Project Structure Guide for Any Stack

Omni is CodigoAi's stack-neutral guide for building with a coding agent. You choose the stack, design and features. Omni provides the project structure before you add a runtime. That gives you room to choose your tools and can save agent credits on rework.

[Free AI coding project structure guide: purpose and structure](https://codigoai.dev/library/stacks/omni).

Related: [Next.js + PostgreSQL](https://github.com/codigoai-dev/starter-project-nextjs-postgres) · [React + FastAPI](https://github.com/codigoai-dev/starter-project-react-fastapi-postgres) · [React + Go + PostgreSQL](https://github.com/codigoai-dev/starter-project-react-go-postgres) · [All starter templates](https://codigoai.dev/library/stacks).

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

Core works on its own. For a shop, put the catalogue and checkout in core and add reviews as a removable feature.

Follow [AGENTS.md](AGENTS.md) for module boundaries, stack selection and the security baseline. Use the chosen stack to implement and verify those controls.

## License

MIT, see `LICENSE`. Made by Aileen Suarez. See more at [codigoai.dev](https://codigoai.dev).
