# Uncertainty-Aware Fairness

The [experiment notebook](UAF_Experiments.ipynb) opens with the **JBI manuscript**. For a reading copy with the calculations hidden, download [UAF_Experiments.html](UAF_Experiments.html) and open it in a browser. It contains the same results and three manuscript figures. Some equations in the historical annex may need an internet connection to render.

The JBI analysis asks which records could resolve an inconclusive audit. In the Texas test roster, dividing 2,000 reviews equally raised the chance of passing from 63.73% to 91.21%. In MIMIC-III, the upper bound was 67.53% with 372 new reference deaths, historical rates and 40 comparisons. These estimates depend on the sampling design, the comparison family and the chosen interval rule.

## What the JBI cells check

| Evidence | Inputs and calculations |
|---|---|
| Table 3 and Table S15 | Recompute operating points from three cohort confusion matrices. |
| C3 · Table 4A and Table S14 | Compare 419 Black and 1,581 White stays with 1,000 per group. Recalculate binomial forecasts at calibration miss rates and test-roster probabilities under sampling without replacement. |
| C3 · Tables S25 and S38 | Replay 320 fixed-budget scenarios under seven rules with totals hidden and known. Binary plan labels yield 4,480 choices and scores without disclosing individual counts or hospital identifiers. |
| C3 · Table 4B and Section S22 | Reconstruct 800 decisions across 100 Texas scenarios from 2,249 archived plan probabilities. Count successful and unsuccessful requests, correct and missed deferrals, and total records requested. |
| C3 · Table 4C and Tables S18 and S19 | Show the reference miss counts contributing to the exact limit, the allowance per tail and the upper and normal results across 16 scenarios. Compare new and retained reference records and check the predictive bounds in Section S12. |
| C3 · Figure 3 and Section S8 | Check the 54.31% and 61.12% upper bounds by reconstructing both marginal count distributions and inverting the two tails. |
| C1 · Algorithm 1 and Section S3 | Recalculate joint Texas verdict changes under empirical binomial and Jeffreys predictive sampling. Summarize the reported hospital bootstrap draws. |
| C2 · Table S41 | Calculate fitted risks and sufficient counts for the sex comparison from reported variance components. |
| C4 · Sections S6 and S17 | Check net changes for a threshold proposal and matched decision rates for 126 alert additions. The 14 model replacements form a separate experiment. |

The notebook maps all four questions to the main figures and the supplement's 30 sections and 41 tables. It reproduces selected calculations. The figures are static exhibits. Model fitting, hospital resampling, individual review draws and other reported experiments are outside the scope of these checks.

## Running the calculations

Use Python 3.11 in a virtual environment. Install the pinned dependencies and register a kernel.

```bash
python -m pip install -r requirements.txt
python -m ipykernel install --user --name uaf --display-name "UAF experiments"
```

Open the notebook in Jupyter, select **UAF experiments**, and run the JBI cells in order through **C4**, stopping before **Historical annex**. The inputs and figures are embedded. The compressed Texas CSV in the Table 4B input cell expands into `jbi_rows`. Its checksum is verified before selection. No clinical database or network connection is required to compute these results.

The JBI outputs were calculated separately from the embedded aggregate inputs. The historical outputs are preserved from the earlier release. This edition has not been executed as a complete notebook. [manifest.json](manifest.json) records both scopes and the checksums of the notebook and reading copy.

## Historical annex

The earlier analysis retains its original 12 main tables, 101 technical-companion tables, figures, code and saved results. Its numbering is independent of JBI. In particular, its 160 pilot forecasts concern conclusiveness. Its execution record applies only to that material. The two external audit adapters are documented as recorded results and their implementations are not included.

## Data access and license

This repository distributes aggregate evidence. Access to the underlying [Texas-100X](https://github.com/bargavj/Texas-100X), [eICU](https://physionet.org/content/eicu-crd/2.0/) and [MIMIC-III](https://physionet.org/content/mimiciii/1.4/) records remains subject to the providers' conditions, including credentialed access for the two intensive care datasets. The repository code is released under the [MIT License](LICENSE).
