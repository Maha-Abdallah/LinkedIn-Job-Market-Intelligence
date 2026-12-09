# LinkedIn-Job-Market-Intelligence
A Python-led analysis of 123,849 LinkedIn job postings, combining data quality, salary and skills analysis, NLP, machine learning, SQL, R, and Power BI reporting assets.

Python-led analytics of 123,849 LinkedIn job postings using SQL, R, NLP and machine learning, with salary, skills, industry and geography insights plus Power BI dashboard assets.

Project overview
This portfolio project explores a snapshot of public LinkedIn job advertisements. It examines job titles, employment types, experience levels, skills, industries, benefits, salary fields, geographic coverage, and job-description text. Python is the primary language; SQL and R provide supporting analysis, while Power BI assets support business-intelligence reporting.

The project also audits the requested February 2024 period. The source snapshot contains only 9 records with an original_listed_time in February 2024, so February is treated as a limited audit slice rather than a representative monthly labour-market sample. Main descriptive analyses and the NLP experiment use the full dataset.
Dataset source and attribution
- Dataset: https://www.kaggle.com/datasets/arshkon/linkedin-job-postings?utm_source=chatgpt.com
- Kaggle uploader / publisher: Arsh Koneru (arshkon)
- Dataset description: A collection of more than 124,000 job-posting records from 2023–2024, accompanied by related company, skills, industry, benefits, and salary information.
The raw dataset is not included in this repository. Download it from the Kaggle page above and follow the dataset page's current licence, attribution, and usage requirements before reusing or redistributing the source data.
Main findings
- The analysed posting table contains 123,849 records and 123,849 unique job IDs; no duplicate IDs or exact duplicate imported posting rows were identified.
- The data contains 24,423 distinct non-missing company names.
- Full-time roles account for 98,814 postings.
- The most frequent mapped job-skill tags include Information Technology, Sales, Management, Manufacturing, and Health Care Provider.
- Hospitals and Health Care is the largest industry tag group.
- The source-normalized salary field is available for approximately 29.1% of postings. The filtered USD-only subset used for salary summaries contains 36,006 records.
- A TF-IDF Logistic Regression model predicts the source-provided experience-level label with 68.25% accuracy and 0.603 macro F1 on a held-out sample. A compact two-hidden-layer neural-network experiment performs worse (0.273 macro F1), so Logistic Regression is retained as the stronger text-model baseline.
These results describe the supplied snapshot and should not be interpreted as live labour-market estimates or confirmed hiring outcomes.
Tools and methods
Python — primary workflow
- Import and inspect source tables
- Validate schema, identifiers, timestamps, missing values, and duplicates
- Clean and transform fields for analysis
- Perform descriptive statistics and exploratory data analysis
- Analyse employment type, experience level, salary, skills, industries, benefits, and geography
- Visualize distributions and group comparisons
- Apply NLP using TF-IDF on job text
- Train and evaluate Logistic Regression and a compact neural-network comparison
- Review interpretable model terms
- Create a SQLite database and export Power BI tables
SQL
SQLite queries cover grouped summaries, skill and industry joins, benefit counts, salary summaries, and February subset analysis.
R
A base-R script provides independent checks of row counts, date coverage, salary summaries, and a work-type/experience association. The script is included but was not executed in the build environment because Rscript was unavailable.
NLP and machine learning
NLP is applied to the supplied job-title and job-description text. The supervised target is the dataset-provided formatted_experience_level field. The neural-network experiment is a compact two-hidden-layer feed-forward model using 32 SVD components derived from TF-IDF features; it is not a transformer or a production language model.
Deep learning and computer vision scope
A small neural-network comparison is included because job-description text can be vectorized for a tabular/text classification experiment. OpenCV and image-based computer vision are not used because the supplied source tables do not contain image or video data.
Power BI
The powerbi/ folder contains a dashboard preview, theme, DAX measures, build guide, and import-ready fact, bridge, and summary tables. The dashboard preview is a static image; an editable .pbix file is not included.
Repository structure
python/
  run_analysis.py                 # Main reproducible Python pipeline

sql/
  job_market_analysis.sql         # SQL analysis queries
  linkedin_job_market.sqlite      # Generated SQLite database

r/
  crosscheck.R                    # Independent base-R checks

powerbi/
  PowerBI_Dashboard_Preview.png   # Static dashboard preview
  PowerBI_Theme.json              # Power BI theme
  DAX_Measures.dax                # DAX measures
  PowerBI_Build_Guide.md          # Dashboard assembly guide
  *.csv                           # Fact, bridge, and summary tables

visuals/
  *.png                           # Figures generated for the analysis

reports/
  LinkedIn_Job_Market_Research_Report.pdf
  LinkedIn_Job_Market_Programming_Companion.pdf
  tables/                         # Exported analysis tables and model results
  run_log.txt                     # Pipeline execution log

requirements.txt                 # Python dependencies
README.md
Reproducibility
1. Install dependencies
pip install -r requirements.txt
2. Download the dataset
Download the source files from Kaggle — LinkedIn Job Postings (2023–2024). Extract the relevant CSV files while preserving the expected source structure, including postings.csv and the related jobs/, companies/, and mappings/ directories.
3. Run the analysis
Using the extracted data directory:
python python/run_analysis.py --data-dir "path/to/extracted/source" --output-dir outputs
Or provide the downloaded dataset archive directly:
python python/run_analysis.py --data-zip "path/to/kaggle-download.zip" --output-dir outputs
The pipeline generates quality-audit results, summary tables, an SQLite database, NLP model outputs, research figures, and Power BI import files.
Included deliverables
- Research report: reports/LinkedIn_Job_Market_Research_Report.pdf — research-style report covering data provenance, date limitations, data quality, descriptive analysis, NLP/ML results, conclusions, and recommendations.
- Programming companion: reports/LinkedIn_Job_Market_Programming_Companion.pdf — annotated programming workflow with code examples, selected outputs, comments, recommendations, SQL/R excerpts, DAX examples, and the Python pipeline.
- Python pipeline: python/run_analysis.py.
- SQL assets: sql/job_market_analysis.sql and the generated SQLite database.
- R cross-check: r/crosscheck.R.
- Power BI assets: dashboard preview, theme, DAX measures, build guide, and import-ready tables.
- Visualizations and tables: generated chart images and analysis exports.
Limitations and responsible interpretation
- These records are public job advertisements, not applicant records, confirmed hires, or employer hiring outcomes.
- The source snapshot is not a live feed and is not necessarily representative of the current job market.
- Only nine records have an original_listed_time in February 2024; do not infer a representative February trend from this small slice.
- Salary information is incomplete and includes unusual values. Salary summaries use USD records with positive source-normalized values no greater than 1,000,000; the original source data is not silently overwritten.
- Missing remote-work flags are treated as Not stated, not as on-site roles.
- Text-model performance is evaluated against the publisher-supplied experience-level label. Job descriptions may contain language that directly reveals that label, so model performance is a diagnostic rather than evidence of general hiring prediction ability.
- R code is supplied for independent checking but was not run in the build environment. The Power BI dashboard preview is static; a native PBIX is not supplied.
Author
Maha Abdalla Aly
