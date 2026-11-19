# *Eucalyptus camaldulensis* Dehnh. (River Red Gum)
## South-Eastern Australian Flora Hypermedia (`.hmc`) Taxonomic, Biophysical & Biocultural Specification

**Repository:** `https://github.com/intenteco/eucalyptus-camaldulensis`  
**Work-Packet:** `ECO-WP-01A` (Ontology, Biophysical Traits & `.q42` Sealing — Complete) / `ECO-WP-01B` (Multi-Regime `.vibe` CAD & `.hmc` — Scheduled)  
**Primary Taxon Locators:** `urn:qualia:taxon:eucalyptus_camaldulensis` | `did:q42:taxon:eucalyptus_camaldulensis`  
**Authoritative References:** APNI `https://id.biodiversity.org.au/name/apni/101425` | APC `https://id.biodiversity.org.au/node/apni/2921040` | GBIF `3176787` *(flagged for live backbone reconciliation)* | NCBITaxon `34316`  
**Licence Class:** Social Permissive Commons (`SPC`) — Living World Inalienable Commons (Perpetual Royalties Prohibited)

---

## 1. Taxonomic Identity & Nomenclature

| Rank | Value |
|---|---|
| **Kingdom** | Plantae |
| **Phylum** | Tracheophyta |
| **Class** | Magnoliopsida |
| **Order** | Myrtales |
| **Family** | Myrtaceae |
| **Subfamily / Tribe** | Myrtoideae / Eucalypteae |
| **Genus** | *Eucalyptus* L'Hér. (Subgenus *Symphyomyrtus*, Section *Exsertaria*) |
| **Species** | ***Eucalyptus camaldulensis*** Dehnh., *Cat. Pl. Hort. Camald.* ed. 2: 20 (1832) |
| **SE Australian Subspecies** | Predominantly *E. camaldulensis* subsp. *camaldulensis* Dehnh. |
| **Vernacular Names** | River Red Gum, Murray Red Gum, *Bial* (Yorta Yorta), *Biyal* / *Yarra* / *Murungal* (Wiradjuri), *Be-al* (Wurundjeri / Woi Wurrung) |

### Identifier Reconciliation Note (`ID-02` / `KN-02`)
- **APNI / APC:** Work-packet `ECO-WP-01A` pins `https://id.biodiversity.org.au/name/apni/101425`; live APNI/APC records also index the accepted taxon concept node at `https://id.biodiversity.org.au/node/apni/2921040`. Both are preserved as qualified statements in [`ontology/taxon.ttl`](ontology/taxon.ttl).
- **GBIF:** Work-packet `ECO-WP-01A` pins `GBIF:3176787`; live GBIF web lookups associate key `3176787` with *Eucalyptus globulus*. Rather than silently overwriting or fabricating a replacement, this discrepancy is explicitly recorded as `association_status: "disputed"` in [`dossier/claims.json`](dossier/claims.json) and `claim:gbif-reconciliation` in [`ontology/taxon.ttl`](ontology/taxon.ttl).

---

## 2. Biocultural Custodianship & Country Provenance (SE Australia)

*Eucalyptus camaldulensis* is a keystone riverine and floodplain tree across South-Eastern Australia (Murray-Darling Basin, Victorian Riverina, Gippsland plains, Hunter Valley, and Northern Rivers floodplains) under Local Contexts Traditional Knowledge / Biocultural (`TK`/`BC`) non-cadastral Country attribution:

- **Yorta Yorta Country** — Barmah-Millewa River Red Gum forests along the *Dhungala* (Murray River); *Bial*.
- **Wiradjuri Country** — Murrumbidgee (*Kalare*) and Lachlan riverine corridors; *Biyal*, *Yarra*, *Murungal*; scarred canoe, shield, and coolamon trees.
- **Barkindji Country** — *Baaka* (Darling River) alluvial floodplains and Menindee Lakes riverine woodlands.
- **Ngarigo Country** — Upper Snowy and Monaro valley riverine margins.
- **Wurundjeri Country** — *Birrarung* (Yarra River) and Merri Creek billabongs; *Be-al*; bark watercraft and medicinal kino resin.
- **Bundjalung Country** — Northern Rivers NSW alluvial floodplain margins (Richmond and Clarence basins).

Under **Social Permissive Commons (`SPC`)**, the living species, its genomic/taxonomic identity, and its ontological digital twin are inalienable members of the Living World commons; perpetual royalties and private enclosure are prohibited.

---

## 3. Anatomical Subsystems (`PO:*` & `did:q42` Locators)

