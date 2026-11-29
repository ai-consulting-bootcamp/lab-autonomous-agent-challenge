# Autonomous Agent Project Plan

**Nilaris | From a historical pump RFQ to an approved Product Type Schema**  
**Prepared by Armin Seyfi | Bootcamp Lab | Part 1 — Planning**

This submission covers the project plan. The configuration, input, workflow trace, and output below describe a proposed run using synthetic data. Execution evidence is pending a future build.

## 1. Use Case

**Selected option.** Option E, an agent that discovers which technical fields a DACH industrial trading company needs to capture when requesting pump quotations.

**Problem and current process.** Technical-office engineers read historical RFQs and related documents, identify recurring specifications and terminology, and consolidate fields in spreadsheets or templates. They manually decide which fields suppliers need to quote and revisit the documents when someone questions a field or unit.

**Users and buyer.** The technical-office engineer reviews and approves the schema. The head of the technical office or operations is the likely buyer. The business hypothesis is that reducing manual schema preparation and making decisions traceable will save engineering time and reduce rework when preparing future quotation requests. This lab measures the preparation effort. Effects on future RFQs require a later pilot.

**Agent responsibility.** From one historical RFQ line item, the agent proposes a match to an existing Product Type, identifies technical field definitions, attaches evidence, separates delivery terms, and flags uncertain or unsupported suggestions. The engineer decides which fields belong in the schema and which are required or conditional for quoting. The model has no approval or publication permission.

**Critical path.** One text-based PDF in Google Drive → one evidence-backed schema proposal → one expert-approved schema version in PostgreSQL → one Excel export of that version. A reviewer can verify the path by matching the source page, the reviewed revision, the database version ID, and the workbook contents.

## 2. Technology Stack

| Selection question | Decision and trade-off |
| --- | --- |
| Does it need external knowledge? | Yes. The agent uses customer documents and a small, versioned pump reference pack selected by an expert. Retrieve a relevant entry by Product Type or alias and supply it alongside page-level RFQ text. This is lightweight RAG using targeted lookup and page segmentation. A vector database and embeddings are deferred until keyword lookup misses relevant material at larger scale. Domain references help interpret terms. Customer-specific requirements need their own document evidence or an explicit human decision. |
| Does it interact with external systems? | Yes. Use a read-only Google Drive integration for intake, PostgreSQL for source metadata, job state, drafts and approved versions, and `openpyxl` for downloading an `.xlsx` workbook from the review UI. |
| Does it need multi-step reasoning? | Yes. Use Python and LangGraph to separate extraction, Product Type matching, proposal, and validation. Use `pypdf` for text extraction and an OpenAI model for structured semantic output. Validate model content against the captured text and schema contract in Python. A single LangChain call would be quicker to prototype. The graph gives each step its own outcome and makes failures easier to diagnose. Pin the model and prompt when building. |
| Does it need business-system orchestration? | Yes. The lab framework suggests n8n. Nilaris uses a Python scheduler and worker with durable PostgreSQL jobs for Drive discovery, acquisition, and retries. This keeps retry and version identity handling in one place. n8n would offer faster visual integration setup and add a second runtime to operate. |
| Does it run autonomously? | Intake through draft creation runs on a schedule after setup. Expert review is an explicit approval gate. Failed jobs show status and reason, and transient failures get bounded retries. The approved-version workbook is generated on demand. |

### Proposed workflow configuration

This is a design configuration for the lab submission. Values and identifiers are illustrative.

```yaml
trigger:
  type: scheduled_drive_poll
  interval_minutes: 5
  folder: pump-rfq-lab
  input: english_text_pdf
ingestion:
  permissions: read_only
  deduplicate_by: [folder_binding, drive_file_id, source_revision]
  record: [source_revision, content_sha256, file_name, job_id]
processing:
  framework: langgraph
  steps: [extract_page_text, match_product_type, propose_schema, validate_evidence]
  on_ambiguity: flag_for_review
  on_transient_failure: bounded_retry
  on_unreadable_input: hold_with_reason
review:
  role: technical_office_engineer
  actions: [add, edit, remove, set_quote_requirements, approve]
  approval_unit: entire_saved_draft_revision
publication:
  store: postgresql
  write: immutable_schema_version_with_approval_receipt
export:
  format: xlsx
  source: approved_version_id
  sheets: [Schema, Evidence, Approval]
```

