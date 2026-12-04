# Iris Dataset — Data Sheet
Version 1.1 (documentation update) | December 2, 2026

## 1. Motivation
The purpose of this project is to create a clean dataset for learning about flower classification. It is designed for students, teachers, and beginner data analysts. It helps users decide which flower measurements are useful for telling three species apart. This project uses the same dataset selected in the Week 13 blueprint. No new funding or collection was involved. Funding for the original research was not established.

## 2. Composition
There are 150 records. Each row represents a recorded flower observation. The data contains four measurements in centimeters and one species label. There are 50 records for each species: setosa, versicolor, and virginica. There are no personal details, images, or synthetic records. Two records have identical measurements and labels. Individual specimen identifiers are not available in the source.

| Field | Meaning | Type |
| record_id | Unique project identifier | Text |
| source_row | One-based row in the Scikit-learn source | Integer |
| sepal_length_cm | Length of sepal | Decimal |
| sepal_width_cm | Width of sepal | Decimal |
| petal_length_cm | Length of petal | Decimal |
| petal_width_cm | Width of petal | Decimal |
| species | Flower species | Category |

The table uses one row per observation because users need to compare measurements across species. Names are easier to understand than numeric labels. The two identifiers support tracing and should not be used as model features.

## 3. Collection
The historical measurements were collected by Edgar Anderson and used in Ronald Fisher's 1936 research. The project uses the corrected copy included in Scikit-learn 1.8.0 and the source is available through UCI. No new flowers were collected and no personal consent is needed for the contents of this file

## 4. Processing
The original source is preserved separately from the curated copy. The executed pipeline saved the source, added source row numbers, renamed measurement columns to include units, and converted the numeric target into a species name. The numeric target column was removed from the curated output because it repeated the same information as the species name. No measurement fields or observations were removed. There were no missing values to fill. No synthetic records were added.

Rows 102 and 143 have the same four measurements and species. They were retained because the source does not establish that they are the same specimen. Removing one would reduce virginica coverage from 50 to 49. Users must consider the matching rows if they use the data for model evaluation.

UCI documents historical errors in rows 35 and 38. The Scikit-learn version already matches the published corrections. The pipeline verified both rows. It did not make new corrections. All 150 records passed the automated required-field, positive-measurement, label, identifier and source-value checks. Automated tests cannot prove that the historical measurements are physically accurate. See the validation record for evidence and the remaining manual-review task.

## 5. Uses
The dataset is suitable for basic classification lessons, descriptive analysis, and comparing flower measurements. Petal measurements show the strongest separation between the three groups. It is not suitable for identifying every iris species because it contains only three species. It is not suitable for diagnosing plant diseases because it has no disease labels. It is also unsuitable for image recognition or climate research because it has no photographs, weather data, or complete location information.

A model trained on these data should not be treated as a reliable field identification system. For model evaluation, matching observations should be kept together in the same split to reduce leakage risk. This project does not train or deploy a model.

## 6. Distribution and maintenance
The project is distributed as a ZIP with the source and curated CSV files, executed notebook, documentation, and validation outputs. UCI identifies the original Iris dataset as CC BY 4.0. The dataset may be shared, adapted, and used commercially with proper attribution, a license link, and an explanation of changes. The license does not guarantee accuracy. No regular update schedule for the historical data was confirmed. The student curator should review issues before issuing a new numbered version. Report upstream errors through UCI or Scikit-learn's issue tracker.

## Downstream guidance
Start with curated_iris.csv and read the validation record. Use the four measurement columns to compare species. Keep record_id and source_row for tracing only. Do not use them as prediction features. Check the license before sharing.

## References
- Fisher, R. (1936). Iris [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C56C76
- UCI dataset and license: https://archive.ics.uci.edu/dataset/53/iris
- Scikit-learn loader: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html
- License: https://creativecommons.org/licenses/by/4.0/
- Issue tracker: https://github.com/scikit-learn/scikit-learn/issues
