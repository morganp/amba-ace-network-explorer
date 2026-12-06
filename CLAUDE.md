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
- The editable source is `source/ACE-Network-Explorer.dc.html`. `public/ACE-Network-Explorer.html` is generated from it and is committed too.

## Build workflow

`tools/bundle.py` (standard library only) builds the bundle. The page is written as a
Design Component source, `source/ACE-Network-Explorer.dc.html` (`<x-dc>` markup, React, and the two
tags `<script src="./support.js">` and `<script src="./ds-base.js">`). The runtime, the
AMBA design kit (`AMBADesignKit_f511ca.ExplorerShell`) and fonts come from a finished
sibling bundle that uses the same kit; the AHB bundle is the seed.

```bash
SEED=~/code/web/morganp.github.io/content/amba-ahb-network-explorer/public/AHB-Network-Explorer.html
python3 tools/bundle.py unpack $SEED /tmp/seed-ace
python3 tools/bundle.py from-dc source/ACE-Network-Explorer.dc.html /tmp/seed-ace public/ACE-Network-Explorer.html
```

Other commands: `unpack <bundle> <dir>` and `pack <dir> <bundle>` for editing a bundle
that has no source file. Only `source/` and `public/ACE-Network-Explorer.html` are committed.
For layout, copy the AXI, APB, LPI, ATB and AHB Network Explorer pages (their bundles
are in `~/code/web/morganp.github.io/content/amba-*-network-explorer/public/`). AXI is
the primary style reference.

Check before finishing: build, serve `public/` with
`python3 -m http.server --bind 127.0.0.1 --directory public`, open the page, confirm
the loader finishes, nothing is blank, and click through the controls.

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

1. `public/ACE-Network-Explorer.html` is freshly built from `source/` and renders from `file://`.
2. `git status` shows only `source/`, `public/ACE-Network-Explorer.html` and docs as changed.
3. Commit and push to `main`, then tell the user so the blog submodule can be added.

Blog-side wiring (done by the user's blog session, not here): submodule at
`content/amba-ace-network-explorer`, one rsync line in `copy-webapps`, a Network pill on the protocol page.
