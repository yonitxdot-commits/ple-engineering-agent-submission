# Engineering acceptance decisions with verifiable deliverables

**Project Links:** [Public repository](https://github.com/yonitxdot-commits/ple-engineering-agent-submission)
**Commit:** 2db6bca2a0cbbc0b612ed175fdf9cb1f015ead7a

![Cover](00-cover.png)

## Scope and result
This is a limited-coverage development entry. Its published candidate harness is the preserved December 7 source used for the successful fill-compaction acceptance trial, with the declared model endpoint switched from the personal Claude Opus 5.5 API to the corresponding Google-sponsored model for Stage 2. We do not claim that the sponsored route has been tested with a live call.

The official local evaluator awarded 1.000 on fill-compaction-acceptance. The original generated DOCX is preserved byte-for-byte from the evaluator export. The optional raw trajectory, which includes competition inputs, is retained privately and omitted from the publication candidate. The older direct-server export lacks a harness tree hash because it was not run from a git entry. The contemporaneous December 7 source backup matches the original submission directory file-for-file, and the DOCX blob hash matches the export. The official artifact checker accepts this partial package with warnings: 1 of 29 tasks has a usable artifact and 28 tasks have no artifacts. The missing tasks score zero; the projected mean using the original local score is 1/29 = 0.03448, not 1.000. The competition's independent grading determines the official score.

## Architecture and engineering reasoning

![Architecture](01-architecture.png)
The harness wraps a headless Pi coding agent using the competition WebSocket protocol. A local relay translates file reads, writes, shell commands and task-provided MCP tools into evaluator requests. The model runs outside the task container; the agent can only use the task's issued files and tools. Its generic engineering instructions require source citations, assessment against applicable governing criteria, separation of missing evidence from confirmed noncompliance, consistency of release/hold decisions, and verification of the requested deliverable. In fill acceptance, it explicitly verifies that the reference compaction test applies to the placed material before drawing conclusions. It avoids treating adequate field test frequency as proof of continuous inspection.

## Failure analysis and generalization
The baseline covers one civil task. Other disciplines remain unevaluated on this exact candidate. Separate development variants explored structural wind, mechanical flushing, and electrical takeoff, but their differing harness versions and practice scores are not included in the candidate's projected score. A later free Qwen3 4B Instruct trial using a modified version of the harness scored 0.000 on the same Civil task: the agent attempted to read compressed DOCX/XLSX bytes as text, then encountered model errors before delivering a file. Another smoke check could list an MCP server's tools but the small model attempted to invoke them as shell commands. A newer experimental version adds format-aware read guards, larger context, and explicit MCP guidance. That version is being evaluated separately, not substituted for the baseline without corresponding genuine artifacts. One subsequent attempt was unmeasured because Docker registry credential retrieval failed before the model ran.

These results indicate a lack of generalization to the small local model, not an established cross-model improvement. A controlled comparison across both models and all 29 tasks, including document-heavy, geometry-heavy and calculation-heavy work, remains incomplete. Further improvements should measure finished deliverables rather than accepting final chat messages, cap tool outputs, parse Office/PDF files with appropriate libraries, identify input-source conflicts early, and validate technical decisions independently against governing data.

## Compute and efficiency

![Measured score versus compute](02-score-compute.png)
The original Civil run used 1,441 seconds of agent time, 13,208,381 recorded input tokens (12,542,869 cache tokens), and 168,101 output tokens. Its actual monetary cost is not established by the result file. The later free Qwen3 run used 151 seconds of agent time, 12,688 recorded input tokens (9,029 cache tokens) and 292 output tokens. Its third-party API cost was zero; local hardware and electricity were not measured. Different harness revisions and model capabilities limit the comparison. The free run occupied 24 minutes 22 seconds end-to-end, mostly due to task container construction. Figures show measured score and agent time, not a hypothetical savings claim.

## Reproduction and limitations
The original official artifact manifest is unchanged. The candidate repo targets the sponsored Claude Opus 5.5 model; evaluation must supply credentials. No private API key, spending guard, or machine-specific endpoint is part of the entry. The official build-only command succeeded and the artifact checker accepted the partial package; a full live sponsored smoke check is not yet verified. Use the official kit and evaluator from the competition repository. This candidate is a partial baseline, not a completed 29-task benchmark. Twenty-eight tasks are explicitly classified as unavailable/unmeasured, rather than falsely labeled as unsuccessful trials. The local Qwen result represents separate diagnostic evidence, without a claim of controlled comparison or sponsored-model validation.

## Task-level results (published candidate baseline)

![Development coverage](03-dev-coverage.png)

| Task | Domain | Local status |
|---|---|---|
| data-hall-mep-routing | Mechanical engineering | Not measured; missing artifact |
| fire-test-validation-memo | Mechanical engineering | Not measured; missing artifact |
| data-hall-mep-routing-offset | Mechanical engineering | Not measured; missing artifact |
| eor-review-corrections | Structural engineering | Not measured; missing artifact |
| foundation-strategy | Civil engineering | Not measured; missing artifact |
| landscape-sheet-revision | Civil engineering | Not measured; missing artifact |
| data-center-site-model | Civil engineering | Not measured; missing artifact |
| engineers-estimate-check | Civil engineering | Not measured; missing artifact |
| footing-settlement-verification | Civil engineering | Not measured; missing artifact |
| solar-supplemental-review | Electrical engineering | Not measured; missing artifact |
| solar-witness-test-package | Electrical engineering | Not measured; missing artifact |
| frame-extension-method | Civil engineering | Not measured; missing artifact |
| fire-solve-convergence | Mechanical engineering | Not measured; missing artifact |
| les-mesh-resolution | Mechanical engineering | Not measured; missing artifact |
| mv-conveyance-study | Electrical engineering | Not measured; missing artifact |
| data-hall-device-takeoff | Electrical engineering | Not measured; missing artifact |
| division-26-specifications | Electrical engineering | Not measured; missing artifact |
| heat-rejection-life-cycle-cost | Mechanical engineering | Not measured; missing artifact |
| cooling-water-flush-plan | Mechanical engineering | Not measured; missing artifact |
| wind-diaphragm-shear | Structural engineering | Not measured; missing artifact |
| seismic-diaphragm-shear | Structural engineering | Not measured; missing artifact |
| roof-deck-design | Structural engineering | Not measured; missing artifact |
| fill-compaction-acceptance | Civil engineering | 1.000 measured |
| shoring-design-verification | Civil engineering | Not measured; missing artifact |
| emergency-spillway-check | Civil engineering | Not measured; missing artifact |
| pre-application-capacity-response | Electrical engineering | Not measured; missing artifact |
| permission-to-operate-memo | Electrical engineering | Not measured; missing artifact |
| backfeed-energization-reply | Electrical engineering | Not measured; missing artifact |
| lv-cable-sizing | Electrical engineering | Not measured; missing artifact |


