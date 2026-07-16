# icon-brand-kit

A build-step-free document-component runtime for authoring polished, branded HTML documents.

Write a document once in a small declarative template dialect (`.dc.html`), drop in a single
`<script>`, and the runtime renders it to a live React tree in the browser — no bundler, no
`npm run build`, no server required. It's the engine I use to turn proposals, questionnaires, and
integration plans into self-contained, good-looking pages that a client can open straight from a file.

## Why

Client-facing documents (proposals, build checklists, integration plans) usually end up as either
static hand-written HTML that's painful to keep consistent, or a full SPA that's overkill for a
document. `dc` sits in the middle: you get loops, conditionals, reusable components, and expression
interpolation with the authoring feel of plain HTML, and the output is a single portable file.

## Features

- **Declarative template dialect** — author inside an `<x-dc>` root using ordinary HTML plus a few
  control tags:
  - `<sc-for>` — repeat a block over a list
  - `<sc-if>` — conditional rendering
  - `<x-import>` / `<sc-name>` — define and import reusable components
  - `<helmet>` / `<sc-helmet>` — manage `<head>`, `<title>`, fonts, and page background
  - `{{ expression }}` — interpolate values and evaluate simple expressions (path lookups, equality)
- **No build step** — a single `<script src="runtime/support.js">` boots the document. The runtime
  parses the `<x-dc>` template, compiles it to React elements, and mounts it.
- **Attached component logic** — a `data-dc-script` block lets a document carry its own stateful
  behavior (the sample proposal has an interactive add-on selector that persists to `localStorage`).
- **On-demand module loading** — components can pull in external modules at runtime (Babel + CDN
  resolution) so a document only loads what it actually uses.
- **Design-mode hints** — `data-screen-label` and `hint-placeholder-val` annotate sections and
  supply preview values, which makes the documents easy to drive from a visual editor.

## The `.dc.html` format

A minimal document looks like this:

```html
<!DOCTYPE html>
<html>
<head>
  <script src="runtime/support.js"></script>
</head>
<body>
<x-dc>
  <helmet>
    <title>My Document</title>
  </helmet>

  <sc-if value="{{ showStats }}" hint-placeholder-val="{{ true }}">
    <p>Stats are on.</p>
  </sc-if>

  <sc-for each="{{ items }}" as="item">
    <li>{{ item.name }} — {{ item.price }}</li>
  </sc-for>
</x-dc>
</body>
</html>
```

The runtime finds the `<x-dc>` element, reads any `data-dc-script` props, compiles the template, and
renders it. See [`documents/`](documents/) for two full, real-world examples.

## What's in here

```
runtime/support.js            Compiled runtime (parser → compiler → React renderer)
documents/integration-plan.dc.html   A supplier-integration plan (loops, conditionals, 3D CSS scene)
documents/solar-proposal.dc.html      An interactive proposal with a stateful add-on selector
data/checklist-data.js        Structured sample data (25 sections, ~260 checkpoints) for a CRM build
```

## Getting started

No install needed. Serve the folder statically and open a document:

```bash
# any static file server works; e.g. Python
python -m http.server 8080
# then open http://localhost:8080/documents/solar-proposal.dc.html
```

Opening a `.dc.html` file directly (`file://`) also works for documents that don't pull external
modules; use a local server if a document imports components from a CDN.

## Architecture

The runtime (`runtime/support.js`) is a small pipeline:

1. **Parse** — locate the `<x-dc>` root and any `data-dc-script` props (`parseDcDocument`).
2. **Compile** — walk the template and translate control tags (`sc-for`, `sc-if`, `x-import`,
   `sc-helmet`) and `{{ }}` expressions into React elements.
3. **Resolve** — a tiny expression evaluator handles path lookups and equality against the
   document's props/state.
4. **Render** — mount the compiled tree, wiring up any attached component logic and the helmet
   head manager.

`support.js` is the compiled output of a separate TypeScript package (`dc-runtime`); the header
comment in the file notes the original build command. This repository showcases the runtime in use
along with the document authoring format — it is a working prototype, not a packaged framework
release.

## Screenshots


## Live Demo

<!-- Static demo: host the folder on any static server / GitHub Pages and link a document here. -->
_Live demo link TBD._

## License

MIT — see [LICENSE](LICENSE).
