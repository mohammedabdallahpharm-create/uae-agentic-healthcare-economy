# UAE Agent-Orchestrated Healthcare Economy

An independent, evidence-led research map of the organisations, infrastructure, data relationships and workflows shaping the UAE healthcare system's possible transition toward agent-orchestrated operations.

**Live status:** Initial prototype / v0.1  
**Baseline date:** 28 November 2026  
**Repository:** https://github.com/mohammedabdallahpharm-create/uae-agentic-healthcare-economy

## Project principles

- A connection on the map must have evidence.
- Announcements, plans, training activity and production deployments must not be conflated.
- A technology integration does not automatically imply autonomous execution or cross-organisation orchestration.
- A data exchange does not imply ownership of the underlying data or unrestricted access.
- Vendor-reported performance figures must be labelled as company-reported unless independently validated.
- Node size is a visual grouping aid only; it is not a score of influence, market share or valuation.

## Current implementation

The first version uses a single HTML/SVG application to preserve the interaction logic and visual style of the supplied UAE Healthcare AI Ecosystem map.

- SVG nodes represent organisations, platforms, infrastructure or workflow objects.
- Directed edges represent documented relationships.
- Edge colour indicates relationship type.
- Dashed edges are reserved for announced/planned or unverified relationships.
- Select a node to inspect its role and mapped relationships.
- Select an edge to inspect its description, evidence status and source.
- Search and evidence-status filters are available.

## Evidence status

| Status | Meaning |
|---|---|
| `verified_operational` | Public evidence describes an operational deployment or an established operating relationship. |
| `verified_activity` | A completed activity or policy issuance is documented, but it is not necessarily a live agent deployment. |
| `announced_planned` | An initiative, agreement, target or future deployment has been announced but is not established as operational. |
| `hypothesis_unverified` | A research hypothesis requiring further verification. |

The status applies to the specific edge, not to the organisation as a whole. A source may establish that a deployment exists without independently validating its performance claims or disclosing the full contract.

## Initial evidence base

1. **MoHAP — National Policy for the Promotion of Smart Health Services and AI in the Health Sector**, 26 November 2026. The 50% agentic-AI deployment figure is a two-year target, not an achieved deployment rate.  
   https://mohap.gov.ae/en/w/mohap-launches-new-initiatives-to-advance-healthcare-services-through-innovation-and-agentic-ai

2. **Malaffi — AI Physician Assistant integrated into Malaffi**, 10 November 2026. The announcement describes the DoH / M42 ADHDS collaboration, Ossi platform integration, Azure UAE hosting, authorised access and continued physician responsibility for clinical decisions.  
   https://www.malaffi.ae/abu-dhabi-integrates-ai-physician-assistant-into-malaffi-to-support-physicians-and-enable-more-time-for-patient-care/

3. **Core42 — Al Wathba Insurance goes live with Agentic AI powered by Core42 Compass**, 16 November 2026. The vendor announcement describes Magure's MagOneAI orchestration layer, Core42 Compass model serving and live insurer case-management workflows. The reported 50% turnaround-time reduction is a company-reported result, not independently audited in this project.  
   https://www.core42.ai/resources/news/al-wathba-insurance-goes-live-with-agentic-ai-powered-by-core42-compass

4. **WAM — UAE AI Office organises specialised agentic AI training programme with EHS and Siemens**, 2 November 2026. This is evidence of a completed capability-building programme and pilot-identification activity, not evidence of production deployment.  
   https://www.wam.ae/en/article/c31xc7f-uae-office-organises-specialised-training

## Known limitations of v0.1

- This is a selected evidence sample, not a comprehensive inventory of UAE healthcare actors.
- Relationship records are based on the cited public sources; contract values, revenue shares, detailed data-processing terms, exclusivity and complete technical architectures are generally not public in these sources.
- The map does not yet cover all emirates, insurers, TPAs, provider groups, HIEs, claims rails, regulators or AI vendors.
- No influence or economic-power scoring is implemented.
- The map currently distinguishes relationship classes and evidence status, but does not yet model the full legal authority, permissions, agent identity, auditability or financial settlement chain.

## Next research and development stages

1. Expand the UAE entity inventory by emirate and system function.
2. Create a structured, separately maintained entity / relationship / source registry.
3. Add contract and ownership evidence only where public sources support it.
4. Map payer-provider claims, authorisation, payment and reimbursement connections.
5. Investigate agent identity, permissions, workflow routing, human approval and audit controls.
6. Add separate Ecosystem, Orchestration & Control, and Economic Power & Value Flow views.
7. Add source freshness and verification dates to every relationship.
8. Test mobile usability, accessibility, graph readability and evidence navigation.

## Deployment

The repository is configured for a static Vercel deployment. The current application entry point is `index.html`. Connect this GitHub repository to Vercel and deploy with no build command and no output-directory override.
