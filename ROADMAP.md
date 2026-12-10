# dddd - Research & Engineering Roadmap

> Discover concepts that improve the discovery of further concepts.

This roadmap translates the vision in [README.md](README.md) into an incremental, falsifiable research and engineering programme. It is organized by evidence gates, not calendar deadlines. All milestones are proposed; unchecked items do not assert the current repository's implementation state.

## 1. Research programme

The central hypothesis is that a system permitted to discover, evaluate and accumulate new conceptual representations can achieve higher out-of-sample problem-solving productivity than a system restricted to a fixed conceptual language under comparable resource budgets.

Three subordinate hypotheses establish the path toward a general framework:

| ID | Hypothesis | Evidence against it |
| --- | --- | --- |
| H1 | Discovered abstractions improve performance on unseen task families after construction cost is included. | Matched fixed-language or random-abstraction baselines perform equally well or better. |
| H2 | A persistent, evidence-bearing concept library improves subsequent discovery beyond independent search runs. | Library ablation shows no advantage, or maintenance and retrieval costs erase the gains. |
| H3 | Some discovery operators transfer across domains with different semantics and validators. | Transfer requires entirely new discovery mechanisms, or does not improve a target-domain baseline. |

These hypotheses are separable. H1 can hold without H2 or H3. Do not infer domain-general intelligence from one successful benchmark.

### Scope and sequence

| Milestone | Deliverable | Primary gate |
| --- | --- | --- |
| M0 | Domain contract and reproducible experiment specification | Baselines, tasks and validity criteria are explicit |
| M1 | Versioned executable concept IR and local runner | Concepts execute, preserve provenance and expose failure conditions |
| M2 | Finite-domain discovery MVP | Competing representations generated and independently evaluated end to end |
| M3 | Persistent library and evolutionary search | Controlled experiments quantify the marginal value of discovery and reuse |
| M4 | Software domain adapter | Representation changes evaluated against unseen requirements |
| M5 | Physical reservoir / nanonetwork adapter | Effective entities tested on held-out ensembles and interventions |
| M6 | Cross-domain discovery and meta-discovery | Transfer and learned search heuristics evaluated against non-transfer baselines |
| M7 | Distributed research infrastructure | Reproducible, auditable scaling beyond single-process experiments |

M2 is the minimum end-to-end prototype. M4 and M5 can proceed in parallel after the relevant M1–M3 interfaces stabilize. Nanonetworks are the primary scientific research environment; finite mathematics is proposed first to de-risk the shared engine with cheap, controlled verification.

A gate can be satisfied by a well-controlled negative result, but a research hypothesis is not thereby confirmed. If validity or implementation gates fail, repair them before scaling. If effectiveness gates fail, publish the result and revise or halt the relevant research branch.

## 2. M0 - Define the discovery problem

**Objective:** establish an unambiguous contract for what the engine generates and how claims are evaluated.

- [ ] Write an architecture decision record defining ontology, concept, representation, observation, operation, intervention, invariant, and evidence.
- [ ] Distinguish executable definitions, proposed hypotheses, formal results, empirical findings, and selection decisions.
- [ ] Define the domain adapter interface: input schemas, admissible actions, tasks, validators, evaluation metrics, and scope.
- [ ] Specify how ontologies map observations into entities and outcomes back into observable or verifiable quantities.
- [ ] Specify representation equivalence, information loss, and dependency handling; avoid assuming universal semantic equivalence is decidable.
- [ ] Select initial finite graph or finite-algebra tasks and a fixed primitive language.
- [ ] Define generation, validation, and holdout datasets or task families before search begins.
- [ ] Register budgets, comparison conditions, metric definitions, repeated-run design, stopping rules, and exclusion criteria.
- [ ] Document prior art, potential benchmark leakage, and expected failure modes.

**Gate:** a versioned experiment specification enables a fixed-representation baseline and one hand-designed alternative representation to be compared by an independent runner on the same tasks. Freeze the first benchmark before building the generator.

## 3. M1 - Executable concepts and reproducibility

**Objective:** establish the smallest useful ontology compiler and concept library without prematurely building a universal language.

### Concept intermediate representation (IR)

