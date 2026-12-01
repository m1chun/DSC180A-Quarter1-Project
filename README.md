# DSC180A-Quarter1-Project
### Group Members: Maya Sissel, Simone Rao, Margot Nissen, and Mieko Chun

## 1. Accessing the Data
We use the **Malawi Fifth Integrated Household Survey (IHS5) 2019–2020** from the 
World Bank Living Standards Measurement Study (LSMS). The data is free, but you need 
a World Bank Microdata account and must accept the terms of use, so it is not 
included in this repo.

1. Go to https://microdata.worldbank.org/catalog/3818/study-description
2. Log in or create a free account, then open the **Get Microdata** tab.
3. Download the **Stata** version of the data.
4. Unzip it and place the folder so this path exists:
   ```
   Malawi/data/raw/MWI_2019_IHS-V_v06_M_Stata/
   ```

The files used are:

| File | Contents |
|---|---|
| `ihs5_consumption_aggregate.dta` | household consumption, region, household size |
| `HH_MOD_B.dta` | household roster (demographics) |
| `HH_MOD_C.dta` | education |
| `HH_MOD_F.dta` | housing characteristics |
| `HH_MOD_L.dta` | durable assets |
| `HH_MOD_M.dta` | farm assets |

## 2. Dependencies
Python 3.10+ with the following packages:
- `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `jupyter`
- `rvp`: the allocation and welfare-surface package from Fischer-Abaigar et al. (2026) which can be accessed here https://github.com/unai-fa/relative-value-of-prediction

To install:
```bash
git clone <https://github.com/m1chun/DSC180A-Quarter1-Project.git>
cd DSC180A-Quarter1-Project
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install numpy pandas scikit-learn matplotlib jupyter
pip install git+https://github.com/unai-fa/relative-value-of-prediction.git
```

The figures use LaTeX for labels if it is installed. If not, matplotlib falls back 
to its built-in math rendering automatically, so no LaTeX install is required.

## 3. Reproducing the Results
Run the two notebooks in order:

```bash
cd Malawi
jupyter nbconvert --to notebook --execute --inplace 01-malawi-poverty-targeting-preprocessing-and-model.ipynb
jupyter nbconvert --to notebook --execute --inplace 02-malawi-poverty-targeting.ipynb
```

| Step | What it does | Output |
|---|---|---|
| `01-malawi-poverty-targeting-preprocessing-and-model.ipynb` | Cleans and merges the survey modules into one household-level dataset (11,434 households), then trains a LASSO model to predict log consumption on 10 random 75/25 train/test splits | `data/processed/survey_2019_2020.csv`, `data/seed/seed_0.csv` … `seed_9.csv` |
| `02-malawi-poverty-targeting.ipynb` | Loads the predictions and builds welfare surfaces and budget expansion paths under the step utility and the CRRA utility, plus the capacity vs. transfer size analysis | Welfare surface figures |

## AI and Human Contribution Statement
The code in this repository was largely adapted from existing code that our mentor, Professor Emily Aiken worked on. It comes from the code 
released with *On the Meta-Design of Allocation Problems* (Fischer-Abaigar et al., 2026), 
which was originally written for household survey data from Ethiopia. The code can be found at https://github.com/unai-fa/relative-value-of-prediction 
Our work consisted of editing and adapting this existing code to the 2019 Malawi Integrated Household 
Survey (LSMS).

Human contribution: Group members (Maya, Simone, Margot, and Mieko) made all decisions 
about how to adapt the code, including mapping Ethiopia variables to their Malawi 
equivalents, data cleaning, feature selection, and running the analysis.

AI contribution: Since the pipeline was already written, AI (Claude) was used 
only in a limited way, to help debug errors that came up while editing the existing code 
for the new dataset. AI did not write the pipeline or the analysis. AI was also used to help organize the repository for reproducibility (folder structure, relative file paths, and this README). AI assistance was used for improving the appearance of visualizations in the 01 notebook. All AI-suggested changes were reviewed and tested by group members.
