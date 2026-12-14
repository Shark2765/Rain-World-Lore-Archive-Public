# LA-15G Integration Handoff

> **Submission record.** Inventory, access limits, proposed edits and delivery statements refer to the independent commission. See [LA-15I](../la-15-integration.md) for the integrated reading and [provenance and editorial changes](../la-15-sources.md) for the original package digest. Links to sibling libraries in the integrated text are editorial additions.

> **Editorial use note:** All original institutional architectures, economic traditions, disciplines, commissioning models, named sponsors, legal/diplomatic instruments, military organizations, worked achievements, and campaign situations in this creative expansion are optional RPG material for *Rain World: The Great Cycle*, not new canon evidence or mandatory setting history. Primary archive evidence and continuity boundaries remain authoritative.

**Commission:** LA-15G — Political and Economic Development (Grand Creative Expansion)\
**Status:** Complete independent creative development package, submitted for supervisory review and subsequent integration.\
**Repository target:** `Shark2765/Rain-World-Lore-Archive-Public`\
**Pinned common baseline:** `5e5e1923f3f04eabbf8d6739f84d955e4736e5b0`\
**Exclusive directory:** `lore/creative-expansion/la-15g-political-and-economic-development/`\
**Prepared:** 2026-12-14

## 1. Directory placement rationale

This library is structured for placement at **`lore/creative-expansion/la-15g-political-and-economic-development/`** to preserve the archive's clean boundary between primary evidence-acquisition commissions (`lore/civilization/`, `lore/technology/`, `lore/iterators/`, `lore/biology/`) and optional creative expansion libraries (`lore/creative-expansion/scientific-frontiers/`, `engineering-invention/`, `biological-engineering/`, `iterator-engineering/`). All internal and cross-archive relative links are verified against this exact path inside the pinned repository tree.

## 2. Package inventory

| File | Primary scope |
| --- | --- |
| `README.md` | Commission index, editorial use note, selective retrieval map, evidence classifications, B/D/W continuity rules, namespace registry, and cross-domain interfaces. |
| `sovereignty-and-institutional-architectures.md` | Four underlying Rain World political principles; six developed institutional architectures (`IA-01`–`IA-06`) covering hydro-thermal federations, House-Collegia, Civic Guild-Assemblies, Sanctum-Curias, Iterator Broadcast-Polities, and Non-Creator Polities; comparative matrix and regional composition. |
| `economic-systems-and-industrial-organization.md` | Two original disciplines (`TPE` Thermodynamic Political Economy and `MERA` Multi-Epoch Capital & Recurrence Actuarial Practice); five non-universal economic traditions (`EC-01`–`EC-05`); five industrial sectors; political consequences of Iterator dependence. |
| `iterator-commissioning-and-sponsorship.md` | Six Unbundled Rights & Duties of commissioning; five commissioning/sponsorship models (`CS-01`–`CS-05`, including well-resourced, peer-sponsored, specialized, and contested forms); six concrete named original sponsor organizations (`SP-01`–`SP-06`). |
| `law-diplomacy-and-collective-action.md` | Four substantive legal traditions (`LT-01`–`LT-04`); four diplomatic instruments (`DI-01`–`DI-04`); six-stage institutional execution lifecycle; dynamics of routine competence, successful reform, institutional drift, and gridlock. |
| `organized-conflict-and-historical-transformation.md` | Four setting-level military/security institutions (`MI-01`–`MI-04`); strategic political economy of cyclic conflict; agonistic peace and post-conflict reconstruction; institutional continuity across four historical eras. |
| `worked-developments-and-achievements.md` | Six fully worked political-economic achievements (`WD-01`–`WD-06`), demonstrating mature operational institutions, tangible outcomes, new downstream possibilities, and realistic tensions. |
| `gameplay-and-campaign-implications.md` | Five-step local political economy builder, four multi-era campaign arcs, eight campaign-ready situations (`PE-S1`–`PE-S8`), and GM portrayal reminders (no RPG rules engine). |
| `integration-handoff.md` | This document: placement rationale, source foundations, neighboring LA-15 interfaces, rival models, proposed bounded cross-references, and consistency examination. |

## 3. Source foundations and archive anchors

LA-15G performed no redundant primary-source acquisition and claims no unperformed raw build or video inspection. All canonical and inferred anchors are inherited directly from the pinned public archive baseline (`5e5e1923f3f04eabbf8d6739f84d955e4736e5b0`):

