# US Road Accident Analysis Using Apache PySpark
STUDENT NAME:PRATHVIKA K NAIK
USN:4SF25CI114_3A

## Problem statement
Process and analyze a large real-world traffic accident CSV using Apache Spark. The project examines dataset structure and quality, detects malformed records, applies a justified schema, cleans and transforms the data, validates the result, and stores the processed dataset in Parquet format.

## Dataset
- **Name:** US Accidents (2016–2023)
- **File:** `US_Accidents_March23.csv`
- **Source repository:** https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023
- **Direct CSV:** https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023/resolve/main/US_Accidents_March23.csv?download=true
- **Reported source size:** 3.06 GB
- **Reported records:** 7,728,394
- **Reported columns:** Verify using the downloaded CSV header and notebook output. Some dataset descriptions refer to 47 fields, while the current dataset viewer exposes 46; the notebook reads the actual header rather than hard-coding the count.
- **Coverage:** 49 US states, February 2016–March 2023.

Do not commit the raw CSV or generated Parquet output to GitHub. Download the CSV when running the notebook.

## Environment
The notebook is prepared for **Google Colab** with PySpark installed from pip. The full CSV is approximately 3.06 GB, so ensure the runtime has enough free disk space and memory. A high-RAM runtime may be required. The notebook sets Spark shuffle partitions to 8 as a starting point; adjust based on the available runtime.

## Steps performed
1. Download the source CSV and record its exact file size.
2. Read the header and build a permissive raw schema with a corrupt-record field.
3. Print source columns, record count, schema, column count and sample rows.
4. Detect malformed records using `PERMISSIVE` mode and `_corrupt_record`.
5. Re-read using an explicit schema for numeric and boolean fields; keep identifiers and unverified categorical fields as strings.
6. Profile nulls, duplicates, descriptive statistics and domain validity checks.
7. Normalize text fields and parse timestamps.
8. Remove records missing essential fields and deduplicate by accident ID.
9. Preserve records with missing optional weather/location data; label selected missing categorical values as `Unknown`.
10. Derive year, month, hour, date, incident duration and severity label; add source metadata.
11. Validate final schema, record count, nulls and duplicate IDs.
12. Write Snappy-compressed Parquet, read it back and compare counts/schema.

## Transformation rationale
- **Text trimming:** removes accidental whitespace from state, city and weather labels.
- **Timestamp parsing:** enables time-based aggregation and date dimensions.
- **Required-field filtering:** excludes records without an ID, valid severity or usable start timestamp.
- **ID deduplication:** treats `ID` as the accident business key.
- **Unknown labels:** retains records where selected categorical values are missing.
- **Date dimensions:** supports accident trends by year, month and hour.
- **Duration:** estimates reported incident duration from start and end timestamps; invalid negative durations remain null.
- **Severity label:** converts the 1–4 severity code into readable categories.
- **Lineage column:** records the source dataset name.

## Data quality strategy
- `PERMISSIVE` mode retains parseable records and places malformed input in `_corrupt_record`; the notebook displays and counts these records.
- Null counts are calculated across source fields.
- Exact duplicate rows and repeated accident IDs are measured.
- Severity, coordinate, distance and humidity domain checks are reported.
- Essential missing/invalid fields are filtered. Optional weather measurements are not filled with arbitrary values.
- Duplicate IDs are removed using `dropDuplicates(["ID"])`.

## CSV vs Parquet
Parquet is columnar, stores data types, supports compression, column pruning and predicate pushdown. These features make it more efficient for repeated analytical queries than row-oriented text CSV.

## Run instructions
1. Open `US_Road_Accident_Analysis_PySpark.ipynb` in Google Colab.
2. Select a runtime with sufficient disk space and RAM.
3. Run cells from top to bottom. The notebook downloads the CSV to `/content/data/`.
4. Wait for all Spark actions and the Parquet write/read-back validation to finish.
5. Record the actual execution results in this README; do not copy estimated counts as measured results.
6. Take a screenshot of the generated `us_accidents_parquet` folder/Parquet part files in Colab's Files pane and save it as `screenshots/parquet_output.png`.
7. Commit the notebook, README and screenshot to your public GitHub repository.

## Results (fill after running)
| Metric | Actual result |
|---|---|
| Original CSV size | To be filled from notebook |
| Original row count | To be filled from notebook |
| Original column count | To be filled from notebook |
| Corrupted records | To be filled from notebook |
| Exact duplicate rows | To be filled from notebook |
| Duplicate IDs removed | To be filled from notebook |
| Final row count | To be filled from notebook |
| Final column count | To be filled from notebook |
| Parquet read-back row count | To be filled from notebook |

## Challenges and resolutions
- **Large download:** stream the download in chunks instead of loading the file into memory.
- **Schema uncertainty:** inspect the real CSV header and explicitly type known numeric/boolean fields.
- **Malformed records:** use permissive parsing and retain a corrupt-record field for inspection.
- **Missing values:** distinguish essential fields from optional measurements to avoid unnecessary row loss.
- **Large-scale processing:** use Spark DataFrame operations instead of loading the full dataset into Pandas.

## Conclusion
This project demonstrates a distributed data-processing workflow from raw CSV ingestion through schema validation, data-quality checks, meaningful transformations and Parquet storage. Complete the results table and observations only after a successful run on the downloaded dataset.

## Attribution
Dataset based on the US Accidents dataset by Sobhan Moosavi et al. Please retain appropriate attribution to the original dataset authors and consult the source repository's terms before redistribution.
