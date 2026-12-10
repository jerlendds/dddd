# dddd - Domain Driven Design Discovery

**Discover better ways to represent a domain, not just better solutions within an existing representation.**

`dddd` is a proposed general-purpose framework for ontology discovery, automated concept formation, representation search, and executable theory construction. It treats the conceptual machinery used to understand and act on a domain as a variable that can itself be discovered, designed, tested, and evolved.

The objective is to discover entities, relationships, boundaries, invariants, operators, mechanisms, and abstractions that make previously difficult problems easier to solve, expose previously inaccessible possibilities, or make entirely new classes of problems expressible.

> Rather than using AI primarily as a problem solver, use it to construct reusable problem-solving languages.

**Status:** research and design stage. This document describes the intended framework, not a claim of implemented functionality or validated results. See [ROADMAP.md](ROADMAP.md) for the proposed implementation sequence and experimental gates.

## 1. What is Domain Driven Design Discovery?

Conventional optimization takes a representation of a problem as given and searches for a solution. Domain Driven Design Discovery (DDDD) searches over the representation itself, as well as the solutions it makes possible.

| Mode | What is searched? | Typical output |
| --- | --- | --- |
| Solution search | Solutions in a given conceptual system | Implementation, proof, decision, design |
| Hypothesis search | Relationships and propositions in that system | Hypothesis, conjecture, model |
| Ontology discovery | The conceptual system itself | New entity, operator, definition, coordinate system, mechanism |
| Meta-discovery | Mechanisms for generating conceptual systems | Reusable discovery operator, search heuristic, theory-construction method |

An **ontology**, in this project, is a domain's working conceptual system: what counts as an entity, how entities relate, what can change, what remains invariant, what operations are meaningful, and how these constructions connect to observations, actions and consequences.

This is not ontology engineering in the narrow sense of maintaining a taxonomy or knowledge graph. A concept may be a type, mathematical definition, executable operator, predictive equivalence class, dynamical state variable, causal abstraction, or experimentally identifiable organizational unit.

Discovery is not simply naming things differently. A useful representation must change what can be inferred, predicted, constructed, controlled, or decided, or reduce the cost of doing so.

### Relationship to Domain-Driven Design (DDD)

DDDD borrows the insight that the quality of a domain model matters. It is not a framework for applying aggregates, repositories, entities, value objects, or other tactical DDD patterns.

| Conventional DDD | DDDD |
| --- | --- |
| Domain modelling through collaboration, language and iterative refinement | Systematic generation and evaluation of competing conceptual systems |
| Bounded contexts and explicit model boundaries | Boundaries themselves become discoverable variables |
| Models guide software design | Models may guide software, business, mathematics, scientific inquiry or engineering |
| Domain insight informs implementation | Experiments, proofs, implementations and outcomes feed back into domain-model discovery |
| Multiple context-specific models can coexist | Multiple representations coexist, with explicit mappings, scope and comparative evidence |

Traditional DDD already recognizes that models evolve. The distinguishing ambition of `dddd` is to make representation evolution an explicit computational search and experimental process, rather than prescribing a new collection of application architecture patterns.

## 2. Why search for representations?

The difficulty of a problem depends on the conceptual machinery available to solve it. A new abstraction may compress many implementations or proofs, reveal a hidden structural equivalence, provide better coordinates for a dynamical system, or expose a previously unrecognized intervention.

| Domain | Conventional objective | Ontological discovery objective |
| --- | --- | --- |
| Software | Implement requirements | Discover composable computational primitives and domain models |
| Product design | Add features | Discover primitives that generate families of useful workflows |
| Business | Optimize existing operations | Discover new units of value, demand, coordination and exchange |
| Mathematics | Prove a conjecture | Discover definitions, invariants and structures that make families of proofs accessible |
| Physics | Estimate parameters or equations | Discover effective degrees of freedom and mechanisms |
| Self-organization | Describe microscopic interactions | Discover persistent, adaptive or functional organizational units |
| Reservoir computing | Optimize benchmark performance | Discover physical structures responsible for information-processing capacity |
| STEM research | Test hypotheses | Discover the concepts that generate better hypotheses and theories |

The representation does not necessarily add new information to the underlying system. It may reorganize that information into a more computationally, empirically or operationally accessible form. Different representations may be valuable for different tasks; there need not be a single correct ontology.

## 3. Examples

### Software: from a crawler to a knowledge-acquisition system

Consider two conceptual systems for the same evolving product:

```text
Website | Page | Article | Feed | Record | Crawl job

Information source | Observation | Claim | Provenance
State transition   | Transformation
```

