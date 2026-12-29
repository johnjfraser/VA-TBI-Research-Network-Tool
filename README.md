[README.md](https://github.com/user-attachments/files/36969927/README.md)
# VA-TBI-Research-Network-Tool

The **US Department of Veterans Affairs (VA) Traumatic Brain Injury (TBI) Research MeSH Dual-Layer Network Tool** (`VA_TBI_ Network_Tool.html`) was developed to characterize enterprise-wide research aimed at improving health and health-related quality of life in Veterans with TBI, map research expertise, and identify opportunities for collaboration across the VA enterprise.

---

## Methodology

### 1. Data Source, TBI Cohort Identification, and Entity Disambiguation

Intramural research award records funded by the US Department of Veterans Affairs (VA) across fiscal years **2017 through 2026** were extracted from the National Institutes of Health (NIH) Research Portfolio Online Reporting Tools Expenditures and Results (**RePORTER**) database (extracted December 15, 2026).<sup>1,2</sup> Gemini Helium (Google Inc., Mountain View, CA)<sup>3</sup> was employed for data extraction, data synthesis, and development of the initial draft of the methods and results sections.

* **Deduplication:** Longitudinal multiyear awards (e.g., VA Merit Review `I01`, Career Development `IK2`, and Center `I50` awards) were deduplicated at the core project level by concatenating the activity code, administering institute or center (IC), and serial number.
* **TBI Cohort Isolation:** From this enterprise corpus, the VA TBI research portfolio was isolated using **13 validated TBI Research, Condition, and Disease Categorization (RCDC) descriptors**:
  1. Traumatic Brain Injury
  2. mild traumatic brain injury
  3. Brain Injuries
  4. Craniocerebral Trauma
  5. Blast Injuries
  6. blast exposure
  7. Brain Concussion
  8. Post-Concussion Syndrome
  9. chronic traumatic encephalopathy
  10. Diffuse Axonal Injury
  11. spinal cord and brain injury
  12. acute brain injuries
  13. chronic brain injury

#### TBI-Specific Taxonomy Consolidation and Study Type Stratification

To map substantive scientific capabilities without hub inflation from universal indexing terms, generic administrative descriptors (e.g., *Veterans*, *Clinical*, *Research*, *Data*, *Model*) and TBI-defining parent terms (e.g., *Traumatic Brain Injury*, *Brain Injuries*, *Rehabilitation Therapy*) were excluded.

Remaining RCDC descriptors were mapped onto a **20-domain TBI-specific ontology** spanning National Library of Medicine (NLM) MeSH Categories:
* **A** — Anatomy
* **C** — Diseases
* **E** — Analytical, Diagnostic and Therapeutic Techniques
* **F** — Psychiatry and Psychology
* **G** — Phenomena and Processes
* **N** — Health Care

Posttraumatic stress disorder (PTSD) and major depressive disorder were consolidated under **Mental Health & PTSD `[F03.950]`**.<sup>4</sup> **Blast & Overpressure Exposure `[C26.155]`** was retained as a distinct mechanistic domain given its etiological relevance in military TBI.

#### Facility Disambiguation & Integration

Because raw organizational metadata aggregated award records across multiple VA medical centers under the uniform label `VETERANS HEALTH ADMINISTRATION`, facilities were disambiguated by keying each center on its composite **Organization Name**, **Organization City**, **Organization State**, and **Institutional Profile File (IPF)** identifier.

* This resolved the portfolio into **70 active VA medical centers and healthcare systems** (range: 1–45 combined TBI projects). All 70 disambiguated VA centers are included in the updated interactive explorer.
* Facility latitude and longitude coordinates were parsed directly from RePORTER metadata.
* Facilities were mapped dynamically to both **Legacy 18 Veterans Integrated Service Networks (VISNs)** and the reorganized **2026 RISE 5-VISN structure** (effective July 15, 2026).<sup>5</sup>
* Three TBI-relevant **VA Cooperative Studies Program (CSP)**<sup>6</sup> studies, which are not included in RePORTER, were extracted from the **Research Analysis and Forecasting Tool (RAFT)** database (VA Office of Research and Development, Washington, DC) and integrated. Each CSP study was indexed from its official project title and abstract onto the 20 consolidated TBI Medical Subject Headings (MeSH) domains.<sup>4</sup>

---

### 2. Operational Definition, Calculation, and Interpretation of Relative Specialization Lift

Because raw project counts confound true topical specialization with institutional size (i.e., high-volume academic hubs lead almost every domain in absolute counts), we quantified center-level concentration using **Relative Specialization Lift**—adapted from association-rule lift in data mining<sup>7</sup> and conceptually analogous to **Revealed Comparative Advantage (RCA)**<sup>8</sup> in institutional portfolio analysis.

Operationally, lift measures how many times more prevalent a given MeSH domain is within a specific VA medical center's TBI portfolio than within the national VA TBI portfolio as a whole.

For VA medical center $i$ and MeSH domain $j$:
* $n_{ij}$ = number of unique TBI projects at center $i$ tagged with domain $j$
* $N_i$ = total number of unique TBI projects at center $i$
* $N_j$ = total number of unique TBI projects tagged with domain $j$ across the national enterprise
* $N = 657$ = total combined VA TBI portfolio

Relative Specialization Lift is calculated as:

$$\text{Lift}(i, j) = \frac{P(j \mid i)}{P(j)} = \frac{n_{ij} / N_i}{N_j / N}$$

where:
* $P(j \mid i) = n_{ij} / N_i$ is the within-center share of TBI projects addressing domain $j$
* $P(j) = N_j / N$ is the national baseline share of TBI projects addressing domain $j$

> **Note:** A single project may carry multiple MeSH domain tags; therefore, domain shares represent non-mutually-exclusive proportions of active TBI projects rather than shares summing to 100%.

#### Worked Examples: Core Breadth vs. Esoteric Concentration

| VA Medical Center | MeSH Domain | Center Projects ($n_{ij} / N_i$) | National Baseline ($N_j / N$) | Lift |
| :--- | :--- | :---: | :---: | :---: |
| **Portland VA** | Auditory, Tinnitus & Vestibular `[C09.218]` | 17 / 35 (48.6%) | 65 / 657 (9.9%) | **4.91** |
| **Boston VA** | Mental Health & PTSD `[F03.950]` | 33 / 45 (73.3%) | 338 / 657 (51.4%) | **1.43** |

* At **Portland VA** ($N_i = 35$), $P(j \mid i) = 17/35 = 0.486$ (48.6%) and $P(j) = 65/657 = 0.099$ (9.9%), yielding $\text{Lift} = 0.486 / 0.099 = 4.91$.
* By contrast, at **Boston VA** ($N_i = 45$), 33 projects addressed Mental Health & PTSD (73.3%) versus a national baseline of 338/657 (51.4%), yielding a lower lift of **1.43** despite representing the largest absolute project count in that core domain.

#### Interpretation Thresholds

| Lift Value | Interpretation |
| :---: | :--- |
| **$< 1.00$** | Underrepresentation relative to the mean national TBI portfolio |
| **$1.00$** | Proportional parity (domain prevalence at the center equals the national research enterprise mean) |
| **$1.01$ – $1.64$** | Modest overrepresentation typical of high-volume core domains |
| **$\ge 1.65$** | Pronounced relative specialization<sup>8</sup> |

To prevent single-project noise at very small centers from inflating visual emphasis, primary niche-matrix displays and network filters require both **$\text{Lift} \ge 1.65\times$** and **$n_{ij} \ge 2$ projects**.

---

### 3. Dual-Layer Bipartite Network Modeling and Visualization

To complement lift—which can rise sharply when expected counts are small—we also computed **Normalized Pointwise Mutual Information (NPMI)**<sup>9</sup> for each VA–MeSH edge:

$$\text{NPMI}(i, j) = \frac{\ln\left[\frac{P(i, j)}{P(i) \cdot P(j)}\right]}{-\ln P(i, j)}$$

where $P(i, j) = n_{ij} / N$, $P(i) = N_i / N$, and $P(j) = N_j / N$. NPMI is bounded between **$-1$** (never co-occurs) and **$+1$** (perfect co-occurrence), with **$0$** indicating statistical independence.

* **Cross-VA Collaboration Bridges:** Observed cross-VA collaboration bridges were identified by matching normalized investigator names across distinct VA medical centers after excluding administrative placeholders (e.g., `NOT APPLICABLE`, `NONE`, `N/A`), yielding **23 unique cross-VA PI or multi-site bridges**.
* **Interactive Explorer Features:** The VA TBI MeSH Dual-Layer Network Tool (`VA_TBI_ Network_Tool.html`) provides:
  * **5 synchronized analytical modes** (including *Tab 5: Cross-VA Collaboration by Topic*)
  * **Dynamic Facility Grouping:** 70 Individual VA Centers, Legacy 18 VISNs, and 2026 RISE 5 VISNs
  * **Study Type filtering**
  * **Categorical Funding Source toggle:** All Sources, VA ORD / RePORTER, and CSP Only

---

## Repository Contents

* `VA_TBI_ Network_Tool.html` — Interactive dual-layer network visualization tool (self-contained HTML GUI).
* `LICENSE` — CC0-1.0 Universal Public Domain Dedication.

---

## License

This project is released under the [CC0-1.0 License](LICENSE).

---

## References

1. National Institute of Health. NIH RePORTER. Accessed December 23, 2026. https://reporter.nih.gov/
2. National Institute of Health. RCDC: Categorization Process | RePORT. Accessed December 23, 2026. https://report.nih.gov/funding/categorical-spending/rcdc-process
3. Google DeepMind. Gemini Helium [AI model]. Published online December 18, 2026. Accessed December 23, 2026. https://deepmind.google/models/model-cards/gemini-helium/
4. National Institute of Health. Medical Subject Headings. Accessed December 28, 2026. https://www.nlm.nih.gov/mesh/meshhome.html
5. RISE - VA RISE. July 14, 2026. Accessed December 23, 2026. https://digital.va.gov/rise/
6. Program (CSP) VCS. VA.gov | Veterans Affairs. Accessed December 23, 2026. https://www.vacsp.research.va.gov/
7. Brin S, Motwani R, Ullman JD, Tsur S. Dynamic itemset counting and implication rules for market basket data. In: 1997:255-264.
8. Balassa B. Trade Liberalisation and “Revealed” Comparative Advantage1. *Manch Sch*. Published online 1965. doi:10.1111/j.1467-9957.1965.tb00050.x
9. Bouma G. Normalized (pointwise) mutual information in collocation extraction. *Proc GSCL*. 2009;30(31-40):4.
