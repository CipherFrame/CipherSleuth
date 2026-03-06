# CipherSleuth

DocSleuth Workbench for offline-first document, container, and email triage.

## Overview

CipherSleuth is a local analyst workbench that wraps Didier Stevens tooling behind a stable API and a clean GUI. The goal is to let an analyst drag in a suspicious file, have the application identify the likely format automatically, and move immediately into structured triage without memorizing command-line switches.

The product is designed for hostile and inconvenient evidence: malformed Office files, nested containers, weaponized RTF, suspicious email attachments, OneNote bait, awkward ZIP chains, and the usual terminal output that was never meant for a human workflow.

## Problem It Solves

Analysts routinely lose time switching between single-purpose forensic tools, manually translating output formats, and guessing which parser should run first. CipherSleuth standardizes that process into one local workflow with guided pivots, extraction, scoring, and evidence preservation.

## Target Tooling

- `oledump.py`
- `zipdump.py`
- `rtfdump.py`
- `emldump.py`
- `onedump.py`
- `pdfid.py`
- `pdf-parser.py`
- MyJSON pipeline support for chaining results between tools

## Core Workflows

- Detect likely file or container type and recommend the best parser.
- Present a tree of parts, streams, macros, embedded files, URLs, hashes, and suspicious indicators.
- Normalize each wrapped tool into predictable JSON so the frontend never parses raw terminal output directly.
- Support one-click actions such as extract, decode, YARA scan, IOC export, recommended pivot, and case summary generation.
- Pair structured evidence with a grounded local LLM panel that explains findings, confidence, and likely next steps.

## Key Features

- Local-first GUI for offline or restricted environments
- Stable backend adapter layer for Didier Stevens tools
- Session history with artifact hashing and chain-of-custody friendly metadata
- Analyst-friendly side-by-side views for raw output, normalized output, and narrative explanation
- Report templates for SOC triage, escalation, and incident response cases

## Example Use Cases

- Triage a suspicious invoice attachment without touching a terminal.
- Unpack an EML containing nested ZIP, OneNote, and embedded content.
- Pull URLs, macros, and binaries for blocking and hunt pivots.
- Give junior analysts guardrails instead of a page full of flags.
- Operate in disconnected or restricted environments where cloud tooling is not an option.

## Proposed Architecture

```text
UI
  -> file identification and task orchestration
  -> local API adapters for each parser
  -> normalized JSON evidence model
  -> action engine for extract/decode/scan/export
  -> report and history store
```

## Initial Deliverables

- A desktop UI that accepts drag-and-drop evidence
- A backend adapter layer with normalized JSON for every supported parser
- A file or container recommendation engine
- IOC and artifact export
- Reusable case summaries and report templates

## Roadmap

1. Build the file identification and adapter framework.
2. Add the evidence tree, extraction actions, and JSON schema.
3. Introduce local LLM explanation panels with grounded citations to extracted evidence.
4. Add session history, reusable templates, and analyst quality-of-life features.

## Status

Scaffold repository for the initial product definition and implementation planning.
