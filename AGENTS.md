# omni: agent guide

Choose the simplest stack that fits the requested project. Use the structure below to keep each change easy to locate and review.

Add the code and dependencies the requested workflow needs. Inspect the relevant modules first. Reuse shared design primitives and module wiring. Choose a theme, authentication and optional modules when the project calls for them.

## Architecture contract

- `app/`: wiring only (entry point, routing, layouts, loading features).
- `core/`: what the product can't work without, plus shared plumbing. Works on its own.
- `features/<name>/`: optional extras that use core and plug into spots that core offers.
- Core never imports from `features/` or `app/`. Core data never references feature data.
- Core and features share one shape (see Folders). Create folders and files as they're needed; the architecture itself is not optional.
- Before building, state the core/feature split. When reviewing, judge against these rules.

## Security baseline

Apply security as you build. Decide who may use each route or action and what data it may read or change. Match additional controls to the app's data and exposure.

- Validate request data on the server, including route parameters, headers you rely on and uploads. Use the validated fields to build database queries and return only the data the caller may see. Escape untrusted output and sanitize user HTML if you render it.
- Enforce permission and record ownership on every restricted server request. Deny access unless the policy allows it. Use the app's authentication requirements to choose a sign-in approach. Add public registration only when the project needs it.
- Keep secrets out of Git, logs and client code. Use least-privilege credentials and preserve the stack's request protections. Apply CSRF protection to cookie-authenticated writes and abuse limits to public forms and sign-in where relevant.
- Test invalid input and verify that unauthenticated or unauthorized requests cannot read or change restricted records. Verify protections in the deployment configuration before launch. Structural checks cover module boundaries. Use runtime tests and review for security behavior. See [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/).

### Stack-specific guidance

Choose the stack's server-side validators, access checks and database driver or ORM. Bind values in SQL or construct document queries from allowlisted fields. Document how to run the runtime checks in the resulting project.

## 1. Decide
- **Read first:** `README.md` and any `manifest.json` in `core/` and `features/`. Keep the stack already chosen.
- **Reuse first.** Search the owning module and shared core for existing components, styles, routes, and helpers. Reuse or extend an existing implementation when its behavior fits. For UI, reuse components when their behavior and accessibility fit. Share button and input styles, variants, and design tokens while preserving each element’s HTML semantics, keyboard behavior, and focus states. Update shared styles in the component or theme.
- **Clear request:** build. State any assumptions in one line.
- **Unknown what to build:** ask one open question ("What do you want to build? Include anything you've decided; skip what you don't know") and nothing else.
- **Thin or unsure:** reply with a short plan (what you understood, the look, pages or screens in one line each) ending "Say go, or tell me what to change." Build after approval.
- Ask only what users see and feel, never how to build it. Never send a list of questions.
- **Sort the project** (a shop: home, products, cart and checkout are core; each payment method and reviews are features; checkout offers a payment spot). Never an "essential feature".

## 2. Choose the stack
- Use what the user named. Otherwise pick the simplest that fits, and say which and why in plain words. No build step or server if plain files do the job.
- Add Docker, an ORM or a UI library when the project needs it.
- Follow the stack's own conventions for file names and tooling. Where it requires a folder (a `src/`, a routes folder), keep `app/`, `core/` and `features/` inside it or let that folder be `app/`.

## 3. Folders
```
core/ or features/<name>/
├── manifest.json
├── frontend/     # pages, components, styles
├── backend/      # logic, data access, API, index (what others may import)
├── database/     # migrations and sample data
└── content/      # fixed text and data
```
Tests sit beside the code they test.

### Manifest
Core and every feature have one, with these names in any stack. Omit the lists you don't use.
```json
{ "id": "reviews", "enabled": true, "requires": [],
  "pages": [{ "path": "/reviews", "label": "Reviews", "area": "public", "component": "ReviewsPage", "nav": 20 }],
  "api": [{ "path": "/api/reviews", "handler": "reviews" }],
  "slots": [{ "name": "product.aside", "component": "ProductReviews", "order": 10 }] }
```
- `pages`: screens or commands. `area`: `public` or `app` (signed-in or tool). `nav`: menu order; omit to hide.
- `slots`: what this module puts into spots that others offer. `component` and `handler` name its own code.
- `requires`: other features it needs, never core. One way only, no cycles. Use another feature only through its index.
- Features reach core data through core's backend, not by querying its tables.

### Wiring
- Core only declares a spot (an interface, registry or injected component it owns) and renders or calls whatever is registered. `app/` reads the manifests and fills the spots, the way the stack normally does it. An empty spot is fine.
- A manifest does nothing by itself: build wiring that honors it. A disabled feature, and any that requires it, adds no routes, menu items or slot content. A missing requirement or a cycle turns the affected features off and says why.
- Adding or removing a feature needs no core edits.

### Turn off or remove
- **Turn off:** `"enabled": false`. Nothing is deleted, and its migrations stay.
- **Remove** (not while another feature requires it): delete its code and wiring. If it has migrations, keep the folder as a stub holding only `database/` and `manifest.json` set to `"enabled": false, "retired": true`. Wiring ignores it; the migration runner still reads it. Without migrations, delete the whole folder.
- Stored data and migration history are kept either way. Deleting data is a separate step: only when the user asks, after saying what will be lost.

Build the essential workflow in core, then add optional modules as needed. Start with the data, API or UI contract that the first workflow depends on.

## 4. Rules
- **Public pages (SEO):** real HTML from the server or build, unique title and description, one canonical, sitemap, robots, crawlable links, fast. Private tools skip this and stay `noindex`.
- **All pages:** one `<h1>`, semantic elements, labels, alt text, keyboard use, contrast, phones.
- **Shared nav and footer:** built once, never repeated per page.
- **Error pages** (404, 401, 403, 500) where they apply, with fixed messages and no error details.
- Keep sign-in in an optional feature when the workflow requires it.
- Free by default: no paid or third-party service unless asked. Delete what you don't use.

## 5. Design
No look ships on purpose. Design one for this product: its own palette, type and spacing, clear hierarchy, styled hover, focus, empty, loading and error states. If undecided, include light and dark and subtle motion that respects reduced-motion settings.

## 6. Done when
- Review the diff for duplicated behavior and styles. Keep feature-specific code with its owner and extract shared code when multiple callers need the same behavior.
- It builds and tests pass (where the stack has them). You ran it, loaded every page with no errors, and checked desktop and phone width.
- If there are features: core runs with all of them off; a disabled one adds no routes, menu items or slot content; a missing requirement is reported clearly; removing one leaves no broken imports. Restore your test changes.
- Verify with the real framework, dependencies and types. Stand-ins don't count as verifying the app.
- If something can't be installed or run, finish what you can and don't recreate frameworks, drivers or package APIs to get around it. Don't call it done: list the blocked checks and how to run them, in your reply and the README.
- `welcome.html` is deleted, unless the user wants to keep it.
- `README.md` describes this project: stack, structure and how to run it. The user has the link and the run command.
