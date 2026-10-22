<div align="center">
  <img src="https://raw.githubusercontent.com/symphonix-health/.github/master/profile/assets/symphonix-health-logo-dark.svg" alt="Symphonix Health" width="420" />
  <br />
  <strong>Governed connectivity for healthcare AI.</strong>
  <br />
  Move clinical and AI data safely, reliably, and at national scale.
  <br /><br />
  <a href="https://symphonix-health.com/pages/ecosystem"><img alt="System catalogue" src="https://img.shields.io/badge/catalogue-68_repos-14919B?style=flat-square" /></a>
  <img alt="Evidence rule" src="https://img.shields.io/badge/evidence-repo_local_proof_required-14B8A6?style=flat-square" />
</div>

<p align="center">
  <a href="https://symphonix-health.com/pages/ecosystem">
    <img src="https://raw.githubusercontent.com/symphonix-health/.github/master/profile/assets/github-org-atlas.svg" alt="Symphonix Health GitHub system atlas" width="100%" />
  </a>
</p>

## Platform

**HelixCare Digital Hospital Ecosystem**

Symphonix Health develops and operates HelixCare — a governed digital hospital ecosystem connecting interoperability infrastructure, clinical applications, and AI safety assurance into one delivery model.

The repositories in this organisation represent the HelixCare stack end-to-end:

- Core interoperability and agent orchestration (for secure exchange, protocol translation, routing, and trust)
- Clinical and operational systems (from access, diagnostics, prescribing, and emergency workflows to specialty and population-health services)
- Safety, assurance, and AI engineering (clinical safety case workflows, requirements governance, verification, and agent SDLC automation)
- Documentation, implementation, and operations support (public docs, implementation assets, tooling, and organisational infrastructure)
For the current repository inventory, refer to the live system catalogue and organisation repository list.

The catalogue was verified from `Symphonix-Health` on 2026-10-21. It is an orientation index, not a readiness verdict. Use repo-local tests, CAID artefacts, seeded data, and runbooks for delivery, safety, or compliance claims.

`FHIR R4` | `HL7 v2` | `CDA` | `X12` | `DICOM` | `SNOMED CT` | `ICD-10/11` | `OpenHIE` | `GHARRA` | `Nexus A2A`

_Most repositories listed here are private to the organisation; public ones are linked._

### Platform spine

