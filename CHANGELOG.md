# Changelog

## 0.3.9 — 2026-12-01

- Start unfamiliar papers with the available overview material. Identify the actual change, comparator, and conditions before checking central claims against evidence. Separate reported observations, proposed explanations, and applicability to the intended setting.
- Add the bundled Academic Writing skill to the optional writing profile. Draft from confirmed evidence, edit for natural academic prose, and check terminology, citations, and document conventions. Include source credits and license notices for the prose guidance.
- Advance the kit to 0.3.9 and the standalone guide to 2.5. Existing dependency pins are unchanged. Add coverage for upgrading from 0.3.8 and copying the new writing skill during offline preparation.

## 0.3.8 — 2026-10-22

- Add progressive paper reading with focused mechanism explanations, explicit claim/evidence/condition boundaries, and comparator-aware method assessment. Keep user-confirmed reading and deferred implementation distinct from AI drafts and actual project validation.
- Route START_HERE and the workbench skill between research continuation and tool configuration. Reuse the current research index, sources, notes, and working tools without repeating onboarding or creating duplicate progress records.
- Add original synthetic research-acceptance cases for a diagram, a versioned conditional claim, and an unequal comparison. Retain the standalone guide and bilingual entry points; no new specialist runtime or service is required.
- Upgrade only pristine tracked first-party foundation skills from older versions, retain whole-directory backups and immutable old kits, and preserve edited/unowned skills and human files. Reject stale foundation files during doctor/apply after a partial upgrade. Advance the kit to 0.3.8 and guide to 2.4; dependency and upstream pins are unchanged.

## 0.3.7 — 2026-10-18

- Default research-watermarks to direct rewriting with the active conversation model. Remove separate model/API/service setup from normal Skill use; existing API configuration does not override this route.
- Make `watermarks` a bundled-only profile that prepares offline without service downloads or backend configuration. Retain the unchanged standalone helper and pinned upstream runtime under the explicit opt-in `watermarks-api` profile.
- Align the standalone guide, bilingual entry points, generated project instructions, provenance and validation paths. Preserve originals, protected spans, existing installations, configuration, and separate watermark-detection verification. Advance the kit to 0.3.7 and guide to 2.3.

## 0.3.6 — 2026-10-15

- Run the watermark service in the launcher process on every platform, fixing Windows path splitting when an interpreter or project path contains spaces. Terminating the launcher stops the actual service. Pinned upstream files remain unchanged.
- Exercise spaces and Unicode in the service fixture, use explicit UTF-8 for fixture comparisons, verify shutdown, and allow up to 60 seconds for cold startup with captured diagnostics on failure.
- Advance the immutable kit to 0.3.6 and guide to 2.2; dependency pins and model configuration are unchanged.

## 0.3.5 — 2026-10-15

- Keep the model-provider API key on the service side. Local status/rewrite clients no longer require a duplicate provider key in their own environment.
- Test the real Layer B service request with the provider key absent from the client environment; keep source preservation and explicit unconfigured-service failures.
- Use the macOS system CA bundle for the service when a Python build has no configured bundle; retain HTTPS verification.
- Advance the immutable kit to 0.3.5 and guide to 2.1; runtime dependencies and selected upstream sources are unchanged.

## 0.3.4 — 2026-10-15

- Add the optional `watermarks` profile with the full watermarks-remover HTTP client and service, pinned source paths/file hashes and retained MIT license, plus an original research integration skill.
- Add project-local API configuration, loopback service startup, and a Layer B paraphrase client that preserves the original and writes a candidate/report. A configured authorized model API is required for real rewriting; Unicode cleanup alone is not treated as this operation.
- Route the workflow after academic drafting/polishing and Anti Defensive Writing. Track source integrity, service wiring, real model execution, and vendor-key detection separately.
- Advance the immutable kit to 0.3.4 and standalone guide to 2.0. Preserve foundation skill bytes and runtime dependency pins; optional model/media/detector backends remain separately configured.

