# Volunteer Lake Monitoring Program Guide

## Purpose

This guide connects the Limnology Safety Monitor workspace to the citizen science programs that depend on volunteer-collected lake data. If you're a volunteer monitor — or a coordinator managing volunteers — this is how to use this workspace within your program's framework.

---

## Supported Programs

### CSLAP — Citizens Statewide Lake Assessment Program (New York)

**Operator:** NYS DEC + NYS Federation of Lake Associations
**URL:** https://www.dec.ny.gov/chemical/81576.html
**Season:** June through September (biweekly sampling)

**How to use this workspace with CSLAP:**
- `/onboard` → Set program to CSLAP, enter your lake and station IDs
- `/sampling-plan` → Generate a plan aligned with CSLAP's biweekly schedule and required parameters
- `/water-quality` → Analyze your results; flag any that exceed CSLAP thresholds before submission
- `/gear-check` → Verify Secchi disk, sample bottles, and thermometer before each field day

**CSLAP parameters this workspace supports:**
| Parameter | Method | Reported To |
|-----------|--------|-------------|
| Secchi depth | Visual (Secchi disk) | CSLAP database |
| Water temperature | Thermometer at 1m | CSLAP database |
| Dissolved oxygen (optional) | Meter or kit | CSLAP database |
| Perceived water quality | Visual scale 1-5 | CSLAP database |
| Aquatic plant coverage | Visual estimate | CSLAP database |
| Water samples | Collected → shipped to lab | DEC lab for TP, Chl-a, pH, conductivity |

---

### Secchi Dip-In (International)

**Operator:** North American Lake Management Society (NALMS)
**URL:** https://www.secchidipin.org
**Season:** Single day event (typically early July) + optional year-round

**How to use this workspace with Secchi Dip-In:**
- `/onboard` → Set program to Secchi Dip-In, enter your waterbody
- `/water-quality` → Enter your Secchi depth reading for trend analysis
- `/site-risk` → Assess safety before heading out on the water

**What this workspace adds:**
- Historical trend context (if you enter prior years' readings)
- Trophic State Index (TSI) calculation from Secchi depth alone (Carlson's TSI)
- Comparison to regional norms

---

### VLMP — Volunteer Lake Monitoring Program (Various States)

Many states run their own VLMPs with slightly different parameters and schedules. Common programs include:

| State | Program | Key Parameters |
|-------|---------|---------------|
| Maine | VLMP/Lakes of Maine | Secchi, TP, color, chlorophyll |
| Vermont | Lay Monitoring Program | Secchi, TP, chlorophyll, temperature profiles |
| New Hampshire | VLAP | Secchi, TP, chlorophyll, pH, conductivity, DO |
| Minnesota | CLMP | Secchi, TP, chlorophyll |
| Wisconsin | CLMN | Secchi, TP, chlorophyll, temperature, DO |
| Florida | LAKEWATCH | Secchi, TP, TN, chlorophyll, color |

**How to use this workspace with state VLMPs:**
- `/onboard` → Enter your state program and its specific required parameters
- The workspace adapts its analysis to your program's parameter set
- `/compliance-audit` → Verify your sampling procedures match your program's QA/QC requirements

---

### EPA National Lakes Assessment (NLA)

**Operator:** US EPA
**URL:** https://www.epa.gov/national-aquatic-resource-surveys/nla
**Season:** Periodic national survey (conducted every 5 years)

If your lake is selected for NLA sampling:
- `/sampling-plan` → Generate an NLA-compatible sampling plan with all required parameters
- `/water-quality` → Full NLA parameter analysis including littoral habitat assessment
- `/compliance-audit` → Audit procedures against NLA Quality Assurance Project Plan (QAPP)

---

## Volunteer Safety Essentials

Volunteer lake monitoring involves working on or near water, often alone or in small teams. This workspace enforces safety protocols regardless of program affiliation.

**Before every field day:**
1. Run `/weather-hold` — verify wind, lightning, and wave conditions
2. Run `/gear-check` — verify PFD, communication device, first aid kit
3. File a float plan with someone who is not on the water
4. If sampling alone, text your location and expected return time

**Standing rules:**
- PFD (life jacket) worn at all times on water — no exceptions
- Do not sample during thunderstorm warnings
- If wind exceeds 15 mph or waves exceed 6 inches, abort
- If you feel unsafe for any reason, abort — the data can wait

---

## Data Quality Tips

Volunteer data feeds into scientific databases and policy decisions. Quality matters.

| Common Error | Prevention |
|-------------|-----------|
| Secchi read with sunglasses on | Always read without sunglasses, shaded side of boat |
| Sample collected near motor exhaust | Collect samples upwind/upcurrent of motor |
| Temperature measured in sun-warmed sample | Measure temperature immediately after collection |
| Bottles not acid-washed (TP) | Follow program's bottle preparation protocol exactly |
| GPS coordinates wrong | Verify GPS coordinates against your station map before logging |
| Data transcription error | Record in field notebook AND digital; cross-check before submission |

---

## Domain Accuracy Note

Program details (URLs, parameters, schedules) are current as of March 2026. Volunteer monitoring programs update their protocols annually — **always verify against your program coordinator's current-year guidance.** This workspace supplements, never replaces, your program's training and QA/QC requirements. If you identify outdated program information, please open an issue.