- [ ] Define typed concept IDs and immutable version references.
- [ ] Implement a finite, inspectable expression language with explicit types, schemas and semantics.
- [ ] Encode assumptions, invariants, relations, operations, applicability scopes and inter-concept dependencies.
- [ ] Represent mappings from domain observations or other concepts into a candidate representation.
- [ ] Define transformation records identifying operator, inputs, output, parameters and validation obligations.
- [ ] Separate semantic definitions from annotations, evidence and evaluation records.
- [ ] Add serialization, schema versioning, deterministic hashing of canonical artifacts and dependency validation.
- [ ] Detect invalid types, unresolved dependencies and cyclic definitions unless explicitly supported by semantics.
- [ ] Implement domain-specific interpreters or lowering backends; do not execute arbitrary generated code in the core process.

### Candidate lifecycle and evidence

```text
proposed → well-formed → executable → evaluated → supported within scope
    │           │           │            │                  │
    └───────────┴───────────┴────────────┴──→ rejected       └──→ contradicted / superseded
```

The lifecycle is a proposed model, not a total ordering of scientific truth. A valid executable concept can be unsupported; a well-formed hypothesis may not yet be executable. A timeout or inconclusive test is not a counterexample. Evidence and validation status belong to a concept version and task scope.

- [ ] Record validation method, evaluator version, inputs, environment, outcomes and uncertainty.
- [ ] Store counterexamples, failed candidates, timeouts and inconclusive runs separately.
- [ ] Make accepted claims traceable to executable artifacts or explicit evidence references.
- [ ] Provide reproducible run manifests with seeds, budgets, dependency versions and artifact digests.
- [ ] Implement bounded execution: time, memory, CPU, disk, search steps and network restrictions as appropriate.
- [ ] Add unit tests, property tests and small exhaustive tests for IR semantics and evaluator behaviour.

**Gate:** a hand-authored concept can be parsed, validated, evaluated, persisted, retrieved and independently re-evaluated. Invalid concepts are rejected with recorded reasons. Deterministic tasks replay identically; stochastic evaluations reproduce the defined statistical protocol.

## 4. M2 - First ontology-discovery MVP: finite mathematics

**Objective:** test whether the search space of concepts can itself be searched productively.

### Initial domain

Use finite graphs as the first candidate domain. Start from vertices, edges, sets, adjacency and basic logical operations. Select task families involving recurring relational structures, invariants, equivalence classes or graph decompositions. Use explicit finite scopes so exhaustive checks are possible where tractable.

Start with a small expression grammar. Avoid hard-coding the target abstraction into the generator. Exhaustive finite validation is evidence only for the tested finite scope; general mathematical claims require a sound proof.

### Discovery engine

- [ ] Implement deterministic baseline task search using the primitive language.
- [ ] Implement typed candidate transformations: composition, abstraction, specialization, quotienting, reification and aggregation.
- [ ] Add structural canonicalization and duplicate detection for supported fragments; treat unknown semantic equivalence as unresolved.
- [ ] Generate definitions and candidate conjectures from recurring patterns or proof substructures.
- [ ] Add constructive search for derived properties and adversarial search for small countermodels.
- [ ] Count the cost of each definition, its supporting lemmas, and its discovery and validation.
- [ ] Persist lineage and complete candidate outcome records.
- [ ] Implement a local CLI or equivalent runner for an end-to-end experiment.

### Benchmark A - Definition invention versus fixed-language search

| Condition | Capability |
| --- | --- |
| A | Fixed-language proof or task search |
| B | Search with reusable lemma invention, but no new definitions |
| C | Search with candidate definition invention and supporting results |
| D | Evolutionary ontology search with persistent concept reuse (completed in M3) |
| Control R | Random admissible definitions under the same grammar and budget |
| Control H | Human-designed abstractions, with their supporting costs reported separately |

Keep the underlying axioms, task distribution, available observations and proof/evaluation rules consistent across conditions. New definitions must be conservative over the agreed foundations where required; any extension of the axioms is a different experimental condition.

**Primary outcome:** held-out verified task-solving rate under a fixed total resource budget. Secondary outcomes: total compute and wall time, proof cost including supporting machinery, concept reuse, construction cost, candidate validity rate and failure distribution. Report each separately rather than aggregating prematurely.

