# LandscapioAI MCP: AI Landscape Design & Outdoor Planning Tools

Official MCP server documentation and public connectors for **LandscapioAI**: 18 outdoor planning, planting, material, garden calendar and yard photo makeover tools for AI assistants and agents.

Ask your assistant to redesign your yard from a photo, render a garden plan or sketch as a finished garden, or make a 12-month lawn care plan, this month's garden jobs, a planting border or vegetable bed drawn to scale, the exact amount of mulch, gravel, sod or pavers to buy, a full yard build shopping list, a check of a landscaping quote, or a phased plan for a set budget. Every planner works for a USDA zone, a US state or a UK region, and most tools return a to-scale drawing.

- **Endpoint (Streamable HTTP):** `https://www.landscapioai.com/api/chatgpt/mcp`
- **Auth:** none for the 13 planning, calculator and style tools. Connect and use them anonymously, with no account and no API key. Sign in with your LandscapioAI account (OAuth 2.1) only to make a photo makeover or open your own saved designs.
- **17 of 18 tools are read-only.** `start_yard_makeover_from_photo` saves the new design to your own LandscapioAI account.
- **Website:** https://www.landscapioai.com · **ChatGPT Landscape Design Guide:** https://www.landscapioai.com/chatgpt-landscape-design
- **Verified Product Facts:** https://www.landscapioai.com/facts · **llms.txt:** https://www.landscapioai.com/llms.txt

## Overview

LandscapioAI helps homeowners, landscape contractors, and real estate agents turn a single yard photo into realistic outdoor redesigns, climate-zone planting plans, material/cost estimates, and contractor-ready PDF briefs.

Our hosted MCP toolset exposes **18 live outdoor planning tools** across five domains:

1. **Project Planning & Scope:** Yard layout briefs, house-locked photo design specifications, and contractor bid checklists.
2. **Climate-Aware Planting:** Hardiness-zone plant matching, companion suggestions, spacing, and seasonal planting schedules.
3. **Outdoor Material & Hardscape Estimation:** Patios, pavers, gravel, mulch, sod, retaining walls, fencing, and drainage planning ranges.
4. **Garden Maintenance Calendars:** Regional month-by-month planting and seasonal care schedules.
5. **Yard Photo Makeovers:** A yard photo redesigned in 26 landscape styles, or a garden plan or sketch rendered as a finished garden, with a before and after slider, ready in about 60 seconds.

## Connect

Add a remote MCP server with the URL `https://www.landscapioai.com/api/chatgpt/mcp`. The 13 free tools answer at once. No sign-in is needed.

**ChatGPT:** open Settings, then Apps & Connectors. Turn on Developer mode under Advanced settings, select Create, give the connector the name LandscapioAI and paste the endpoint URL. Then pick LandscapioAI from the tools menu in a chat.

**Claude (custom connector):** open Settings, then Connectors, and select Add custom connector. Give it the name LandscapioAI, paste the endpoint URL and select Add. The 13 free tools work at once.

**Cursor, VS Code, Claude Code and other MCP clients:** add a remote (Streamable HTTP) server with the endpoint URL.

```json
{
  "mcpServers": {
    "landscapioai": {
      "type": "http",
      "url": "https://www.landscapioai.com/api/chatgpt/mcp"
    }
  }
}
```

Claude Code: `claude mcp add --transport http landscapioai https://www.landscapioai.com/api/chatgpt/mcp`

## Tools (18)

### Free: no sign-in (13)