The first is organized around retrieval. The second makes temporal observations, claims, provenance and transformations first-class concepts. Change detection, contradiction tracking, entity resolution and event reconstruction become more natural capabilities.

A candidate ontology should be tested by implementing representative workflows in both models and comparing invariant preservation, change cost, complexity, migration cost and performance on requirements withheld during discovery. Merely renaming `Article` to `Claim` proves nothing.

### Business: from customer categories to operational constraints

An organization may classify customers by industry while their actual common need is coordinating uncertain dependencies under resource, evidence and timing constraints. A different unit of analysis may expose opportunities for shared infrastructure across otherwise unrelated markets.

Candidate models should be evaluated through decision quality, demand validation, willingness to pay, integration costs and operational outcomes. Structural analogy alone is not evidence of a viable market.

### Mathematics: from proof search to definition invention

A theorem prover searches within a mathematical language. A discovery system also proposes new definitions, supporting lemmas and transformations of that language. Galois theory illustrates the kind of conceptual move of interest: replacing direct reasoning about polynomial roots with reasoning about symmetries of a splitting field.

The cost of introducing a definition and proving supporting results must be counted. Test the abstraction on unseen theorem families; a definition encoding the desired answers is memorization, not productive abstraction. Formal soundness is a non-negotiable constraint.

### Physics: from nanoparticles to effective computational entities

A self-assembled nanoparticle network may be described through particles, junctions and microscopic states. A competing representation could describe history-dependent conductive motifs, collective relaxation modes, switching avalanches, or predictive states.

A candidate functional entity can be defined by its response to an admissible family of input histories rather than solely by its geometry. Two structurally different motifs might belong to the same functional class if their responses are sufficiently equivalent within a stated scope.

The research question is whether such entities explain, predict or enable control of reservoir behaviour more effectively or economically than existing representations. Their existence, separability and transferability are hypotheses, not assumptions.

## 4. Framework architecture

The proposed architecture separates domain-specific semantics and validation from shared mechanisms for representation search.

```mermaid
flowchart TD
    D[Domain adapters] --> E[Observations and constraints]
    E --> G[Candidate ontology generation]
    L[Versioned concept and operator library] --> G
    G --> I[Executable concept IR]
    I --> C[Constructive exploration]
    I --> A[Adversarial exploration]
    C --> V[Domain validation and experiments]
    A --> V
    V --> S[Multi-objective selection]
    S --> L
    V --> E
    S --> R[Reports, predictions, designs and counterexamples]
```

The **ontology compiler** is the intended bridge between candidate conceptual systems and executable, testable artifacts. It lowers concept definitions into representations a domain adapter can interpret, compile, simulate, prove, query or otherwise evaluate. It does not make an arbitrary natural-language statement executable merely by assigning it a name.

| Component | Responsibility |
| --- | --- |
| Domain adapters | Define observations, tasks, constraints, interventions, evaluation and applicable semantics |
| Structural extraction | Identify recurring substructures, relations, invariants, dynamics and candidate equivalences |
| Candidate generation | Propose representations via symbolic synthesis, graph rewriting, learned representations, LLMs and human contributions |
| Concept IR | Encode typed definitions, dependencies, mappings, scopes, operators, invariants and validation obligations |
| Constructive exploration | Derive consequences, solve tasks, generate designs, conjectures and experiments |
| Adversarial exploration | Seek contradictions, failure conditions, non-identifiability, counterexamples and competing explanations |
| Validation | Execute tests, formal checks, simulations, interventions or other domain-appropriate evaluations |
| Selection | Compare admissible candidates on utility, complexity, transfer, robustness and cost |
| Concept library | Persist candidate versions, evidence, negative results, reusable concepts and discovery lineage |
| Experiment engine | Schedule, reproduce and compare evaluations under explicit budgets |

The LLM, where used, is a proposal mechanism. It is not the authority deciding whether a concept is mathematically true, physically real, or economically useful.

## 5. Concept representation

A concept should have an operational definition and an explicit scope. It may be symbolic, continuous, relational, executable, or hybrid. Not every useful scientific hypothesis is immediately executable, but non-executable proposals should remain distinguishable from evaluated concepts.

The following is a **proposed logical schema**, expressed as Rust-like pseudocode. It is not an existing API.