For a theorem family with original proofs $\pi_i$ and discovered definition machinery $D$:

$$
L_{\mathrm{old}}=\sum_i \ell(\pi_i),\qquad
L_{\mathrm{new}}=\ell(D)+\sum_i \ell(\pi_i\mid D).
$$

Use a common accounting convention, including dependencies, supporting proofs and shared lemmas without double-counting. Report proof/description cost separately from search compute. Lock the task families used to assess generalization; do not allow the candidate generator to inspect holdout answers or proofs.

**MVP gate:** conditions A–C and control R execute against a frozen benchmark, producing reproducible candidate traces and independently verified outcomes. Report positive, null and negative effects. Establish baseline correctness and evaluate H1 before interpreting a higher-complexity engine as an improvement.

## 5. M3 - Persistent conceptual libraries and evolutionary search

**Objective:** test whether cumulative conceptual infrastructure provides measurable benefits beyond isolated discovery runs.

- [ ] Implement population-based candidate search, mutation, recombination and selection with explicit budgets.
- [ ] Maintain diversity of candidate representations and scope-specific alternatives; do not optimize one universal ontology score.
- [ ] Gate candidates on hard correctness and domain constraints before applying Pareto selection.
- [ ] Implement versioned library retrieval, dependency resolution and reuse of verified lemmas or concepts.
- [ ] Add optional LLM candidate proposals constrained to the same IR and checked by the same validators.
- [ ] Record model identifiers, prompts, outputs, seeds where available, token usage and actual cost; distinguish replay from exact regeneration of non-deterministic model outputs.
- [ ] Compare heuristic, random, symbolic and learned proposal distributions with matched budgets.
- [ ] Add formal verification adapters (e.g., Lean or SMT solvers) as required by target tasks; retain soundness and trust-boundary checks.
- [ ] Measure library growth, retrieval overhead, redundancy and cross-task concept reuse.
- [ ] Establish policy for superseding, invalidating and re-evaluating dependent concepts when assumptions change.

### Benchmark B - Cumulative discovery

Compare condition D from Benchmark A to C (fresh library per run), fixed-library and retrieval-only controls, and D with discovered concepts removed. Include a matched-budget replay of selected candidates without evolutionary selection to isolate the contribution of the search policy where feasible.

Use sequential task batches with no access to future holdouts. Evaluate the cumulative cost of building and maintaining the library as well as subsequent search savings. Analyze multiple independent seeds and task-family splits.

**Gate:** an ablation report quantifies whether persistent concepts and evolutionary selection improve held-out productivity. If library reuse fails to cover construction and maintenance costs, investigate retrieval, redundancy, or poor abstraction selection before adding distributed workers.

## 6. M4 - Software and product-domain discovery

**Objective:** demonstrate that the same concept, transformation and validation contracts can operate outside mathematics.

### Benchmark C - Knowledge-acquisition architecture

Construct two or more implementations of a small information retrieval and aggregation system, holding initial functional requirements and external observable behaviour constant.

- [ ] Establish a conventional ontology: website, page, article, feed, record, crawl job.
- [ ] Establish a competing ontology: information source, observation, claim, provenance, state transition, transformation.
- [ ] Extract signals of representational inadequacy from code, tests, traces and change requests: repeated cases, nullable fields, redundant transformations, state synchronization and cross-service orchestration.
- [ ] Generate model changes through reification, decomposition, composition and temporalization.
- [ ] Lower selected conceptual changes into executable schemas, types, interfaces or reference implementations.
- [ ] Introduce unseen requirements such as temporal change detection, contradiction tracking or provenance queries; keep requirements unavailable during discovery and freeze them before evaluation.
- [ ] Compare against the original architecture, ordinary refactoring and a human-designed model using comparable implementation effort.
- [ ] Evaluate invariant preservation, regression tests, implementation and migration cost, change surface, runtime/resource regressions, and reuse across withheld workflows.

Predefine architectural complexity measures and report their limitations. Lines of code alone do not establish better design. Count migration, added abstraction and maintenance overhead; prevent candidates from bypassing tests or silently reducing functionality.

