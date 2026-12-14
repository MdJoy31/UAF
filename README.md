# Uncertainty-Aware Fairness in Machine Learning for Healthcare Audits

The [notebook](UAF_Experiments.ipynb) follows the paper and its supplement. Download the [HTML copy](UAF_Experiments.html) to read the saved results and three figures offline without installing software.

Which records should a hospital review after an inconclusive fairness audit? The target in these examples is an 80% chance that the entire interval for the gap in miss rates falls within ±10 percentage points.

In the Texas test cohort, dividing 2,000 reviews equally between Black and White patients raised the pass probability from 63.73% to 91.21% compared with historical allocation. In the MIMIC-III projection, increasing the Black sample alone could not raise the probability above 67.53% with 372 new White reference deaths. That bound assumes independent sampling at historical miss rates and equal error shares across 40 comparisons and the reference.

## What the notebook checks

| Evidence | Inputs and calculations |
|---|---|
| Table 3 and Table S15 | Recompute operating points from three cohort confusion matrices. |
| C3 · Table 4A and Table S14 | Compare 419 Black and 1,581 White stays with 1,000 per group. Recalculate binomial forecasts at calibration miss rates and test-roster probabilities under sampling without replacement. |
| C3 · Tables S25 and S38 | Replay 320 fixed-budget scenarios under seven rules with totals hidden and known. Binary plan labels yield 4,480 choices and scores without disclosing individual counts or hospital identifiers. |
| C3 · Table 4B and Section S22 | Reconstruct 800 decisions across 100 Texas scenarios from 2,249 archived plan probabilities. Count successful and unsuccessful requests, correct and missed deferrals, and total records requested. |
| C3 · Table 4C and Tables S18 and S19 | Show the reference miss counts contributing to the exact limit, the allowance per tail and the exact upper bounds and normal approximations across 16 scenarios. Compare new and retained reference records and check the predictive bounds in Section S12. |
| C3 · Figure 2 and Section S4 | Compare 4,200 and 5,000 deaths per group under independent sampling. Check the lower bound over the stated range of miss rates. |
| C3 · Figure 3 and Section S8 | Check the 54.31% and 61.12% upper bounds by reconstructing both marginal count distributions and inverting the two tails. |
| C1 · Algorithm 1 and Section S3 | Recalculate joint Texas verdict changes under empirical binomial and Jeffreys predictive sampling. Calculate the hospital bootstrap percentage from the reported draw count. |
| C2 · Table S41 | Calculate fitted risks and sufficient counts for the sex comparison from reported variance components. |
| C4 · Sections S6 and S17 | Check net changes for a threshold proposal and matched decision rates for 126 alert additions. The 14 model replacements form a separate experiment. |

The opening guide maps the 4 research questions to 30 supplementary sections and 41 tables. The notebook recalculates selected results from aggregate inputs. The figures are static. Model fitting, hospital resampling and individual chart reviews require data outside this release.

## Running the calculations

Use Python 3.11 in a virtual environment with access to Jupyter. Install the pinned dependencies and register the kernel.

~~~bash
python -m pip install -r requirements.txt
python -m ipykernel install --user --name uaf --display-name "UAF experiments"
~~~

Open the notebook in Jupyter, select **UAF experiments**, restart the kernel and run the cells in order. The calculations use embedded inputs and need no clinical database or network connection. The Table 4B input cell checks the compressed Texas data after decompression. The variable `jbi_rows` contains the resulting records.

The saved outputs come from separate aggregate checks. The assembled notebook has not been rerun end to end. The [manifest](manifest.json) records file checksums and distinguishes 800 collection choices from 100 paired comparisons across the same scenarios.

## Data access and license

This repository distributes aggregate evidence. Access to the underlying [Texas-100X](https://github.com/bargavj/Texas-100X), [eICU](https://physionet.org/content/eicu-crd/2.0/) and [MIMIC-III](https://physionet.org/content/mimiciii/1.4/) records remains subject to the providers' conditions, including credentialed access for the two intensive care datasets. The repository code is released under the [MIT License](LICENSE).
