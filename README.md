<!--
  Findings below are the state of the analysis as recorded during revision. Check every number and claim against your FINAL submitted version before publishing.
  Do not commit raw WVS or Asian Barometer microdata. Both have their own access terms. Ship scripts and download instructions instead.
-->

# Divided Retrospection: Testing the Ethnic Modetation of Asymmetric Economic Voting in Malaysia

**Do Malaysian voters punish incumbents for bad economic times? Do losses weigh more than gains? Does ethnicity change the answer?**

![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![fixest](https://img.shields.io/badge/fixest-feglm-276DC3?style=flat-square)
![Data](https://img.shields.io/badge/data-WVS_·_Asian_Barometer_·_OpenDOSM-555?style=flat-square)

Undergraduate dissertation (POLS0102), BSc PPE with Social Data Science, UCL. Supervisor: Prof. Roland Kappe.
📄 [Read the dissertation (PDF)](https://github.com/user-attachments/files/35847473/MSIA_ECONOMIC_VOTING_PUBLIC.POLS0102.pdf)

---


## Summary

Most economic voting research comes from Western democracies. Malaysia is a useful contrast: a long-dominant ruling coalition (Barisan Nasional) and an ethnic redistribution regime, the New Economic Policy (NEP). I link individual-level survey responses to **objective state-level unemployment and GDP data** and test three hypotheses:

| | Hypothesis | Result |
|---|---|---|
| **H1** | Worse economic conditions lower support for the incumbent | **Supported for unemployment** (not GDP or inflation) in pooled models with state-clustered SEs; weaker with state fixed effects |
| **H2** | Losses count more than gains (loss aversion, Prospect Theory) | **Null.** No asymmetry under the magnitude-equality Wald test (β<sub>L</sub> + β<sub>G</sub> = 0) in either data source |
| **H3** | The effect differs between Bumiputera and non-Bumiputera voters | **Null** in both linear and asymmetric forms |

The contribution, stated narrowly: **the first individual-level evidence linking objective state-level macroeconomic conditions to incumbent vote choice in Malaysia.** The null results matter too. The asymmetry often assumed in this literature, and the ethnic moderation you might expect under the NEP, do not appear here.

## Data

| Source | Use | Access |
|---|---|---|
| World Values Survey, Waves 6–7 | Vote choice, linked to state economic data | Free registration at worldvaluessurvey.org |
| Asian Barometer Survey, Waves 3–6 | Subjective economic perceptions (complementary analysis) | Application to ABS |
| OpenDOSM | State-level unemployment and GDP | Open data |

## Methods

- **Model:** fixed-effects logistic regression (`fixest::feglm`); average marginal effects and predicted probabilities via `marginaleffects`
- **Inference:** standard errors clustered by state. `clubSandwich` CR2 is the small-cluster robustness check.
- **Timing:** lagged two-year unemployment window (t−1 to t−3), chosen on causal-ordering grounds relative to survey fieldwork
- **Asymmetry:** gain–loss decomposition relative to the year before the window. The test is β<sub>L</sub> + β<sub>G</sub> = 0, which tests equal magnitude. An earlier draft used β<sub>G</sub> = β<sub>L</sub>, the wrong test, and I corrected it.
- **Pre-specified rule:** H2 and H3 are tested only on indicators with a significant H1 baseline
- **State fixed effects:** left out of the primary models, because cross-state variation is the comparison the theory is about (Kropko & Kubinec 2020). They are reported as a supplementary within-state question.

## Lessons

✍️ <!-- 3–4 sentences in your own voice. Strong material here: catching and correcting the wrong Wald test; refusing to
     specification-shop when the lag window weakened H3; reading the WVS/ABS asymmetry inversion as a measurement problem
     rather than a finding. This is where an employer sees research judgement. -->

## Repository structure

```
malaysia-economic-voting/
├── R/
│   ├── 01_clean_wvs.R
│   ├── 02_clean_abs.R
│   ├── 03_link_opendosm.R      # state-year unemployment & GDP, lag windows, gain/loss split
│   ├── 04_models_h1.R
│   ├── 05_models_h2_h3.R
│   └── 06_figures_tables.R
├── data/
│   ├── README.md               # how to obtain WVS/ABS; raw files are NOT committed
│   └── opendosm/               # small open-data extracts (OK to commit)
├── output/{figures,tables}/
├── paper/dissertation.pdf
├── renv.lock                   # pinned package versions
└── README.md
```

To reproduce: get the survey files (see `data/README.md`), run `renv::restore()`, then run the scripts in `R/` in order.

---
<sub>Part of [Loon Wei's portfolio](https://github.com/LoonWeiFoo) · conflict data, political economy, defence policy</sub>
