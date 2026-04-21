<div align="center">

# 🔐 Privacy-Preserving Federated Learning in Cloud Healthcare

### A PRISMA 2020 Systematic Literature Review of 30 peer-reviewed studies on privacy techniques, threat models, and defensive trade-offs in distributed medical AI

<br>

[![Methodology](https://img.shields.io/badge/Methodology-PRISMA_2020-0969DA?style=flat-square)](https://prisma-statement.org/)
[![Studies Reviewed](https://img.shields.io/badge/Studies_Reviewed-30-1F883D?style=flat-square)](#-prisma-2020-workflow)
[![Databases](https://img.shields.io/badge/Databases-IEEE_·_PubMed_·_Scopus_·_ACM-8250DF?style=flat-square)](#)
[![Domain](https://img.shields.io/badge/Domain-Healthcare_AI_/_Privacy_ML-CF222E?style=flat-square)](#)
[![Status](https://img.shields.io/badge/Status-Completed-1F883D?style=flat-square)](#)

<br>

<img src="assets/fl-threat-architecture.svg" alt="FL Threat Architecture" width="100%"/>

</div>

---

## 📖 At a Glance

> Federated Learning (FL) lets hospitals train shared ML models **without centralising patient data** — but FL alone is not privacy. Gradient updates leak. Cloud aggregators aren't trustworthy. And regulation (GDPR, HIPAA) demands more than "we promise."
>
> This review cuts through the noise — synthesising **five years of research** into a structured, critical analysis of what works, what breaks, and what's missing.

| | |
|---|---|
| **Module** | Privacy and Network Security |
| **Institution** | University of Salford — MSc Cybersecurity, Threat Intelligence and Forensics |
| **Module Leader** | Dr. Muhammad Ateeq |
| **Authors** | Jegan Kamalnath · Alen Antony *(Group 6)* |
| **Submission** | April 2026 |
| **Method** | PRISMA 2020-compliant Systematic Literature Review |
| **Corpus** | 30 peer-reviewed studies (2020–2025) drawn from IEEE Xplore, PubMed/MEDLINE, Scopus, ACM DL |

---

## 🎯 Why This Review Matters

Healthcare is the single most valuable — and most regulated — data domain in ML. Hospitals sit on decades of radiology, EHR, and genomic data that could transform diagnostics, but **can't be centralised**. Federated Learning promised a solution. Recent research shows that promise has cracks.

This review answers **nine research questions** spanning technique effectiveness, cloud threat models, real-world deployment, and regulatory alignment. The headline finding is uncomfortable:

> **No single privacy-preserving technique dominates all dimensions. Every mechanism trades one property for another.**

Healthcare FL needs *hybrid* defences — and the literature still hasn't converged on what "good enough" looks like.

---

## 🔬 PRISMA 2020 Workflow

<table>
<tr>
<td width="50%" valign="top">

A four-stage funnel reduced **128 initial records** to **30 high-quality studies** included in synthesis:

```
IDENTIFICATION
└── Database search (4 sources)          n = 128
    └── Duplicates removed               n = −26
        └── SCREENING
            └── Title/abstract           n = 102
                └── Excluded             n = −41
                    └── ELIGIBILITY
                        └── Full-text    n =  61
                            └── Excluded n = −17
                                └── QUALITY ASSESSMENT
                                    └── 14-criterion QA
                                        └── Failed QA     n = −14
                                            └── INCLUDED ✓
                                                n =  30
```

</td>
<td width="50%" valign="top">

**Key methodological decisions**

- **4 databases + 1 snowball source** — IEEE Xplore, PubMed/MEDLINE, Scopus, ACM DL; Google Scholar for citation snowballing
- **Database-specific Boolean queries** — tuned per index (e.g. MeSH on PubMed, TITLE-ABS-KEY on Scopus)
- **Temporal window 2020–2025** — FL moves fast; earlier seminal work (McMahan 2017, Dwork 2006) retained as background
- **14-question quality instrument** — custom-designed; covers threat modelling, non-IID evaluation, regulatory alignment, scalability
- **QA threshold ≥ 5.0 / 14.0** — excludes technically thin or under-reported studies
- **Inter-rater agreement** — Cohen's κ ≥ 0.70 target during extraction

</td>
</tr>
</table>

---

## ❓ Research Questions

<details>
<summary><b>Click to expand — 9 research questions driving the review</b></summary>

<br>

| RQ | Question |
|----|----------|
| **RQ1** | What privacy-preserving methods have been proposed for FL in cloud healthcare, and how do they compare? |
| **RQ2** | What are the main privacy risks and attack vectors against healthcare FL in the cloud? |
| **RQ3** | What are the major constraints and trade-offs (compute, communication, utility) of existing solutions? |
| **RQ4** | What gaps exist in the literature and what are promising future research directions? |
| **RQ5** | How well do privacy-preserving FL methods address cloud-specific constraints (bandwidth, heterogeneity, regulation)? |
| **RQ6** | How do private FL models cope with non-IID data across geographically distributed institutions? |
| **RQ7** | How effective are current defences against gradient inversion and membership inference attacks? |
| **RQ8** | What real-world healthcare FL deployments exist, and how do claims compare to simulation-based tests? |
| **RQ9** | Which cloud deployment models have been studied, and how does context affect mechanism selection? |

</details>

---

## ⚔️ Attack Surface

Six attack classes emerged across the corpus — but the literature is *heavily* skewed toward passive inference attacks. Active integrity threats (poisoning, Sybil) remain under-researched in healthcare FL, despite having direct clinical safety consequences.

<div align="center">
  <img src="assets/fl-attack-taxonomy.svg" alt="FL Attack Taxonomy" width="100%"/>
</div>

### Five Formal Adversary Models

The review reconstructs each attack against a consistent cryptographic adversary framework:

| Adversary | Role | Knowledge | Goal |
|-----------|------|-----------|------|
| 🎭 **Honest-but-Curious (HbC)** | aggregator / client | full transcript | infer private info from observation |
| 😈 **Malicious Active** | client / server | full protocol | corrupt model or reconstruct data |
| ⚔️ **Byzantine** | subset of clients | other clients' distributions | poison via crafted gradients |
| 🔍 **Inference-Only External** | third-party observer | black-box oracle `O(·)` | membership / attribute inference |
| 🤝 **Colluding Parties** | *t*-subset of clients | shared transcripts | reconstruct honest inputs |

> Most studies default to the **HbC aggregator** assumption — but cloud deployments arguably warrant a stronger malicious-active model, a point many papers glossed over.

---

## 🛡️ Privacy-Preserving Techniques: Compared

The review evaluates **seven approaches across five dimensions**. The honest answer: *there are no silver bullets.*

<div align="center">
  <img src="assets/fl-technique-comparison.svg" alt="Technique Comparison Matrix" width="100%"/>
</div>

### Key technical findings

<table>
<tr>
<td width="50%" valign="top">

**Differential Privacy (18/30 studies)**
- Most common technique due to low cost + formal ε-guarantees
- Central DP vs Local DP: **at ε=10, central DP → 1.2% accuracy drop; LDP → 6.8%**
- Central DP assumes honest aggregator — unsafe for untrusted clouds
- Moments accounting (Rényi divergence) enables tighter privacy budgets across T rounds

**Homomorphic Encryption**
- CKKS in MetisFL: **~7% overhead** (vs 20–30% for Paillier)
- Multi-key FHE suffers **privacy budget explosion** as client count grows
- No accuracy loss — strongest cryptographic choice when compute allows

</td>
<td width="50%" valign="top">

**Secure Multi-Party Computation**
- Shamir secret sharing + gradient masking
- **Quadratic communication cost** — breaks beyond ~50 clients
- TEE-backed secure aggregation (SGX/SEV) mitigates scaling but adds hardware trust + side-channel risk

**Blockchain FL**
- Smart contracts enforce aggregation integrity, eliminate single point of failure
- **~22% communication overhead** + non-trivial on-chain storage
- Solves aggregator manipulation, but poor fit for bandwidth-constrained clinical networks

</td>
</tr>
</table>

---

## 🧩 Cryptographic Foundations

Every technique in this review reduces to one of these primitives. The review provides formal definitions and FL-specific implementations:

<details>
<summary><b>Click to expand — formal definitions</b></summary>

<br>

**(ε, δ)-Differential Privacy**

> A mechanism *M* satisfies (ε, δ)-DP if for all outputs *S* and adjacent datasets *D*, *D*′:
> `Pr[M(D) ∈ S] ≤ e^ε · Pr[M(D') ∈ S] + δ`
>
> **In FL:** Gaussian mechanism adds noise `N(0, σ²·Δf²)` to aggregated gradients. DP-SGD clips per-sample gradients to sensitivity Δf before noise addition.

**Homomorphic Encryption (CKKS)**

> `Enc(m₁) ⊕ Enc(m₂) = Enc(m₁ + m₂)` — supports approximate arithmetic over real vectors.
>
> **In FL:** each client encrypts gradient `gᵢ` under public key `pk`; aggregator computes `Enc(Σgᵢ)` without ever decrypting.

**Shamir's Secret Sharing**

> Secret *s* split into *n* shares; any *t* shares reconstruct *s* via Lagrange interpolation; fewer than *t* reveal nothing.
>
> **In FL:** gradient `gᵢ` split across *n* servers; `Σgᵢ` only recoverable via *t*-of-*n* cooperation.

**Secure Aggregation (SecAgg)**

> Aggregator's view of individual updates is computationally indistinguishable from a simulation given only the sum.
>
> **In FL:** pairwise masks that sum to zero; dropout-robust through secret-shared mask seeds (Bonawitz et al., 2017).

</details>

---

## 🕳️ Research Gaps Identified

After synthesising 30 studies, seven recurring blind spots emerged. These are where the **next generation of healthcare FL research needs to focus**:

| # | Gap | Why It Matters |
|---|-----|----------------|
| 1 | **Vertical FL underrepresented** | Real clinical scenarios split *features* across institutions (imaging ↔ genomics ↔ EHR). HFL-centric defences don't transfer. |
| 2 | **No standardised benchmarks** | Federated healthcare ML lacks a MIMIC-III equivalent — cross-study comparisons are unreliable. |
| 3 | **Active integrity attacks ignored** | Model/data poisoning under-studied despite having *clinical safety* implications (biased diagnoses, backdoored models). |
| 4 | **Regulatory alignment only technical** | Papers claim GDPR/HIPAA compliance without engaging legal definitions of *personal data*, *consent*, *right to erasure*. |
| 5 | **Real-world deployment rare** | Simulation dominates. Organisational governance, hospital-network realities, and clinician workflows barely addressed. |
| 6 | **Non-IID data handling** | Most privacy evaluations use IID splits. Severe non-IID — the actual healthcare condition — is understudied. |
| 7 | **Post-quantum gap** | CKKS and Paillier rest on assumptions a large quantum computer would break. **Healthcare data outlives today's crypto.** None of 30 studies addressed this. |

---

## 💡 Recommendations

<table>
<tr>
<td width="33%" valign="top">

### 🏗️ For System Designers

Use **hybrid DP + secure aggregation** as a pragmatic baseline.

- Formal ε-guarantees
- Feasible compute cost
- Broad defence coverage

For highly sensitive categories (genomic, mental health), set **ε ≤ 5**.

</td>
<td width="33%" valign="top">

### ☁️ For Cloud Operators

Adopt a **zero-trust architecture**.

- Never trust the aggregator
- Run aggregation inside TEEs
- Or operate entirely over HE-ciphertexts with client-controlled keys

Honest-but-curious is not a safe cloud assumption.

</td>
<td width="33%" valign="top">

### 🏥 For Healthcare Institutions

Apply **Local DP as a minimum** alongside any central mechanism.

- Defence-in-depth
- Protects against both local *and* external attackers
- Independent of aggregator trust

</td>
</tr>
</table>

### 🚀 Future Research Priorities

1. **Privacy-preserving Vertical FL** for multi-modal healthcare data fusion
2. **Standardised benchmark suites** reflecting realistic heterogeneity and adversarial conditions
3. **Compliance-by-construction** FL frameworks with cryptographic audit trails for GDPR/HIPAA
4. **Post-quantum FL** leveraging NIST-standardised (2024) lattice-based primitives
5. **Real clinical network studies** to validate simulation findings and surface governance challenges

---

## 📁 Repository Structure

```
.
├── README.md                                         # You are here
├── LICENSE                                           # Academic use license
├── .gitignore
├── assets/
│   ├── fl-threat-architecture.svg                    # End-to-end FL threat surface
│   ├── fl-attack-taxonomy.svg                        # Six attack classes visualised
│   └── fl-technique-comparison.svg                   # Trade-off matrix across 5 dimensions
└── paper/
    └── Privacy_Preserving_FL_Healthcare_SLR.pdf      # Full systematic literature review
```

---

## 🛠️ Skills & Topics Demonstrated

<div align="center">

![Federated Learning](https://img.shields.io/badge/Federated_Learning-FF6B6B?style=for-the-badge&logoColor=white)
![Differential Privacy](https://img.shields.io/badge/Differential_Privacy-4ECDC4?style=for-the-badge&logoColor=white)
![Homomorphic Encryption](https://img.shields.io/badge/Homomorphic_Encryption-556270?style=for-the-badge&logoColor=white)
![SMPC](https://img.shields.io/badge/SMPC-C7F464?style=for-the-badge&logoColor=black)
![PRISMA 2020](https://img.shields.io/badge/PRISMA_2020-0969DA?style=for-the-badge&logoColor=white)
![GDPR](https://img.shields.io/badge/GDPR-003399?style=for-the-badge&logoColor=white)
![HIPAA](https://img.shields.io/badge/HIPAA-DC382D?style=for-the-badge&logoColor=white)
![Threat Modelling](https://img.shields.io/badge/Threat_Modelling-CF222E?style=for-the-badge&logoColor=white)

</div>

- 📚 **Systematic Literature Review** methodology (PRISMA 2020)
- 🔐 **Privacy-preserving ML** — DP, HE, SMPC, Secure Aggregation, TEE
- 🛡️ **Threat modelling** — formal adversary taxonomies, attack surface mapping
- ☁️ **Cloud security architecture** — trust boundaries, zero-trust design
- ⚖️ **Regulatory compliance** — GDPR, HIPAA, data protection by design
- 🔬 **Academic research** — critical synthesis, comparative analysis, gap identification
- 📊 **Technical writing** — IEEE format, formal notation, structured argumentation

---

## 📖 How to Cite

If this review informs your academic work, please cite:

```bibtex
@techreport{kamalnath_antony_2026_fl_healthcare_slr,
  author      = {Kamalnath, Jegan and Antony, Alen},
  title       = {{Privacy-Preserving Techniques for Federated Learning
                 in Cloud-Based Healthcare Systems: A Systematic
                 Literature Review}},
  institution = {University of Salford, School of Science,
                 Engineering and Environment},
  type        = {MSc Coursework — Privacy and Network Security},
  year        = {2026},
  address     = {Manchester, UK}
}
```

---

## 📚 Key References

<details>
<summary><b>Foundational works cited in the review</b> (full list in the paper)</summary>

<br>

**Federated Learning foundations**
- McMahan, H. B. et al. (2017). *Communication-Efficient Learning of Deep Networks from Decentralized Data.* AISTATS.
- Kairouz, P. et al. (2021). *Advances and Open Problems in Federated Learning.* Foundations and Trends in ML.
- Bonawitz, K. et al. (2017). *Practical Secure Aggregation for Privacy-Preserving Machine Learning.* ACM CCS.

**Privacy primitives**
- Dwork, C. et al. (2006). *Calibrating Noise to Sensitivity in Private Data Analysis.* TCC.
- Abadi, M. et al. (2016). *Deep Learning with Differential Privacy.* ACM CCS.

**Attacks on FL**
- Shokri, R. et al. (2017). *Membership Inference Attacks Against Machine Learning Models.* IEEE S&P.
- Zhu, H. et al. (2019). *Deep Leakage from Gradients.* NeurIPS.
- Geiping, J. et al. (2020). *Inverting Gradients — How Easy Is It to Break Privacy in Federated Learning?* NeurIPS.
- Melis, L. et al. (2019). *Exploiting Unintended Feature Leakage in Collaborative Learning.* IEEE S&P.

**Review methodology**
- Page, M. J. et al. (2021). *The PRISMA 2020 Statement.* BMJ.
- Kitchenham, B. & Charters, S. (2007). *Guidelines for Performing Systematic Literature Reviews in Software Engineering.*

**Healthcare FL — recent**
- Rieke, N. et al. (2020). *The Future of Digital Health with Federated Learning.* npj Digital Medicine.
- Guan, C. et al. (2024). *MetisFL: Federated Learning for Neuroimaging with Privacy-Preserving Encryption.* Patterns, Cell Press.
- Bouacida, N. & Mohapatra, P. (2021). *Vulnerabilities in Federated Learning.* IEEE Access.

</details>

---

## 👥 Authors

<table>
<tr>
<td width="50%" valign="top">

### Jegan Kamalnath
*MSc Cybersecurity, Threat Intelligence and Forensics*
University of Salford

**Contributions**
- Introduction & Research Questions
- Technical Background (adversary taxonomy, formal definitions)
- Methodology (PRISMA protocol, 14-question QA instrument)
- Final proofreading & formatting

</td>
<td width="50%" valign="top">

### Alen Antony
*MSc Cybersecurity, Threat Intelligence and Forensics*
University of Salford

**Contributions**
- Results & Findings (comparative analysis, attack taxonomy)
- Challenges & Limitations
- Conclusion & Future Work
- Abstract

</td>
</tr>
</table>

> Produced for the *Privacy and Network Security* module under the supervision of **Dr. Muhammad Ateeq**.

---

## 📄 License

This repository is released for **academic and educational purposes only**. See [LICENSE](LICENSE) for full terms. The paper is provided for reference — please cite appropriately if used in academic work.

---

<div align="center">

### *"Federated learning alone does not guarantee privacy.*
### *With the right combination of techniques — it can come close."*

<br>

**⭐ If this work helped your research, a star is appreciated.**

</div>
