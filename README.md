# Fuzzy Ontology-Driven Sweethearting Detection

Code and ontology for the paper:

> Rashmi S R, Krishnan Rangarajan and Samyak Jayaram. *A Fuzzy Ontology-Driven Inference Framework for Graded Sweethearting Detection from Retail Point-of-Sale Transaction Logs.* (under review, 2026)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Rashmimugdha/fuzzy-sweethearting/blob/main/notebooks/fuzzy_sweethearting.ipynb)

## What this repository contains

The framework represents point-of-sale (POS) transactions in a fuzzy OWL 2 ontology and assigns each transaction graded memberships in **PureError**, **MildFavouritism** and **CashierFraud** (deliberate sweethearting) with a small, weighted Mamdani rule base. All five input variables are derived from POS transaction logs:

| Variable | Abbreviation | Meaning |
|---|---|---|
| Scan-avoidance ratio | SA | Share of scan attempts that did not register an item |
| Void frequency | VF | Post-scan voids per transaction |
| Manual price-cut | MPC | Percentage below shelf price |
| Cashier-customer familiarity | FAM | How often the pair has transacted together (from anonymized customer IDs) |
| Scan-rate deviation | SR | `max(0, 1 - r_t / r_c)`: how far the registered scanning rate falls below the cashier's normal rate |

```
fuzzy-sweethearting/
├── notebooks/
│   └── fuzzy_sweethearting.ipynb   # reproduces every figure (1-9), table and number in the paper
├── ontology/
│   └── sweethearting.owl           # fuzzy OWL 2 ontology (RDF/XML), as exported by the notebook
├── requirements.txt
├── CITATION.cff
└── LICENSE
```

## How to reproduce

**In Google Colab (easiest):** click the *Open in Colab* badge above, then *Runtime → Run all* (about 10 minutes on a CPU runtime). The notebook installs its dependencies, downloads the DATA MINING CUP 2019 data from a pinned public mirror, checks the files against MD5 checksums and reproduces every result. All random seeds are fixed.

**Locally:**

```bash
git clone https://github.com/Rashmimugdha/fuzzy-sweethearting.git
cd fuzzy-sweethearting
pip install -r requirements.txt
jupyter notebook notebooks/fuzzy_sweethearting.ipynb
```

Built-in checks stop the notebook if any value printed in the paper changes. The baseline results in Table 5 depend on the
scikit-learn version, which the notebook pins to 1.9.1.

The notebook also tests the fixes for the two coverage gaps discussed in Section 4.3, on a copy of the rule base.

## Data

The experiments use the public [DATA MINING CUP 2019](https://www.data-mining-cup.com/reviews/dmc-2019/) self-checkout fraud data (1,879 training and 498,121 test sessions). The data are **not** redistributed here; the notebook downloads them automatically. Please respect the competition's terms of use.

## Citation

If you use this code, please cite the paper (see `CITATION.cff`).

## License

Code is released under the MIT License (see `LICENSE`).

## Contact

Rashmi S R (rashmi-cs@dayanandasagar.edu), Department of Computer Science and Engineering, Dayananda Sagar College of Engineering, Bangalore, India.