```rust
struct Concept {
    id: ConceptId,
    version: Version,
    parents: Vec<ConceptRef>,
    definition: Expression,
    input_schema: Schema,
    output_schema: Schema,
    assumptions: Vec<Constraint>,
    invariants: Vec<Constraint>,
    scope: ApplicabilityDomain,
    operators: Vec<Operator>,
    relations: Vec<Relation>,
    predictions: Vec<Prediction>,
    evidence: Vec<EvidenceRef>,
    counterexamples: Vec<CounterexampleRef>,
    lineage: Vec<TransformationRef>,
    evaluation: Vec<EvaluationRef>,
}
```

An ontology is a versioned collection of concepts, their dependencies, semantics, constraints and mappings. Mappings may connect raw observations to discovered entities, or one representation to another. They need not be invertible; information loss and preserved properties should be explicit.

Concept identity, provenance and evidence are distinct from conceptual validity. A persistent ID does not certify correctness. Concepts can be proposed, executable, evaluated, supported within scope, contradicted or superseded. Negative results remain part of the library.

### Discovery operators

| Operator | Transformation |
| --- | --- |
| Abstraction / specialization | Remove or introduce assumptions |
| Quotient / canonicalization | Identify equivalent states or redundant structures |
| Aggregation / decomposition | Combine interacting entities or split overloaded concepts |
| Reification | Turn a relationship, process or event into an entity |
| Coarse-graining | Construct effective variables from microscopic state |
| Dualization / representation change | Exchange perspectives or change coordinates |
| Composition / parameterization | Build larger operators or families of mechanisms |
| Temporalization | Introduce history, transitions and temporal dependence |
| Boundary revision | Change system boundaries and the division between internal and external state |
| Causal abstraction | Preserve specified intervention-relevant behaviour |
| Generative abstraction | Represent families through construction rules |
| Analogy transfer | Transport a structural pattern across domains |
| Mathematical construction | Categorification, completion, localization, internalization, gluing or deformation |

Each operator should declare its preconditions, transformation, preserved or relaxed properties, and validation obligations. Candidate generation can use a mixture of heuristic search, evolutionary variation, symbolic methods and learned proposal distributions.

## 6. The discovery loop

1. Establish the domain, observation model, available interventions, baseline representations, tasks and evaluation budget.
2. Identify failures, recurring structures, costly reasoning, unexplained behaviour and opportunities for abstraction.
3. Generate competing ontologies by applying discovery operators or proposing new operational definitions.
4. Lower candidates into executable representations where possible; check semantics, invariants and feasibility.
5. Derive consequences and challenge candidates through tests, proofs, simulations, counterexamples and interventions.
6. Compare against baselines and alternative representations using held-out tasks and appropriately scoped metrics.
7. Retain supported candidates, trade-offs, failure conditions and lineage. Recombine or revise them in later discovery cycles.

An important long-term feedback loop is to learn which discovery operators generate useful concepts in which circumstances. The library then improves not only the available concepts but potentially the process of concept formation itself.

## 7. Evaluation: what makes an ontology better?

Let $X$ be observations or underlying states, $A$ admissible interventions, $Y$ outcomes, $\mathcal O$ a candidate ontology, $\phi_{\mathcal O}$ its observation-to-representation mapping, and $M$ a model expressed within it. An illustrative objective is:

$$
\mathcal L(\mathcal O,M) = L(\mathcal O) + L(M\mid\mathcal O)
+ \lambda_p E_{\mathrm{pred}} + \lambda_i E_{\mathrm{int}}
+ \lambda_t E_{\mathrm{transfer}} + \lambda_c C_{\mathrm{compute}}.
$$

The description costs include the machinery needed to construct and use the representation; prediction, intervention and transfer errors must be measured on appropriate tasks. The weights must account for units and scale. This is an illustrative domain-dependent objective, not a universal fitness law. Prefer reporting a vector of metrics and Pareto trade-offs over hiding them in a single score.

| Criterion | Evidence of value |
| --- | --- |
| Predictive sufficiency | Relevant outcomes predicted on unseen data |
| Intervention fidelity | Responses to controlled changes predicted within scope |
| Dynamical closure | Effective states support relevant future evolution under specified inputs |
| Deductive productivity | More verified results per total construction and search cost |
| Compression | Lower total description or implementation cost, including the abstraction |
| Compositionality | Concepts combine without violating relevant constraints |
| Transferability | Useful behaviour generalizes to new tasks, systems or conditions |
| Operationalizability | Entities and properties can be identified, measured, computed or formally defined |
| Generativity | New useful hypotheses, experiments, designs or workflows follow |
| Robustness and efficiency | Benefits persist under perturbation and realistic resource accounting |

Soundness, applicable hard constraints and required invariants are gates, not tradeable rewards. Novelty and generativity are secondary to validity and measured usefulness. Not every metric applies to every domain; adapters must state which apply and why.

