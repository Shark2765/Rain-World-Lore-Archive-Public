# Experimental and mathematical physics

> **Editorial use note:** All equations, mathematical symbols, named constants, units, numerical illustrations, instruments, and experimental protocols in this document are **explicitly fictional local laws and illustrative assumptions** created for *Rain World: The Great Cycle*. They are **not** verified real-world physics, recovered canonical formulas, or compulsory campaign mathematics. Adopt, refine, or replace them according to the physical frameworks active in your campaign.

**Commission:** LA-15D — Fundamental and Exotic Physics\
**Navigation:** [LA-15D Entry](README.md) · [Fundamental Frameworks](fundamental-physical-frameworks.md) · [Void & Non-Void Fields](void-rarefaction-and-non-void-fields.md) · [Scientific Disciplines](scientific-disciplines-and-revolutions.md) · [Integration Handoff](integration-handoff.md)

## 1. Purpose of mathematical and experimental physics in Rain World

Good fictional science does not need pages of decorative jargon; it needs **clean quantitative relationships** that tell a scientist *what to measure*, *what a rival theory predicts differently*, and *where an engineering design will succeed or break*. The formalisms below give Iterators and mortal Ancient physicists a shared, rigorous language for distinguishing frameworks `F1`–`F4` (as well as `LA-12 M1`–`M4` and `LA-14B P1`–`P2` / `T1`–`T3`) through reproducible, non-destructive experiments.

## 2. Local fictional formalisms, constants, and units

Every unit and constant below is an **illustrative fictional convention** (named after characteristic setting concepts rather than SI historical figures).

### A. Null-Point Decompression Law (Framework `F1`)

In `F1`, the condensation plenum exerts an ambient phase pressure $\Pi_0$ (measured in local *plenum-tension units*, $\mathrm{Pt}$). A qualified elemental fuel of state $X$ possesses a finite condensation tension $u_c(X)$ per unit substance mass $m$. Across a controlled rarefaction transition from ambient pressure $\Pi_0$ to a shaped null-point shell pressure $\Pi_s < \Pi_0$, the recoverable field-flux work $W_{\text{max}}$ obeys:

$$
W_{\text{max}} = \kappa_R \, m \, \big[u_c(X_{\text{before}}) - u_c(X_{\text{after}})\big] \left(1 - \frac{\Pi_s}{\Pi_0}\right) - E_{\text{center}}
$$

- **$\kappa_R$ (Rarefaction Coupling Efficiency, dimensionless, $0 < \kappa_R < 1$):** Determined by cavity geometry and seed-stock stability.
- **$E_{\text{center}}$ (Active Centering Overhead):** Energy required to hold the singular null point off the casing walls.
- **Physical consequence:** Raising $\Pi_s$ closer to $\Pi_0$ (a shallower decompression) yields less work per pass but keeps $X_{\text{after}}$ inside the **reversible tier**, enabling closed-loop recuperators. Dropping $\Pi_s \to 0$ maximizes single-pass yield but strips $X_{\text{after}}$ into unrecoverable ash.

Here `max` denotes available work at the chosen settings. Subtract ancillary loads too. Recharging restores the stock’s lost free energy from another source and costs more with losses. A negative balance calls for power input.
- **Local weight-relief prediction:** External gravitational acceleration scales with the local plenum gradient: $\mathbf{g}_{\text{eff}} = -\gamma_\Pi \nabla \Pi$. Flattening $\nabla \Pi$ reduces apparent weight while leaving inertial mass $m$ strictly unchanged.

### B. Equivalence-Breaking Admittance Equations (Framework `F2`)

In `F2`, a body of conserved substance inventory $m_0$ in a uniform, time-independent polarized admittance field obeys two **separate** equations of motion—one for effective gravitational loading $\mathbf{W}_{\text{eff}}$ and one for inertial response $\mathbf{F}_{\text{net}}$:

$$
\mathbf{W}_{\text{eff}} = m_0 \, \mathbf{G}_{\text{eff}} \cdot \mathbf{g}_s, \qquad \mathbf{F}_{\text{net}} = m_0 \, \mathbf{M}_{\text{eff}} \cdot \mathbf{a}
$$

Here $\mathbf{G}_{\text{eff}}$ and $\mathbf{M}_{\text{eff}}$ are dimensionless $3 \times 3$ symmetric tensors (positive definite for inertia) (reducing to the identity matrix $\mathbf{I}$ in undisturbed space). To compare measurements cleanly, physicists define two scalar ratios along any test axis $\hat{n}$:

$$
\eta_n = \frac{|\mathbf{W}_{\text{eff}} \cdot \hat{n}|}{m_0 g_0} \quad (\text{Weight-Relief Ratio}), \qquad \mu_n = \frac{\hat{n}^T \mathbf{M}_{\text{eff}} \hat{n}}{1} \quad (\text{Inertial-Admittance Ratio})
$$

- **Ordinary mechanics:** $\eta_z = 1$, $\mu_x = \mu_y = \mu_z = 1$.
- **Pure weight relief (F1 or scalar F2):** $\eta_z < 1$, $\mu_x = \mu_y = \mu_z = 1$.
- **Anisotropic corridor (F2 signature):** $\eta_z = 0.2$, $\mu_{\parallel} = 0.15$ (easy forward acceleration), $\mu_{\perp} = 4.0$ (high lateral stability against derailment).
- **Momentum bracing conservation.** Use $\mathbf p=m_0\mathbf M_{\rm eff}\mathbf v$ in the anchor reference system. During switching include the change of the tensor itself in $d\mathbf p/dt$. At fixed speed along a principal axis, $\Delta p_{\rm body}=m_0v(\mu_{\rm after}-\mu_{\rm before})$ and $\Delta p_{\rm frame}=-\Delta p_{\rm body}$, counting fields and supports with the frame and assuming no external impulse. The drive must also supply or recover $\Delta K=m_0v^2(\mu_{\rm after}-\mu_{\rm before})/2$ and account for field storage, anchor recoil and losses.

### C. Seam-Flux & Non-Commutative Closure Holonomy (Framework `F3`)

In `F3`, the rate of cross-seam flux $J$ across an active boundary area $A_b$ depends on the local **seam-admittance** $\sigma_s$ (per unit area, in fictional *seam-siemens* per area unit, $\mathrm{Ss}$) and the cross-seam potential difference $\Delta D$:

$$
J = \iint_{A_b} \sigma_s \, \Delta D \, dA, \qquad \sigma_s(\text{ordinary}) \approx 0
$$

Adopt a separate transport law for a multicomponent phase reference. Seam throughput alone predicts neither a loop shift nor order dependence. For a matrix connection $A_s$ and two loops based at the same bench, define invertible path-ordered transports

$$
U_X=\mathcal{P}\exp\left(\oint_X A_s\right),\qquad U_Y=\mathcal{P}\exp\left(\oint_Y A_s\right).
$$

- **Physical consequence.** Where $U_X U_Y \ne U_Y U_X$, a suitable witness resolves different final states in the two orders, realizing LA-02A T01. A scalar fringe shift alone can occur with fully commuting phases. Reverse traversal must undo the forward transport before it can serve as its inverse.

### D. Hysteretic Field-Memory Kernel (Framework `F4`)

In `F4`, the effective constitutive response $\mathbf{R}(t)$ of a phase-memory material (such as a registered ceramic, doped conduit rail, or rarefaction liner) depends on its baseline state $\mathbf{R}_0$ plus an integral over prior coherent field/acoustic excitation $\boldsymbol{\Phi}(\tau)$ weighted by a material-specific **memory kernel** $K(t-\tau)$:

$$
\mathbf{R}(t) = \mathbf{R}_0 + \int_{-\infty}^{t} K(t - \tau)\, \boldsymbol{\Phi}(\tau)\, d\tau
$$

- **Regime insulation (`LA-12 M4`):** For excitations below a basin threshold $|\boldsymbol{\Phi}| < \Phi_{\text{crit}}$, $K$ decays smoothly and reversibly (ordinary elastic/industrial behavior). This convolution describes only the small-signal response. Add a separate history-dependent basin offset and switching rule to model lasting memory. When a coherent resonant pulse exceeds $\Phi_{\text{crit}}$, a permanent offset $\Delta \mathbf{R}_{\text{perm}}$ locks into the lattice—imprinting a durable phonon waveguide or field-memory charge until erased by thermal annealing or an inverse pulse sequence.

## 3. Six original scientific instruments

**Classification:** Original RPG material. These are practical, buildable laboratory and field instruments—not magical "scan everything" boxes.

