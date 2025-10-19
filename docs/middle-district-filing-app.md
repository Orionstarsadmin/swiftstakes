# Middle District of Florida Court-Filing Formatter – Product & Technical Draft

> **Disclaimer:** This document is based on publicly available guidance from the U.S. District Court for the Middle District of Florida (MDFL) and Federal Rules of Civil Procedure as of 2024. Always confirm with the latest local rules, CM/ECF manuals, and judge-specific preferences before shipping the product to production.

## 1. Problem Statement
Legal teams often submit filings that fail local-rule formatting requirements, prompting costly rework. The goal is to deliver a web app that accepts source material (paste or document upload) and emits a Middle District–compliant PDF/Word filing with correct caption, headings, spacing, signatures, and certificates of service.

## 2. Compliance Snapshot
* **Captions:** MDFL requires a top margin of 1.5", centered court name, parties listed left/right, and case number aligned per Rule 1.05(d). Subsequent pages must include a continuation caption (case name + case number in header).
* **Fonts & Spacing:** Local Rule 1.08(b) – 14-point font (Times New Roman or Century Schoolbook) and double-spaced body text except for block quotes, footnotes, and certificate sections.
* **Margins:** Rule 1.08(a) – at least 1" margins; 1.5" top margin on first page.
* **Page Limits:** Motion and memorandum limits described in Rule 3.01; app should warn when draft exceeds limit.
* **Signature Blocks:** Electronic signature acceptable (`/s/ Name`), followed by contact block satisfying Rule 1.08(d).
* **Certificate of Service:** Required when serving by means other than CM/ECF; templated language should be provided.
* **Exhibits:** Label as "Exhibit A", include placeholder for description, ensure separate caption pages per local preferences.

## 3. Target Users & Personas
1. **Associate Attorneys:** Need quick, compliant formatting without paralegal assistance.
2. **Paralegals/Docketing Clerks:** Handle large volume of filings; need batch tools.
3. **Solo Practitioners:** Limited resources; rely on automation for compliance.

## 4. Core User Journeys
1. **Paste Workflow:** User pastes draft text → selects document type (motion, notice, response) → app normalizes formatting → preview → download PDF/Word.
2. **Upload Workflow:** User uploads DOCX/RTF → app parses and maps headings into MDFL template → preview corrections → export.
3. **Template Builder:** User completes guided form (party names, case number, judge, relief requested) → system renders skeleton document.
4. **Compliance Checker:** User uploads or pastes existing filing → app highlights violations (font size, spacing, caption layout) with fix suggestions.

## 5. Feature Set
| Priority | Feature | Description |
| --- | --- | --- |
| P0 | Secure Paste & Upload Intake | Supports paste, DOCX, DOC, RTF, and PDF ingestion using client-side sanitization and server parsing (Aspose.Words, Mammoth, or python-docx). |
| P0 | MDFL Template Engine | Dynamic template per document type with configurable caption, headings, signature block, certificate. |
| P0 | Formatting Normalizer | Applies font, spacing, paragraph styles, page margins using layout rules. |
| P0 | Preview & Export | Real-time preview (HTML/React) and export to PDF/DOCX via server rendering (WeasyPrint, DocxTemplater). |
| P1 | Compliance Validation | Rule engine to flag margin violations, missing certificate, over-length, missing signature. |
| P1 | Metadata Capture | Store matter ID, filing type, due date; integrate with practice management APIs. |
| P2 | Collaboration & Versioning | Commenting, change log, ability to share drafts. |
| P2 | Filing Checklist | Auto-generated checklist referencing MDFL rule citations. |

## 6. System Architecture
```
┌─────────────────────────────────────────────────────────────────┐
│ React Front End                                                  │
│  • Rich text editor (TipTap/Slate)                               │
│  • Upload manager with drag/drop                                 │
│  • Rule validation dashboard                                     │
│  • Preview pane                                                   │
└───────────────┬──────────────────────────────────────────────────┘
                │HTTPS (REST + WebSocket for previews)
┌───────────────▼──────────────────────────────────────────────────┐
│ Application API (Node.js + TypeScript / NestJS)                  │
│  • Auth & RBAC (Clerk/Auth0)                                     │
│  • Document parsing services                                     │
│  • Formatting pipeline orchestrator                              │
│  • Rule engine API                                               │
│  • Export service wrapper                                        │
│  • Audit logging                                                 │
└───────────────┬───────────────────────────┬──────────────────────┘
                │                           │
      ┌─────────▼─────────┐        ┌────────▼─────────────┐
      │ Worker Pool       │        │ Persistence Layer    │
      │ (Python or Rust   │        │ (PostgreSQL + S3)    │
      │ microservices)    │        │ • Filing metadata    │
      │ • DOCX/PDF render │        │ • Templates          │
      │ • NLP cleanup     │        │ • Stored drafts      │
      │ • Exhibit splitter│        │                     │
      └───────────────────┘        └──────────────────────┘
```