**Central falsifiable hypothesis:** under matched resource budgets, systems that discover and accumulate reusable conceptual representations achieve greater out-of-sample problem-solving productivity than systems restricted to a fixed representation.

Controls should include fixed representations, human-designed abstractions, random admissible abstractions, ordinary feature engineering or search, library ablations, and full construction-cost accounting. Failure to improve is a legitimate experimental result.

## 8. Initial research environments

- **Finite mathematics:** graph theory, finite algebra and finite dynamical systems provide controlled domains for definition invention, exhaustive counterexample search and formal proof.
- **Software domain evolution:** competing representations of an information acquisition system provide a practical test of change cost, composability and functional expansion.
- **Nanonetworks and physical reservoir computing:** simulation ensembles and controlled perturbations provide a scientifically grounded test of emergent entity discovery, effective dynamics, physical computation and transfer.
- **Business and wider STEM:** operational and scientific adapters extend the framework once shared abstractions and evaluation protocols are demonstrated.

For the physical-reservoir direction, a candidate mapping $z=\phi(x)$ may be valuable when a much smaller effective state supports dynamics $\dot z\approx G(z,u)$ under specified inputs. Reconstruction error alone does not establish dynamical closure or causal fidelity. Compare with full microscopic simulations, conventional reduced models and independent experimental measurements when available.

See [ROADMAP.md](ROADMAP.md) for concrete work packages, experiments and success conditions.

## 9. Design commitments and non-goals

- **Domain-driven, not domain-agnostic semantics:** reuse discovery infrastructure; preserve domain-specific evidence, constraints and evaluators.
- **Pluralism:** preserve competing representations and explicit applicability conditions instead of forcing a universal ontology.
- **Executable where possible:** a knowledge graph alone is not enough; concepts should have operational or formal semantics.
- **Evidence before acceptance:** generated text, plausible naming and benchmark gains alone do not establish validity, causality or novelty.
- **Reproducible discovery:** version inputs, candidates, operators, evaluators, results, budgets and counterexamples.
- **Open-ended but bounded experiments:** recursive library growth is a research objective, not a guarantee of unbounded improvement.

`dddd` is not an ORM, a tactical DDD scaffold, a universal theorem prover, an autonomous scientific authority, or a replacement for domain expertise. It is not intended to assume that every domain has one privileged representation or that an efficient abstraction is necessarily a physically real entity.

## 10. Research lineage

Selected starting points from the project's background notes (not a comprehensive or independently verified literature review):

| Work | Relevance |
| --- | --- |
| [Lenat - Automated Theory Formation in Mathematics (1977)](https://mlanthology.org/ijcai/1977/lenat1977ijcai-automated/) | Heuristic concept and theory formation |
| [Colton et al. - Automatic Concept Formation in Pure Mathematics](https://ijcai.org/proceedings/1999/112) | Automated mathematical concept generation |
| [DreamCoder](https://arxiv.org/abs/2006.08381) | Recursive abstraction and library learning |
| [FunSearch](https://www.nature.com/articles/s41586-023-06924-6) | Evolutionary program discovery |
| [Learning Interestingness in Automated Mathematical Theory Formation](https://arxiv.org/abs/2511.14778) | Selection of useful mathematical concepts |
| [AI Feynman](https://arxiv.org/abs/1905.11481) | Structured symbolic equation discovery |
| [SINDy autoencoders](https://arxiv.org/abs/1904.02107) | Joint coordinate and governing-equation discovery |
| [Computational Mechanics: Pattern and Prediction, Structure and Simplicity](https://arxiv.org/abs/cond-mat/9907176) | Predictive equivalence and effective states |
| [Emergence and Causality in Complex Systems](https://pmc.ncbi.nlm.nih.gov/articles/PMC10887681/) | Causal and multiscale abstraction |
| [Information Processing Capacity of Dynamical Systems](https://www.nature.com/articles/srep00514) | Measuring physical computational capacity |
| [Self-assembled nanoparticle reservoir computing](https://doi.org/10.1002/adma.202402319) | Physical experimental environment |
| [In materia reservoir computing](https://www.nature.com/articles/s41563-021-01099-9) | Physical network computation and simulation |

## 11. Project direction

The long-term asset of `dddd` is a growing, evidence-bearing library of conceptual systems, discovery operators, experimental protocols and domain-specific discovery heuristics. The objective is to improve the rate at which useful knowledge and actionable possibilities can be constructed, not merely to accumulate descriptions of what is already known.

Implementation, packaging, installation and licensing details are deliberately not specified here until the repository's actual configuration and project decisions are established.
