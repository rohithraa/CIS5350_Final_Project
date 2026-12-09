# CIS5350_Final_Project
Final Project using depMap to analyze BCL6 dependency on Tumour cells

<span style='font-size:large'>**Questions:**</span>

1\.	Which lymphoma subtypes depend on BCL6 most strongly?

2\.	Does dependency differ between the two DLBCL cell-of-origin subtypes, germinal-centre B-cell (GCB) and activated B-cell (ABC)?

3\.	Which other genes have knockout profiles that track BCL6's across all cell lines (co-essentiality), suggesting a shared pathway or complex?

<span style='font-size:large'>**Data:**</span>



| Source | File | Used for |
|---|---|---|
| DepMap 26Q3 | `CRISPRGeneEffect.csv` | Chronos gene effect (main outcome) |
| DepMap 26Q3 | `CRISPRGeneDependency.csv` | Dependency probability (dependent / independent call) |
| DepMap 26Q3 | `Model.csv` | Cell line name, lineage, disease, subtype, RRID |
| DepMap 26Q3 | `OmicsExpressionTPMLogp1HumanProteinCodingGenes.csv` | BCL6, MYC, BCL2 expression (log2 TPM+1) |
| DepMap 26Q3 | `OmicsSomaticMutations.csv` | CREBBP, EP300, TP53, EZH2 mutations |
| DepMap 26Q3 | `OmicsFusionFiltered.csv` | BCL6 fusions |
| DepMap 26Q3 | `CRISPRInferredCommonEssentials.csv` | Genes removed before co-essentiality |
| Cellosaurus API | NCIt codes C36080 (GCB), C36081 (ABC) | Cell of origin, matched on RRID |


<span style='font-size:large'>**How to Run:**</span>

Put the above in a data/ folder next to the notebook (like this):

```
bcl6-depmap/
├── bcl6_pipeline_tidyverse.ipynb
├── data/
│   ├── CRISPRGeneEffect.csv
│   └── ... (other files)
└── out/            (created when you run the notebook)
```

Then open the notebook and choose Kernel → Restart & Run All. Run the cells in order, because later cells use objects created by earlier ones.

<span style='font-size:large'>**Results:**</span>

1. <span style='font-size:small'>BCL6 dependency is restricted to germinal-center-derived lymphomas</span>
2. <span style='font-size:small'>High BCL6 expression is necessary but not sufficient for dependency</span>
3. <span style='font-size:small'>BCL6 dependency is co-essential with a germinal-center B-cell program</span>  
   (Figures I generated is a folder called output in P00)

<span style='font-size:large'>**AI Use:**</span>

<span style='font-size:large'>**Tool and model:** </span>

Claude (Opus 5.5)

<span style='font-size:large'>**What I used AI for:** </span>

Cell line classification: Used AI to help retrieve cell-line annotations from the Cellosaurus API using NCIt codes (C36080 for GCB and C36081 for ABC). This helped classify DLBCL cell lines by their cell of origin, with RRID matching used to connect the annotations to DepMap models.

Code debugging and generalization: Initially, I had specified individual file paths and assumptions about the input data. AI suggested making the pipeline more adaptable by implementing a file-search function that locates the required CSV files within the project directory and helper functions that identify gene columns and relevant metadata automatically. This also allowed the code to handle variations in file naming and column organization.

Handling edge cases: AI helped identify ways to make the pipeline more robust when certain conditions were not met. For example, the code skips statistical comparisons when the sample size falls below the predefined minimum, rather than producing potentially unreliable results. Similarly, optional analyses are skipped when the required genes or data are unavailable.

Troubleshooting: Used AI to diagnose coding errors and suggest modifications during development. I reviewed and incorporated the suggestions where appropriate.

<span style='font-size:large'>**What I verified independently:**</span>

Cross-checked the cell-line annotations retrieved through Cellosaurus against the corresponding cell-line records and identifiers.

Reviewed the cohort classification logic to ensure that lymphoma subtypes were assigned correctly and that specific DLBCL subtypes were identified before the broader DLBCL category.

Checked if the output values post changes matched with my intial finidings but then realized that ai had changed the threshold then reffered to papers and played around with the threshold to get some good hits like MEF2B.