### Key Components
* **Document Intake Service:** Uses `mammoth` (DOCX → HTML) or `pdfminer.six` to convert input into normalized HTML.
* **Formatting Pipeline:** Applies CSS/HTML transformations, ensures caption block structure, enforces spacing rules, and injects dynamic metadata.
* **Template Library:** YAML/JSON definitions storing boilerplate for various filings; easy to update when rules change.
* **Rule Engine:** Declarative rules (e.g., JSONLogic) executed server-side; results feed UI warnings.
* **Rendering:** Server uses headless Chrome (Puppeteer) or WeasyPrint to render HTML to PDF; docx templating for Word export.

## 7. Data Model Sketch
* `users` – profile, roles, firm association.
* `matters` – case metadata, MDFL division, judge.
* `documents` – JSON body (structured sections), version history, status.
* `templates` – document type, version, jurisdiction, sections.
* `exports` – file pointer (S3 key), format, timestamp.
* `audit_logs` – user actions for compliance.

## 8. Formatting Specification
1. **Caption Generator**
   * Input: Plaintiff(s), Defendant(s), case number, division, judge.
   * Output: Two-column table with parties vs. case number (right aligned); 1.5" top margin on first page.
2. **Heading System**
   * Level 1: ALL CAPS, centered (e.g., "MOTION TO DISMISS").
   * Level 2: Title Case, left aligned, bold.
   * Level 3: Sentence case, italics optional.
3. **Body Styling**
   * Font: Times New Roman 14 pt; double spaced paragraphs with 0 pt before/after.
   * Block quotes: single spaced, 0.5" left/right indent.
   * Footnotes: 12 pt, single spaced.
4. **Signature Block**
   * `/s/ Name`, Florida Bar number, firm, address, phone, email.
   * Optional co-counsel entries.
5. **Certificate of Service**
   * Template text referencing Fed. R. Civ. P. 5(b). Allow for method selection (CM/ECF vs mail).
6. **Exhibit Handling**
   * Auto-generate cover sheet with caption + "Exhibit X".
   * Provide placeholder for description and attachments.
7. **Page Numbering**
   * Bottom center, Arabic numerals starting on page 2 if mandated by judge; configurable.
8. **Table of Authorities/Cases** (for longer motions)
   * Provide optional generator with alphabetical ordering.

## 9. Compliance & QA Workflow
1. **Rule Updates:** Maintain jurisdictional rules in versioned repo; include last verified date.
2. **Automated Tests:** Snapshot tests verifying generated documents match reference PDFs; unit tests for rule engine.
3. **Accessibility:** WCAG 2.1 AA front-end; support keyboard navigation for legal teams with disabilities.
4. **Security:** SOC2-ready; encryption at rest/in transit; PII handling for sealed filings.
5. **Auditability:** Track each transformation for defensibility if filing challenged.

## 10. Implementation Roadmap (Phased)
1. **Discovery (2 weeks):** Confirm rules with MDFL clerk, gather samples, define templates.
2. **MVP (6 weeks):**
   * Paste/upload intake, MDFL motion template, PDF export, compliance warnings, authentication.
3. **Beta (4 weeks):**
   * DOCX export, template management UI, exhibit generator, user feedback loop.
4. **GA (6 weeks):**
   * Batch processing, integrations (Clio/NetDocs), analytics dashboard, multi-jurisdiction framework.

## 11. Open Questions
* Handling sealed filings requiring different headers?
* Automating judge-specific procedures (e.g., page limits)?
* Supporting pro se litigant accessibility (simplified mode)?
* How to version templates when rules update mid-case?

## 12. Success Metrics
* **Adoption:** 80% of pilot matters use generated filings.
* **Compliance:** <2% rejection rate due to formatting.
* **Efficiency:** Reduce drafting time by 40% compared to manual formatting.
* **User Satisfaction:** NPS > 40 among legal staff.

## 13. Future Enhancements
* AI summarization to auto-draft factual background from exhibits.
* Real-time collaboration with commenting and track changes.
* Knowledge base for judge-specific preferences with community updates.
* Integration with CM/ECF for one-click filing (subject to authorization).

