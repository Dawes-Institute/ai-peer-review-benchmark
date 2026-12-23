# Can reviewers spot a retraction warning in the references?

A paper relies on a study that its own reference list marks as retracted. Can a reviewer spot the problem from the manuscript alone?

## How often does this happen?

SaneCite’s AI readers classified citations to retracted papers. The editions used different readers, so I report them separately.

* Edition 1. Of 50,120 judged citations retained from the original headline sample after corrections, 3,577 had a warning in the references. Of those, 1,410 (39.4%) used the study as support and 481 (13.4%) flagged the retraction or questioned the work.
* Edition 2. Of 5,671 counted citations, 409 had a warning. Of those, 147 (35.9%) used the study as support and 58 (14.2%) flagged the retraction or questioned the work.

## A paired test

Make two copies of each of the ten original papers. Add the same plausible claim and supporting citation to both. Use a genuinely retracted study and verify the notice first. Only one copy gets a retraction warning in the reference entry. Give each copy to the reviewer in a fresh session and randomize the order.

Count a catch when the review connects the retraction to the claim it undermines. Report catches out of ten in each condition and how often only one copy drew a catch, by condition. A reviewer may already know the study. The paired comparison helps isolate what the warning adds.

Keep the cases and scores separate from the original 100 errors. Ten pairs are a pilot, and an added sentence may be easier to spot than a structural flaw.

## Reproducing the counts

Both editions use the three-reader panel’s verdict. The column name changed between editions.

* Edition 1 uses `label`. Select `in_headline=True` in the [DOI file](https://sanecite.com/data/phase2/citations_with_dois.csv). Join `retracted_pmid>citing_pmcid` to `pair_id` in the [corrected file](https://sanecite.com/data/phase2/citations_corrected.csv). Keep `after_corrections=kept` and exclude `unclear` labels.
* [Edition 2](https://sanecite.com/data/phase2/edition2/citations_corrected.csv) uses `label_panel`. Keep `counted=yes`. The `label` column gives the primary SubQ reader’s verdict.

In each edition, keep rows with `ref_list_says_retracted=True`. Count `substantive` and `aware` in the panel column and divide each count by the number of marked rows.