### 1. Differential Torsion-Pendulum Admittance Balance (DTPAB)
- **What it measures:** Separately measures vertical apparent weight ($\eta_z$) via a precision quartz spring balance and horizontal inertial mass ($\mu_x, \mu_y$) via the oscillation period $T = 2\pi \sqrt{I_{\text{eff}} / \kappa_{\text{wire}}}$ of a suspended horizontal dumbbell carrying identical test masses.
- **Calibration:** Verified in an unpowered reference chamber outside the field zone using matched ceramic standards.
- **Failure modes:** Air currents, electrostatic attraction to chamber walls, or magnetic contamination in the test weights can mimic an admittance shift; requires evacuated or baffled bell-jar housing.

### 2. Null-Point Interferometric Calorimeter (NPIC)
- **What it measures:** Encloses a miniature test rarefaction assembly inside a double-walled optical-thermal shell that tracks total electrical work $W$, total radiated/conducted heat $H$, acoustic loss, and mass-inventory change $\Delta m$ simultaneously.
- **Discriminating role:** Directly tests whether a cell's energy output closes locally against convertible tension (`F1` / `M1`) or exhibits a persistent unaccounted cross-seam balance (`F3` / `M2`).
- **Failure modes:** Unaccounted radiation leakage through optical viewports or miscalibrated spent-residue mass traps.

### 3. Lattice-Phase Dispersion Spectrometer (LPDS)
- **What it measures:** Fires a swept band of low-power piezoelectric acoustic pulses into a solid wall, girder, or bedrock face and maps phase velocity vs. frequency to chart internal **phonon waveguide bands** and grain-boundary scattering losses.
- **Discriminating role:** Predicts exact `LA-14B T1` phase-slip ceilings and locates imprinted `F4` waveguides vs. disordered gravel/Rot baffles.
- **Failure modes:** Poor surface coupling grease or hidden hairline air cracks near the sensor horn produce false opacity readings.

### 4. Holonomy Ring & Closure Witness Loop (HRCWL)
- **What it measures:** Moves two matched, phase-locked optical/ceramic witness crystals along opposite closed tracks around a candidate rarefaction works or deep geological shaft, then recombines their optical reference fringes at the origin.
- **Discriminating role.** The original ring detects a relative phase. For order, add a second independent loop and compare the full witness orientation after XY and YX from identical starts.
- **Failure modes:** Thermal expansion mismatch between the two tracks or mechanical vibration along one arm creates false fringe shifts; use matched dummy paths, exchange the crystals and reverse the loop direction ($+$ vs. $-$) to check for drift.

### 5. Hysteretic Relaxation Probe (HRP)
- **What it measures:** Applies a brief, standardized acoustic-field impulse to a ceramic or alloy specimen and records its internal refractive/mechanical relaxation curve over seconds to days.
- **Discriminating role:** Separates genuine `F4` phase-memory retention from ordinary thermal cooling or viscoelastic creep.
- **Failure modes:** Ambient superstructure hum or temperature swings can mask subtle long-tail relaxation curves.

### 6. Passive Strata-Gradient Gravimeter Array (PSGGA)
- **What it measures:** A distributed triad of ultra-stable vertical load-spar pendulums and optical plumb-lines placed at separated elevations (e.g., basement, mid-can, and rooftop).
- **Discriminating role:** Maps natural non-Void crustal strata-gradients ($\mathbf{g}_s$ under `F2`) and detects slow seasonal or industrial field drift across a district.
- **Failure modes:** Local groundwater table shifts or heavy rooftop rain accumulation create ordinary Newtonian mass-attraction signals that must be subtracted using hydrological logs.

## 4. Five discriminating experimental programs

**Classification:** Original RPG material. Each program is designed to let a capable researcher cleanly decide between competing models—and yield valuable engineering knowledge regardless of which hypothesis wins.

### Program E1 — The Equivalence-Breaking Trial (`F1` vs. `F2`)
- **Question:** Does a powered Iterator low-gravity zone (`LA12-E09`, `ET2`) merely flatten gravitational pull (`F1`), or does it independently alter inertial mass (`F2`)?
- **Protocol:** Place a calibrated **DTPAB** inside an authorized low-G service corridor (e.g., a cycling chamber at 0.3G apparent weight) and compare its horizontal torsion oscillation period against an identical reference balance in a 1G hallway. Rotate the dumbbell $90^\circ$ to check for directional anisotropy ($\mu_x \neq \mu_y$).
- **Outcomes:**
  - *If $\eta_z = 0.3$ while $\mu_x = \mu_y = 1.0$:* Supports `F1` (or scalar-weight `F2`). Engineers immediately know heavy cargo still carries full collision momentum.
  - *If $\mu_x \neq 1.0$ or $\mu_x \neq \mu_y$:* With matched torsional stiffness and field effects on the suspension excluded, favors `F2` equivalence breaking and opens the door to anisotropic transit corridors and inertial flywheels.

