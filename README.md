# OUAF CMA Bundle Dependency & Impact Analyzer (`ouaf-cma-analyzer`)

A lightweight, zero-dependency Python CLI tool for **Oracle Utilities Application Framework (OUAF)** products (**CC&B, MDM, C2M, CCS, WAM/DAM**).

## The Problem
Migrating Configuration Migration Assistant (CMA) bundles across environments (DEV -> TEST -> UAT -> PROD) frequently fails during import because a Business Object, UI Map, Service Script, or Algorithm depends on a Lookup, Extendable Lookup, Data Area, or Characteristic Type that was accidentally left out of the Migration Request/Plan.

## Features
- **XML Bundle Parser:** Parses exported OUAF CMA XML files (supports single XML files or directories of extracted bundle files).
- **Dependency Mapping:** Extracts relationships across Maintenance Objects (MO), Business Objects (BO), Algorithms, Algorithm Types, Scripts (BPA/Service/Plug-in), UI Maps, Data Areas, Lookups, Extendable Lookups, To Do Types, and Characteristic Types.
- **Missing Reference Detection:** Flags external dependencies referenced inside schemas, Groovy/BPA script steps, or algorithm parameters that are missing from the bundle.
- **Impact Analysis:** Identifies which objects in the bundle are impacted if a core lookup, script, or data area changes.
- **Mermaid.js Visualization:** Generates an interactive Mermaid.js dependency flowchart (`.mmd` and `.md` report) color-coded by object type and highlighting missing objects in red.

## Quick Start

### 1. Run with Sample Data (No Installation Required)
```bash
PYTHONPATH=src python3 -m ouaf_cma_analyzer.cli analyze samples/sample_cma_bundle.xml --output-dir report_output
```

### 2. Install as a CLI Tool
```bash
pip install -e .
ouaf-cma-analyzer analyze path/to/your_cma_export.xml --output-dir report_output
```

### 3. Ignore Base/Standard OUAF Objects
You can pass a list of standard base-package prefixes (e.g., `F1-`, `C1-`, `D1-`) so the analyzer only flags missing custom (`CM-`) objects:
```bash
ouaf-cma-analyzer analyze samples/sample_cma_bundle.xml --ignore-prefixes F1-,C1-,D1- --output-dir report_output
```

## Output Artifacts
Running `analyze` generates three files in your output directory:
1. `dependency_report.md` — Executive summary, missing dependency alerts, impact matrix, and embedded Mermaid diagram.
2. `dependency_graph.mmd` — Raw Mermaid.js graph definition ready for Mermaid Live Editor or GitHub Markdown.
3. `dependency_data.json` — Structured JSON graph for CI/CD pipeline gates.

## CI/CD Gate Mode
Use `--fail-on-missing` to exit with code `1` if any unresolved custom dependencies are detected:
```bash
ouaf-cma-analyzer analyze samples/sample_cma_bundle.xml --ignore-prefixes F1-,C1-,D1- --fail-on-missing
```

## License
MIT License
