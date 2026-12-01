<p align="center"><img src="assets/cover.svg" alt="SeqForge — From sample to result. A product engineering case study by Jose Wang." width="100%" /></p>

<p align="center"><a href="https://seqforge.com"><strong>Explore the live website ↗</strong></a> &nbsp; · &nbsp; <a href="#the-system">The system</a> &nbsp; · &nbsp; <a href="#engineering-decisions">Engineering decisions</a> &nbsp; · &nbsp; <a href="#my-role">My role</a></p>

## Biology has enough complexity. Ordering shouldn't add more.

SeqForge is a sequencing company in San Diego. This project connects its public website, customer ordering, internal operations and laboratory workflows in one deployed application.

I work on the product from the customer's spreadsheet through the lab's result handoff: understand the workflow, build a demo, test the awkward cases, and keep improving it with feedback.

**Live on AWS. Built for an actual business. Still evolving.**

## The system

| Customer experience | Laboratory operations | Platform foundation |
| :--- | :--- | :--- |
| Service-specific sequencing and oligo intake | Sample receiving and Sanger work queues | Next.js + TypeScript |
| Tubes, plates, spreadsheets and saved drafts | Plate planning and instrument-file workflows | PostgreSQL + Prisma |
| Account defaults and customer pricing | Result preparation and controlled publication | Authenticated customer and staff roles |
| Order history and private result delivery | Operational history and role-based actions | AWS deployment, HTTPS and email integration |

The platform supports **Sanger, Nanopore, Oligo and Fragment Analysis** intake. Each service has its own data requirements; method acceptance and lab processing remain service-dependent.

```mermaid
flowchart LR
    A[Public website] --> B[Customer portal]
    B --> C[Validated order intake]
    C --> D[(Orders and price snapshots)]
    D --> E[Staff and lab workspace]
    E --> F[Plate and instrument workflows]
    F --> G[Reviewed result publication]
    G --> H[Private customer downloads]
    G --> I[Email notifications]
```

*Conceptual architecture. Infrastructure addresses, credentials and internal implementation are intentionally omitted.*

## Engineering decisions

### 01 / Treat a sample and a reaction as different things
One physical DNA sample can need more than one sequencing primer. The order model preserves that distinction, so plate locations, reaction counts and pricing stay consistent.

### 02 / Make spreadsheets a first-class input
Customers already have sample lists. Service-specific imports, column mapping and useful validation reduce repetitive entry while preserving sample identity and physical locations. Larger lists use grouped and paged views rather than hundreds of simultaneous editors.

### 03 / Keep the quote attached to the order
Account-specific pricing and order snapshots separate today's catalogue from what a customer actually submitted. A later price change should not rewrite an earlier order.

### 04 / Make retries boring
Submission keys and transactional writes keep interrupted requests from creating duplicate orders. Customer-facing names can repeat; system-generated order numbers identify the actual records.

### 05 / Connect the lab without skipping the human decisions
Receiving, plate planning, instrument exports and result packaging belong in the same workflow. Scientific review and deliberate result publication remain explicit steps.

## My role

**Jose Wang — product direction, ordering/backend workflows and deployment.** I translate customer and laboratory needs into working features, iterate through demos and feedback, and connect the customer experience to internal operations.

**Frontend collaboration:** [rukang123](https://github.com/rukang123) contributed the public website's visual design and frontend interactions. The project combines that work with the ordering and laboratory platform described here.

## How I build

- Write down the workflow and edge cases before expanding the feature set.
- Use whatever tools help, while keeping the system understandable and changes reviewable.
- Ship a demo, learn from real feedback, and improve the next iteration.
- Explore new technology when it solves a concrete problem in the project.

## A conversation starter

Ask me about modelling samples versus reactions, making bulk imports forgiving without losing data, preserving historical pricing, or taking a lab workflow from a spreadsheet to a deployed application.

The live link is a business website, not a disposable sandbox. This repository is a public project showcase; the full application source, customer data and operational configuration remain private. It does not claim a specific throughput, SLA or certification.

---

<sub>SeqForge case study · Jose Wang · December 2026. Visual assets and project materials are presented for portfolio review; no software licence or rights to the private implementation are granted.</sub>
