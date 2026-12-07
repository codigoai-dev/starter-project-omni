# omni

**A stack-neutral starter guide, not a runnable application.** It's for building a project with an AI coding agent when you haven't picked a tech stack. Tell your agent what you want; it chooses the simplest stack that fits and builds inside a clear structure, so the project stays organized as it grows. Nothing is prebuilt: no code, theme or features.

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
