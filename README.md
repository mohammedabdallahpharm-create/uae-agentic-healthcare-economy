# UAE Agent-Orchestrated Healthcare Economy

An independent, evidence-led research map of the organisations, infrastructure, data relationships and workflows shaping the UAE healthcare system's possible transition toward agent-orchestrated operations.

**Live status:** Abu Dhabi three-sub-bubble map / evidence registry v0.4  
**Baseline date:** 28 November 2026  
**Repository:** https://github.com/mohammedabdallahpharm-create/uae-agentic-healthcare-economy

## Project principles

- A connection on the map must have evidence.
- Announcements, plans, training activity and production deployments must not be conflated.
- A technology integration does not automatically imply autonomous execution or cross-organisation orchestration.
- A data exchange does not imply ownership of the underlying data or unrestricted access.
- Vendor-reported performance figures must be labelled as company-reported unless independently validated.
- Node size is a visual grouping aid only; it is not a score of influence, market share or valuation.
- Regulatory permission, platform operation, data access, workflow control and economic value capture are separate questions.

## Current implementation

The first version uses a single HTML/SVG application to preserve the interaction logic and visual style of the supplied UAE Healthcare AI Ecosystem map.

- SVG nodes represent organisations, platforms, infrastructure or workflow objects.
- Directed edges represent documented relationships.
- Edge colour indicates relationship type.
- Dashed edges are reserved for announced/planned or unverified relationships.
- Select a node to inspect its role and mapped relationships.
- Select an edge to inspect its description, evidence status and source.
- Search and evidence-status filters are available.

## Evidence registry v0.4

The evidence registry is stored separately from the visualisation:

**File:** `evidence/registry-v0.4.json`

- 32 source records
- 22 system entities / actor classes
- 32 documented relationships
- Expanded open research questions
- Source publication dates (where known), access date, source type, evidence scope and limitations
- Explicit distinction between verified operational relationships and regulatory/verified activity
- Abu Dhabi is organised into three connected sub-bubbles: Clinical & Population Health; Insurance & Claims; AI & Orchestration.\n- Adds SEHA, Daman Healthcare Solutions, PureHealth ownership links and facility-level Malaffi connection relationships.

The expansion focuses on national and emirate-level health-information exchange and the payer-provider transaction layer:

- **Riayati / NUMR:** national unified medical-record programme and stated integration with NABIDH and Malaffi.
- **NABIDH:** Dubai health-information exchange.
- **Malaffi:** Abu Dhabi health-information exchange, operated by ADHDS under a public-private partnership with DoH.
- **Shafafiya:** DoH data standards portal and exchange software/web services, including claims-related healthcare transactions.
- **E-Claims Post Office:** Riayati component facilitating payer-provider eligibility, authorisation, claims, e-prescription and response exchange in the Northern Emirates.
- **CBUAE / DoH / DHA:** federal insurance and TPA registration, emirate-level health insurance permits, and Abu Dhabi provider-payer/TPA regulatory frameworks.

### Important interpretation boundaries

- HIE connectivity is not agentic orchestration.
- A claims exchange platform is not necessarily a claims adjudication engine.
- A regulator's requirement is not evidence of compliance by every regulated entity.
- A TPA's permitted regulatory role does not prove a specific insurer–TPA contract.
- A platform operator does not automatically own the underlying patient records.
- Historical platform metrics shown on official pages last updated in 2024 are not presented as current 2026 totals.
- The CBUAE 2026 insurance register has been located but not yet parsed into individual insurer/TPA entities.

## Evidence status

| Status | Meaning |
|---|---|
| `verified_operational` | Public evidence describes an operational deployment, platform or established operating relationship. |
| `verified_activity` | A completed activity, policy, standard, register or regulatory obligation is documented; this does not prove universal implementation. |
| `announced_planned` | An initiative, agreement, target or future deployment has been announced but is not established as operational. |
| `hypothesis_unverified` | A research hypothesis requiring further verification. |

The status applies to the specific relationship, not to the organisation as a whole. A source may establish that a deployment exists without independently validating its performance claims or disclosing the full contract.

## Initial agentic AI evidence base

1. **MoHAP — National Policy for the Promotion of Smart Health Services and AI in the Health Sector**, 26 November 2026. The 50% agentic-AI deployment figure is a two-year target, not an achieved deployment rate.  
   https://mohap.gov.ae/en/w/mohap-launches-new-initiatives-to-advance-healthcare-services-through-innovation-and-agentic-ai

2. **Malaffi — AI Physician Assistant integrated into Malaffi**, 10 November 2026. The announcement describes the DoH / M42 ADHDS collaboration, Ossi platform integration, Azure UAE hosting, authorised access and continued physician responsibility for clinical decisions.  
   https://www.malaffi.ae/abu-dhabi-integrates-ai-physician-assistant-into-malaffi-to-support-physicians-and-enable-more-time-for-patient-care/

3. **Core42 — Al Wathba Insurance goes live with Agentic AI powered by Core42 Compass**, 16 November 2026. The vendor announcement describes Magure's MagOneAI orchestration layer, Core42 Compass model serving and live insurer case-management workflows. The reported 50% turnaround-time reduction is a company-reported result, not independently audited in this project.  
   https://www.core42.ai/resources/news/al-wathba-insurance-goes-live-with-agentic-ai-powered-by-core42-compass

4. **WAM — UAE AI Office organises specialised agentic AI training programme with EHS and Siemens**, 2 November 2026. This is evidence of a completed capability-building programme and pilot-identification activity, not evidence of production deployment.  
   https://www.wam.ae/en/article/c31xc7f-uae-office-organises-specialised-training

## Known limitations

- The visual map remains a selected evidence sample, not a comprehensive inventory of UAE healthcare actors.
- The expanded registry is evidence coverage, not a full market census.
- Contract values, revenue shares, detailed data-processing terms, exclusivity and complete technical architectures are generally not public in the sources reviewed.
- The registry does not yet include a parsed current DoH authorised insurer/TPA roster or a verified named insurer–TPA relationship inventory.
- The map does not yet model agent identity, permissions, auditability, legal delegation or the complete financial settlement chain.
- No influence or economic-power scoring is implemented.

## Next research stages

1. Extract the current DoH authorised insurer and TPA lists and reconcile them with the CBUAE register.
2. Verify current Shafafiya transaction participation, operational scope and technical pathways.
3. Expand named insurer, TPA, provider and product/network relationships from current primary sources.
4. Collect current claims adjudication, medical billing, prior-authorisation and payer-provider contract rules.
5. Investigate agent identity, permissions, workflow routing, human approval, audit controls and exception handling.
6. Trace the economic settlement chain without inferring financial control from message routing.
7. Only after evidence coverage improves, add separate Ecosystem, Orchestration & Control, and Economic Power & Value Flow views.
8. Add source freshness and verification dates to every relationship.
9. Test mobile usability, accessibility, graph readability and evidence navigation.

## Deployment

The repository is configured for a static Vercel deployment. The current application entry point is `index.html`. The evidence registry is currently a separate JSON research artefact and is not yet wired into the visual interface.
