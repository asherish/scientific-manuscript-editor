# Venue-aware drafting and submission preparation

Venue-aware drafting and submission preparation align **the manuscript's scientific claims, its research stage, and the target venue's actual requirements**. A main-paper draft should fit a realistic venue page budget from the outset while remaining sufficiently complete for scientific appraisal.

## Establish the applicable venue rules

Venue policies determine which presentation choices are mandatory. Before applying submission rules, the editor **must** identify the exact venue, article type, submission stage, current official instructions, and template. Check the applicable main-paper length and what counts toward it, structure, appendix and supplementary-material permissions and length limits, reviewer access to those materials, anonymity, reference, figure, disclosure, and writing-style rules. Keep venue requirements separate from common field conventions or editorial preferences; if a rule cannot be verified, report that uncertainty.

## Budget the main paper and preserve supporting detail

For drafts **before or after experiments**, the main paper **should** fit the verified venue limit while stating the research question, consequential definitions and assumptions, central methodological argument, and the evaluation design or evidence needed to assess its claims. Allocate extra derivations, detailed implementation procedures, planned analyses, and reproducibility information to a **submitted appendix or supplement only when permitted** by the applicable rules. A permitted appendix does not replace the essential explanation and evidence needed in the main paper.

If an appendix or supplement is prohibited or its page budget is insufficient, the editor **should preserve the remaining technical detail in clearly identified non-submitted notes or an internal appendix** for the author's use and future implementation. **Never imply that this material will be submitted or available to reviewers**, and do not cite it as reviewer-accessible evidence. If the omission would prevent scientific appraisal, flag the limitation and request an author decision rather than treating private notes as a workaround. When the venue is unspecified or requirements are unverified, use an author-provided or explicitly provisional budget and label it as such; **do not invent venue limits**. Check the compiled page count when possible, and otherwise report that compliance is unverified.

## Reconcile the manuscript with the completed research

The submitted manuscript must describe the completed work, not merely the original plan. Reconcile procedures, data, settings, deviations, analyses, and findings with the research record. Then check that the title, Abstract, Introduction, and Conclusion communicate the same contribution supported by the Results. Place important uncertainty and scope limitations near the claims they qualify.

Use the relevant section references from `SKILL.md` when substantive exposition needs work. In particular, `results.md` contains guidance for evidence-linked findings, and `discussion.md` covers scientific interpretation and limitations. This file governs venue-aware allocation and submission-stage reconciliation, not the detailed construction of those sections.

## Measure the space that must be recovered

When revising a manuscript to meet a page limit, compile it using the applicable template and determine how far the counted content exceeds the permitted space. Set a reduction target with a reasonable margin for subsequent edits and layout changes.

**Measure rendered space rather than relying on word counts.** A small wording change can eliminate a line, while a substantially larger deletion may leave the occupied space unchanged.

When floating figures, tables, or nonbreakable blocks make page-level changes difficult to interpret, **consider** using two complementary measurements: a text-length measure relatively insensitive to float placement, such as a reliable rendered text-line count, and the actual occupied extent of all counted content, including figures and tables. The latter determines whether the manuscript fits.

Test uncertain or consequential compression candidates on a working copy. Measure the combined changes rather than assuming that their individual space savings are additive.

Do not violate the required template, compromise legibility, or remove space reserved for essential forthcoming results merely to make a draft appear compliant.

## Prefer compression that preserves content

Resolve unsupported claims, broken logic, and missing scientific explanations before optimizing length. Start with changes that preserve both scientific content and reader understanding, such as concise rephrasing, unnecessary notation removal, and elimination of genuinely redundant explanations.

If these changes are insufficient, **consider** larger interventions, including paragraph consolidation, relocation of supporting detail, or section reorganization. Seek a solution that preserves the paper's central contribution and evidence before proposing their removal. Obtain author approval for consequential omissions or structural changes outside the authorized scope, such as dropping a contribution list or conclusion or relocating an experiment.

When mathematical definitions consume space, consult `notation.md`. When captions are shortened, preserve their independent interpretability as described in `figures.md`.

## Preserve the function of repeated information

Repetition alone is not a sufficient reason for deletion. Before shortening a passage, identify whether the repeated information establishes known context, connects neighboring explanations, supplies a prerequisite, qualifies a claim, or supports an independent reading route.

When a repeated explanation serves such a function, retain the necessary cue and shorten the rest, using a precise cross-reference where appropriate. Apply the known-to-new principle in `composition.md`.

Compression **must** preserve scientific meaning, claim strength, and logical relationships. For example, changing “may increase error” to “increases error” strengthens the claim, while joining two independent reasons with a causal connective can change their relationship.

Check combined edits for missing or duplicated definitions, qualifications, and references.

## Distinguish deletion from relocation

Distinguish information that serves no remaining purpose from information that remains necessary but need not occupy main-paper space.

Retain essential definitions, assumptions, evidence, and qualifications where readers need them. Move additional material needed for evaluation, reproduction, or implementation to appropriate supporting material under the allocation rules above. Preserve associated unresolved decisions and verification notes.

When the venue excludes a limitations or similar section from the main-paper budget, **consider** relocating extended qualifications there, provided the claims remaining in the main paper are still correctly bounded and independently interpretable.

Verify where consequential relocated material remains accessible. Report substantive omissions and relocations according to `verification.md`.

## Recover space from short paragraph endings

Once larger revisions have stabilized the layout, inspect the rendered manuscript for paragraphs whose final line contains only a few words.

**Consider** shortening such paragraphs by a small, meaning-preserving edit that eliminates the extra line. Recompile and repeat the inspection because edits can change line breaks.

Use this technique when it produces an actual layout benefit without reducing clarity. Avoid artificial spacing adjustments that undermine template compliance or readability.

## Verify the final space budget

Compile the combined revision and verify the occupied extent of the counted content relative to the applicable limit. Check other measurable venue requirements, such as abstract length, when relevant.

Report the achieved reduction, remaining space or overflow, consequential content changes, and any limitations of the measurement. A manuscript that just reaches the boundary has little tolerance for subsequent revisions.

If typesetting or reliable measurement is unavailable, report the limitation instead of claiming verified compliance. Use `verification.md` for scientific verification of the original and revised material. Successful page fitting does not establish semantic equivalence.

## Verify the assembled submission

The assembled submission **should** be reviewed with its figures, tables, captions, equations, references, and required supplementary material. Check consistency of terminology, quantities, sample sizes, labels, claims, and the paper's central takeaway. Use `verification.md` for the original-to-revised scientific comparison when an existing manuscript has been edited, and report unresolved policy or author decisions explicitly.

## Sources and applicability

- Verdecchia and Bogner (2025), *Notes On Writing Effective Empirical Software Engineering Papers: An Opinionated Primer*, Section 5.2 — shortening paragraphs with sparsely occupied final lines and caution about layout adjustments: https://arxiv.org/html/2506.11002v1

The source offers field-oriented writing advice, including some formatting suggestions that are not appropriate under every venue's rules. The measurement, combined-edit testing, and space-margin workflow above are practical editorial heuristics derived from revision experience, not a validated universal compression procedure. Apply the verified venue rules and the scientific safeguards in `SKILL.md`.