**Gate:** at least one candidate ontology can be executed and compared against baseline implementations on the same conformance suite and withheld feature set. Document whether representation change improves practical change economics and which workflows it makes easier or harder to express.

## 7. M5 - Nanonetwork Ontology Discovery Engine

**Objective:** identify and test effective computational entities in self-assembled, nonlinear, stateful physical networks rather than assuming microscopic particles are the only meaningful entities.

### M5.1 - Reference simulations and observations

- [ ] Build or integrate a reference simulator of a network of particles and stateful junctions with explicit physical assumptions.
- [ ] Define units, boundary conditions, electrode geometry, stimulus protocol, temperature assumptions, conductance laws and state-evolution rules.
- [ ] Verify simple circuits analytically; test Kirchhoff residuals, conservation properties where applicable, solver convergence and numerical stability.
- [ ] Generate ensembles varying network geometry, density, junction kinetics, electrode placement and material parameters.
- [ ] Record node potentials, edge currents, internal junction states, switching events and observable electrode outputs where available.
- [ ] Track seeds, physical parameters, solver tolerances, input protocols and trajectory provenance.
- [ ] Separate simulator-only microscopic access from experimentally observable signals; evaluate them as distinct information regimes.
- [ ] Freeze ensemble-level train/validation/test splits; avoid leakage from time windows of the same realization across splits.

A candidate phenomenological junction model is $I_e=g_e(w_e)V_e$ with $\dot w_e=f_e(w_e,V_e,T_e)$. For a tunnelling model, $g_e=g_{0,e}\exp(-\beta_e d_e)$, with $\beta_e$ in inverse-length units. These are model templates, not a claim that one model captures every relevant nanoscale mechanism.

### M5.2 - Candidate organizational and computational ontologies

- [ ] Generate candidates across material, junction, graph, topological, dynamical, event, informational, functional and organizational levels.
- [ ] Discover motifs, conductive pathways, switching-event clusters, relaxation modes, collective variables and predictive states.
- [ ] Define functional entities by reproducible responses to specified families of stimulation histories, not merely geometric similarity.
- [ ] Explore leaky integrators, delays, nonlinear mixers, history-dependent thresholds, contextual gates, sequence detectors and distributed memory as candidate classes.
- [ ] Test whether proposed motifs can be independently identified and composed; explicitly model overlap and interaction if separability fails.
- [ ] Apply quotienting, aggregation, temporalization, coarse-graining and causal abstraction to construct competing ontologies.
- [ ] Discover reduced dynamics $z=\phi(x)$, $\dot z\approx G(z,u)$ and test closure, multi-step rollout stability and relevant observability under specified inputs.
- [ ] Compare predictive equivalence of histories under admissible future stimulation; do not infer equivalence for untested protocols.

### M5.3 - First physics experiment: electrical leverage and memory

For a connected passive linear resistive network with positive conductances, nonzero applied terminal voltage $V_{\mathrm{app}}$ and effective conductance $G_{\mathrm{eff}}>0$, consider:

$$
\frac{\partial G_{\mathrm{eff}}}{\partial g_e}
=\left(\frac{\Delta V_e}{V_{\mathrm{app}}}\right)^2,\qquad
\lambda_e=\frac{g_e}{G_{\mathrm{eff}}}
\frac{\partial G_{\mathrm{eff}}}{\partial g_e}.
$$

Under these assumptions $\lambda_e$ is dimensionless and equals the edge's fraction of total dissipated electrical power. Verify the identity numerically by finite differences and check $\sum_e\lambda_e=1$ within numerical tolerance. This identity does not establish nonlinear memory mechanisms.

Construct a candidate leverage-weighted relaxation spectrum:

$$
\rho(s)=\sum_e\lambda_e\,\delta(s-\log(\tau_e/\tau_0)),
\qquad s=\log(\tau/\tau_0),
$$

where $\tau_0>0$ is a reference time and $\tau_e>0$ is a defined relaxation time under a specified regime. State-dependent conductances require a declared snapshot or linearization protocol and a separate justification of what leverage means in that regime. The static identity applies to the frozen linear network, not automatically to the differential response of a switching network.

