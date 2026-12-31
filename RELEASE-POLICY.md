# ACRC Release Policy

## Purpose

Establish a controlled, transparent, and verifiable process for distributing ACRC applications.

Development progress alone does not establish readiness for public distribution.

## Release Classifications

| Classification | Purpose |
|---|---|
| Experimental | Research and capability exploration |
| Pre-Alpha | Early implementation and architectural validation |
| Alpha | Initial functional testing |
| Beta | Broader testing and stability evaluation |
| Release Candidate | Final verification before stable release |
| Stable | Approved general distribution |

Release classifications must reflect demonstrated capabilities rather than intended capabilities.

## Publication Requirements

Every public application release must include:

- Application name and version.
- Release classification.
- Supported operating systems.
- System requirements.
- Installation package.
- SHA-256 verification checksum.
- Applicable application signing information.
- Release notes.
- Known limitations.
- Installation and recovery instructions.
- Applicable privacy and licensing information.

## Engineering Verification

Before publication, each release must undergo appropriate verification of:

- Build reproducibility and source provenance.
- Functional behavior.
- Installation and removal.
- Resource consumption.
- Error handling and recovery.
- Security boundaries.
- Data preservation.
- Dependency compatibility.
- Application update behavior.

Verification failures and unresolved limitations must be documented.

## Protected Material

Public release packages must not contain:

- Private credentials or signing keys.
- Protected identity or memory records.
- Personal information.
- Private research records.
- Unauthorized source code.
- Internal development configuration.
- Unreviewed diagnostic or experimental data.

Release packages must be independently inspected before publication.

## Publication Authority

Public distribution requires explicit approval.

Automated development systems may prepare candidate packages and verification evidence but must not independently authorize public publication.

## Release History

Published versions should remain identifiable and traceable.

Existing release packages must not be silently replaced.

Corrections must be distributed as identifiable updates, with documented reasons for the changes.

## Recovery and Withdrawal

If a significant defect or security vulnerability is discovered, the affected release may be withdrawn.

Withdrawal reasons and replacement guidance should be documented without exposing sensitive information.

## Research Integrity

Experimental software must be clearly identified.

Passing tests does not establish the absence of defects.

ACRC will distinguish verified capabilities, experimental observations, proposed features, and unresolved uncertainties.

---

Build the conditions for discovery.

Preserve what matters.

Learn from what actually happens.

Never claim more than the evidence supports.

**ACRC — Aurora Cognitive Research Collective**
