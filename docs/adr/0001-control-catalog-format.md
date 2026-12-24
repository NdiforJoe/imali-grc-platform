# ADR-0001: Control catalog format: simple internal schema with OSCAL export

- **Status:** Accepted
- **Date:** 2026-12-24
- **Deciders:** Joseph Fonmedig

## Context

The control catalog is the backbone of the Imali GRC platform. Every policy-as-code
rule, monitoring check, evidence item and audit request references a control ID from
it, so its format affects every other module.

Engineers need to write, review and change controls through pull requests. A control
change should be readable in a diff, and one control must map to six frameworks
(POPIA, JS2, PCI DSS v4.0.1, SOC 2, ISO 27001:2022 and NIST SP 800-53).

At the same time, auditors, assessors and GRC tools increasingly expect OSCAL, NIST's
machine-readable format for catalogs, system security plans, assessment results and
POA&Ms. A format only our platform understands would make it harder to share
evidence or adopt GRC tooling later.

These needs pull in different directions: what is easiest for engineers to maintain
is not the format the wider compliance ecosystem reads. We need to choose how
controls are authored and stored.

## Options considered

### 1. Custom JSON schema only
Controls are written in a simple JSON format validated by our own JSON Schema.
- Pros: easy to learn, readable diffs, fast to build.
- Cons: proprietary; no external tool or assessor can consume it.

### 2. OSCAL-native catalog
Controls are written directly as OSCAL documents.
- Pros: industry standard; interoperable from day one.
- Cons: deeply nested and verbose; small control changes produce hard-to-review
  diffs; every contributor needs OSCAL expertise to edit a control.

### 3. Custom schema as source of truth, with OSCAL export
Engineers author simple JSON validated by our JSON Schema. A build step generates
OSCAL outputs (a component definition and system security plans), which are
validated in CI.
- Pros: simple authoring and review; standard outputs for external consumers.
- Cons: we must build and maintain the export.

## Decision

We will author controls in a simple internal JSON schema and generate OSCAL outputs
from it in CI (option 3). The internal schema is the source of truth; OSCAL files are
build artefacts and are never edited by hand.

## Consequences

### Positive
- Contributors can add or change a control without learning OSCAL.
- Control changes are small, readable pull requests that can be reviewed properly.
- Assessors and GRC tools receive standard OSCAL documents.

### Negative / trade-offs
- We own the export code and must keep it working as both the schema and OSCAL evolve.
- The internal schema could grow fields that OSCAL cannot express cleanly, or OSCAL
  could add concepts our schema lacks. The export must fail loudly rather than drop
  data silently.
- Two representations of the same controls exist. If anyone edits the generated OSCAL
  directly, the two drift apart, so generated files must be clearly marked and
  checked in CI.

### Follow-ups
- Generate the Imali Pay system security plan in OSCAL (Project 22).
- Extend the export to OSCAL POA&Ms when `conmon/` is built.
- Revisit this decision if Imali adopts a GRC tool that requires native OSCAL input.
