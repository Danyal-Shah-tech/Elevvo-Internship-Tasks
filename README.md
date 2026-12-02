# Retail analytics and exploratory data analysis

Three Python notebooks completed during Danyal Shah’s data analyst internship at Elevvo Pathways in August 2025.

| Business question | Analysis |
|---|---|
| Which customers buy recently, often and at higher value? | [RFM customer segmentation](RFM_Analysis.ipynb) derives recency, frequency and monetary measures from transactions. |
| How do weekly retail sales vary over time? | [Retail time series](Time_Series_Analysis.ipynb) examines trends and seasonal patterns in Walmart sales. |
| How do Titanic survival rates differ across passenger groups? | [Titanic exploration](Titanic_EDA.ipynb) compares outcomes across class, age and gender. |

## Reproduce an analysis

Open a notebook in Google Colab and run its cells in order. The RFM notebook reads an Excel workbook from its configured URL. Titanic expects its passenger CSV at `/content/train.csv`. Retail expects the Walmart `train.csv` and `features.csv` in `/content/`. Use separate sessions for Titanic and retail because their training files share a name.

For local use, install the packages in `requirements.txt`, run `jupyter lab` and update the notebook input paths. The notebooks contain the charts and transformations for review.

## Interpretation and next steps

RFM describes purchasing history. A useful follow-up is checking whether customer segments remain stable in a later transaction window. Retail trend interpretation likewise benefits from a held-out period.

Refer to each original dataset provider for reuse terms.
