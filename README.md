# Magnetorheological Trail Comb That Releases Plants and Locks onto Hidden Snare Wire

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Edge & Embedded AI](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=edge-embedded-ai)

---

### Why We Invented This Technology
Muntjac, wild pigs, civets, bears, elephants, tigers and the critically endangered saola are caught in wire snares that hold them until they die of injury, thirst or exhaustion, or leave them maimed if they break free. WWF modelled about 12.3 million snares (range 8.2 to 24.8 million) in the protected areas of Cambodia, Laos and Vietnam alone; this is an estimate, not a count, and the number of animals killed is not reliably known. The best current answer is rangers searching on foot, supported by patrol-mapping software that suggests where to walk but does not sense the wire: field studies cited by WWF put detection at roughly 25-33% of snares present, and a missed snare can keep catching animals long after it is set. If nothing changes, forests that still look intact keep emptying of ground-dwelling animals, some species may be lost for good, and communities that depend on wild foods lose them too, while rangers carry the burden of a slow and exhausting search.

### The Innovation
## Abstract
Rangers find roughly one hidden snare in five by eye. This disclosure inverts the search: the ranger's tool offers itself to be caught. A hand-pushed comb carries hooks that fold away from vegetation at about 2 N. When steel wire seats in a hook's throat, the wire itself completes a magnetic circuit. That unbalances a permanent-magnet flux bridge, stiffens a magnetorheological (MR) film and triggers a wrap spring that locks the hook. Plants slip through; steel is held, with no power needed. A small edge-AI unit reads the flux and hook angle to classify each contact and flag thinner wire. Shared, location-protected records turn finds, blanks and planted test loops into honest estimates of the snares still missed.

