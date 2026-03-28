# Field Data Logger Integration Guide

## Purpose

Most limnological fieldwork uses handheld or deployed data loggers to measure water quality parameters. This guide covers how to get data from common instruments into this workspace for analysis with `/water-quality`.

---

## YSI (Xylem)

**Models:** ProDSS, ProQuatro, EXO2, EXO3

**Export formats:** CSV, KOR (YSI KorDSS software)

**How to export:**
```bash
# From KorDSS software
# 1. Connect sonde via USB or Bluetooth
# 2. Data > Download from Sonde
# 3. Export > CSV

# File typically looks like:
# Date,Time,Temp(C),pH,SpCond(uS/cm),DO(%),DO(mg/L),Turb(NTU),Depth(m)
# 03/28/2026,08:00:00,14.2,7.83,412,92.3,9.4,2.1,0.5
```

**Column mapping for `/water-quality`:**
| YSI Column | Workspace Parameter |
|-----------|-------------------|
| Temp(C) | temperature |
| pH | ph |
| SpCond(uS/cm) | conductivity |
| DO(mg/L) | dissolved_oxygen |
| Turb(NTU) | turbidity |
| Depth(m) | depth |
| Chlor(ug/L) | chlorophyll_a (if equipped) |
| BGA-PC(ug/L) | phycocyanin (HAB indicator) |

**Tips:**
- YSI EXO sondes with BGA-PC (phycocyanin) sensor provide real-time cyanobacteria screening — if equipped, always include this column
- SpCond (specific conductance) is temperature-compensated; Cond (raw conductivity) is not — use SpCond for trend analysis
- Calibrate pH and DO probes before every field day — this workspace cannot compensate for sensor drift

---

## Hanna Instruments

**Models:** HI98194 (multiparameter), HI9829 (portable), edge series

**Export formats:** CSV via Hanna HI-Connect software or USB

**How to export:**
```bash
# From HI-Connect
# 1. Connect meter via USB
# 2. Measurements > Select date range
# 3. Export > CSV

# File typically looks like:
# Date;Time;pH;EC(uS/cm);TDS(ppm);DO(mg/L);Temperature(C)
# Note: Hanna uses semicolons as delimiter in some regions
```

**Tips:**
- Hanna meters often use semicolons — if `/water-quality` chokes on the CSV, check the delimiter
- HI9829 can log continuously at 1-60 second intervals — useful for drift detection in trophic state analysis
- Edge meters store data internally; download before it fills (5000 reading limit on some models)

---

## In-Situ (Aqua TROLL, Level TROLL)

**Models:** Aqua TROLL 600, Aqua TROLL 500, Level TROLL 700

**Export formats:** CSV via VuSitu software or Win-Situ

**How to export:**
```bash
# From VuSitu mobile app
# 1. Connect to TROLL via Bluetooth
# 2. Data > Download Logs
# 3. Share > CSV

# From Win-Situ desktop
# 1. Connect via USB/SDI-12
# 2. Data Management > Download
# 3. Export > CSV
```

**Column mapping:**
| In-Situ Column | Workspace Parameter |
|----------------|-------------------|
| Temperature (C) | temperature |
| Actual Conductivity (uS/cm) | conductivity |
| pH | ph |
| RDO Concentration (mg/L) | dissolved_oxygen |
| Turbidity (NTU) | turbidity |
| Chlorophyll a (ug/L) | chlorophyll_a |
| BGA-PE (ug/L) | phycoerythrin |
| Pressure (psi) | depth (convert: depth_m = psi * 0.703) |

**Tips:**
- Aqua TROLL 600 supports fDOM (fluorescent dissolved organic matter) — valuable for DOC estimation if your study includes organic loading
- RDO (optical DO) sensors need less frequent calibration than electrochemical — but still verify against Winkler titration for regulatory work
- Level TROLL data includes barometric compensation — critical for accurate depth/pressure readings

---

## Eureka (Manta+)

**Models:** Manta+ 35, Manta+ 40

**Export formats:** CSV via Eureka Software Suite

**Column mapping follows similar conventions.** Key difference: Eureka uses "Total Algae" (chlorophyll + phycocyanin combined) as a default field — separate the components if HAB screening is required.

---

## Manual Entry (Grab Samples)

If you're using field test kits (LaMotte, Hach, API) or lab results:

```
/water-quality
Date: 2026-03-28
Location: Lake Echo, Station 1, 0.5m depth
pH: 7.8
DO: 8.2 mg/L
Temperature: 16.4 C
Secchi depth: 2.1 m
Total phosphorus: 22 ug/L (lab result)
Chlorophyll a: 4.8 ug/L (lab result)
```

**Tips for manual entry:**
- Always include depth and location — surface readings mean different things than bottom readings
- Lab results take 1-7 days; enter field parameters immediately and lab parameters when available
- Secchi depth is a single visual measurement — always log it even when you have instrument data

---

## Continuous Monitoring (Deployed Sondes)

For sondes deployed on buoys or at fixed stations:

1. Set logging interval: 15-minute intervals recommended for trend analysis, 1-hour for long-term monitoring
2. Download data weekly (minimum) — memory fills and batteries die
3. Use `/water-quality` with the full CSV to look for:
   - Diel DO curves (photosynthesis/respiration cycling)
   - Thermal stratification onset (temperature at multiple depths)
   - Conductivity spikes (runoff events)
   - Rapid pH swings (productivity indicators)

**Deployed sonde maintenance schedule:**
| Task | Frequency |
|------|-----------|
| Wipe sensors (biofouling) | Weekly |
| Calibrate pH and DO | Biweekly |
| Check battery | Weekly |
| Download data | Weekly |
| Full sensor replacement | Annual |

---

## Domain Accuracy Note

Instrument specifications and export procedures in this document are based on manufacturer documentation current as of March 2026. Firmware updates may change export formats or column names. **Always verify column mappings against your specific instrument model and firmware version before batch-processing data.** If you identify outdated information, please open an issue.