| Repository | Role |
|---|---|
| BulletTrain | FHIR R4-native health information exchange and orchestration fabric. |
| global-agent-registry | GHARRA registry for healthcare agent discovery, trust, routing, and federation. |
| nexus-a2a-protocol | JSON-RPC 2.0 agent-to-agent protocol and command-centre reference implementation. |
| [symphonix-bridge-sdk](https://github.com/symphonix-health/symphonix-bridge-sdk) | Protocol translation SDK using FHIR R4 as the canonical clinical pivot. |
| prompt-engine | YAML-driven prompt assembly, policy clauses, and multi-agent optimisation. |

### Clinical sibling systems

| Repository | Role |
|---|---|
| ambulance-ems | Ambulance and EMS computer-aided dispatch, ePRF, and A&E handover. |
| analytics-bi | Healthcare analytics and BI platform with OLAP cubes, materialised-view SLAs, dashboard embedding, and k-anonymity. |
| appointment-system | FHIR R4 appointment, slot, and scheduling workflows. |
| blood-transfusion | Blood transfusion and blood-bank workflow surface. |
| cancer-pathway-tracker | Cancer pathway tracking, MDT coordination, staging, and treatment planning. |
| citizen-portal | National patient health portal for record access, consent management, proxy and carer grants, and break-glass notifications. |
| clinical-pathways | NICE and WHO pathway personalisation and execution over Bridge SDK routes. |
| clinical-trial-system | Clinical trial management for protocol lifecycle, sites, subjects, IP accountability, and adverse events. |
| community-nursing | District nursing visit coordination, wound care, and palliative workflows. |
| enterprise-epr | Enterprise electronic patient record: openEHR-style clinical data repository, master patient identity, PAS/ADT, order communications, statutory reporting, AQL, and consent-scoped FHIR R4 views. |
| epaccs | Electronic palliative care coordination with ReSPECT, ADRT, DNACPR, and proxy consent. |
| eps | Electronic Prescription Service clinical workflow simulator. |
| erp | Healthcare enterprise ERP for GL, AP, AR, procurement, inventory, HR, and payroll. |
| etps | Electronic Transfer of Prescriptions transport simulator. |
| genomics-interpretation | Genomic variant interpretation and clinical reporting. |
| gp-system | England primary-care workflows, prescribing, referrals, results, and GP Connect. |
| hear-the-risk | Patient-facing risk communication that renders clinical risk scores as sound and plain language. |
| helixcare-diagnostic-access-network | Early-stage federated diagnostics access gateway: contracts, CAID artefacts, seed data, journeys, and safety evidence. |
| HMIS | Aggregate facility reporting, disease surveillance, indicators, and DHIS2-style flows. |
| insurance-eclaims | EDI X12 claims, eligibility, prior authorisation, adjudication, and denial management. |
| lis | Laboratory information system with HL7 v2 MLLP, FHIR R4 results, QC, and critical values. |
| maternity-system | Booking-to-discharge maternity record, CTG-linked escalation, and PMRT package creation. |
| mha-administration | Mental Health Act administration, detention workflows, tribunal management, and section tracking. |
| mortuary-and-me | Medical Examiner death certification, coroner referral, mortuary custody, and donation workflows. |
| nursing-station | Inpatient ward workflow: observations, tasks, care plans, medicines, and handover. |
| pacs-ris | Radiology information system and DICOM archive with DICOMweb viewer, reporting workflow, and critical-finding paging. |
| patient360-assistant | Governed Patient360 assistant federating healthcare systems through the BulletTrain MCP Gateway. |
| pharmacy-system | Community and hospital dispensing with BCMA five-rights checks and a controlled-drug register. |
| picis-system | Acute clinical information system for theatres, anaesthesia, and critical care. |
| provider-portal | Clinician and receptionist workspace with FHIR R4 write-path, staged MFA login, and signed prescriptions. |
| rehabilitation | Therapy plans, exercise programmes, and recovery tracking. |
| scheduling-gateway | Referral modality router between appointment, telemedicine, and asynchronous workflows. |
| screening-recall | Population screening recall and invitation management. |
| supply-chain-erp | Inventory, purchasing, logistics, cold-chain breach handling, and UDI movement tracking. |
| [symphonix-eps-ig](https://github.com/symphonix-health/symphonix-eps-ig) | FHIR R4 implementation guide for electronic prescription workflows. |
| symphonix-health-counterpoint | Split-identity architecture: patient PII in an encrypted on-device vault, pseudonymised clinical data server-side. |
| triage-api | Clinical risk triage API with traditional and AI-specific observability signals. |
| vr-therapy | Clinician console for immersive VR therapy sessions with live status, abort, and distress monitoring. |

### Agent, assurance, and engineering systems

| Repository | Role |
|---|---|
| caid-agent | Full-SDLC AI agent system for requirements, generation, review, and traceability. |
| csaa | Clinical safety assurance, hazard seeding, and DCB0129/DCB0160 artefact drafting. |
| REA-Agent-mcp | Requirements Engineering Agent MCP server and requirements-quality tools. |
| signalbox-mcp | Browser, GUI, accessibility, and scenario verification driver. |
| agent-skills | Shared agent skills and operating guidance. |
| health-agent-workspace | Cross-agent workspace harness and health-agent integration context. |
| healthcare-pain-points-plan | Healthcare pain-point planning, requirements, and traceability inputs. |
| ormdet-governance-console | Governance console for ormdet regulatory, risk, and audit reporting with policy decisions and evidence. |
| second-brain-kb | Durable cross-agent knowledge base and repository map. |
| symphonix-assurance | Estate-wide UAT programme, V-model gates, test catalogue, and assurance reporting. |
| symphonix-emulator-kit | Runtime framework for per-workspace external-system emulators with fixture and LLM backends. |
| symphonix-health-research-to-caid-agent | Published-paper mining that turns research findings into CAID prompts, evidence bundles, and gated implementation handoffs. |
| symphonix-national-health-metadata-library | Source-aware metadata, validation, and provenance library for synthetic health-data assurance. |
| workspace-tooling | Workspace-wide port registry, inventory reports, and enforcement hooks. |

### Public, design, and operational support

| Repository | Role |
|---|---|
| [.github](https://github.com/symphonix-health/.github) | Organisation profile README, the GitHub system atlas, and public GitHub landing content. |
| alerting | Shared Prometheus and Alertmanager base rules for the estate's observability plan. |
| dashboards | Parameterised Grafana service dashboard template shared across the estate. |
| design-system | Design tokens, brand assets, UI kits, and the Symphonix launchpad prototype. |
| kenya-uhc-implementation | Kenya SHA/SHIF UHC implementation planning and pilot evidence. |
| symphonix-demo-tunnel | Governed, short-lived Cloudflare demo tunnel control plane for the estate. |
| symphonix-email-action-worker | Cloudflare inbound email worker for structured agent actions. |
| symphonix-health-docs | Internal documentation, brand assets, research, and strategy for Symphonix Health. |
| symphonix-health.github.io | Documentation site for platform, protocol, architecture, and catalogue content. |
| symphonix-public | Public website, blog, launch material, and marketing site assets. |
| tool-library | Non-healthcare civic-domain CAID pipeline stress-test target. |


## Documentation

- [System catalogue](https://symphonix-health.com/pages/ecosystem)
- [Nexus A2A protocol](https://symphonix-health.com/pages/agent-protocol)
- [GHARRA global agent registry](https://symphonix-health.com/pages/agent-registry)
- [Developer documentation](https://symphonix-health.com/pages/developers)
