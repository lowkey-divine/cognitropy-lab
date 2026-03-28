# EDDMapS Submission Template

## When to Use

Use this prompt after completing a `/field-survey` or `/anomaly-report` that identified a confirmed or suspected invasive species. This generates a structured report formatted for EDDMapS (Early Detection & Distribution Mapping System) submission.

## Prompt

```
Generate an EDDMapS-compatible submission record for the following field observation.

Required fields:
- Species: [common name and scientific name from /species-id result]
- Observer: [from context/role.md]
- Observation date: [date of field survey]
- GPS coordinates: [decimal degrees, WGS84 datum]
- State: [state]
- County: [county]
- Location description: [brief text description of location]

Assessment fields:
- Abundance: [isolated | scattered/few | common/frequent | dense/dominant]
  Isolated = 1-5 individuals
  Scattered = 6-50 individuals or small patch (<100 sq ft)
  Common = 50+ individuals or moderate patch (100-1000 sq ft)
  Dense = dominant in area or large patch (>1000 sq ft)

- Infestation area (estimated):
  Length (ft): [estimated]
  Width (ft): [estimated]

- Habitat type: [forest | grassland | wetland | riparian | roadside | disturbed | agricultural | residential | aquatic]

- How detected: [visual survey | incidental observation | monitoring plot | reported by public | photo review]

- Phenological stage: [vegetative | flowering | fruiting/seeding | dormant | dead standing]

- Photos: [list of photos taken, reference to outputs/ directory]

- Confidence level: [confirmed ID | probable ID | tentative ID | unknown - needs expert review]

- Management status: [no management | management planned | management in progress | managed - monitoring]

- Notes: [any additional context — proximity to waterways, vectors, associated species, management access considerations]

Format the output as:
1. A structured record ready for manual entry into EDDMapS web form
2. A CSV row compatible with EDDMapS bulk upload format
3. A plain-text summary suitable for emailing to a state invasive species coordinator

Include a reminder to also submit to iNaturalist for community verification if confidence level is below "confirmed ID."
```

## Output Location

Save generated submission records to `outputs/eddmaps/` with filename format:
`YYYY-MM-DD_species-name_location.md`

## Notes

- EDDMapS requires a free account for submission (https://www.eddmaps.org/registration)
- First-time reporters may have submissions reviewed by state coordinator before posting
- GPS coordinates must be in decimal degrees (e.g., 34.0522, -118.2437), not degrees-minutes-seconds
- If reporting a Tier 1 federal/state regulated species, also file a direct report with your state's Department of Agriculture — do not rely solely on EDDMapS for regulated species
