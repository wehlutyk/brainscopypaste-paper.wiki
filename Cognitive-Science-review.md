Don't forget to put all changes in blue so that the reviewers can get a quick view of how much/what has changed.

## Merged critiques

* No clear *prediction → result* path. So properly introduce *dynamical systems*, *cultural attractors*, *representation transformation process*, *in vivo/in vitro*, make predictions and relate them to more literature. [#14](https://github.com/wehlutyk/brainscopypaste-paper/issues/14).
* Missing literature to relate to: sentence recall (Potter & Lombardi), false memories (Deese), subjective organization (Tulving, Zaromb), working memory and attention (Jefferies), iterated learning (Kirby). [#15](https://github.com/wehlutyk/brainscopypaste-paper/issues/15).
* Messy feature selection: missing features (POS, phonological density, semantic similarity, features relative to sentence), and missing all-feature regression. [#16](https://github.com/wehlutyk/brainscopypaste-paper/issues/16).
* Results are based on several arbitrary decisions (feature selection, types of quotes, rules in substitution detection, binning, spam-filter). Convince the reader that differences in those choices don't change the results (i.e. no butterfly effect, slightly different choice → very different result). [#17](https://github.com/wehlutyk/brainscopypaste-paper/issues/17).
* Our claim on the "contractile" process needs demonstration; our evidence only lends to a hypothesis. [#18](https://github.com/wehlutyk/brainscopypaste-paper/issues/18).
* Suspicion of bias from single-substitution. [#19](https://github.com/wehlutyk/brainscopypaste-paper/issues/19).

## Detailed critiques

### Todd Gureckis

* Results based on several arbitrary decisions (feature selection, types of quotes, rules in substitution detection). Convince the reader that differences in those choices don't change the results (i.e. no butterfly effect, slightly different choice → very different result).
* Our claim on the "contractile" process needs demonstration; our evidence only lends to a hypothesis. And, we should relate to Iterated Learning tasks (Kirby, Griffiths, Kalish, Lewandowsky, ...), it's similar.
* Bad writing.

### Reviewer #1

* No clear *prediction → result* path, so it's confusing: theories introduced don't re-appear later in the discussion:
  * *Dynamical systems*, *cultural attractors*, and *representation transformation process* should be fleshed out, with examples, and interpreted with predictions, then narrowed down to quotation test case
  * Should thus reconnect to wider literature
  * Also missing literature on sentence recall
  * How do substitutions affect quotes (typification from Lauf), with semantic distance too or not?
  * *In vivo/in vitro* should be more developped
* Missing factors: POS (influences substitution rate?), phonological neighbourhood density (has expectations about those)
* No all-feature regression, there are likely interactions. Better way to eliminate features.
* Problem with sigma (coz single-substitution -- gives example), also suspicions that phi might be biased because of single-substitution.
* Binning, other detail questions, and features relative so sentence.

### Reviewer #2

* Missed literature on recall (Deese, Tulving, Zaromb).
* No semantics:
  * No word-word semantic similarity measure
  * Flaw in Network variables on FA: most substitutions are on low-freq words, so less well measured in FA. Network semantic measures should be based on corpus analyses (i.e.?).
  * If the question is to predict the new word, frequency+semantic similarity should do the job. Semantic similarity can be gotten with LDA, Topics, or the like, on the dataset.
* Looking at changing context of quotes would be very interesting (though we can't do it)

### Reviewer #3

* Missing robustness check on substitution detection
* Feature selection is messy and not well done. +why not show that all correlated features show the same pattern in suscept. and bias?
* Precision/recall analysis on spam-filtering (and precision is more important here)
* Convergence is a hypothesis, not demonstrated
* Interested in better dataset (→ gistr)