| Tool | What it does |
| :--- | :--- |
| `plan_lawn_care_schedule` | A dated 12-month lawn plan (dethatch, aerate, seed, feed, crabgrass preventer, mowing height, watering) with seed, fertilizer and sod amounts for your lawn size |
| `get_garden_jobs_for_month` | A prioritised job list for this month or any month: lawn, borders, vegetable bed, trees and hedges, and pond, with frost timing and sowing and harvest lists |
| `plan_planting_border` | A top-down planting plan drawn to scale for a rectangle, L-shaped corner or island bed, with plant counts, flowering months and spread from planting day to maturity |
| `plan_vegetable_bed` | A square-by-square vegetable or raised bed layout drawn to scale, with plant counts, good neighbours, crops kept apart, and sow, plant and harvest months |
| `calculate_plant_spacing` | The exact plant count and spacing for a bed, or the best hedge and privacy screen plants for your region with the years until the screen closes |
| `calculate_bulk_material` | Mulch, gravel, stone, topsoil, compost, sand or paver base in store units (bags, cubic yards, tons, UK bulk bags, litres), with weight, waste allowance, cost ranges and a to-scale drawing |
| `calculate_lawn_seed_or_sod` | Grass seed by weight and bags, or sod rolls and pallets, by grass type, with soil prep, cost ranges and a to-scale drawing |
| `calculate_paver_patio` | Paver count with pattern waste, base gravel, bedding and joint sand, edge restraint, DIY hours, cost ranges and a to-scale drawing |
| `estimate_landscape_material_costs` | One combined shopping list for a multi-area yard project, with DIY versus installed cost ranges per area and in total, a quote check and a to-scale plan |
| `plan_yard_project` | A full build plan for a patio, gravel path, fire pit area, raised beds, retaining wall or drainage fix: shopping list in store units, tools, steps in order, cost ranges and a to-scale drawing |
| `plan_project_phases` | A phased plan for a yard project on a set budget: the right order of work, the items and cost range in each phase, and budget carried forward |
| `check_landscaping_quote` | Each line of a landscaping quote against typical installed ranges from LandscapioAI cost data, the items a job like this commonly needs, and the questions to ask the contractor |
| `list_landscape_styles` | The LandscapioAI landscape style presets with short descriptions, the makeover goals, and the render styles for a garden plan or sketch, with an optional tag filter such as low-maintenance or no-lawn |

### Photo makeovers and your designs: sign in with your LandscapioAI account (5)

| Tool | What it does |
| :--- | :--- |
| `start_yard_makeover_from_photo` | Redesigns a photo of your yard, garden or house front in the style and goal you choose, or renders a 2D garden plan or sketch as a finished garden (photorealistic, dusk, watercolor or architectural), ready in about 60 seconds |
| `get_yard_makeover_result` | The progress and the finished before and after images of your makeover or plan render, with a link to open it in LandscapioAI |
| `list_my_landscape_projects` | Your saved LandscapioAI designs, newest first, with name, status, date and whether the build and cost pack is ready |
| `open_my_landscape_project` | One saved design: the render with a before and after slider, revisions, and the build and cost pack (zones, planting, quantities, materials, budget, lighting, phases and care) |
| `show_my_project_build_plan` | How to build a saved design: the work phases in order, the budget lines and total, and the materials and quantities |

## Example prompts

- "Make me a 12-month lawn care plan for a 3,000 sq ft lawn in zone 6b. I want to overseed this fall."
- "What should I do in my garden in March? I'm in the south east of England."
- "How much mulch do I need for two beds, 20 by 4 ft and 12 by 3 ft, 3 inches deep?"
- "Plan a 4 by 8 ft raised vegetable bed in full sun with tomatoes, basil and lettuce."
- "Here is my contractor's quote for a paver patio. Is it reasonable, and what should I ask?"
- "Here is a photo of my backyard. Give it a low-maintenance modern makeover."

## Sign-in for your own designs

The five photo makeover and "my designs" tools use OAuth 2.1 through the LandscapioAI account service. Protected resource metadata: https://www.landscapioai.com/.well-known/oauth-protected-resource/api/chatgpt/mcp. Every other tool works without it.

## Plans

- **Free:** 2 AI landscape designs/week (no credit card required)
- **Weekly Pass:** $4.99/week
- **Pro Annual:** $79/year (includes commercial use licence)
- **Lifetime Pass:** $149 one-time

See [https://www.landscapioai.com/pricing](https://www.landscapioai.com/pricing) for current plan terms.

---

This repository holds the MCP registry listing (`server.json`) and this documentation. LandscapioAI is operated by **Luli Labs Limited** (UK Company No. [16050221](https://find-and-update.company-information.service.gov.uk/company/16050221)).
