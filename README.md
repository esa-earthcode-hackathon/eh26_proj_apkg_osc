# Oil Spill Detection on EarthCODE

This project is about turning INESC TEC's cloud-ready oil-spill detection
Application Package (APKG) into an EarthCODE-compliant Open Science Catalog
(OSC) record, running it through ZOO-Project-DRU, and publishing its outputs
with traceable provenance.

The workflow and challenges below reflect the team's project plan. This
README will be updated with verified validation, execution, and result details
as they become available.

## Workflow

1. **Select the application package** — use the INESC TEC oil-spill detection
   workflow.
2. **Validate the recipe** — check the Common Workflow Language (CWL) and
   Earth Observation Application Package (EOAP) descriptions with their
   validators.
3. **Publish the tool** — use `cwl2ogcrecord` to create an OSC record and
   check it against EarthCODE requirements.
4. **Execute the workflow** — run it on ZOO-Project-DRU using the OGC API -
   Processes interface.
5. **Publish the results** — make the EOPF-compatible GeoZarr outputs
   available together with their provenance.

## Provenance

For each run, the aim is to record **what ran, which input data it used, and
which version was used**. The team is also investigating how to protect full
provenance with a secure signature. Provenance signing is a design challenge,
not a completed capability at this stage.

## Tools and data

- **Application:** INESC TEC oil-spill detection APKG
- **Validation:** CWL validator and EOAP validator
- **Catalog record:** `cwl2ogcrecord` and the Open Science Catalog
- **Execution:** ZOO-Project-DRU and OGC API - Processes
- **Outputs:** EOPF-compatible GeoZarr
- **Other tools mentioned in the project plan:** Apploy and EOPF GeoZarr

The input dataset and the package's current compatibility with the latest
ZOO-Project version still need to be documented. For reproducible runs, add
the dataset name and access link, relevant version or acquisition details,
and any licensing or access conditions here.

## Current challenges and next steps

- Make the APKG production-ready and compatible with the latest
  ZOO-Project version.
- Decide how to store and securely sign complete provenance.
- Ensure that generated outputs are compatible with EOPF GeoZarr.
- Select and document an example APKG, make it available, validate it, and
  generate its OSC record.
- Add verified execution details and result links after running the workflow.

## Repository contents

- `contributor_folders/` — individual team work and notebooks.
- `final_notebooks/` — shared project notebooks.
- `data/data.csv` — a small example CSV; it is not identified as oil-spill
  input data.

No deployment or run commands are documented yet. Add them here once the
package, input data, and ZOO-Project execution setup are finalized.

## Team

| Name | Affiliation / role |
|---|---|
| João Campos | INESC TEC, project lead |
| Gérald Fenoy | GeoLabs |
| Fabrice Brito | Team member |
| Simone Tripodi | Terradue |

## Project links

- **Slack:** `#eh26_proj_apkg_osc`
- **GitHub:** [esa-earthcode-hackathon/eh26_proj_apkg_osc](https://github.com/esa-earthcode-hackathon/eh26_proj_apkg_osc)
