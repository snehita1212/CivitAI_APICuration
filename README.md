# CivitAI_APICuration
To investigate how popularity differs across model types on Civitai, and how engagement and image activity varies between them.

FILE DESCRIPTIONS

Civitai_ModelsAnalysis_Clean.ipynb
    Main notebook. Loads saved API extracts, cleans and validates
    model and image records, examines model composition and popularity,
    aggregates image engagement, integrates the datasets, calculates
    correlations and exports analytical data. The appendix documents
    the historical API extraction and version-ID validation procedures.

Second_Analysis.ipynb
    Supplementary analysis notebook. Uses df_analysis_full.csv to
    aggregate downloads, observed images and reactions by model type,
    produce comparative charts and calculate Spearman correlations
    across the four model types.

models_2025.jsonl
    Saved model extract: 3,699 records, one per eligible model.
    Contains identifiers, model type, creator, earliest version and
    publication information, popularity counts and extraction timestamp.

models_2025.csv
    Tabular model dataset: 3,699 rows and 18 columns. Includes model
    metadata and derived measures such as age in days, downloads per
    day, likes per 100 downloads and comments per 1,000 downloads.

images_expansion.jsonl
    Saved image extract: 185 model-level records containing nested
    image lists, representing 9,798 image-model associations before
    cleaning. Images were requested newest-first, up to 100 per model.

images_expansion.csv
    Flattened image extract: 9,798 rows and 12 columns, including
    model and image IDs, timestamps, version IDs and engagement counts.
    This is the raw association export; it retains 24 duplicate pairs.

df_analysis_full.csv
    Final integrated analytical dataset: 185 rows and 17 columns,
    one row per matched model. Contains model characteristics,
    popularity statistics and aggregated image engagement measures.
    Represents 9,774 cleaned image-model associations.

models_missing_dates.jsonl
    Six model records logged because publication dates were missing.
    Retained for extraction auditing; not used in the final analysis.

checkpoint.json
    Extraction progress metadata, including the next pagination cursor,
    pages completed, models examined and last update timestamp.
    Retained for auditing and potential resumption of collection.

3. REPRODUCING THE ANALYSIS

Requirements: Python 3, Jupyter Notebook or VS Code with a Jupyter
kernel, pandas, numpy, matplotlib, scipy and seaborn.

Install dependencies if necessary:
    pip install pandas numpy matplotlib scipy seaborn jupyter

Recommended directory layout (the notebooks use different relative
paths for their inputs):

    project/
        README.txt
        Civitai_ModelsAnalysis_Clean.ipynb
        Second_Analysis.ipynb
        civitai_extraction/
            checkpoint.json
	    df_analysis_full.csv
            models_2025.jsonl
            models_2025.csv
            models_missing_dates.jsonl
            images_expansion.jsonl
            images_expansion.csv

Run the main notebook from the project directory using Run All.
It uses the saved JSONL extracts and does not require API requests.
Its export cells write df_analysis_full.csv and images_expansion.csv
inside civitai_extraction/. Copy the regenerated df_analysis_full.csv
into the project directory before running Second_Analysis.ipynb,
which reads that file from its working directory. Alternatively, use
the supplied integrated CSV directly for the supplementary analysis.

The historical extraction code in the main notebook appendix is
reference material, not part of the executable analysis. Repeating
live collection is not necessary and may produce different results.

2. LIMITATIONS AND REPRODUCIBILITY NOTES

- Model pagination was incomplete; the sample is not a census or a
  representative random sample of the entire platform.
- The image sample deliberately oversamples less common model types.
  The initial 30-model pilot is not included in the saved image data.
- Observed images are capped at 100 per model and are not lifetime
  image totals. Image activity is not restricted to 2025.
- Image reactions are measured at collection time, without adjustment
  for image age. Deleted or restricted content may be absent.
- Version-ID verification was exploratory; the final dataset uses
  API-reported model associations rather than verified-only matches.
- The supplementary notebook includes charts with manually specified
  grouped values. If the underlying data change, update those values
  or generate the charts directly from the grouped DataFrame.
- Supplementary correlations are based on four model-type aggregates,
  not 185 independent model-level observations; interpret cautiously.
