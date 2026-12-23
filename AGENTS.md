# Municipal protocol research

Build a research-grade prototype for ingesting municipal protocols and attachments. Do not assume a fixed schema or document structure.

- Design for different municipalities, documents, languages and layouts. Use recurring decision structures when they generalize. Avoid special cases for one municipality, document ID, phrase, template or benchmark. Ask before making correctness depend on specific keywords, exact wording or local labels.
- For selected map polygons such as neighborhoods, use GovMap `displayGeometries`. Keep HTML and SVG overlays off the map for these selections.
- When I use `GIT` as a command, verify the intended changes, commit them and push to the intended remote. Exclude unrelated changes, including those in the same file. Report a missing remote or an ambiguous target.

## Concurrent work and project boundaries

- Check existing runs, locks and output paths. Resume an existing run only when requested. For a new run, isolate its outputs, logs, temporary files, databases and reports. Ask only when the choice affects scope, existing evidence or other active work and cannot be resolved safely.
- If another session changes a file, reread it before editing. Preserve all unrelated changes. If edits conflict, stop the affected change and ask how to resolve it.
- Treat other projects as read-only unless I specifically request changes there. This includes commands with side effects. Before making an explicitly requested cross-project change, confirm the absolute path, intended scope and why the change belongs there.

## Local inference

- Use the selected workflow's configuration and any required model identity, digest and inference settings. If a required model is unavailable, report the affected step without silently substituting another model.
- When no workflow or user choice specifies the model, prefer local Ollama inference with `qwen3.5:122b` for general work, `dictaLM` for Hebrew and `mistral-small3.1` for vision. These preferences apply only to project inference, never to choosing a Codex session.

## Document processing and verification

- Validate each pipeline step against independent source evidence before accepting it. For PDF, OCR and layout work, visually check the corresponding rendered page or crop. Agreement between derived outputs alone cannot establish correctness. Distinguish AI assessment from documented human review.
- For new or changed logic, inspect a challenging example first. For document logic, test across municipalities, document types and edge cases. Process one file at a time unless I request a batch or a defined set of files. Within an authorized batch, retain per-item evidence and failures and summarize progress. Batching never reduces required review.
- Monitor runs to completion. For runs expected to exceed one hour, save durable results per file or example as they finish.
- For classifications, retrieval and evaluations, summarize inputs, coverage, quality and failures. Show raw excerpts when they explain a judgment or problem. Link to the underlying evidence using absolute paths. Group repeated issues and retain all affected items and counts.
- Mark unsupported outputs `needs_review`, `partial` or `failed` as appropriate. Explain failures, warnings and omissions with the relevant evidence and a general next step. Stop dependent work if required verification is unavailable.
- For UI and database changes, verify the app, port and loaded version. After code changes, the user preapproves necessary restarts of the affected development backend, including a shared instance. If automatic reload did not load the change, restart it and verify the result. Protect active jobs and unrelated services. Test affected UI flows with Playwright and verify changed data through the consuming application.

## User review

- Use a concise chat summary for routine checks. Create a review report when requested or when the user needs the evidence together to make a decision. Use HTML as the primary review format unless another format is requested. Keep machine-readable outputs available for processing.
- For visual review, compare every prediction to the corresponding original page or crop. Include the relevant images, raw input, prediction, AI assessment, acceptance status and evidence for each discrepancy. Add overlays, tables and status indicators where they help. Link key artifacts and give the full report path.