- [ ] Specify how junction relaxation times are assigned or estimated and how state dependence is handled.
- [ ] Compare leverage-weighted, uniform-weighted, shuffled-weight and conventional graph-statistic descriptors under the same accessible information and model budgets.
- [ ] Predict held-out memory curves and nonlinear information-processing capacities using a predeclared readout and stimulation protocol.
- [ ] Perturb high-leverage, low-leverage and matched random junctions; compare predicted and actual response changes.
- [ ] Match or control conductance, kinetics, electrode proximity and relevant topology when feasible.
- [ ] Test whether the descriptor transfers across independent network realizations and stimulus regimes.
- [ ] Report failure under strongly coupled, nonlinear, history-dependent or unobservable regimes rather than expanding scope after seeing test data.

**Falsification:** the weighted descriptor fails to improve held-out prediction against matched alternatives, or its intervention predictions fail under the claimed conditions. It may remain a valid electrical quantity without being a useful memory descriptor.

### M5.4 - Scientific benchmark suite

| Hypothesis | Test | Comparison |
| --- | --- | --- |
| Functional motifs explain reservoir performance | Predict held-out capacity measures | Static graph statistics; learned features |
| Electrical leverage captures relevant memory structure | Predict memory curves and perturbation effects | Uniform/shuffled weighting; conventional features |
| Entities transfer across realizations | Discover in one ensemble, evaluate on another | In-domain and transfer-free models |
| Effective dynamics reduce simulation cost | Compare rollout error and runtime at matched fidelity | Full simulator; PCA/state-space reductions; SINDy/Koopman methods |
| Functional entities have intervention-relevant meaning | Perturb candidate structures and predict responses | Matched random and competing structural interventions |
| Ontology search adds value beyond ordinary feature engineering | Compare discovery strategies under matched budgets | Handcrafted features; representation learning; GNNs |

Use appropriate domain measures, including information-processing capacity, task-level performance, intervention error, closure error, transfer, computational cost and complexity. Specify estimator bias, finite-sample effects, readout training, and measurement uncertainty. Compare models at comparable input information and resource budgets; the full microscopic simulator is a reference, not a claim of perfect physical truth.

**Simulation gate:** release a reproducible benchmark with independent ensembles, matched controls and a report of all primary outcomes. A candidate ontology may be useful for prediction yet fail as a causal or mechanistic explanation.

**Physical validation gate:** when independent experimental data and apparatus are available, test surviving mechanisms on real devices with preregistered predictions, measurement uncertainty and controlled perturbations where feasible. Until then, findings remain simulation evidence, not validated physical mechanisms.

## 8. M6 - Cross-domain discovery and meta-discovery

**Objective:** establish which mechanisms of concept formation are reusable across different domains.

- [ ] Compare transformation histories from mathematics, software and physics to identify productive operator classes and failure regimes.
- [ ] Implement explicit structural analogy mappings with source/target assumptions and preserved relations.
- [ ] Transfer discovery operators and search heuristics, not just domain labels or natural-language metaphors.
- [ ] Test transfer on a target domain never used to tune the transferred operator policy.
- [ ] Compare transferred heuristics with target-only search, random transfer and equal-budget independent learning.
- [ ] Learn proposal distributions or operator-selection policies from historical evaluations while preventing holdout feedback leakage.
- [ ] Test improvements with a fixed LLM or no LLM, separating library/heuristic gains from model upgrades.
- [ ] Prototype a business adapter with explicit operational constraints, observable outcomes and intervention costs; treat structural market analogies as hypotheses requiring customer and commercial validation.
- [ ] Explore additional scientific adapters only when measurement and validation contracts are tractable.

**Gate:** provide controlled evidence of whether reusable operator knowledge reduces cost or improves outcomes on unseen target tasks. Mere compatibility with a shared schema is not evidence of successful transfer.

## 9. M7 - Distributed and self-organizing discovery infrastructure

**Objective:** scale validated discovery mechanisms into a reproducible, collaborative research system.

