# Pediatric Oral Analgesic Calculator (Web)

This repository contains a browser-based calculator converted from a spreadsheet version.

## What it does

- Selects brand: `Tylenol` or `Advil`
- Selects formulation: `Infant Drops` or `Children's Liquid`
- Accepts weight in `kg` and `lbs` (uses kg when kg > 0; otherwise lbs / 2.2)
- Calculates:
  - Unrounded mg range
  - Unrounded mL dosing range
  - Rounded mL dose (nearest whole mL)
  - Daily maximum mg and mL
  - SIG text
- Print button (enabled once a valid weight is entered): prints a parent handout only — the selected product with its manufacturer packshot, active ingredient and strength, weight, rounded dose, SIG, daily maximum, and any warning. On-screen inputs, results cards and reference tables are hidden in print.

## Product photos on the printout

Manufacturer packshots, used for identification only, stored in `assets/`:

- Children's Tylenol — Children's Liquid, acetaminophen 160 mg/5 mL (Berry shown): tylenol.ca, Kenvue
- Infants' Tylenol — Infant Drops, acetaminophen 80 mg/mL (Grape shown): tylenol.ca, Kenvue
- Children's Advil — Children's Liquid, ibuprofen 100 mg/5 mL (Grape shown): advil.ca, Haleon
- Advil Pediatric Drops — Infant Drops, ibuprofen 40 mg/mL (Grape shown): advil.ca, Haleon

Flavour in the photo may vary. The strength on the bottle's label must match the strength shown on the printout — that, not the flavour or the photo alone, identifies the product. Packaging may change; always read and follow the label.

## Medical disclaimer

This tool is for educational/informational use only. It is not medical advice and does not replace clinical judgment, local protocols, product monographs, or pharmacist/physician review.