## 0.3.3 — 2026-10-15

- Add Anti Defensive Writing to the optional writing profile as a bundled MIT adaptation of Adkid-Zephyr's pinned Chinese/English skill source, retaining its license, source hashes, and explicit modification notice.
- Connect the skill to generated START_HERE, the standalone guide, project-rule template, and bilingual documentation. Use it after drafting/polishing to clarify supported contributions while preserving material unfavorable findings, evaluation conditions, and necessary qualifications.
- Advance the immutable kit to 0.3.3 and standalone guide to 1.9. Preserve existing foundation skill bytes and runtime/source dependency pins. New framing skill files can be prepared offline; other writing downloads and host discovery remain separate checks.

## 0.3.2 — 2026-10-12

- Add an optional Undermind workflow for discovery, citation expansion, available-PDF analysis, and handoff to the user's existing reference manager and notes.
- Distinguish DOI metadata from a verified stored PDF; keep workspace-specific cite keys and original-source checks explicit.
- Add the workflow to generated START_HERE, the standalone guide, both READMEs, configuration checks, and service attribution. Keep existing foundation skill bytes unchanged so earlier installations retain their upgrade path.
- Advance the immutable kit to 0.3.2 and standalone guide to 1.8. The installer does not install the service, buy a plan, upload a library, or schedule searches; runtime dependencies and profile selection are unchanged.

## 0.3.1 — 2026-10-03

- Preserve the revised bilingual README style; package its Chinese translation and check language-independent release markers. Publish a new immutable kit so both existing 0.3.0 variants can upgrade without replacing their old kit.
- Read the installed version in first-PDF commands and execute those documented shell commands in online installation checks. Validate links inside copied kits, and add actual previous-release upgrade/resume/preservation checks to CI.
- Declare Python 3.12+ for the current data/figures pins; reject an incompatible interpreter before creating a new profile or attempting package repair. Foundation remains Python 3.11+.
- Add three first-task requests and a full-text claim example with source locators, assumptions, unsupported-claim handling, and an executable synthetic calculation. Add proposed PaperQA model-query acceptance cases; real model queries remain unperformed.
- Clarify model-provider sharing/cost and verification scope in both READMEs; update standalone guide edition 1.7 and attribution.

## 0.3.0 — 2026-10-03

- Add the optional PaperQA profile, pinned to paper-qa 2026.8.12, and an original research-paperqa skill. Default foundation installation remains light and does not install PaperQA.
- Support installer-owned bundled skills in selected profiles, including offline file preparation and preservation of edited skills. Existing foundation skill bytes are unchanged.
- Check real synthetic PDF ingestion, duplicate handling, page-linked source contexts, and JSON serialization with outbound connections blocked and no model calls. Add optional copied-engine installation/resume and CLI checks to the three-platform Python 3.12 runtime CI jobs.
- Use extended Windows paths for PaperQA package installation and runtime checks to handle deeply nested LiteLLM files without changing system policy. Preserve existing runtime ownership and repair boundaries.
- Add a concise PaperQA workflow and standalone guide edition 1.6, with explicit selected-paper/model scope, project-local state, credentials, provider cost, and cited-claim verification. Update attribution and release metadata.
- Real model queries, retrieval relevance, host discovery, and scientific claim acceptance remain unverified.

## 0.2.4 — 2026-10-03

- Present README as a project overview with features, quick start, usage, documentation, contributing, and license sections.
- Identify the Python installer and standalone guide directly; add the CI status badge and clone instructions.
- Advance kit metadata for the revised bundled README. The standalone guide, installer behavior, original skills, and dependency/source pins are unchanged.

## 0.2.3 — 2026-10-03

- Shorten README around setup and the first task; group references by purpose.
- Simplify the standalone guide as edition 1.5, preserving the foundation and seven-step workflow, source checks, authorization, evidence, and recovery.
- Make AUTOMATION a command reference; separate current catalog, manual candidates, and historical checks in SKILLS.
- Reduce wide configuration tables and duplicate release instructions. Keep directory paths and public source records.
- Advance the kit version so revised bundled documents coexist with previous releases. Installer behavior, original skills, and dependency/source pins are unchanged.