- [ ] Introduce content-addressed experiment artifacts and a dependency-aware scheduler.
- [ ] Support parallel candidate generation, constructive exploration, adversarial search and evaluator workers.
- [ ] Define idempotent jobs, resource budgets, cancellation, retries and failure propagation.
- [ ] Maintain provenance across workers and independent concept contributions.
- [ ] Explore decentralized search niches, recombination and horizontal transfer of concepts through a shared library.
- [ ] Evaluate centralized versus decentralized search at matched resources; quantify communication and coordination overhead.
- [ ] Provide visualization for ontology graphs, concept lineage, scope, counterexamples, candidate populations and Pareto fronts.
- [ ] Add human review and permissions for externally consequential actions, private datasets and physical experiments.
- [ ] Export reproducible research artifacts: manifests, code, data references, evaluator versions, metrics, uncertainty and negative results.

**Gate:** replay a distributed experiment independently and demonstrate resource-accounted scaling. Publish any coordination overhead, reproducibility limits or adverse selection effects. Distributed search and recursive self-improvement remain research questions, not assumed outcomes.

## 10. Proposed technical structure

The following structure is a starting design, not a description of existing files. Keep the first implementation local and small; split modules into separate crates or packages only when the interfaces justify it.

```text
dddd/
├── README.md
├── ROADMAP.md
├── docs/                 # Design decisions, semantics and research protocols
├── core/                 # Concept IR, dependencies, lineage and evidence
├── discovery/            # Operators, proposal policies and selection
├── validation/           # Evaluator contracts, proof and test integration
├── library/              # Versioned concepts and experiment artifacts
├── runtime/              # Local runner, budgets and reproducibility
├── domains/
│   ├── finite_math/      # Initial controlled discovery environment
│   ├── software/        # Executable domain-model comparisons
│   └── nanonetworks/     # Physical simulation and effective-model discovery
├── benchmarks/          # Frozen tasks, splits, baselines and metrics
└── experiments/         # Reproducible configurations and result manifests
```

| Layer | Candidate technology / approach |
| --- | --- |
| Core IR and runtime | Rust, typed expression language, property testing |
| Scientific experimentation | Python scientific tooling, Rust for performance-sensitive simulation |
| Formal validation | Finite-model checking; Lean or SMT when justified |
| Storage | Local structured files initially; Arrow/Parquet or Zarr for large trajectory data |
| Analysis | NumPy, Polars, DuckDB |
| Structure and dynamics | Graph mining, spectral methods, state-space models, SINDy, Koopman methods |
| Symbolic discovery | Expression rewriting, program synthesis, PySR where applicable |
| Proposal generation | Heuristics, evolutionary search, optional LLM providers |
| Scheduling and visualization | Local runner initially; experiment DAGs, network graphs and phase-space views later |

Treat every technology choice as provisional. Avoid a distributed service mesh, a custom graph database, a universal theorem-proving language or a provider-specific agent framework before the first benchmark needs it.

## 11. Proposed interface boundaries

These signatures express responsibilities, not an implemented API. Exact types and serialization remain M0–M1 decisions.

```text
DomainAdapter
  observe(source) -> ObservationSet
  validate(concept, scope) -> ValidationReport
  evaluate(ontology, task, budget) -> EvaluationRecord
  intervene(state, action, budget) -> Outcome  # optional capability

DiscoveryOperator
  applicable(ontology, context) -> Applicability
  propose(ontology, context, budget) -> CandidateSet

DiscoveryEngine
  discover(domain, problem, library, budget) -> DiscoveryRun

ConceptLibrary
  store(candidate, lineage, evidence) -> VersionedRef
  retrieve(query, scope) -> CandidateSet
```

Domain adapters must specify which capabilities and validation mechanisms actually exist. A proof obligation and an empirical prediction cannot be treated as interchangeable forms of evidence. Store evaluation records separately for each scope, domain and version.

A minimal future run manifest should include:

```yaml
experiment: finite_graph_definition_discovery
protocol_version: 0.1.0
condition: definition_invention
seed: 0
domain_version: <version>
task_split_digest: <digest>
initial_library_digest: <digest>
operator_set_digest: <digest>
evaluator_version: <version>
budget:
  wall_time_seconds: 600
  max_candidates: 1000
metrics:
  - heldout_verified_solve_rate
  - construction_cost
  - total_search_cost
```

