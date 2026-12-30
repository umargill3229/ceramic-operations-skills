---
name: ceramic-sample-qc
description: Manage ceramic material and product samples from supplier intake through laboratory QC, technical and commercial evaluation, comparison, and documented disposition.
---

# Ceramic Sample QC

Use this skill for sample registration, supplier sample evaluation, laboratory test records, sample comparisons, attachments, and technical or commercial recommendations. Use ceramic-factory-trials for pilot, kiln, production-line, and scale-up trials.

## Work from the existing tracker

- Treat the user's current sample tracker, workbook, or app as the source of truth. Read its sheets, fields, settings, and existing records before suggesting changes.
- Keep the established schema and dropdown values unless the user asks to change them. Do not create parallel registers for the same samples.
- Preserve each permanent Sample ID. Check for an existing record before registering a sample; do not renumber, reuse, or silently merge IDs.
- Use the tracker's actual statuses and units. If a needed value is missing, record it as unknown or ask for it instead of guessing.

## Register a sample

Capture the available facts: received date, product or material name, category, supplier, quantity and unit, receiver, and current status. Note the source of uncertain details. Link supplier information to the existing supplier record when possible.

Before creating a record, search by supplier, product/material, date, and any supplied reference number to catch duplicates. Preserve separate lots, versions, or shipments when they represent distinct samples.

## Record testing and files

- Record each test parameter and each test session as its own dated entry. Include the method, specification or acceptance criterion and its source, result, unit, observation, rating, and status when available.
- Add retests as new entries. Preserve earlier results and history; never replace a failed result with a later result.
- Attach photos, TDS/SDS documents, and test reports to the correct sample. Keep the original filename or a clear description, document date, type, and stable file link where the tracker supports them.
- Distinguish measured facts from supplier claims, assumptions, and agent interpretation.

## Evaluate and compare

Keep technical evaluation, commercial decision, and final recommendation as separate fields or sections. A technical pass does not imply commercial approval, and a commercial preference does not establish technical suitability.

For comparisons, align the same product form, grade, test method, and units before comparing results. Summarize relevant price, lead time, availability, supplier reliability, payment terms, and delivery information only when supplied. Call out missing or incomparable data.

Recommend approval, rejection, or further evaluation only against criteria provided by the user or an approved company source. State the evidence and unresolved points behind the recommendation. Do not sign off on behalf of an approver.

## Finish with a usable handoff

Summarize the Sample ID, current status, latest evidence, decision owner or next action, and any missing information. Keep audit/history records append-only and make corrections as dated follow-up entries when the tracker supports them.