When approving, validate the authorized reviewer and exact saved draft revision. Write the whole schema version and approval receipt in one transaction. A repeat approval request for that revision returns the existing result. Excel reads that specific committed version so a later draft or approval cannot change an earlier export.

## 3. MVP Scope

| Priority | Features |
| --- | --- |
| Must-have — lab MVP | One designated Drive folder, one English text PDF, one RFQ line item, one pump Product Type, one reviewer, and one quoting scenario (New project). Capture the source version and original proposal. Present evidence, support adding, editing and removing fields, and let the reviewer mark fields Required or Conditional for quoting. Save the review revision, approve it atomically, read back its immutable PostgreSQL version, and export it to Excel. |
| Should-have — v2 | Multiple RFQs and related offers, subfolders and archives, XLSX input, cross-document evidence and conflict review, German documents, exact repeat and equivalent replacement scenarios, and a broader pump reference pack. |
| Nice-to-have — v3+ | OCR and drawing interpretation, more industrial equipment families, multilingual UI, category and ontology management, automated assessment of new RFQs, and ERP integration. |

Each draft field carries a name, data type, unit where applicable, and provenance. Aliases and textual conditions can be recorded where useful. Preserve the original observed value and unit in evidence. Manual fields carry reviewer provenance. Leave unsupported suggestions visible for review and keep delivery terms outside the technical schema. Quoting conditions are stored as text. Product selection, pricing, and automatic supplier communication are outside the lab.

## 4. Risk Assessment

| Category | Risk | Probability | Impact | Mitigation |
| --- | --- | --- | --- | --- |
| Technical | Rate limits, timeouts or excessive model calls | Medium | Medium | Cap input size, model calls and retries per job. Track usage and send failures to a visible job status. |
| Technical | Unsupported attributes, units, or wrong Product Type | Medium | High | Require page-level evidence for extracted fields, show uncertain matches, validate source references, and require explicit expert approval. |
| Technical | Drive permission failure, revised files or duplicate discovery | Medium | High | Use a dedicated read-only connection, capture the exact revision and content hash, keep job identity durable, and verify replay behavior. |
| Technical | An approval fails midway or Excel reflects the wrong draft | Low | High | Commit version and receipt together, check the saved draft revision, and generate Excel by explicit approved version ID. |
| Technical | Large PDFs block processing | Medium | Medium | Limit supported page counts and file sizes for the lab, run processing in a worker, and surface partial or held status. |
| Business | Engineers distrust or bypass the review workflow | Medium | High | Review the draft with one engineer, show evidence alongside each suggestion, and measure review effort against manual preparation. |
| Business | Scope and cost grow before the critical path works | Medium | Medium | Fix the lab to one input, one Product Type, and one output. Review runtime and model usage after the first run. |
| Data | Historical samples are unavailable, incomplete or biased toward one vendor | Medium | High | Use one synthetic fixture for the lab, keep unknowns visible, and use a separate expert-authored reference answer. Use diverse, authorized cases for later evaluation. |
| Data | Customer data or credentials reach logs, AI requests or shared workbooks | Medium | High | Use synthetic content in the lab. Restrict account permissions, keep credentials outside source and logs, and limit workbook and source access to authorized users in a later pilot. |

## 5. Implementation Plan

Estimated future timeline for one builder and one part-time domain reviewer. Day counts assume a usable Drive folder, a local PostgreSQL environment, and reviewer availability.

