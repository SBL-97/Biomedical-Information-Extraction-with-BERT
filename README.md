# Extracting participants, interventions and outcomes from clinical trial abstracts

This University of Bristol group project evaluated how well different methods recover **who participated, what intervention was studied and which outcomes were measured** from EBM-NLP abstracts. It compares rule-based extraction, biomedical transformers, prompting and a two-stage random-forest/CRF model. The [group report](reports/clinical-trial-extraction.pdf) describes the experiments, contributors and evaluation protocol.

## What changed with the evaluation criterion?

Across **178 common test documents**, the RF–CRF pipeline achieved the highest mean span F1 (0.392) and precision (0.702), but its participant-span F1 was only 0.134. PubMedBERT achieved the highest downstream query F1 (0.730). The first metric rewards matching annotated text boundaries. The query metric measures whether the extractions help retrieve the relevant documents.

## Follow the analysis

| Stage | Files |
| --- | --- |
| Prepare the annotations and inspect sentence labels | [Preparation and EDA](notebooks/01_data_preparation_and_eda.ipynb) |
| Check whether the sentence groups align with the PIO labels | [Clustering notebook](notebooks/02_preliminary_clustering.ipynb) and [stored clustering metrics](outputs/clustering_summary.csv) |
| Compare extraction methods | The [experiment notebooks](notebooks/) beginning with `03` cover rules, biomedical encoders, prompting and the decomposed pipeline. |
| Inspect the scoring | [Evaluation notebook](notebooks/4_Evaluation_Code.ipynb), [encoder predictions](outputs/Axis1B/) and [other saved outputs](outputs/) |

## Reproducing the experiments

The first notebook expects the extracted corpus at `../EBM-NLP-master/ebm_nlp_2_00` when launched from `notebooks/`. Obtain the annotations from the [EBM-NLP project](https://github.com/bepnye/EBM-NLP). The checked-in sentence tables and prediction CSVs support inspection without training the models.

Some experiment notebooks use the authors’ local directories. Before rerunning them, set their data and output paths for your machine. The evaluation notebook reads prediction files from its working directory. Point those reads to the corresponding files under `outputs/` and `outputs/Axis1B/`. Its RF–CRF input, `Axis2B_FULL_SUBMISSION.csv`, is absent from the checked-in outputs, so reproducing the full comparison also requires that prediction file. The group report contains the published comparison.
