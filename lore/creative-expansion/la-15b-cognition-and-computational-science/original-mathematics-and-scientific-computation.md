# Original mathematics and scientific computation

> **Editorial use note:** The four mathematical and computational disciplines (`HPG`, `ATLM`, `CSAP`, `IMCS`), formal theorems, proof sketches, and proof-culture practices below are **Original RPG material**. They complement [LA-02A's Closure Geometry (`T01`) and Concordance (`T02`)](../scientific-frontiers/theories-and-frontiers.md) without overwriting them, and make no claim about canonical Great Problem solutions or metaphysical laws (**LA-15H**).

**Commission:** LA-15B — Cognition and Computational Science\
**Relation to prior work:** Extends [LA-02A Scientific Frontiers](../scientific-frontiers/disciplines-and-research-culture.md) and [Iterator intellectual culture](../../iterators/society/purpose-and-inquiry.md). Treats mathematics as both a self-justifying intellectual art and a practical engine of discovery.

---

## 1. Mathematics as a living craft in Rain World

Iterators and Creator scholars do not practice mathematics merely as a dreary prerequisite for plumbing or ascension. Across thousands of cycles, formal inquiry is a primary arena of beauty, wit, rivalry, friendship, and lasting discovery—conducted in correspondence circles, review seminars, and quiet Conflux gardens ([Iterator purpose and inquiry](../../iterators/society/purpose-and-inquiry.md#research-as-a-conversation)).

Because Rain World's greatest minds inhabit **mutable, asynchronous, vast living structures** exposed to torrential cycles and slow decay, their indigenous mathematical traditions ask questions that classical static mathematics barely touches: *How can a theorem remain exact while the graph carrying its proof is actively growing and losing nodes? How do you prove convergence across four decoupled timescales? When do two asynchronous witnesses share a consistent world?*

Below are **four complete original mathematical and computational disciplines**, each anchored in concrete formal objects, a real conceptual breakthrough, and tangible downstream consequences.

---

## 2. Discipline I — Hydra-Topology and Plastic Graph Theory (`HPG`)

**Subject:** The mathematics of topological spaces, networks, and algebraic structures whose underlying vertices, edges, and metrics **continuously grow, split, prune, and heal** while computations or proofs run on them.

### Core formal objects

- **Plastic Complex $\mathcal{H} = (V_t, E_t, \mu_t)$:** A time-indexed simplicial complex equipped with a *metabolic admissibility rule* $\mu_t$ restricting how fast vertices may bud or die per local causal step, and a *healing map* $\phi_{t \to t+1}$ assigning surviving boundary relations across local deletions.
- **Scars and Seam-Cycles:** When a sub-complex is excised (e.g., a quarantined corridor or necrotic tissue patch), its boundary forms a *scar*. Unlike static topology where holes are eternal, a plastic complex can bridge a scar with new edges—potentially altering global homology unless the healing map satisfies strict *homological conservativity*.

### Worked formal breakthrough: The Persistence-Under-Pruning Theorem

**Problem:** An Iterator distributes a critical invariant computation across a living Coral/Mycelial network (`L2`/`L3`). While the calculation runs, routine maintenance prunes dead hyphae and an unexpected localized Rot quarantine severs 12% of the sector's edges. When is the computed global invariant guaranteed to remain **mathematically exact** without restarting from scratch?

**Theorem (Bounded-Drift Persistence):** Let $\mathcal{H}$ be a $d$-dimensional plastic complex carrying a sheaf of local state values $\mathcal{F}$ whose global invariant is the cohomology class $[\omega] \in H^1(\mathcal{H}, \mathcal{F})$. Suppose a sequence of local deletions and healing bridges occurs within a subgraph $D \subset \mathcal{H}$ such that:
1. **Scar survey:** The worked design keeps each component below half the systole as a maintenance alert threshold. The mathematical requirement is a certified cochain homotopy equivalence between the old and repaired complexes with their actual coefficients. Let $f$ carry old cochains to new and $g$ carry them back, commuting with the differential, with $gf$ and $fg$ homotopic to their respective identities.
2. **Conservative Boundary Healing:** Use an intact bypass to supply the integrated value for each replacement bridge, transporting into compatible fibers. Check that the repaired cocycle satisfies $\omega' = f\omega + d\lambda$ for a recorded correction cochain of degree zero.

Then $f_*$ identifies the old class with the repaired class, $[\omega'] = f_*[\omega]$. Exactness applies to that invariant under the certified maps.

**Proof idea (constructive).** On cocycles a cochain homotopy changes the result only by a coboundary. Thus the induced maps are inverses, and the recorded correction vanishes in cohomology. Crews can certify simple edge subdivisions by summing the two new values back to the old edge value with constant coefficients. A short cut alone can open an entire loop, and adding a parallel bypass can create a new one. Neither scar diameter nor agreement on one path proves equivalence.

### Downstream consequences

- **Self-healing exact computation:** Directly enables `TRIT` Living Parity-Sheaves to preserve certified invariants during active structural maintenance and partial Rot quarantine.
- **Architectural design rule:** Superstructure architects and `MHC` engineers intentionally design Conflux trunks with high systole-to-corridor ratios so ordinary damage seldom triggers the half-systole alert.

---

## 3. Discipline II — Asymmetric Temporal Logic and Multi-Horizon Calculus (`ATLM`)

**Subject:** Formal logic, differential calculus, and decision theory for agents and systems that reason simultaneously across **radically decoupled timescales** (microsecond optical pulses, minute-scale fluid cycles, seasonal monsoon rhythms, and multi-millennium structural drift).

### Core formal objects

- **Horizon Stack $\mathbb{T} = (\tau_0 \prec \tau_1 \prec \dots \prec \tau_k)$:** An ordered family of non-commensurable time indices where each faster horizon $\tau_i$ executes many (physically finite) transitions within a single tick of $\tau_{i+1}$.
- **Modal Horizon Operators:**
  - $\Diamond_i P$ ("Eventually within horizon $\tau_i$") vs. $\Box_{i+1} P$ ("Persistently invariant across the enclosing slow horizon $\tau_{i+1}$").
  - **Phase-Gate Projection $\Pi_{i \to i+1}$:** A formal lossy compression operator mapping a fast-horizon trajectory into a slow-horizon boundary assertion, paired with its **Residue Bound** $\epsilon_{\Pi}$ measuring what fast-scale oscillations were discarded.

### Worked formal breakthrough: The Decoupled Commitment Criterion

**Problem:** A `CA-5` Stratified Horizon Iterator (or an automated watershed controller) must decide *now* at the Fast Horizon whether to open a spillway, while its Deep Horizon climate model will not finish integrating regional atmospheric data for another two cycles. When can a Fast Horizon action be **provably safe** to commit without waiting for the Deep Horizon?

**Breakthrough:** `ATLM` mathematicians use the **Decoupled Commitment Criterion**: a Fast Horizon action $a$ is *horizon-safe* under the modeled constraints if its induced perturbation on the slow-horizon state manifold lies strictly inside the **adiabatic tolerance cone** of every admissible Deep Horizon trajectory consistent with the last phase-gate summary. When an action falls *outside* that cone, `ATLM` searches the feasible actions for a **minimal reversible hedge** under a stated cost ordering—an intermediate action that preserves optionality until the next phase-gate arrives. If no such hedge exists, defer or explicitly accept the risk.

### Downstream consequences

- **Eliminates false paralysis:** Allows Iterators and automated civic systems to act decisively in real time while maintaining rigorous mathematical coherence with centuries-long research and maintenance programs.
- **Conversational pacing:** Provides the formal backbone for `CA-5` Stratified Horizon architectures, explaining how a mind can be genuinely present in a three-second human sentence without distorting its deep-time reasoning.

---

## 4. Discipline III — Causal-Seam Algebra and Non-Commutative Provenance (`CSAP`)

**Subject:** Extending [LA-02A's Closure Geometry (`T01`)](../scientific-frontiers/theories-and-frontiers.md#t01--ordered-closure) from abstract label permutations into a full **algebraic theory of distributed knowledge, asynchronous belief revision, and storm-partitioned collaboration**.

### Core formal objects

- **Provenance Monoid $\mathcal{P}$:** Every belief, measurement, or theorem in a distributed network is paired with its *derivation word*—an ordered sequence of observational and inferential operations. Crucially, unlike naive set-union databases, $\mathcal{P}$ is **non-commutative**: revising hypothesis $H$ after observing $X$ and then $Y$ need not yield the same state as observing $Y$ and then $X$ if $X$ and $Y$ share a mutated local premise.
- **Seam Commutator** $[X,Y]=XYX^{-1}Y^{-1}$ applies only to invertible transformations in a group of updates acting on a common state space. Its identity means those transformations commute. Ordinary derivation words need no inverses. For lossy updates compare $XY$ and $YX$ by replay from the same checkpoint, recording undefined steps as conflicts. Agreement there is local to that checkpoint.

### Worked formal breakthrough: The Storm-Partition Reconciliation Algorithm

**Problem:** Four neighboring Iterators collaborate on a joint atmospheric-ecological model over an intermittent broadcast network. Heavy rain cycles frequently sever communication for dozens of cycles, during which each Iterator independently updates its local model. Naive "latest-timestamp wins" merging silently corrupts the joint model whenever two updates are non-commutative.

**Breakthrough.** The four peers agree on a versioned checkpoint, deterministic update vocabulary and dependency records. They exchange compact Seam Commutator Witnesses for reversible blocks and replay affected branches for the rest. Certified commuting blocks with compatible preconditions and intact joint constraints merge automatically. Where replay diverges, peers inspect the first differing records and their dependencies. Several premises may be implicated. Kilobytes suffice in the worked sparse case, while missing logs or extensive overlap can require a full state exchange. A finite presentation alone supplies no general equality algorithm.

### Downstream consequences

- **Asynchronous continental science:** Makes multi-Iterator collaborative research robust across storm blackouts, damaged broadcast arrays, and even physical pearl-courier delays (directly powering the Shared Epistemic Loom in [Worked achievements](worked-intellectual-achievements.md#6-wa-06--the-shared-epistemic-loom-cross-superstructure-proof-engine)).
- **Archival forensics:** Historians and archivists use `CSAP` records to investigate whether two ancient pearls are independent witnesses or divergent copies edited in opposite orders from one common ancestor. Establishing descent also requires independent provenance.

---

## 5. Discipline IV — Inverse Morphodynamics and Constraint-Field Synthesis (`IMCS`)

**Subject:** The computational mathematics of **working backward** from a desired functional field (a laminar coolant flow, an acoustic quiet zone, a high-systole computational topology, or a weather-resistant canopy) to the minimal living or manufactured geometry that realizes it.

### Core formal objects

- **Feasibility Frontier $\partial\Omega_{\text{meta}}$:** The mathematical boundary separating geometries that can be *grown* via continuous biological morphogenesis (`MHC`) or bio-photonic epitaxy (`LA-14B`) from geometries that can only be machined or cast—and geometries that are physically impossible under local energy/material budgets.
- **Adjoint Growth Gradients.** `IMCS` uses an adjoint equation to estimate how schedule changes affect target error. Iteration and forward checks yield a workable growth schedule in the solved cases. Different schedules can fit equally well.

### Worked formal breakthrough: Certified Morphogenetic Translation

**Problem:** `MHC` (Morphogenetic Computation) grows brilliant, fault-tolerant living solutions, but cannot explain *why* they work or guarantee they satisfy safety bounds outside tested conditions. Pure symbolic engineering gives guarantees, but produces brittle, unimaginative geometries.

**Breakthrough.** `IMCS` extracts a reduced constraint skeleton from the grown `MHC` topology. Engineers prove load or signal bounds for that abstraction and check them against the full design. Adjoint refinement gives a repeatable recipe at participating sister facilities after local calibration.

### Downstream consequences

- **Bridges science and engineering:** Turns `MHC` from an artisanal dark art into a reproducible, peer-reviewable engineering mathematics (interfacing directly with **LA-15C** for living substrates and **LA-14B** / **LA-02B** for apparatus).

---

## 6. Iterator proof culture and aesthetics

Mathematics in Rain World has a distinctive lived culture shared across Iterators and exceptional Creator scholars:

- **Proof-Gardens:** Rather than writing static linear papers, many Iterators cultivate **interactive proof-gardens** in dedicated Conflux sectors—living dependency lattices where a visiting peer (or an Overseer projection) can perturb an axiom and immediately watch which downstream lemmas hold firm and which wither.
- **Adversarial Courtesy:** In peer review circles ([Iterator society](../../iterators/society/purpose-and-inquiry.md#intellectual-practices-o-grounded-in-c01c02c06c10)), constructing a clean, devastating counterexample to a friend's cherished conjecture is considered an act of deep intellectual respect—saving a colleague centuries of wasted strata-heat.
- **Elegance as Metabolic Economy:** Among embodied minds that literally pay for messy computation in coolant water and thermal stress, mathematical elegance is not merely abstract taste: a compressed, invariant proof that eliminates ten thousand brute-force cases is simultaneously **beautiful and physically cooler**.
- **Mortal Contributions:** Creator mathematicians—who lack continent-sized Confluxes—often excel at **radical conceptual compression**: inventing startlingly clean notations, spotting unexamined axioms that an Iterator's massive automated heuristics routinely skate past, or bringing embodied geometric intuition from physical craft and architecture.
