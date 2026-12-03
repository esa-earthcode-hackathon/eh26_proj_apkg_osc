# Application Package as OGC Record

---

## What?

> The Application Package is a document that describes the data processing application by providing information about the parameters, executable, dependencies and metadata. This file document ensures that the application is fully portable among all supporting scenarios and supports automatic deployment. Most importantly, the Application Package information model allows the deployment of the application as an OGC Process.
>
> The Application Package includes the following information: (1) Reference to the executable that implements the Application; (2) Description of its input/output variables.
>
> The Application Package uses the standard Common Workflow Language (CWL) specification to describe the Application, its parameters, tools, runtime environments, and arguments.

> A Record makes a resource discoverable by providing summary information (metadata) about the resource. In this context, resources are things that would be useful to a user or developer, such as features, coverages, maps, styles, assets, machine models, services, processes, widgets, notebooks, etc.
>
> An implementation of the OGC Records standard provides a way to browse or search a curated collection of records known as a catalog.

---

## Why is this relevant?

Being able to publish CWL as an OGC Record in a catalog allows for better sharing 😁🤙

---

CWL files in ILIAD Registry already include OGC Records-compliant metadata

We have written issues to cwl2ogcrecords:

<https://github.com/transpiler-mate/transpiler-mate-api/issues/9#issue-6745955572>

<https://github.com/transpiler-mate/transpiler-mate-api/issues/10#issue-6746184366>

<https://github.com/transpiler-mate/transpiler-mate-api/issues/11#issue-6746222351>

---

## Blockers and WIP 🚧🚧

We were not able to create a CWL CommandLineTool which could be used as a Workflow step to publish the final outputs to EarthCODE Open Science Catalog. More info at [Publish to EarthCODE](https://sunnydean.github.io/LPS25_Pangeo_x_EarthCODE_Workshop/publish#step-1-make-your-data-accessible)  

---

Valid execution in EDITO infrastructure:

![Chosen APKG running as an EDITO Job](/assets/image.png)

---

## LINKS

[OGC BEST PRACTICE](https://docs.ogc.org/bp/20-089r1.pdf)

[OGC API - RECORDS](https://docs.ogc.org/is/20-004r1/20-004r1.pdf)
