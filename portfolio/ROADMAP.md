# Defensive security project roadmap

All projects below are planned. Their completion criteria describe the evidence needed before they can be presented as finished work.

## 1. Windows telemetry and detection

Collect Windows and Sysmon events in an isolated lab. Define one detection hypothesis and generate a benign test sequence.

Completion evidence:
- A setup diagram, configuration notes, and event sources.
- Original detection logic with the fields and conditions explained.
- A known test sequence and the observed matching events.
- A benign comparison case, likely false positives, and limitations.

A query matching one example does not establish broad detection coverage.

## 2. Incident investigation

Use an authorized dataset or a lab whose solution may be published. Investigate a specific question and construct an evidence-backed timeline.

Completion evidence:
- Dataset attribution and publication permission.
- Queries, filters, timestamps, and time-zone handling.
- A timeline linked to the underlying records.
- Findings that distinguish observations from inferences.
- Proposed containment steps clearly separated from actions actually performed.

## 3. Python log-analysis tool

Build a small tool for one repeated analysis task, such as normalizing timestamps or summarizing authentication events. Use synthetic fixtures.

Completion evidence:
- A documented input schema and reproducible command.
- Tests for malformed input, empty input, and expected results.
- Sample input and output that contain no personal or operational data.
- Known assumptions and limits.

The existing customer-data transformation script is not a substitute for a security log-analysis project.

## 4. Detection comparison

Choose one narrow question, such as how two authentication-alert thresholds behave on the same labeled dataset.

Completion evidence:
- A defined research question and dataset provenance.
- Reproducible queries or code.
- A stated evaluation method and measured results.
- Discussion of false positives, missed cases, and dataset limitations.

Results apply to the tested dataset and conditions. They should not be presented as universal performance claims.

## Study alongside graduate work

Work on one primary project at a time. Use a related HTB Academy module to address the next knowledge gap, then apply it in an independent artifact.

Coursework may inform a project idea, but publication of course materials or assessed work requires checking the relevant rules. The master's program, schedule, and elective choices have not been assumed here.

The first milestone is one reproducible investigation and one tested detection, rather than a fixed number of platform completions.

## Assistance

This roadmap was prepared with OpenAI Codex assistance. It describes proposed work, not work already performed.