## Background & Prior Work
Today's practice is visual foot search. In eastern Cambodia, [O'Kelly et al. 2018](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5792563/) found about one snare in five was detected, and [a later search-effort study](https://www.sciencedirect.com/science/article/abs/pii/S0006320719317033) averaged 0.20. The nearest mechanism found, GM's [passive MR clutch](https://patents.google.com/patent/US5848678A/en), varies coupling by magnet spacing, but its steel ring is part of the clutch. A [magnetic clean-up rake](https://patents.google.com/patent/US20090223198A1/en) collects loose scrap and has no selective lock.

**Incumbent and margin:** against visual search, the comb plus the ranger's eyes targets about 3 times as many snares found per area covered.
**Basis:** incumbent 0.20 (cited). Comb design targets, untested: contact 0.90 × seating 0.80 × lock 0.90 × share of snares in combed lanes 0.80 = 0.52. Combined: 1 − (0.48 × 0.80) = 0.62; 0.62 ÷ 0.20 = 3.1. The margin stays at 2 times if the comb alone finds only 25%.

## Competitive Landscape & Strategic Edge
Alternatives include detection dogs, camera traps, patrol-planning software and handheld metal detectors. Dogs need handlers and care; cameras and software do not touch the wire. Metal detectors are the most serious rival: they sense without contact, but need batteries, continuous sweeping and interpretation, and can respond to mineralised soil. My searches found no published evaluation of them for snares, so a head-to-head trial is essential. The blind spot is treating a snare as something to be *seen*. Camouflage hides it from eyes, yet it must still lie where a passing body will touch it. A comb that touches everything but holds only steel exploits the one property a poacher cannot remove without disabling the trap.

## Core Concept
**Inverted assumptions.** Searchers normally avoid the trap; here the tool is meant to be caught. MR devices normally contain their entire magnetic circuit; here a vital segment is missing, and the snare supplies it. Damping is normally commanded by a controller; here the target's material commands it.

**Comb layout.** A 1.8 m staff pushes a 0.9 m ground bar on skid shoes. Twelve spring-mounted hook cartridges sit at 75 mm pitch, with tips running 20–30 mm into leaf litter. A 0.6 m mast carries four more cartridges with throats turned 90° to catch the vertical sides of neck snares. A noose at least 150 mm across therefore meets one or more hooks, and a flat noose offers both its near and far arcs. Working speed is 0.3–0.5 m/s. Each glass-fibre shank has a 40 N breakaway joint, and a tether retains the parted cartridge.

**Hook and throat.** Each hook pivots on a 22 mm hub, with a 25 mm effective arm. A 50 mN·m return spring lets it fold backward at about 2 N (0.050 ÷ 0.025), so stems slide underneath and the hook resets. Fixed at the throat floor are two low-carbon-steel lips, each 8 mm long and 10 mm apart. Transverse wire drops into their shallow grooves and bridges them. The returning hook wipes grit from the lips on each cycle.

**Differential flux bridge.** An open 10 mm throat still leaks flux, which would partly stiffen a simple MR brake. Two matched ferrite magnets, each about 25 mm² × 1.5 mm, therefore drive two loops:

- Loop 1 passes through the lips and throat.
- Loop 2 passes through a sealed dummy gap trimmed with a steel screw.
- Both loops return through the same MR stack in opposite directions.

With an empty throat, the screw is adjusted until stack flux is close to zero. Because both magnets drift similarly with temperature, the null is largely preserved. Steel in the throat lowers only loop 1's reluctance, leaving net flux in the stack:

Φ_net = Φ₁(wire) − Φ₂(reference)

A 2 mm galvanised cable has about 2.2 mm² of steel and carries at most 3.3 µWb at 1.5 T. After contact gaps (about 0.25 mm effective each) and changed leakage, the design estimate is Φ_net ≈ 1.5 µWb.

**MR pilot.** The stack has 12 shear faces with 0.2 mm gaps, filled with MR grease containing about 30 vol% carbonyl iron to resist settling. Pole teeth concentrate flux into 5 mm² per face at 7 mm mean radius, giving B = 1.5 µWb ÷ 5 mm² = 0.3 T. Taking a yield stress of about 13 kPa at that field:

T_pilot = N·τ_y·A·r = 12 × 13,000 × 5×10⁻⁶ × 0.007 ≈ 5.5 mN·m

This is derated to 4 mN·m for misalignment. Unlocked drag from viscosity, residual flux and the flexible dust boot is budgeted at 1 mN·m or less.

**Wrap-spring amplification.** MR torque alone is too small to hold a snare. It therefore drags the control tang of a six-turn wrap spring, which a light spring biases open at 2 mN·m. Unlocked drag cannot overcome this bias. Wire-induced drag exceeds it by about 2 mN·m, so the coils grip the hub as the hook starts to rotate:

T_hold = (T_pilot − T_bias)(e^{μθ} − 1), with θ = 12π rad

For μ = 0.12–0.15, holding torque is about 0.18–0.57 N·m, or 7–23 N at the hook. The ranger feels a firm tug, distinct from the 2 N vegetation release. Engagement takes about 5–10° of rotation, or 2–4 mm of travel. At 0.5 m/s that is 4–9 ms, comparable with typical millisecond MR response. Cutting and removing the wire collapses the net flux and frees the hook.

**Detection range.** Mechanical locking is specified for ferrous sections of at least 1.5 mm², typical of many brake and clutch cables. Thinner wire may let the hook fold, but still disturbs the bridge, so electronics cover that case.

**Edge-AI layer.** Each cartridge has one Hall sensor in the shared flux limb and another reading hook angle; a strain gauge reads shank load. Hook rotation closes a contact and wakes a shared Cortex-M4-class controller:

1. Record flux, angle and load at 1 kHz for 256 ms, including a short pre-trigger buffer in the still-powered sensor front end (used only while sweeping).
2. Subtract the running empty-throat flux baseline.
3. Estimate steel section from peak Φ_net using a bench calibration table.
4. Run an int8 one-dimensional convolutional network of roughly 8,000 parameters. Classes are stem, cable, solid wire, loose scrap and magnetite smear.
5. Buzz if wire probability exceeds 0.5 or the hook remains locked. The network can add an alert but can never cancel a mechanical lock.
6. If the empty baseline drifts by more than 20% of the reference-wire signal, request cleaning.

**Knowledge-commons layer.** Patrol units synchronise by Bluetooth at the ranger station; no forest network is needed. Contributors share labelled waveforms, wire types, distance combed and *blank* sweeps. A label enters training only after a second person confirms the cut wire. Before selected patrols, a separate team plants *n* tagged, locked-open loops that cannot tighten. If *k* are recovered, detection probability is estimated as p = (k+1)/(n+2), and snares remaining as finds × (1−p)/p. Waveforms are open; exact locations stay with the site's custodians, and only coarse, delayed summaries are released. All planted loops must be logged and retrieved.

## Physics & Logical Feasibility
The magnets do no net work over a cycle; the ranger's push supplies all mechanical energy. The wrap spring multiplies torque, not energy, drawing holding force from the load itself. Flux is conserved: the stack never receives more than the wire can carry. If all twelve ground hooks fold together, resistance is about 24 N plus skid drag, which is manageable but tiring.

Critical assumptions are that wire seats within about 0.25 mm of both lips, that the null holds after knocks and dirt, and that wrap-spring friction stays within 0.12–0.15. Friction affects holding force exponentially, so contamination control matters. Nylon, plant-fibre and most austenitic stainless snares will not trigger the lock. The comb finds snares; it does not provide a remote alarm when an animal is caught.

## Implementation Readiness & Key Constraints
Every component class exists: ferrite magnets, MR grease, wrap springs, Hall sensors and microcontrollers. The integration does not, and should be proved in order:

1. **Bench cartridge (estimated 3–4 months):** measure empty and bridged torque with 1.2–4 mm wires, wet, muddy and at 15–45 °C. Proceed only if the ratio is at least 3:1.
2. **Litter-box trials (estimated 4–6 months):** tune hook geometry, false locks and seating.
3. **Blind forest trial (estimated 6–12 months):** compare visual search, metal detector and comb over identical planted loops, recording finds per kilometre *and per hour*.
4. **Local manufacture:** release drawings, trim jig and firmware.

The hardest problems are likely to be seating in tangled litter, rattan and dense stems, and keeping the narrow MR gaps sealed.

## Utility & Purpose
Snares kill indiscriminately, and those missed today may keep killing for months. The comb gives foot patrols a way to find steel wire that they cannot see, on the trails, fence gaps and approaches where animals are funnelled. It works in darkness under canopy, without a network, and its basic lock works with flat batteries. Immediate users are ranger teams, community patrols and snare-removal volunteers in Cambodia, Laos, Vietnam and neighbouring countries. Beneficiaries include muntjac, bears, wild cats, saola habitat and communities whose dogs and livestock are caught. The planted-loop method also tells managers whether a falling snare count means fewer snares or poorer searching.

## Potential Applications & Impact
First uses are trail sweeps at known hotspots, checks along brush drift-fences and verification after a visual clearance. Researchers could use the comb to calibrate snare-density estimates.

The enabling principle is broader: a **target-completed MR circuit**, in which a mechanism changes stiffness because of the material it touches. Possible peaceful uses include keeping baling wire out of animal feed, catching steel in recycling and compost streams, and clearing abandoned fence wire. Fully passive material-selective grippers could simplify robots working in dirt or without power. For edge AI, the architecture shows a useful division of labour: physics makes the fast, fail-safe decision, while a tiny model handles ambiguity, calibration and learning. Its long-term significance depends on whether the bridge remains stable in real mud.

## Market/Adoption Feasibility (If Applicable)
Estimated small-batch parts cost is US$135: sixteen cartridges at $5 ($80), frame and staff at $30, and electronics at $25. An electronics-free version would be about $110. These are engineering estimates, not quotations, and exclude assembly labour. Bicycle-type workshops could make frames and replace hooks; cartridges need a simple flux-trimming jig. Adoption should begin with conservation groups already running patrols, using one comb per team. The main barrier is walking speed: if combing halves distance covered, a 3.1-fold gain per area becomes about 1.5-fold per hour. Teams should therefore comb high-risk lanes rather than entire forests.

## Risk & Counterarguments
**Unexploded ordnance is a stop condition:** never use this contact tool where mines or munitions may remain, including parts of Laos, Cambodia and Vietnam, unless mine-action authorities have cleared the area. A sprung snare can whip the staff, so users need eye protection, gloves and distance. Electrified snares require an insulated staff and separate checks. Dense undergrowth may make combing impractical, and poachers may move off trails or switch to nylon; [WWF notes](https://wwfasia.awsassets.panda.org/downloads/southeast_asia_snaring_crisis_wwf_9july2020_v1_1.pdf) that they adapt. WWF also reports a modelled detection rate near 33%; against that baseline the target gain falls to 2.1 times. Ground nests and sensitive plants should be avoided. Location leaks could help poachers.

## Open Questions & Future Research Directions
What fraction of snares lies in combable lanes, by habitat? How often does a loose noose slide past a hook without seating? Can wider lips or stacked magnets extend locking to 1 mm wire without increasing false locks? Does accumulated magnetite unbalance the bridge faster than hook wiping can correct it? Future variants could use replaceable hook shapes, a two-person wide bar or a small tracked carrier. Non-ferrous snares may need load-extension signatures, since a synthetic line stretches differently from a rooted stem. A separate capture-alert device is still needed for animals already caught. Open waveform sharing should be tested for transfer between forests and wire types.

## Novelty Threshold Justification
**High Novelty, provisional.** The closest mechanism found is [US5848678A](https://patents.google.com/patent/US5848678A/en), a passive permanent-magnet MR clutch whose ferromagnetic member is internal and whose coupling depends on spacing. The closest tool is [US20090223198A1](https://patents.google.com/patent/US20090223198A1/en), a magnetic scrap rake. Neither excerpt describes the claimed combination: (a) a foreign wire bridging an external throat, (b) unbalancing two opposed permanent-magnet loops, (c) stiffening their shared MR film, and (d) triggering a wrap spring that holds steel while plants release. Combining the references would yield a magnetic rake or an internally adjusted clutch, not a contact-selective lock. Three searches cannot establish legal novelty; a professional search remains advisable.

## References & Prior Art Checks
- [O'Kelly et al. 2018, snare detectability](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5792563/)
- [Search effort and snare detectability](https://www.sciencedirect.com/science/article/abs/pii/S0006320719317033)
- [WWF, *Silence of the Snares*, 2020](https://wwfasia.awsassets.panda.org/downloads/southeast_asia_snaring_crisis_wwf_9july2020_v1_1.pdf)
- [US5848678A, passive MR clutch](https://patents.google.com/patent/US5848678A/en)
- [US20090223198A1, magnetic clean-up tool](https://patents.google.com/patent/US20090223198A1/en)
- Ostrom, *Governing the Commons*, 1990 (recalled; commons-governance background)

**Prior art searched** (three searches; result excerpts reviewed, not full documents):
1. "wire snare detection rangers metal detector OR magnetometer OR radar tool find hidden snares forest detectability probability experiment Cambodia". Used: O'Kelly 2018, the search-effort study and WWF 2020.
2. "patent magnetorheological fluid clutch or brake permanent magnet flux path completed by external ferromagnetic object steel wire locks hook, passive ferrous-selective latch". Used: US5848678A.
3. "drag rake comb hook device to sweep trail for snares tripwire detection grapnel ferrous wire magnetic snare removal tool anti-poaching patent". The tool reported shortening this query. Used: US20090223198A1.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/magnetorheological-trail-comb-that-releases-plants-and-locks-onto-hidden-snare-wire)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-magnetorheological-trail-comb-that-releases-plants-and-locks-onto-hidden-snare-wire)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-magnetorheological-trail-comb-that-releases-plants-and-locks-onto-hidden-snare-wire)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Magnetorheological-Trail-Comb-That-Releases-Plants-and-Locks-onto-Hidden-Snare-Wire.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Magnetorheological-Trail-Comb-That-Releases-Plants-and-Locks-onto-Hidd.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Magnetorheological-Trail-Comb-That-Releases-Plants-and-Locks-onto-Hi.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/4srSqeYtZ24m5uEHTEC5npDGs_urSDJku1hnNqiER8U)
- [View Implementation Guide on Arweave](https://arweave.net/jbwifif8H4PoQ1R8Nyl0tvPz57KsORhKPZWjdMluEHY)

**Suggested Citation:**
> Unpatentable.org (2026). *Magnetorheological Trail Comb That Releases Plants and Locks onto Hidden Snare Wire.* Defensive Publication Series.
> https://unpatentable.org/innovation/magnetorheological-trail-comb-that-releases-plants-and-locks-onto-hidden-snare-wire

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Edge & Embedded AI",
  "published": "2026-12-29",
  "arweave_main_tx": "4srSqeYtZ24m5uEHTEC5npDGs_urSDJku1hnNqiER8U",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "jbwifif8H4PoQ1R8Nyl0tvPz57KsORhKPZWjdMluEHY",
  "value_unlocked": "$0.6B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
