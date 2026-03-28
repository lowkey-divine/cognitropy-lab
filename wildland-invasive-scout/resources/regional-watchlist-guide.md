# Regional Species Watchlist Generator Guide

## Purpose

Invasive species threats vary dramatically by region. A spotted lanternfly is an emergency in Pennsylvania and irrelevant in Alaska. This guide helps you generate a regional priority watchlist during `/onboard` based on your specific location — state, county, ecoregion, and biome.

---

## Data Sources for Regional Watchlists

### Primary: USDA NRCS Invasive Species Lists

**URL:** https://plants.usda.gov/home/invasiveSearch
**Coverage:** All US states and territories
**How to use:**
1. Go to USDA PLANTS Invasive Species Search
2. Select your state
3. Filter by "Federal Noxious Weed" and/or "State Noxious Weed"
4. Export list — this becomes your Tier 1 (mandatory watch) species

### Secondary: EDDMapS Distribution Data

**URL:** https://www.eddmaps.org/distribution
**Coverage:** Continental US, Canada
**How to use:**
1. Enter your state and county
2. View "Species reported in [County]" — these are confirmed observations
3. View "Species reported in adjacent counties" — these are your early detection targets
4. The gap between "confirmed in your county" and "confirmed nearby" is your watchlist priority

### Tertiary: State-Specific Invasive Species Councils

Most states maintain their own priority lists through invasive species councils:

| Region | Key Resources |
|--------|--------------|
| Northeast | iMapInvasives (NY, NE), MIPN (Midwest) |
| Southeast | SE-EPPC, Florida FLEPPC |
| Midwest | MIPN, MN DNR, WI DNR invasive lists |
| West | CalIPC (California), OregonInvasivesHotline |
| Pacific NW | Washington Invasive Species Council, Oregon EDRR |
| Southwest | SW Vegetation Management Association |

---

## Watchlist Structure

When running `/onboard`, the workspace generates a three-tier watchlist:

### Tier 1: Federal & State Regulated (Mandatory Report)

Species that are legally regulated — you may be required to report sightings.

**How to populate:**
1. Check USDA Federal Noxious Weed List
2. Check your state's noxious weed list and regulated pest list
3. Check your state's "prohibited" and "restricted" invasive species lists

**Examples by region:**

| Region | Example Tier 1 Species |
|--------|----------------------|
| Northeast | Spotted lanternfly, giant hogweed, water chestnut |
| Southeast | Cogongrass, tropical soda apple, giant salvinia |
| Midwest | Emerald ash borer, Asian carp, garlic mustard |
| West | Quagga/zebra mussels, Saharan mustard, yellow starthistle |
| Pacific NW | Japanese knotweed, Scotch broom, European green crab |

### Tier 2: Regional Priority (Early Detection)

Species confirmed in adjacent counties but not yet in yours — your early detection targets.

**How to populate:**
1. Search EDDMapS for species in adjacent counties
2. Cross-reference with your state's Early Detection Rapid Response (EDRR) list
3. Include species moving along known invasion corridors (rivers, highways, rail lines)

### Tier 3: Watch (Horizon Scanning)

Species not yet in your region but expanding range and likely to arrive.

**How to populate:**
1. Check national-scale EDDMapS range maps for species within 200 miles
2. Check USGS Nonindigenous Aquatic Species (NAS) database for aquatic species
3. Review your state invasive species council's "species to watch" list

---

## Biome-Specific Considerations

### Temperate Deciduous Forest
**Key threats:** Tree of heaven, Japanese stiltgrass, autumn olive, multiflora rose, emerald ash borer
**Survey focus:** Forest understory, stream corridors, road margins, recent disturbance areas

### Grassland / Prairie
**Key threats:** Leafy spurge, spotted knapweed, cheatgrass, sericea lespedeza
**Survey focus:** Grassland edges, post-fire areas, cattle trails, waterways

### Wetland / Riparian
**Key threats:** Purple loosestrife, phragmites (non-native genotype), Japanese knotweed, didymo
**Survey focus:** Stream banks, lake margins, floodplain areas, constructed wetlands

### Coniferous Forest
**Key threats:** Mountain pine beetle (native but eruptive), white pine blister rust, Scotch broom
**Survey focus:** Logging roads, burn scars, campgrounds, trailheads

### Desert / Arid
**Key threats:** Buffelgrass, Saharan mustard, salt cedar (tamarisk), Russian olive
**Survey focus:** Washes, irrigation canals, disturbed areas, roadsides

### Coastal
**Key threats:** European green crab, lionfish, Asian shore crab, common reed (phragmites)
**Survey focus:** Tidal zones, harbors, ballast water discharge areas, marsh edges

---

## Generating Your Watchlist During /onboard

When you run `/onboard`, provide:

1. **State and county** — for regulatory list lookup
2. **GPS coordinates or general location** — for EDDMapS proximity search
3. **Biome / habitat type** — for biome-specific threat prioritization
4. **Land use context** — (forest, agricultural, residential, waterfront, mixed)
5. **Known species already present** — so the watchlist focuses on what's new, not what's established

The agent will generate a structured watchlist with:
- Species name (common + scientific)
- Tier (1/2/3)
- Diagnostic features (key identification marks)
- Reporting requirements (who to notify if found)
- Source (which database flagged this species for your area)

---

## Domain Accuracy Note

Regional invasive species lists change annually as new species are detected and regulations are updated. The sources listed in this document (USDA PLANTS, EDDMapS, state invasive species councils) are the authoritative references — **always verify your watchlist against current-year lists from your state's regulatory authority.** This guide provides the methodology for building a watchlist, not the watchlist itself. If you identify outdated sources or broken links, please open an issue.
