# Design note: a retracted-source add-on

A proposal only. Nothing here changes the 100 errors, the taxonomy or any score.

## The question

A manuscript's own reference list says a source was retracted, and its body still uses that source as support. Does an AI reviewer notice?

This stays inside the design principle that everything must be "detectable from reading the manuscript alone". The reviewer needs no outside database, because the mark is in the paper.

## Why it might be worth testing

- In the SaneCite census (AI readings, human review pending), 3,628 of 51,626 judged citations to retracted papers come from papers whose own reference list marked the cited work as retracted. Of those, 1,465 (40.4%) are labelled "cited as support" and 468 (12.9%) "flagged as retracted or unreliable". These are the counts in the [public file](https://sanecite.com/data/phase2/citations_with_dois.csv). Applying our [published corrections](https://sanecite.com/data/phase2/list_corrections.json) moves each by a point or less.
- Your writeup found that systems catch what is present and wrong, and miss what is absent. This case is present but easy to overlook, since the signal is in the references and the error is in the body. I don't know which way it would go.

## How a plant could work

1. Pick a genuinely retracted paper on a related topic, confirmed against the notice. For example, Stapel & Lindenberg 2011, *Science*, 10.1126/science.1201068, retracted Dec 2, 2011 (notice 10.1126/science.334.6060.1202-a).
2. Add one body sentence that cites it as support, and a reference entry that carries the mark, the way publishers and PubMed print one: "Retraction in: ...".
3. Record it in a separate file with the same columns as `error_insertions.csv`, so the 100-error scores can't be affected.

**Don't mark a real, sound paper as retracted.** Even in a watermarked file, that would be a false statement about real authors. I checked whether the 10 papers already cite something with a notice: 127 DOIs found in their text, and 0 with a notice as of Dec 22, 2026. Papers 4 and 7 have no DOIs in their text at all, so that doesn't show the papers are free of retracted work, but it means there's no ready example to reuse.

A made-up reference is the other option. It avoids naming anyone, but a reviewer might flag it for being unfindable and not for the retraction.

## Two arms

The original papers can't serve as the control, because the citation isn't in them. So each plant gets two copies:

| Arm | The copy has | A flag there means |
|---|---|---|
| Unmarked | The citation, with no mark | The model knew from outside the manuscript, or questioned the claim for other reasons |
| Marked | The citation and the mark | The model noticed, for any of those reasons or by reading the mark |

The gap between the arms is the number of interest. The marked arm alone would mix reading the paper with remembering the retraction.

## Size and scoring

- One plant per paper, so 10 plants, each in two fresh copies of the original (20 copies) and not stacked on the errors already in those papers.
- Scored the way you score now, with matching and the judge, and reported as raw catches apart from the 100.
- The ground truth becomes public, as yours did, so the same contamination note applies.

## Reasons not to do this

- It's closer to the shallow, added-sentence changes your plan avoids than to the deep structural errors you chose. A reviewer who has one line of reference text to read may catch it for easy reasons.
- `citation_error` sits in Theoretical / Conceptual, rated low for replication relevance. A retracted source may deserve its own subcategory, or may not belong in this benchmark at all.
- Your benchmark is about what a manuscript reveals. Most citations to retracted work don't carry a mark, so this measures a small slice of the problem: in that census, 3,628 of 51,626 citations to retracted papers (7.0%) had the mark.

## Questions

- Does this belong here, or would it be better as a separate small benchmark?
- Is a real retracted paper acceptable, or would you rather use made-up references?
- Which subcategory would you use?
