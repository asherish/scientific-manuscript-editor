# Related work: establish an accurate comparison

Related Work helps readers judge **what prior research established, what remains unresolved, and how the present study relates to the closest alternatives**. It may appear in a separate section or be integrated into an Introduction or Discussion, depending on the paper's structure.

## Organize around scientific relationships

Give each literature-positioning passage a central purpose, such as establishing a research gap, explaining the basis for an approach, or showing how the present study extends existing evidence. A catalogue of related studies is not a sufficient purpose.

When organizing prior work, distinguish two useful dimensions of relevance:

- **Shared research problem:** Studies that share an objective, task, input, output, intermediate objective, assumption, or evaluation target. These comparisons help establish the contribution relative to the closest alternatives.
- **Shared methodological idea:** Studies that use related principles or techniques, possibly for different problems. These connections help explain the intellectual basis of the approach and how it has been adapted.

Check whether either dimension has been overlooked when it matters to the contribution. A method-centered review can miss studies that address the same problem through different techniques, while a problem-centered review can obscure important methodological foundations.

Retain detailed explanations of adopted techniques where readers need them, and cite their sources there. The Related Work discussion **should** focus on the relationship between those techniques and the present contribution.

Use multiple relevant sources when making claims about a research direction. One convenient paper rarely establishes the limits of an entire literature. Conversely, an extensive citation list is not evidence of a complete review: prioritize sources that allow readers to evaluate the actual scientific comparison. Verify descriptions against the cited works, including the conditions under which their findings hold.

## Develop comparisons rather than inventories

Each paragraph or paragraph group **should** communicate a meaningful relationship between the present study and a group of prior studies. A useful progression is shared problem or methodological idea → representative studies → consequential similarities or differences → significance for the present study.

Synthesize differences shared by multiple studies rather than repeating the same comparison for each citation. Where a common comparison dimension genuinely connects several groups, use it to develop a coherent section-level argument. Do not force distinct studies into a single contrast.

Check whether the scientific relevance of each cited study or group is apparent. Replace vague statements of similarity or difference with specific comparisons and their implications. Remove descriptive material that neither establishes necessary context nor supports the comparison.

When compressing the literature review, retain the comparisons needed to assess the central contribution. Additional comparisons may be moved to permitted supporting material under `submission.md`; verify that consequential attribution and citations remain intact.

## Position benchmarks and established protocols

Where the field has standard datasets, benchmarks, tasks, reference implementations, or evaluation protocols, explain which ones shape the comparison and why. State consequential differences in sampling, target definitions, labels, populations, input availability, or metrics before calling results comparable. Do not imply that every field has a canonical benchmark, or that a method must use one when it cannot answer the research question.

## Compare fairly with the closest alternatives

The closest alternatives deserve the most precise comparisons. First establish whether they address the same task under comparable inputs and assumptions. Then explain both similarities and the differences that matter to the research question. For example, two methods may share an evaluation dataset but receive different observations at prediction time; that difference matters before comparing their scores. Different architectures alone do not establish a new scientific contribution.

Do not claim that conventional methods uniformly fail, that no previous work exists, or that the present study is first without adequate evidence. When a literature gap is uncertain, state the limitation of the search or flag it for verification. In an Introduction, communicate only the comparison needed to motivate the research question; use this reference for a deeper positioning when appropriate.

## Use an evidence-based comparison matrix when useful

When several closely related approaches need systematic comparison, **consider** a matrix with **methods as columns** and scientifically relevant properties, task assumptions, or desiderata as rows. Choose features because they matter scientifically, not to make the proposed method look superior. Verify each entry against the underlying paper; represent unknown or incomparable properties honestly and include important disadvantages of the proposed approach.

When it aids scanning, **consider** placing the present method in the final column, as suggested by Faloutsos's *salesman matrix*; do not bias the comparison toward a favorable scorecard. Continue to cite relevant sources **wherever their ideas or methods are used**, including in the Method and Discussion; do not adopt MetaPaper's advice to avoid citations outside the survey.

## Sources and applicability

- Sharon Goldwater, *Writing research papers: content and organization* — section-level purpose, specific commonalities and differences, and their significance: https://homepages.inf.ed.ac.uk/sgwater/writing/content.html
- Verdecchia and Bogner (2025), *Notes On Writing Effective Empirical Software Engineering Papers: An Opinionated Primer*, Section 3.5 — comparison-centered literature positioning and synthesis of related studies: https://arxiv.org/html/2506.11002v1
- Webster and Watson (2002), *Analyzing the Past to Prepare for the Future: Writing a Literature Review* — synthesizing literature around concepts rather than a sequence of authors: https://aisel.aisnet.org/misq/vol26/iss2/3/
- Faloutsos, *MetaPaper v14* — comparison matrices as a reader aid; adapt its persuasive framing to neutral, source-verified comparisons: https://www.cs.cmu.edu/~christos/MetaPaper/faloutsos_MetaPaper_v14.pdf
- Peyton Jones, *How to Write a Great Research Paper* — fair acknowledgment of prior work: https://john.cs.olemiss.edu/~hcc/researchMethods/2016spr/notes/PeytonJones/Writing_paper_handout.pdf
- Ulmer et al. (2022), *Experimental Standards for Deep Learning in Natural Language Processing Research* — experimental comparisons and reporting standards relevant to benchmarks and prior systems: https://aclanthology.org/2022.findings-emnlp.196/

Goldwater and Verdecchia and Bogner offer educational writing guidance; the two dimensions of relevance and the paragraph progression above adapt their comparison-centered principles rather than prescribing a universal taxonomy or fixed paragraph template.

Ulmer et al. focuses on deep-learning NLP; adapt its benchmark guidance to the actual field. Faloutsos's matrix is a presentation heuristic, not a license to omit citations or to overstate comparative advantages.