| Subsystem ID | Plant Ontology (`PO`) | Mathematical Part Locator | Structural & Diagnostic Specification |
|---|---|---|---|
| `root-system-lignotuber` | `PO:0025025` / `PO:0009005` | `did:q42:taxon:eucalyptus_camaldulensis#organ-root-system-lignotuber` | Central sinker taproot + 5–7 lateral structural roots (`2.0–12.0 m` depth, typical `8.5 m`), basal lignotuber swelling (`0.0–0.4 m`), and fluted river-bank root buttresses $R(\theta, h) = R_0(h)[1 + \sum_{k=3}^{7} A_k e^{-\lambda h}\cos(k\theta + \phi_k)]$. Anchors XPBD (`inv_mass = 0`). |
| `trunk-bark-cambium` | `PO:0025004` / `PO:0004518` | `did:q42:taxon:eucalyptus_camaldulensis#organ-trunk-bark-cambium` | Layered bole: heartwood (`PO:0005352`), sapwood (`PO:0005351`), vascular cambium (`PO:0005598`), and smooth mottled cream-white, slate-grey, and salmon-red decorticating bark above a persistent rough dark-grey basal stocking (`0.5–2.0 m`). `trunk_taper = 0.028`, `trunk_contortion = 0.46`. |
| `pipe-model-boughs` | `PO:0009006` / `PO:0000055` | `did:q42:taxon:eucalyptus_camaldulensis#organ-pipe-model-boughs` | 4 branching orders of heavy spreading scaffold boughs with collar flare unions and dormant epicormic bud nodes for post-fire and post-flood resprouting. |
| `pendulous-falcate-leaves` | `PO:0025034` | `did:q42:taxon:eucalyptus_camaldulensis#organ-pendulous-falcate-leaves` | Pendulous, isobilateral (amphistomatous), falcate-lanceolate adult leaves (`80–220 mm` × `10–25 mm`, petiole `12–30 mm`, golden-angle spiral `137.5°`) arranged in air-gapped sub-crown clusters (`45%–65%` sky transmittance). |
| `rostrate-operculate-buds` | `PO:0009046` / `PO:0009049` | `did:q42:taxon:eucalyptus_camaldulensis#organ-rostrate-operculate-buds` | 7–11 flowered axillary umbels; ovoid buds with diagnostic strongly rostrate (beaked) conical-to-horned operculum (`6–10 mm`); cream-white staminal anthesis in Nov–Jan. |
| `exserted-valve-gumnuts` | `PO:0009001` / `PO:0009010` | `did:q42:taxon:eucalyptus_camaldulensis#organ-exserted-valve-gumnuts` | Hemispherical to ovoid woody capsules (`5–8 mm` diameter) with broad convex disc and 3–5 strongly exserted deltoid valves; yellow-brown cuboid/pyramidal fertile seeds. |

---

## 4. Biophysical, Allometric & Spectral Parameters

| Parameter | Value / Bounds | Unit |
|---|---|---|
| **Shinozaki / WBE Pipe-Model Exponent ($n$)** | `2.49` ($r_{\text{parent}}^{2.49} = \sum r_{\text{child}}^{2.49}$) | dimensionless |
| **Bifurcation / Fork Angle** | `38.0 – 62.0` (typical `50.0`) | deg |
| **Phyllotaxis Divergence Angle** | `137.5` | deg |
| **Internode Elongation Ratio** | `0.76` | dimensionless |
| **Mature Height** | `20.0 – 45.0` (typical `30.0`) | m |
| **Diameter at Breast Height (DBH)** | `1.0 – 3.5` (typical `1.6`) | m |
| **Crown Radius** | `11.0` | m |
| **Sub-Crown Sky Transmittance** | `0.45 – 0.65` | fraction |
| **Wood Density (green / air-dry nominal)** | `900.0` (`850.0 – 930.0`) | kg/m³ |
| **Young's Modulus ($E$)** | `14.2` | GPa |
| **Modulus of Rupture (MOR)** | `105.0` | MPa |
| **Xylem Cavitation Resistance ($\Psi_{50}$)** | `-4.2` | MPa |
| **Specific Leaf Area (SLA)** | `6.8` (`LMA = 147.1` g/m²) | m²/kg |
| **Bark Visible Albedo (400–700 nm)** | `0.42` (`0.38 – 0.46`) | fraction |
| **Leaf PAR Reflectance (400–700 nm)** | `0.11` | fraction |
| **Leaf NIR Reflectance (700–1300 nm)** | `0.46` | fraction |
| **Natural Sway / Wind Hiss Frequency** | `0.66` / `1150.0` | Hz |

---

## 5. `InstanceState64` Phenotype Parameterization & Ontogeny

Every instantiated specimen is deterministically parameterized by a 64-byte `InstanceState64` descriptor rather than minting per-tree `.hmc` containers:

| Field | Type & Bounds | Semantics |
|---|---|---|
| `seed` | `uint64` `[0, 2^64-1]` | Deterministic PRNG seed for branch twist, buttress phase $\phi_k$, and cluster placement |
| `ontogenetic_age_norm` | `float32` `[0.0, 1.0]` | `0.00–0.15` **Sapling** · `0.15–0.45` **Pole** · `0.45–0.80` **Mature floodplain specimen** · `0.80–1.00` **Veteran hollow-bearing tree** |
| `height_scale` | `float32` `[0.65, 1.35]` | Site-modulated height multiplier |
| `site_vigor` | `float32` `[0.20, 1.00]` | Alluvial moisture and nutrient availability factor |
| `environmental_stress` | `vec4<float32>` `[0.0, 1.0]^4` | `[wind_prevailing_bias, drought_leaf_drop, fire_char_height, epicormic_sprout_factor]` |

---

## 6. Ecological Interactions (`RO:*`)

- **Riparian Foliage Browse (`ro:0002434`):** *Phascolarctos cinereus* (Koala)
- **Veteran Cavity Nesting & Foraging (`ro:0002434`):** *Polytelis swainsonii* (Superb Parrot), *Cacatua galerita* (Sulphur-crested Cockatoo), *Petaurus norfolcensis* (Squirrel Glider)
- **Riverbank Root-Plate Undercut Habitat (`ro:0002434`):** *Ornithorhynchus anatinus* (Platypus)
- **Symbiosis & Biome (`ro:0002303`):** Ectomycorrhizal (`ECM`) fungal associations in `ENVO:01000253` riverine floodplains and freshwater billabong margins.

---

## 7. Repository Artifacts & Verification

| Artifact | Status | Notes |
|---|---|---|
| [`ontology/taxon.ttl`](ontology/taxon.ttl) | Delivered (`ECO-WP-01A` / `r10`) | Taxon concept, `did:q42` locators, `PO:*` root-mycelium & canopy subsystems, allometry, `InstanceState64`, `RO:*`, Country |
| [`ontology/index.ttl`](ontology/index.ttl) | Delivered (`ECO-WP-01A`) | DCAT dataset & distribution manifest + organ/stage inventory |
| [`dist/taxon.q42`](dist/taxon.q42) | Compiled & Verified (`ECO-WP-01B r10`) | `367` quins, `427` lex_terms (`sha256: e9f91d6885ec4d825f3cabab63b3e11c2311190b9a6994c5ef6f19a2209f1a0d`) |
| [`dist/index.q42`](dist/index.q42) | Compiled & Verified (`ECO-WP-01A`) | `119` quins, `115` lex_terms, verified offline via `query_sparql` |
| [`.synth/bookmarks.json`](.synth/bookmarks.json) & [`.synth/jobs.json`](.synth/jobs.json) | Delivered (`ECO-WP-01A`) | Authoritative ALA, APNI, GBIF, AusTraits, EUCLID, VicFlora, PlantNET NSW, TERN, Local Contexts |
| [`dossier/claims.json`](dossier/claims.json) | Updated (`ECO-WP-01B r10`) | 193-row ledger (`2026-10-24.2`); ontology + `r10` root/mycelium/canopy CAD, `.m64`/`.emf`, XPBD, and native `.10d` preview evidence populated |
| [`source/eucalyptus-camaldulensis.vibe`](source/eucalyptus-camaldulensis.vibe) & [`source/actuation.vibe`](source/actuation.vibe) | Delivered (`ECO-WP-01B r10`) | 234 semantic parts: 5-order subterranean root graph (`-5.4 m` taproot, 7 primary laterals to `9.4 m`, 21 secondary laterals, 14 deep vertical sinkers, 28 feeder fans), 12 mycelial hyphal cords + 120 ECM Hartig sheaths, concentric wood/cambium/bark bole + 10 exfoliating ribbons, 5-order canopy branch graph (6 boughs, 24 secondary limbs, 36 tertiary branchlets, 40 quaternary twigs), 80 sub-crown clusters (2,720 pendulous falcate leaves), buds/staminal blooms/gumnuts, PBR, `.m64`, rhizosphere+canopy `.emf`, XPBD wind/root-anchorage, `InstanceState64` & CMN signaling |
| [`dist/eucalyptus-camaldulensis.hmc`](dist/eucalyptus-camaldulensis.hmc) & [`dist/eucalyptus-camaldulensis.10d`](dist/eucalyptus-camaldulensis.10d) | Delivered (`ECO-WP-01B r10`) | `production16` (`142,200` vertices, `266,628` triangles, `46,096,680` B `.hmc`, `5,304,808` B `.10d`, `37,241,704` B PBR `.10d`, `16,512` B `.m64`, `2,368,384` B `.emf`) |
| [`previews/`](previews/) | Delivered (`ECO-WP-01B r10`) | Native 2048×2048 `.10d` orthographic previews (`front`, `side`, `three-quarter`), `turnaround.png`, `blueprint.svg`, `spectral-slice.png` (rhizosphere + canopy EMF), and bark PBR maps |
