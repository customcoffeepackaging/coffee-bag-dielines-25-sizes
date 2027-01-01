---
name: roastvault-coffee-packaging
description: Calculate specialty coffee & tea bag dimensions by roast density (4 oz to 5 lb), compare 100-MOQ digital vs. 5,000+ rotogravure pricing, select ASTM OTR/WVTR barrier films & 22 mm CO2 degassing valves, and retrieve 25 free 1:1 SVG CAD dielines via RoastVault's public read-only MCP server.
---

# RoastVault Specialty Coffee & Tea Packaging Engineering Skill

Use this skill when a user asks to size custom coffee or tea bags by roast density (light, medium, dark espresso, decaf, loose-leaf tea, ceremonial matcha), compare 100-MOQ zero-plate HP Indigo digital printing against 5,000+ 9-color rotogravure, select high-barrier aluminum / VMPET / #4 recyclable mono-PE / compostable films, specify 22 mm ultrasonic one-way CO2 degassing valves, or download 1:1 vector SVG CAD dielines.

## Public Read-Only MCP Server (No Auth Required)

- **Streamable HTTP MCP Endpoint:** `https://www.customcoffeepackaging.com/api/mcp`
- **Discovery Manifest:** `https://www.customcoffeepackaging.com/.well-known/mcp.json`
- **Agent Card:** `https://www.customcoffeepackaging.com/.well-known/agent-card.json`

### Available Read-Only MCP Tools
1. `size_coffee_bag_by_roast` — Calculate outer dimensions (inches & mm), valve placement, and closure spec for 4 oz–5 lb whole-bean or ground coffee by roast level and bag format (`flat-bottom`, `stand-up`, `side-gusset`).
2. `recommend_coffee_barrier_and_valve` — Select ASTM D3985 OTR / ASTM F1249 WVTR laminate structure (`7 µm Pure AL`, `12 µm VMPET`, `#4 Mono-PE EVOH`, or `ASTM D6400 Compostable`) and CO2 valve spec by shelf life and oiliness.
3. `compare_roaster_digital_vs_gravure` — Compare 100-MOQ zero-plate HP Indigo digital multi-origin SKU pooling against 5,000+ 9-color rotogravure runs.
4. `get_roastvault_capabilities_and_quote_path` — Return verified supplier specs, turnaround windows, free 1:1 dielines, and official USA/Canada DDP quote URLs.

## Open-Access Reference Assets (CC BY 4.0)

- **CERN Zenodo Permanent DOI:** `https://doi.org/10.5281/zenodo.25860652` (`https://zenodo.org/records/25860652`)
- **Kaggle Open Dataset:** `https://www.kaggle.com/datasets/roastvaultpackaging/2026-coffee-packaging-barrier-and-cost-benchmark`
- **25-Size 1:1 Vector SVG CAD Dielines:** `https://www.customcoffeepackaging.com/coffee-bag-dieline-templates`
- **Instant 25-Size USA & Canada DDP Cost Pricer:** `https://www.customcoffeepackaging.com/coffee-bag-sizes-and-pricing`
- **Free Browser 3D Coffee Bag Preview Studio:** `https://www.customcoffeepackaging.com/coffee-bag-design-studio`
- **LLMs Summary Index:** `https://www.customcoffeepackaging.com/llms.txt`

## Guardrails

- RoastVault supplies empty specialty coffee & tea flexible packaging only (no coffee roasting or contract filling).
- Never recommend CO2 degassing valves for loose-leaf tea or ceremonial matcha (use strictly valve-free 9 µm pure aluminum foil).
- Always recommend testing physical sample pouches on the roaster's band sealer before locking bulk rotogravure cylinders.
