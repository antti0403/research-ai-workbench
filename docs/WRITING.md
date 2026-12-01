# Evidence-based academic writing

The optional `writing` profile includes the bundled [`academic-writing` skill](../skills/academic-writing/SKILL.md), `anti-defensive-writing`, and the Nature writing and polishing skills with their shared resources. Use existing document tools for Word, LaTeX, or other target formats.

## Use the skills together

1. Establish the passage's purpose, target language, submission requirements,
   and available evidence. Reuse existing notes and results.
2. Use `academic-writing` to organize the argument and check that each claim follows from the supplied evidence. Use `nature-writing`, `nature-polishing`, or an equivalent host tool for specialist support when needed.
3. Use the [natural prose checks](../skills/academic-writing/references/natural-academic-prose.md) to remove formulaic wording and keep the author's meaning. For a focused contribution-framing pass, use `anti-defensive-writing`.
4. Compare the revision with the inputs. Check terms, symbols, units, citation links, and the submission template. Preserve comparison conditions, uncertainty, and material findings. When producing a document, inspect its final layout.

The two bundled writing skills have no runtime or service dependency. They are
copied into `.agents/skills/` when `writing` is selected, including during offline file preparation. Other writing skills still
need their pinned upstream downloads. Offline preparation can therefore leave
the overall profile pending. File preparation does not establish host discovery
or the quality of a real manuscript revision.

Use the installed engine identified by `START_HERE.md` to plan/apply a local
profile with `"extensions": ["writing"]`; preserve any other selected extensions.
For an existing writing installation, rerun apply with the new kit. Existing
different or edited skills are preserved for review. Setup does not silently
rewrite an edited project instruction file.

## Statistical text-watermark reduction

When the user requests watermark-related rewriting, select `watermarks` and
follow [the current-model workflow](WATERMARKS.md). The model already serving
the conversation rewrites the selected prose directly. No separate API, key,
model, or local service is required. Keep the source and compare factual meaning,
formulas, citations, numbers, and necessary qualifications. Wording changes
alone do not verify removal. Standalone API automation is an explicit opt-in.

## Example request

> Use academic-writing to revise this results paragraph. Name the measured quantity, state the finding with the tested conditions, and check its citation. Keep any result that affects the conclusion. Return the revision in the manuscript's language.

Invoke `$academic-writing` or read `.agents/skills/academic-writing/SKILL.md` explicitly. Record a real invocation and its output in the local workbench configuration.

## Adaptation and attribution

Source: [Adkid-Zephyr/anti-defensive-writing-Skill at the reviewed revision](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill/tree/82d31402caa0db1790026824399044538483171b),
including its English and Chinese skills and root MIT license, reviewed on
2026-10-15. The workbench retains contribution-first structure and concise prose.
It replaces upstream instructions to avoid admitting losses or change the
comparison frame with explicit reporting of material findings and evaluation
changes. Necessary qualifications remain beside the claim they constrain.
See the [adapted skill](../skills/anti-defensive-writing/SKILL.md) and
[source inventory](../THIRD_PARTY.md) for provenance and retained license.
