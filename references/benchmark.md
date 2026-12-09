# Benchmarks and datasets: explain what the resource enables researchers to measure

A benchmark contribution **should** help readers understand what is being measured, how the measurement is operationalized, and what conclusions evaluations using the benchmark can support. A dataset contribution may instead provide observations or resources for multiple research purposes without prescribing a single evaluation protocol.

## Establish the purpose and composition

The opening **should** identify the phenomenon, capability, or research need the resource addresses, then explain its overall composition. Introduce components in an order that helps readers follow their subsequent descriptions and dependencies.

Distinguish information available to evaluated methods from reference information and procedures used for evaluation, including differences in access during development and testing. State overall scale and consequential properties, such as synthetic construction, early when they materially affect understanding of the resource.

## Make the measurement design understandable

Check whether readers can recover the relevant elements of the resource:

- Intended purpose, target phenomenon, and scope.
- Components and their relationships.
- Tasks, available inputs, and expected outputs.
- Reference outcomes, scoring criteria, or other evaluation procedures.
- Data sources, construction, distributions, and evaluation cases.
- Metrics and their interpretation.
- Data partitions and safeguards against leakage, contamination, or gaming.
- Scale, coverage, and representative examples.
- Differences from existing resources and their scientific significance.

Use `problem.md` for task formulation and construct validity, `experiments.md` for data quality, documentation, and evaluation design, and `related-work.md` for comparisons with existing resources. Refer to definitions established elsewhere rather than duplicating their full explanations. Apply only the elements relevant to the resource; a dataset need not define a benchmark.

## Describe the resource independently of the proposed approach

A benchmark normally defines an evaluation problem that multiple eligible approaches can address. Describe its components and procedures in terms of that problem rather than the internal operations of the proposed method. Anchor each explanation in task concepts already established, not in a particular solution's components.

For example, describe which development data are available for method selection rather than defining the data partition through the particular parameters tuned by one method. Disclose consequential method-dependent construction choices or evaluation assumptions when they exist.

Order the explanation by conceptual dependencies: introduce a component before another component whose definition depends on it. When both a benchmark and a method are contributions, **consider** presenting the benchmark before the method if this establishes the concepts and evaluation criteria needed to understand the approach without forward references.

Define metrics that constitute the benchmark as part of its specification when doing so clarifies the resource. Keep study-specific comparisons, additional analyses, and execution settings in the experimental setup.

## Allocate detail according to its scientific role

The main paper **should** retain enough information for readers to understand the resource, assess its measurement validity, and identify its contribution relative to existing resources. Detailed construction procedures, extended examples, documentation, and implementation specifications may be placed in supporting material in accordance with `submission.md`.

Do not defer information essential to interpreting the benchmark's purpose, assumptions, or evaluation claims merely to save space.

## Sources and applicability

- Raji et al. (2021), *AI and the Everything in the Whole Wide World Benchmark* — benchmark purpose, task representation, scope, and limits of generalization: https://arxiv.org/abs/2111.15366
- Bean et al. (2025), *Measuring What Matters: Construct Validity in Large Language Model Benchmarks* — alignment of phenomena, tasks, scoring metrics, and claims: https://proceedings.nips.cc/paper_files/paper/2025/hash/1967e0fc3aa6cbbace562f5cb8e3954e-Abstract-Datasets_and_Benchmarks_Track.html
- Reuel et al. (2024), *BetterBench: Assessing AI Benchmarks, Uncovering Issues, and Establishing Best Practices* — benchmark design, documentation, comparison, and quality safeguards: https://arxiv.org/abs/2411.12990
- Gebru et al. (2021), *Datasheets for Datasets* — dataset motivation, composition, collection, and intended use: https://doi.org/10.1145/3458723

These sources focus on AI or ML resources, with Bean et al. specifically addressing LLM benchmarks. Transfer their measurement and documentation principles where relevant to the research field. The checklist, explanation order, and distinction between resource specification and study-specific use above are editorial applications, not a prescribed manuscript structure or a complete benchmark-quality certification.