## 0.2.2 — 2026-10-03

- Reject Windows junctions and reparse points in managed paths, and confirm resolved paths stay inside the workspace. Protect interpreter parent directories while allowing POSIX venv interpreter links.
- Record runtime ownership in state and a matching environment marker before creation. Repair only recognized environments; reuse working legacy runtimes without adopting or modifying their packages.
- Recheck foundation skills and the current PDF runtime before applying extensions. Record runtime creation and dependency failures for recovery.
- Ignore normal Python bytecode caches beside their source files during skill verification, while still rejecting source edits, unexpected scripts, and links.
- Normalize the skill root before comparisons so macOS temporary-directory aliases, Windows short paths, and relative paths use the same canonical location.
- Accept optional UTF-8 BOMs in profiles and state; validate state structure and nested records before using them. Capture Unicode subprocess output explicitly.
- Update unchanged installer-owned START_HERE.md when the engine version changes, backing up its previous contents. Preserve edited entry points and provide versioned instructions.
- Add CI for Windows, macOS, and Linux on Python 3.11, 3.12, and 3.14; add separate actual PDF/figures installation and resume checks on Python 3.12.
- Add repository validation, a first-task walkthrough, and maintenance priorities. Keep guide version 1.4 and existing dependency/skill pins.

## 0.2.1 — 2026-10-03

- Add a component-level third-party inventory with authors, pinned sources, license links, installation scope, runtime dependencies, and workflow inspirations.
- Credit the original YiLight video, the transcript used for review, ASD-STE100, Karpathy, upstream skills, and the paper used in the reading example.
- Exclude `nature-figure` from automatic selection because the pinned skill contains `figures4papers` assets whose reuse permission is unresolved. Keep the `figures` plotting runtime. Existing installations are not removed.
- Retain source and attribution documents in the installed engine kit, and require the same provenance checks for future contributions.
- Correct public-download guidance. The guide remains version 1.4; this patch does not add a research workflow.

## 0.2.0 — 2026-10-03

- Add macOS/Linux and Windows launchers, with existing-Python reuse and a local Astral uv fallback.
- Prepare a common project, two original skills, an isolated PDF runtime, persistent rules, and installation state before asking research questions.
- Add AI-led three-question intake and a validated local profile format; defer specialist choices when research needs are unknown.
- Add catalog-based installation for selected literature, writing, symbolic, units, MATLAB-guidance, data, and figure extensions.
- Pin upstream revisions and verify archive or file hashes. Preserve different existing skills, retain licenses, and isolate runtimes per profile.
- Add plan, apply, doctor, offline preparation, resumable checks, and meaningful preservation/failure tests.
- Exclude ARS from automatic installation because its reviewed revision uses CC BY-NC 4.0 terms.
- Update the English guide to 1.4. Native discovery and personal research acceptance remain separate from installer tests.

## 0.1.0 — 2026-10-03

- Package the setup workflow as a standalone repository, preserving single-file use through SETUP.md.
- Publish guide version 1.3 in English, adapted from the original Chinese guide version 1.2. Separate instruction language, conversation language, and deliverable language.
- Use portable English filenames for new project records while preserving users' existing localized names.
- Add a landing page, skill provenance and verification scope, compatibility notes, troubleshooting, and project templates.
- Include a real public-abstract reading example. Clearly distinguish it from full-text review or setup on another computer.
- Preserve clear communication, evidence checks, and task-based selection of diagrams and interactive explanations.
- Add an MIT license for original material and third-party notices.

Repository version and guide version are tracked separately. The English guide preserves the seven-step workflow and its authorization and evidence boundaries. Actual installer tests and unverified platforms are recorded separately in docs/COMPATIBILITY.md.
