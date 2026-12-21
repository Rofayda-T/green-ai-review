# Green AI: Resource Allocation for Sustainable Machine Learning

**A systematic mapping study of 106 primary studies (2020–2026) on how to cut the energy use and carbon footprint of deep learning.**

Graduation research paper, BSc Software Engineering, Haliç University (Istanbul), 2026
Author: **Rofayda Taha** · Advisor: Dr. Mohanad Y. S. Alayedi

![Systematic Mapping Study](https://img.shields.io/badge/Method-Systematic%20Mapping%20Study-22c55e)
![PRISMA 2020](https://img.shields.io/badge/PRISMA-2020-16a34a)
![Studies](https://img.shields.io/badge/Primary%20studies-106-4ade80)

---

## Why this matters

For years AI research chased small accuracy gains with ever-larger models, huge hyperparameter searches and more compute. This is often called **"Red AI"**. Its energy use and carbon emissions are now hard to ignore.

**Green AI** treats efficiency as a first-class metric alongside accuracy: computational cost, energy, carbon footprint (gCO₂e) and hardware use.

Teams usually optimize one piece in isolation (a pruned model here, a GPU power cap there). This study maps the field into **one multi-layer picture** of how those techniques fit together.

## Key findings

| Optimization layer | What it does | Reported reduction |
|---|---|---|
| **Algorithm level** | Pruning, knowledge distillation, quantization-aware training | up to **55%** emissions at the edge |
| **Infrastructure / hardware** | DVFS, GPU power-capping, runtime telemetry | **22.9%** runtime emissions |
| **Macro scheduling** | Moving training across regions and hours to match clean energy | up to **70%** net emissions |

- The largest gains come from **combining** model compression with **carbon-aware scheduling**.
- **Industry vs. academia:** academia focuses on compressing models (fewer FLOPs), while industry keeps models unchanged and shifts *when and where* they run, to protect service-level objectives.
- **Sim-to-real energy gap:** many papers estimate savings in simulation and miss real system effects such as context switches, page faults and multi-tenant contention.

## Methodology

- **Approach:** Systematic Mapping Study following Kitchenham & Charters, with a modified **PRISMA 2020** selection flow.
- **Databases:** IEEE Xplore, ACM Digital Library, SpringerLink, MDPI.
- **Period:** January 2020 – May 2026 (plus key foundational works).
- **Selection:** 138 full-text candidates → **106 included primary studies** with empirical energy or carbon measurements.
- **Quality assessment:** four criteria (empirical validation, energy/carbon metrics, transparency, relevance); a study needed ≥ 3 of 4.

**Search string**
```
("Green AI" OR "Sustainable Computing" OR "Energy-Efficient Machine Learning")
AND ("Resource Allocation" OR "Carbon-Aware Scheduling" OR "Energy Optimization"
     OR "Quantization" OR "Model Compression" OR "Power Management")
```

### Research questions
1. **RQ1:** Which resource allocation methods improve the energy efficiency of ML systems?
2. **RQ2:** How can Green AI approaches be classified by optimization layer and scope?
3. **RQ3:** What empirical evidence exists on energy, carbon, efficiency and model performance?
4. **RQ4:** What gaps and future directions remain?

## Taxonomy

```
Green AI resource allocation
├── 1. Algorithm-Level Optimization        (40 studies, 37.7%)
│      pruning · knowledge distillation · quantization · efficient architectures
├── 2. Infrastructure & Hardware Orchestration (33 studies, 31.1%)
│      DVFS · power-capping · compiler tuning · energy telemetry
└── 3. Macro-Level Spatial-Temporal Scheduling (33 studies, 31.1%)
       geo-distributed placement · temporal workload shifting · RL schedulers
```

Publication activity grew steadily and peaked in **2024** (25 studies).

## Evaluation metrics

- **Complexity:** FLOPs, parameter count, memory footprint.
- **Hardware telemetry:** power (W) and temperature via NVIDIA NVML / Intel RAPL; energy E in kWh.
- **Carbon:** `CO₂e = E_total × CI_regional(t)`
- **Accuracy-per-Watt**, a proposed efficiency ratio:
  ```
  ApW = Model performance (e.g. Top-1 accuracy) / Total energy consumed (kWh)
  ```

## Open challenges and future directions

- Close the **sim-to-real energy gap** with measured, not estimated, energy.
- **Standardize carbon accounting.** Cloud hypervisors often hide hardware power data.
- Build **energy telemetry into IDEs and CI/CD**, so efficiency is checked during development instead of after release.
- **Autonomous carbon-aware orchestration** with deep reinforcement learning.
- **Neuromorphic and edge hardware** for event-driven workloads (10×–100× potential savings).

## Contents

> Update this list to match your actual files.

```
green-ai-review/
├── paper/
│   └── Green_AI_Resource_Allocation_SMS.pdf   # Full paper
├── figures/                                   # PRISMA flow, taxonomy, trends
└── README.md
```

## Citation

```bibtex
@misc{taha2026greenai,
  author = {Rofayda Taha and Mohanad Y. S. Alayedi},
  title  = {Resource Allocation Methodologies for Sustainable Machine Learning:
            A Systematic Mapping Study of Green AI Paradigms},
  school = {Hali{\c{c}} University, Department of Software Engineering},
  year   = {2026}
}
```

## Contact

**Rofayda Taha** · [Portfolio](https://rofayda-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/rofaydataha615/) · rofaydabadertaha@gmail.com
