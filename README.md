# IDSA Antibiotic Duration Reference

A single-file, dark-themed clinical reference tool for evidence-based antibiotic durations and regimens, derived from IDSA, ATS, SHEA, AASLD, AAP, AHA, ACR, and CDC guidelines.

Built for bedside use by hospitalists, infectious disease consultants, and other clinicians who need rapid access to guideline-supported durations along with consultant-level caveats.

---

## Live demo

Once deployed via GitHub Pages, this tool is accessible at:
`https://sunnypately.github.io/idsa-antibiotic-duration/`

---

## Features

- **Search** by condition, syndrome, alternate names, pathogen, or regimen (e.g., "CAP", "pyelo", "MRSA bacteremia", "nec fasc", "C diff")
- **Category filters**: Respiratory, Genitourinary, Bloodstream, CNS, Bone & Joint, Skin & Soft Tissue, Gastrointestinal, Other
- **For each entry**:
  - Recommended duration with stratification (uncomplicated vs complicated)
  - Preferred regimens with doses, including alternatives for PCN allergy / MRSA risk / Pseudomonas risk
  - Caveats, contraindications, and stewardship pearls
  - Clinical pearls (stability criteria, source-control considerations, diagnostic thresholds)
  - Guideline citation
- **Self-contained**: no dependencies, no build step, no API keys. Runs entirely client-side.
- **Offline-capable** once loaded.

---

## Conditions covered (~33 entries)

**Respiratory** — CAP (outpatient, inpatient, severe/ICU), HAP/VAP, aspiration pneumonia, sinusitis, GAS pharyngitis, AOM

**Genitourinary** — uncomplicated cystitis, pyelonephritis, complicated UTI/CAUTI, prostatitis, PID, asymptomatic bacteriuria

**Bloodstream** — *S. aureus* bacteremia (MSSA & MRSA), GNR bacteremia, candidemia, infective endocarditis (native valve)

**CNS** — community-acquired bacterial meningitis, healthcare-associated ventriculitis/meningitis, brain abscess

**Bone & Joint** — native vertebral osteomyelitis, diabetic foot infection, prosthetic joint infection, native septic arthritis

**Skin & Soft Tissue** — non-purulent cellulitis, purulent SSTI, necrotizing fasciitis, animal bite wounds

**Gastrointestinal** — *C. difficile* (initial, fulminant, recurrent), complicated intra-abdominal infection, SBP, cholangitis/cholecystitis, infectious diarrhea

**Other** — febrile neutropenia, Lyme disease, active pulmonary TB

---

## Sources

- IDSA / ATS Community-Acquired Pneumonia Guideline (2019)
- IDSA / ATS HAP/VAP Guideline (2016)
- IDSA Uncomplicated UTI Guideline (2010)
- IDSA Asymptomatic Bacteriuria Guideline (2019)
- IDSA / SHEA *C. difficile* Focused Update (2021)
- IDSA Complicated Intra-Abdominal Infection Guideline (2010)
- AASLD Ascites / SBP Guideline (2021)
- IDSA Bacterial Meningitis Guideline (2004)
- IDSA Healthcare-Associated Ventriculitis/Meningitis Guideline (2017)
- IDSA Native Vertebral Osteomyelitis Guideline (2015)
- IDSA Diabetic Foot Infection Guideline (2012) + IWGDF
- IDSA Prosthetic Joint Infection Guideline (2013)
- IDSA Skin and Soft Tissue Infection Guideline (2014)
- IDSA MRSA Treatment Guideline (2011)
- IDSA Candidiasis Guideline (2016)
- AHA Infective Endocarditis Guideline (2015, IDSA-endorsed)
- IDSA Febrile Neutropenia Guideline (2010)
- IDSA / AAN / ACR Lyme Disease Guideline (2020)
- IDSA Group A Strep Pharyngitis Guideline (2012)
- AAP Acute Otitis Media Guideline (2013)
- CDC STI Treatment Guidelines (2021)
- ATS / CDC / IDSA TB Treatment Guidelines (2016) + 2022 short-course update
- Yahav et al. *CID* 2019 (7-day GNR bacteremia)
- Sawyer et al. *NEJM* 2015 (STOP-IT trial)

---

## Deployment

### GitHub Pages

1. Push this repo to GitHub.
2. **Settings → Pages → Source → Deploy from branch → `main` → `/ (root)` → Save.**
3. Wait ~1 minute. The tool will be live at `https://<username>.github.io/<repo-name>/`.

### Cloudflare Pages

1. Connect this repo in the Cloudflare Pages dashboard.
2. No build command needed. Output directory: `/`.
3. Deploy.

### Local

Just open `index.html` in any browser. No server required.

---

## Clinical use notice

Durations and regimens reflect published IDSA / ATS / SHEA / AASLD / AAP / AHA / ACR / CDC guidance at the time of revision and are generalized to **uncomplicated, immunocompetent adult hosts** unless otherwise noted.

Always individualize based on:
- Source control adequacy
- Clinical response
- Host factors (immunocompromise, renal/hepatic function, drug interactions, allergies)
- Local antibiogram and stewardship considerations
- Pathogen-specific susceptibilities

This tool is a **reference aid**, not a substitute for clinical judgment, infectious disease consultation, or the most current published guidelines. Verify against the latest guideline editions before prescribing.

---

## Revision

**2026.04** — initial public release

---

## License

MIT License — see `LICENSE` file. Free to fork, adapt, and share with attribution.

---

## Author

Built by [Sunny Pately](https://github.com/sunnypately), hospitalist and ID committee member, Johnston Willis Hospital, Richmond VA.

Feedback, corrections, and contributions welcome via issues or pull requests.
