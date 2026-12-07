# Automotive System Engineering

## Project overview

This repository contains the early system model and stakeholder requirements
for a Driver State Monitoring (DSM) system. The model explores monitoring
visual fatigue, reporting driver state, and identifying sensor or calibration
issues.

The requirements are a draft for stakeholder review, not an approved product
baseline. They cover R&D, the Integration Team, the Financial Team, Suppliers,
the Manufacturer, the Regulatory Body, and Management.

## Project files

- `Project_requirements.sdoc` - stakeholder requirements managed with StrictDoc.
- `Driver State modle.gaphor` - driver-state monitoring use-case model.
- `internal block diagram.gaphor` - system context and architecture diagrams.
- `strictdoc_config.py` - StrictDoc project configuration; excludes the local
  Python virtual environment from document discovery.

## Export the requirements

From the repository root in PowerShell, run:

```powershell
.\venv\Scripts\strictdoc.exe export .
```

This exports the StrictDoc project to `output\html`. Open
`output\html\index.html` to browse the generated documentation. The command
expects StrictDoc to be installed in the repository's `venv` environment.

## Stakeholder review checklist

Before approving a requirements baseline, stakeholders should agree on:

- Measurable fatigue-detection performance and false-alert limits.
- Output latency, availability, and supported operating conditions.
- The driver-state values, units, and invalid-data behavior in the interface.
- Per-vehicle cost and lifecycle-cost targets.
- Target markets and applicable safety and data-protection obligations.
- Whether any approved diagnostic workflow may retain or export driver imagery.

Each requirement has a unique `DSD-*` identifier and a verification method in
its comment. Update the requirements and diagrams together when stakeholder
decisions change the system scope or behavior.