### Program E2 — The Twin-Station Ledger & Calorimetry Test (`F1`/`M1` vs. `F3`/`M2`)
- **Question:** Is mass rarefaction a strictly local material conversion (`F1`/`M1`), or does it tap a shared cross-seam potential (`F3`/`M2`)?
- **Protocol:** Combine **NPIC** measurements on a bench cell with synchronized archival audits of two physically isolated district conversion works drawing from the same deep geological basin (controlling for shared intake pipes, clocks, and weather). Introduce an authorized scheduled load step at Station A while monitoring Station B's output-to-fuel ratio and running an **HRCWL** around the deep bore.
- **Outcomes:**
  - *Closed local balance + zero cross-station drift + zero holonomy:* Strongly supports `F1`/`M1`.
  - *Correlated output dip at Station B tracking geological seam affiliation + measurable non-commutative holonomy:* Favors `F3`/`M2` over purely local conversion once common loads are excluded, motivating seam-capacity management as a new industrial discipline.

### Program E3 — The Monolithic Plate & Waveguide Sweep (`LA-14B T1` vs. `T2` vs. `F4`)
- **Question:** How does solid-surface traversal work, and does material history govern permeability?
- **Protocol:** Construct three identical-dimension test slabs of the same ceramic composition: (1) freshly cast un-annealed ceramic, (2) vibration-imprinted ceramic conditioned in a superstructure conduit (`F4`), and (3) a laminated slab with a microscopic internal air gap. Scan all three with an **LPDS** and test passage of a harmless tethered `T1` acoustic-slip spindle (or observe a consenting Overseer's traversal).
- **Outcomes:**
  - *Blocked by all three solid slabs (requiring an edge seam):* Confirms `LA-14B T2` micro-conduit/node transit.
  - *Passes Slab 1 and Slab 2 equally, blocked by Slab 3's air gap:* Confirms baseline `LA-14B T1`.
  - *Passes Slab 2 smoothly while scattering in Slab 1:* Confirms `F4` imprinted waveguides—immediately enabling engineered doped-lattice freight conduits!

### Program E4 — The Twin-History Ceramic Audit (`F4` vs. Chemical Composition)
- **Question:** Why do two chemically identical batches of rarefaction-liner ceramic perform differently in service (`LA-12` multi-axis purity)?
- **Protocol:** Take two halves of a single homogeneous ceramic ingot. Subject Half A to a registered cyclic field-annealing sequence while holding Half B at identical bulk temperature without field registration. Assay both chemically (confirming identical composition), then test both with an **HRP** and mount them in matched non-destructive comparator benches (`LA-12 A04`).
- **Outcomes:**
  - *Identical performance:* Indicates hidden trace chemistry or micro-cracking was responsible.
  - *Reproducible, persistent divergence in relaxation curve and coupling sign:* Establishes `F4` hysteretic materials science and creates a new industrial quality standard.

### Program E5 — The Non-Void Gradient Harvest Demonstration (`F2` / `N1` Proof-of-Concept)
- **Question:** Can useful mechanical or electrical work be extracted continuously from natural crustal strata-gradients without Void Fluid?
- **Protocol:** Deploy a **PSGGA** across a tall vertical shaft (e.g., an Iterator stilt or deep canyon elevator) to verify a stable natural $\Delta \mathbf{g}_s$. Install a small closed-loop load-spar switching pendulum, meticulously metering switching input power $P_{\text{switch}}$ against mechanical shaft output $P_{\text{out}}$ and measuring anchor-bolt strain.
- **Outcomes:**
  - *$P_{\text{out}} \le P_{\text{switch}}$:* No net harvest demonstrated at these settings; still yields an ultra-sensitive gravimetric map.
  - *Sustained $P_{\rm out}>P_{\rm switch}$ with anchor strain and field sag.* Check whole cycles including startup, reset, drive, losses, stored energy and recharge. Net export tracking drawdown of the postulated accessible field reservoir supports N1. Strain by itself measures loading.