The values are illustrative placeholders, not approved benchmark limits. Record actual resource use; equal candidate counts are not necessarily equal compute costs. Set final budgets and applicable metrics before running comparative evaluations.

## 12. Evaluation and scientific discipline

Every benchmark should answer the question: **what additional capability does representation discovery provide beyond simpler alternatives?**

- Use matched task access, computational budgets and evaluation rules; separately report model calls, tokens, CPU/GPU resources, wall time and financial cost where applicable.
- Report construction, validation, migration, retrieval and maintenance costs, not merely amortized downstream performance.
- Separate training, search validation, final holdout and external replication data; freeze final holdouts and use new holdouts for subsequent tuned iterations.
- Use multiple independent runs and appropriate uncertainty estimates; treat correlated trajectories and tasks as correlated rather than independent samples.
- Specify meaningful effect sizes and comparison procedures before experiments. Report null results, missing evaluations, timeouts and uncertainty, not only successful candidates.
- Require formal validity for mathematical claims; require operational definition, prediction and intervention tests appropriate to empirical mechanism claims.
- Prefer metric vectors and Pareto fronts; report any normalization, weighting or selection policy used.
- Include ablations that remove newly introduced concepts, library access, transferred heuristics or selected discovery operators.
- Distinguish previously known abstractions rediscovered by the system from candidate novel concepts. Novelty requires a literature and prior-art check.

### Main risks

| Risk | Mitigation / falsification strategy |
| --- | --- |
| Combinatorial explosion | Typed grammars, bounded search, canonicalization, explicit budgets and diversity-aware pruning |
| Ontological underdetermination | Preserve alternatives, specify scope, seek discriminating tests and interventions |
| Memorization disguised as abstraction | Count definitions and dependencies; hold out entire task families |
| Evaluator exploitation | Independent validators, locked holdouts, adversarial tests and transparent accounting |
| False causal interpretations | Intervention fidelity tests and competing explanations; acknowledge non-identifiability |
| Simulator artifacts | Numerical verification, alternate assumptions and independent physical data |
| Library bloat | Dependency-aware deduplication, retrieval-cost analysis, pruning and ablation |
| LLM-generated invalid concepts | Constrained IR, untrusted candidate inputs and domain-specific validation |
| Premature domain generalization | Require adapter-level evidence and cross-domain transfer tests |
| Recursive discovery stagnation | Compare against fixed libraries and independent search; halt unproductive growth |

## 13. Initial backlog and decisions

The first implementation slice should be deliberately narrow:

1. Define the domain adapter and candidate/evidence contracts.
2. Choose and freeze a small finite-graph benchmark with a primitive language and held-out tasks.
3. Implement a typed expression IR, deterministic interpreter and versioned artifact format.
4. Implement fixed-language search and an independent evaluator.
5. Add two or three transformations (e.g., composition, quotienting and reification), structural deduplication, and candidate lineage.
6. Run fixed-language, lemma-only, definition-invention and random-definition conditions.
7. Publish the comparison, failures and implementation lessons before expanding to population search or new domains.

Open decisions requiring maintainer review:

- Initial Rust/Python division of responsibilities, project layout, package naming and toolchain.
- First finite task families, grammar, proof/evaluation semantics, effect sizes and compute budget.
- Representation of continuous, symbolic and hybrid concepts without over-generalizing the first IR.
- Artifact storage and versioning format; acceptable reproducibility constraints for external model providers.
- Availability of reference nanonetwork simulators, independent physical data and experimental resources.
- License, contribution policy, repository governance, dataset rights and release criteria.

## 14. Long-term success criterion

The project succeeds as a research programme if it can show, under controlled conditions, that constructing and accumulating useful conceptual systems measurably improves the ability to solve problems, generate hypotheses, or design interventions that were not used to construct those systems.

A stronger result would establish that the accumulated mechanisms of concept formation improve subsequent discovery in multiple domains. That is a separate, more demanding hypothesis.

The measure of progress is not how many ontologies an agent generates. It is how much independently validated work the resulting conceptual machinery makes possible, at what cost, and under what conditions.
