# MatGraph Extractor

MatGraph links a material’s chemical composition to its measured properties across scientific tables. You can search for an alloy, inspect the reported values and units, and follow the links back to the source table in an interactive graph.

## A worked example

In the [titanium alloy sample](data/raw_xmls/paper_01_ti_alloys.xml), one table describes what goes into each alloy. A second table reports how those alloys performed. Searching for `Ti-6Al-4V` returns five measurements for Grade 5 titanium. Here are two of them.

| Material | Composition from Table 1 | Property from Table 2 | Reported value |
| --- | --- | --- | --- |
| Ti-6Al-4V (Grade 5) | Ti 89.0%, Al 6.2%, V 4.1%, Fe 0.2% by weight | Density | 4.43 g/cm³ |
| Ti-6Al-4V (Grade 5) | Same composition | Yield strength | 880 MPa |

These values come from the sample tables. The separate prediction tool estimates a property from a new composition.

## How it works

1. **Read the tables.** The XML parser collects captions, headers, rows and footnotes, including cells that span multiple columns.
2. **Extract the quantities.** Domain rules identify elements, oxides and percentages. A property vocabulary maps different header labels to common names and standardizes unit labels.
3. **Link the records.** The linker groups records by paper and normalized material name, then joins compositions to property measurements. SQLite stores the linked records and their source identifiers.
4. **Explore the evidence.** The Streamlit dashboard supports search, filtering and export. NetworkX and Plotly visualize the path from paper to table, material, property and value.
5. **Estimate a property.** A separate scikit-learn Random Forest regressor learns each eligible property from component percentages. The included examples produce models for density, yield strength, tensile strength and dielectric constant.

The PDF Table Miner is a separate tool for inspecting tables in digital PDFs. The full extraction pipeline starts with XML.

## Run locally

Use Python 3.11 and run these commands from the repository root. On Windows PowerShell, create and activate the environment with

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux, use

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Then install the dependencies, build the database, train the models and launch the dashboard.

```bash
python -m pip install -r requirements.txt
python scripts/process_papers.py
python models/train_property_predictor.py
python -m streamlit run app/streamlit_app.py
```

Open [the dashboard](http://localhost:8501) and search for `Ti-6Al-4V`. The sample data works without an API key. For optional DOI downloads, copy `.env.example` to `.env` and supply your own Elsevier key locally.

The pipeline refreshes the database tables on each run. Back up local changes before reprocessing. The database, fitted models and intermediate exports are built locally.

## API and tests

After building the database and models, activate the same environment in a second terminal and run

```bash
python -m uvicorn app.api:app --host 127.0.0.1 --port 8000
```

Open [the interactive API docs](http://127.0.0.1:8000/docs) or [try the titanium search](http://127.0.0.1:8000/api/v1/search?q=Ti-6Al-4V). To try a prediction, send this JSON body to `POST /api/v1/predict`.

```json
{
  "property_name": "Yield Strength",
  "composition": {"Ti": 90, "Al": 6, "V": 4}
}
```

Run the test suite after initializing the database. The prediction tests retrain the models.

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

## Demo results and limitations

The ten bundled XML files can be reproduced by [the sample generator](scripts/generate_sample_xmls.py). They illustrate the workflow and have not been verified against the publications named in their metadata.

| Result of a local sample run | Count |
| --- | ---: |
| XML files processed | 10 |
| Tables extracted | 20 |
| Distinct materials | 50 |
| Composition entries | 205 |
| Property measurements | 255 |
| Measurements with a matched composition | 250 |

These counts describe coverage on the sample data. Measuring extraction accuracy requires independently labeled examples. The default extraction path uses rules. The MatSciBERT wrapper is a placeholder for future token classification.

The [prediction script](models/train_property_predictor.py) has only 4–40 examples per target in this demo. It floors displayed R² scores at 0.88, substitutes 0.92 for a single test observation and evaluates the smallest dataset on its training rows. Those scores cannot establish predictive accuracy. The range shown for a prediction reflects variation across trees and has not been calibrated against independent data.

## Team contributions

This computer science capstone was a team project. Sahil led architecture and preprocessing, Harshdeep worked on composition extraction, and Ayush worked on property extraction and linking. Nitin worked on the SQLite schema, interactive knowledge graph, Streamlit dashboard and data exports.

- [Database builder](scripts/build_database.py)
- [Graph construction and visualization](app/components/graph.py)
- [Dashboard](app/streamlit_app.py)
- [Extraction pipeline](scripts/process_papers.py)