- **Governance & Commissioning:** [LA-09 (`governance-and-sovereignty`)](../../civilization/governance-and-sovereignty/README.md) — `G1`–`G4` macro-frameworks, `P1`–`P3` project structures, separation of funding/authorization/ownership, and documentary evidence ceiling.
- **Law & Justice:** [LA-10 (`law-and-conflict`)](../../civilization/law-and-conflict/README.md) — `A/B/C` justice forums, remit/standing distinctions, and recurrence-harm analysis.
- **Conflict & Warfare:** [LA-11 (`warfare-and-cyclic-conflict`)](../../civilization/warfare-and-cyclic-conflict/README.md) — `E1`–`E4` conflict environments and `V1`–`V3` Void-effect distinctions.
- **Citizen Recognition & Protection:** [LA-04 (`citizen-id-drones`)](../../technology/citizen-id-drones/README.md) — **D**-lane city-specific recognition, conditional protection limits, and direct-contact boundaries.
- **Cultural, Religious & Withdrawal Context:** [11B (`creator-culture`)](../../civilization/creator-culture/README.md), [LA-06 (`ascensionism-and-dogma`)](../../civilization/ascensionism-and-dogma/README.md), and [LA-07 (`final-age-and-departure`)](../../civilization/final-age-and-departure/README.md).
- **Iterator & Non-Creator Social Context:** [11C (`iterators/society`)](../../iterators/society/README.md), [LA-05 (`cognition-and-personhood`)](../../iterators/cognition-and-personhood/README.md), and [13B (`non-creator-societies`)](../../biology/non-creator-societies/README.md).
- **Prior Creative Baselines:** [LA-02 (`creative-expansion`)](../README.md) and [LA-14B (`iterator-engineering`)](../iterator-engineering/README.md).
- **Shared Integration Policy:** [LA-05–LA-13 active synthesis](../../integration-la-05-13.md).

## 4. Neighboring-domain interfaces (LA-15 commissions)

Because all eight LA-15 commissions work independently against the same baseline, LA-15G does not import unpublished LA-15 findings or settle premises owned by sibling commissions. The table below preserves explicit integration hooks for supervisory synthesis:

| Neighboring domain | Premise owned by neighbor | Conditional interface preserved in LA-15G |
| --- | --- | --- |
| **LA-15A (Industrial equipment and construction)** | Physical machinery, rail/viaduct engineering, fabrication plants, energy/extraction hardware, and telemetry sensors. | LA-15G models the *economic organization, financing, guild contracts (`SP-04`), and `TPE` budgets* of industry and construction without specifying physical apparatus. Any LA-15A build-time, energy-density, or sensor architecture plugs directly into `TPE` and `WD-01`/`WD-03`. |
| **LA-15C (Living design)** | Organism architectures, biological engineering, purposed-organism genetics, and living-material fabrication. | LA-15G owns the *property, licensing (`EC-03`), Civic Seed-Commons, bio-insurance liability (`LT-03`), and perimeter-governance (`MI-04`)* frameworks. Specific LA-15C engineered organisms slot cleanly into `EC-03` lineage charters without altering biological mechanisms. |
| **LA-15F (Cultural and religious life)** | Doctrinal theology, liturgical practices, artistic traditions, House customs, and everyday spiritual life. | LA-15G treats religious bodies (`IA-04`, `SP-03`) and House patronage (`IA-02`, `EC-04`) strictly as *legal trusts, landowners, mediators, and endowment economies*, leaving internal theology, aesthetics, and ritual meaning to LA-15F. |
| **LA-15H (Metaphysical explanations)** | Underlying ontology of the Cycle, recurrence mechanics, Echoes, Void Fluid metaphysics, and ascension. | Every recurrence-sensitive institution in LA-15G—`MERA` annuities, House succession (`IA-02`), multi-cycle restitution (`LT-02`), cyclic war logistics, and `V3` deterrence—is explicitly **conditional** on whichever metaphysical model a campaign selects (keyed to baseline placeholders `LA-08 M1`–`M4` and `LA-11 V1`–`V3`). LA-15G never resolves metaphysics. |
| **LA-14B (Iterator engineering)** | Bio-photonic/hard-light physics (`P1`/`P2`), traversal (`T1`–`T3`), mycelial fabric (`MSE`), and divergence (`D1`–`D5`). | Composable optional layer: `IA-05` Broadcast-Polities, `MI-04` alarm-mycelia, and `WD-06` Overseer diplomacy work equally well with or without LA-14B's specific physical mechanisms. |

## 5. Rival models and preserved alternatives

LA-15G deliberately avoids imposing a single canonical political economy:

- **Sovereignty & Scale:** `IA-01`–`IA-06` can operate inside a unified commonwealth (`LA-09 G1`), a regional league (`G2`), rival sovereign states (`G3`), or overlapping non-territorial jurisdictions (`G4`).
- **Economic Scarcity & Exchange:** Campaigns may run a planned thermodynamic-quota metropolis (`EC-02`), a vibrant commercial Pearl-Credit corridor (`EC-01`), a prestige-driven endowment society (`EC-04`), a guild-licensed bio-economy (`EC-03`), or a post-departure salvage-and-toll frontier (`EC-05`)—or combine them across sectors.
- **Iterator Status:** Ranges from full Chartered Civic Personhood and peer co-commissioning (`CS-01`, `CS-03`, `WD-03`) to commercial trustee neutrality (`CS-02`), specialized ecological/diplomatic mandates (`CS-04`), or contested patron capture (`CS-05`) with lawful routes to emancipation.
- **Conflict & Eras:** Covers peaceful agonistic competition, low-conflict regulated basins, post-conflict demilitarized corridors (`WD-05`), and multi-era transitions from flourishing expansion through uneven withdrawal ([LA-07](../../civilization/final-age-and-departure/README.md)) to thriving interspecies post-departure compacts (`WD-06`).

## 6. Proposed bounded integration updates upon supervisory acceptance

No existing repository files were modified by this commission. Upon supervisory acceptance, the following bounded cross-reference updates are recommended:

| Existing archive file | Proposed bounded edit |
| --- | --- |
| `lore/creative-expansion/README.md` | Add a row to the opening navigation table routing political institutions, economic systems, Iterator commissioning, diplomacy, and post-conflict/interspecies political economy to [Political and economic development (LA-15G)](README.md), plus a brief scope note alongside `LA-02` and `LA-14B`. |
| `lore/research-index.md` | Add an entry under `Creative subject routes` pointing to `lore/creative-expansion/la-15g-political-and-economic-development/README.md`. |
| `lore/civilization/governance-and-sovereignty/README.md` | Add a brief cross-reference note pointing readers seeking concrete institutional architectures (`IA-01`–`IA-06`), economic traditions (`EC-01`–`EC-05`), named sponsors (`SP-01`–`SP-06`), and worked achievements (`WD-01`–`WD-06`) to `LA-15G`. |
| `lore/civilization/law-and-conflict/README.md` | Add a brief pointer to `law-diplomacy-and-collective-action.md` for substantive legal traditions (`LT-01`–`LT-04`) and diplomatic instruments (`DI-01`–`DI-04`) compatible with `LA-10 A/B/C`. |
| `lore/civilization/warfare-and-cyclic-conflict/README.md` | Add a brief pointer to `organized-conflict-and-historical-transformation.md` for fictional military/security organizations (`MI-01`–`MI-04`), cyclic war economics, and post-conflict reconstruction (`WD-05`). |
| `lore/biology/non-creator-societies/README.md` | Add a brief pointer to `IA-06`, `EC-05`, `DI-04`, and `WD-06` in `LA-15G` for optional organized Scavenger/Slugcat political-economic structures. |

## 7. Bounded consistency examination and delivery confirmation

A bounded consistency examination was performed across all nine documents prior to packaging:
- **Namespace integrity:** Confirmed zero identifier collisions with `LA-09` (`G1`–`G4`, `P1`–`P3`), `LA-10` (`A`–`C`, `P1`–`P3`), `LA-11` (`E1`–`E4`, `V1`–`V3`), `LA-08` (`M1`–`M4`), or `LA-14B` (`P1`–`P2`, `T1`–`T3`, `H1`–`H4`, `D1`–`D5`). All LA-15G identifiers use dedicated prefixes (`IA-`, `EC-`, `CS-`, `SP-`, `LT-`, `DI-`, `MI-`, `WD-`, `PE-S`, `TPE`, `MERA`).
- **Relative-link integrity:** All internal links and cross-archive links resolved cleanly against the pinned repository tree (`5e5e1923f3f04eabbf8d6739f84d955e4736e5b0`).
- **Continuity & evidence integrity:** **B**, **D** (Citizen ID Drones, Metropolis), and **W** boundaries remain explicitly labeled; original RPG material is never represented as recovered canon; no actionable real-world combat/weapon guidance and no RPG rules engine are included.
- **Deliverable format:** Packaged as a downloadable ZIP archive preserving the exact repository-relative directory path `lore/creative-expansion/la-15g-political-and-economic-development/*.md`.
