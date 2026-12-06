# ACE Network Explorer: build instructions for Claude

Interactive single-page explorer for networks of AMBA ACE components: coherent interconnect, ACE and ACE-Lite managers, snoop filters, directories, memory subordinates.
Part of the AMBA explorer family. The blog at lizard-spock.co.uk serves it from the
AMBA Explorer folder, so the file name is a contract.

## Deliverable (read first)

Claude Design is no longer available. Build the page locally, with no platform export.

- **One self-contained bundled HTML file named exactly `public/ACE-Network-Explorer.html`.**
  The blog copies it by that name and the hub links to it by that name. Do not name
  it `ProtocolExplorer.html` or `index.html`.
- No spaces in file names. All references relative. Project meta (`CLAUDE.md`,
  `README.md`) stays at the repo root, never in `public/`.
- The editable source lives in `src/` and **is committed**. `public/ACE-Network-Explorer.html` is
  generated from it and is committed too.

## Build workflow

`tools/bundle.py` (standard library only) unpacks and repacks the bundle format:

```bash
python3 tools/bundle.py unpack <bundle.html> src/     # bundle -> editable source
python3 tools/bundle.py pack   src/ public/ACE-Network-Explorer.html   # editable source -> bundle
```

`src/template.html` is the page: a Design Component (`<x-dc>` markup plus React),
with fonts and the `support.js` runtime as files in `src/assets/` referenced by uuid.
Edit `src/template.html` directly. Keep the uuid references, and leave `src/assets/`
and the `*.json` files alone unless adding a font or script.

First build: seed `src/` from a finished sibling so the header, panels, node and edge
drawing, inspector and controls carry over, then replace the protocol content:

```bash
python3 tools/bundle.py unpack ~/code/web/morganp.github.io/content/amba-atb-network-explorer/public/ATB-Network-Explorer.html src/
```

(AXI, APB, LPI, ATB and AHB bundles are in the blog repo submodules under
`~/code/web/morganp.github.io/content/amba-*-network-explorer/public/`. AXI is the
primary style reference. Rename the `<title>`, accent and header text.)

Check before finishing: pack, open `public/ACE-Network-Explorer.html` from `file://` in a browser,
confirm the loader finishes, nothing is blank, and the console has no errors.
Preview with the Chrome tools or `open public/ACE-Network-Explorer.html`.

## Style

Match the AXI, APB and LPI Network Explorers (already built): same header, back-link,
panel layout, node and edge drawing, inspector, controls. JetBrains Mono for labels. Dark
theme, oklch palette, accent cyan, hue 195. Do not invent a new layout.
Header carries a "Protocol" pill linking to `ACE-Explorer.dc.html`, same style as the
"Network" pill on the protocol pages. Until the protocol page exists in the hub, leave
the pill out.

## Content

- Spec: AMBA ACE (IHI 0022). Signal, state and message names must match it exactly. No invented signals.
- Must cover: Snoop fan-out and response collection per transaction. Shareability domains. MOESI state per line per cache. Snoop filter and directory hit or miss. ReadShared, ReadUnique, CleanUnique, WriteBack, MakeInvalid. ACE-Lite managers as non-caching. DVM message routing.
- Presets: dual-cluster coherent SoC, ACE-Lite DMA on coherent port, snoop-filter vs broadcast, plus a free editor (add, remove, wire, rename nodes).
- Step and play through a transaction or packet flow, with state per node and link.
- Inspector on click: configuration, state, the spec rule that applies.
- Break-it controls: snoop filter miss, two writers to one line, wrong shareability, missing snoop response. The page names the rule violated.
- Cheat sheet panel: rules a designer checks when building this kind of network.

## Prose rules

- Manager and Subordinate, not Master and Slave. Note once that older documents use the old terms.
- Define each acronym once, on first use.
- British spelling. No em dashes.
- Do not describe how the page was made.

## Before you say it is done

1. `public/ACE-Network-Explorer.html` is freshly packed from `src/` and renders from `file://`.
2. `git status` shows only `src/`, `public/ACE-Network-Explorer.html` and docs as changed.
3. Commit and push to `main`, then tell the user so the blog submodule can be added.

Blog-side wiring (done by the user's blog session, not here): submodule at
`content/amba-ace-network-explorer`, one rsync line in `copy-webapps`, a Network pill on the protocol page.