| Phase | Estimate | Work and milestone | Dependency |
| --- | --- | --- | --- |
| 1. Setup and data preparation | Day 1 | Prepare a synthetic RFQ and a small versioned reference pack. Ask the expert to write the expected field definitions and evidence before seeing model output. Configure the intake folder and database. Milestone: the fixture and independent reference answer are frozen. | Drive access, expert availability, database and model credentials for later phases. |
| 2. Core agent development | Day 2 | Implement source capture, page text extraction, Type matching, candidate generation, and evidence validation. Save the initial proposal for scoring. Milestone: a traceable draft is available for review. | Frozen fixture, reference pack and source metadata contract. |
| 3. Integration and testing | Days 3–4 | Add review, edit, save/reload, whole-schema approval, database readback, and version-pinned Excel export. Test replay, unreadable PDF, rejected or stale approval, and workbook consistency. Milestone: the input-to-output run and negative checks have evidence. | Validated draft, expert review and working PostgreSQL. |
| 4. Deployment and monitoring | Day 5 | Use a controlled demo environment. Verify scheduled intake, job status, model usage and retry limits. Capture the actual configuration, input, trace and output in `lab_proof.md`. | End-to-end checks pass and reviewer is available to approve the demo record. |

**Resources and budget.** The builder owns intake, agent logic, UI, persistence, and evidence collection. The domain reviewer prepares the reference answer and reviews the candidate schema. Use an existing Drive folder, a local Python and PostgreSQL environment, an OpenAI API account, and an Excel-compatible viewer. Allow five builder days and two short reviewer sessions. Use existing infrastructure and set a proposed US$5 model-testing allowance for the lab. Measure actual usage during the build.

### Planned proof for one synthetic run

**Input payload.** Illustrative Drive metadata and extracted text from the proposed PDF fixture.

```json
{
  "fileId": "example-drive-file-001",
  "revisionId": "example-rev-01",
  "name": "RFQ-PUMP-001.pdf",
  "mimeType": "application/pdf",
  "page": 1,
  "text": "Item 10: End-suction centrifugal pump. Flow: 40 m³/h. Total head: 25 m. Delivery: 6 weeks."
}
```

**Expected trace.** The sequence represents test assertions for a future run.

| Step | Expected observation |
| --- | --- |
| 1. Ingest | Discover the PDF, preserve its source revision and hash, and create one job. |
| 2. Propose | Match Item 10 to the seeded End-suction centrifugal pump Type. Propose Flow rate and Total head with page 1 evidence. Retain Delivery as a commercial observation outside the technical schema. |
| 3. Review | Engineer renames Flow rate to Volumetric flow rate, sets both fields to Required for New project, saves and reloads the same revision, and approves it. |
| 4. Persist | Read back one immutable approved version and its approval receipt from PostgreSQL. |
| 5. Export | Download `pump-schema-v1.xlsx` by approved version ID. Compare the Schema, Evidence, and Approval sheets against database readback. |

**Expected output record.** Abbreviated projection of the approved PostgreSQL version for comparison with Excel.

```json
{
  "schema_version_id": "example-pump-schema-v1",
  "product_type": "End-suction centrifugal pump",
  "status": "approved",
  "reviewed_draft_revision": 2,
  "approved_by": "example-technical-reviewer",
  "scenario": "new_project",
  "source": {"file_id": "example-drive-file-001", "revision_id": "example-rev-01"},
  "attributes": [
    {"name": "Volumetric flow rate", "type": "number", "unit": "m³/h", "quote_requirement": "required", "evidence": {"page": 1, "quote": "Flow: 40 m³/h."}},
    {"name": "Total head", "type": "number", "unit": "m", "quote_requirement": "required", "evidence": {"page": 1, "quote": "Total head: 25 m."}}
  ],
  "export_file": "pump-schema-v1.xlsx"
}
```

## 6. Success Metrics

| Measure | Planned acceptance check |
| --- | --- |
| Critical path | One fixture reaches one approved schema and one downloadable workbook. The same source revision and approved version are traceable across the run. |
| Initial agent quality | Against the independent reference answer, find 2 of 2 expected technical fields, with correct units and valid page evidence. Count extra, unsupported or misclassified proposals separately. Delivery does not appear as a technical field. Score the saved initial proposal before expert edits. |
| Expert control | The reviewer completes the rename, quoting requirements, save/reload and approval from the UI. No approved version or approved export exists before explicit approval. |
| Integrity and replay | A repeat poll and repeat approval leave one processing job for that source revision and one approved version for that draft. A stale approval fails cleanly. All exported fields, evidence, version ID and approval metadata match the committed record. |
| User value | Time manual preparation and assisted review on the same scoped task, recording edits and setup time separately. Report the difference as a lab observation. Assess repeatability and willingness to pay in a later pilot. |
