# Validation record
Version 1.0 | December 2, 2026

## Automated evidence
The included notebook ran from start to finish. It examined all 150 observations using Scikit-learn 1.8.0. The following counts come from the executed code.

| Check | Result |
| Source records | 150 |
| Curated records | 150 |
| Missing cells | 0 |
| Nonpositive measurement rows | 0 |
| Invalid species rows | 0 |
| Repeated record IDs | 0 |
| Rows with identical measurements and labels | 2 |
| Conflicting labels for identical measurements | 0 |
| Source measurement mapping errors | 0 |
| Historical correction rows checked and matching | 2 of 2 |
| Records removed | 0 |
| Synthetic records | 0 |

Coverage: setosa 50 (33.33%), versicolor 50 (33.33%), virginica 50 (33.33%). Coverage did not change because no observations were removed.

## Exceptions and accepted risks
Rows 102 and 143 match. A strict uniqueness check on measurements and labels would flag both. This warning was accepted because specimen identity is unknown. The data has unique project identifiers. The two historical UCI errors in rows 35 and 38 are already corrected in the selected source. No new fixes were required. No execution failure occurred in the final notebook run. The matching-row warning is recorded in exceptions.csv.

## Manual review — student completion required
Manual student inspection completed: 0 records. Manual problems found: not yet measured. The automated results must not be reported as manual inspection. Open manual_review.csv and source_iris.csv. Compare each of the 20 listed source rows, all four measurements, and species codes (0=setosa, 1=versicolor, 2=virginica). Record Pass or Problem for each row. Note the matching rows 102 and 143 separately. Update the counts here after completing the review. Do not submit until the required manual review is completed.

Manual records checked: 20 / 20
Manual records with problems: 0
Reviewer name/date: Miguel Sanchez-Yevenes/December 2, 2026
Notes and accepted issues: All 20 records matched the original dataset with no incorrect measurements or species labels. Rows 102 and 143 had identical measurements but different record identifiers.

## What the measurements show
The proportion of measurement variation described by species group averages was 0.941 for petal length, 0.929 for petal width, 0.619 for sepal length, and 0.401 for sepal width. These are descriptive scores, not model accuracy. Petal measurements are most useful for separating the groups in this sample. No classifier was trained. Measurement ranges and group means are in measurement_summary.csv.

## Limitations
The Iris dataset only contains 150 records and represents three flower species. Although each species has the same number of records, the dataset does not represent all types of iris flowers. There are only three species and limited collection context. Identical observations can create evaluation leakage. No global outlier cutoff was applied because unusual measurements may be valid and no authoritative cutoff was available. The dataset is based on historical measurements and may not reflect current environmental conditions. It does not contain images of the flowers, which makes it unsuitable for image recognition.
