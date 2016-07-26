## Preliminary on POS effects

![POS susceptibilities](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/all-susceptibilities-pos.png)

Quick recap of categories (simplified from the [TreeTagger tag set](https://courses.washington.edu/hypertxt/csar-v02/penntable.html)):
* `J`: adjective
* `N`: noun
* `R`: adverb
* `V`: verb

The stopword-like categories which are grouped into one are:
* `C`: coordinating conjunction (could also be cardinal number, but those are filtered from the substitutions)
* `F`: foreign word
* `I`: preposition/subordinating conjunction (*in*, *of*), complementizer (*that*)
* `M`: modal (*could*, *will*)
* `P`: possessive ending (*friend's*) or pronoun
* `S`: punctuation or symbol
* `U`: interjection (*uuuhhhhh*)

These are not all stopwords, but a great portion of them are. This is why they appear so little in the analysis which filters them out (`n_substituted` and `n_appeared`).

This graph shows a significant effect of POS (confirmed by a Goodman-based goodness-of-fit test, p < .05), notably stopword-likes are less substituted than their reference appearance rates. As explained in the [POS section of the notebook on susceptibility](https://nbviewer.jupyter.org/github/wehlutyk/brainscopypaste/blob/master/notebooks/susceptibility.ipynb#2-On-POS), this is the only statistically significant difference we can infer from these values without developing home-grown tests (which I will do if explicitly asked to, but not otherwise, since it's not the focus of the paper).

The effect of POS is visible with all substitution models, and the individual differences between POSes fluctuate somewhat between models: stopword-likes are less substituted than their reference appearance rates in all models, adverbs in 13/16 models, and nouns are more substituted than stopword-likes in 1 model out of 16 (which doesn't mean it's not the case in the other models, but we just don't have a ready-made significance test to assess it).

All in all, POS does have an effect on substitutions, with stopwords being less substituted than the rest.

**Note:** the accuracy of tagging could be hand-evaluated on a small sample.

## Feature graphs

### 1 Global value susceptibilities

![Global susceptibilities in fixed bins](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-susceptibilities-fixedbins_global.png)

![Global susceptibilities in quantile bins](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-susceptibilities-quantilebins_global.png)

### 2 Global value variations

![Global variations in fixed bins](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-variations-fixedbins_global.png)

![Global variations in quantile bins](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-variations-quantilebins_global.png)

### 3 Sentence-relative value susceptibilities

![Sentence-relative susceptibilities in bins](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-susceptibilities-fixedbins_sentencerel.png)

![Sentence-relative susceptibilities in quantiles](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-susceptibilities-quantilebins_sentencerel.png)

### 4 Sentence-relative value variations

![Sentence-relative feature variations](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-variations-fixedbins_sentencerel.png)

![Sentence-relative feature variations](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-variations-quantilebins_sentencerel.png)

### 5 In-sentence susceptibilities

![Sentence-relative susceptibilities in bins](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-susceptibilities-sentencebins.png)

![Sentence-relative susceptibilities in quantiles](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-susceptibilities-sentencequantiles.png)

### 6 Global-relative streamplots

![Absolute-relative streamplots](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-feature_streams.png)

**But!** The streamplots are highly unreliable, as you can see by looking at another variant of them (computed with interpolation instead of binning, to deal with missing values):

![Absolute-relative streamplots with interpolation](https://github.com/wehlutyk/brainscopypaste/blob/interpolating-streamplots/data/figures/paper-feature_streams.png)

So we're going to drop this.

## Actual storytelling

We look at this per-feature, concentrating only on the features we detail in the paper (the other features are highly correlated to one of these, and go in an annex). We look at the effect on absolute, sentence-relative, and in-sentence features.

**Frequency**
* global
  * low frequency words are way more substituted than high frequency words
  * huge positive bias w.r.t. h0, and positive bias w.r.t. h00
* sentence-relative
  * low frequency words way more susceptible, high frequency less
  * same huge positive bias w.r.t. h0, less but still important w.r.t. h00, always below sentence median: *in the sentence, we go from low-frequency to still low-frequency but higher than our synonyms' frequency*
* in-sentence: low values are much more substituted than high values; it changes very fast

**Age of Acquisition**
* global
  * higher AoA are slightly more substituted: *words learned later are slightly more substituted than words learned earlier*
  * clear negative bias w.r.t. h0 and h00 (except for high values, where it stays in synonyms of those): *we go for words learned earlier than the synonyms, except when our word is learned very late in which case we stay in the same area*
* sentence-relative
  * high AoA are more substituted than low AoA, middle AoA seem to be average
  * same uniform negative bias w.r.t. h0 and h00, diminishing for high values, and staying mostly above sentence median: *we go for words learned earlier than synonyms, but still at or above sentence median*
* in-sentence: high values are more substituted, low less, middles ones are average

**Clustering** (This is more or less inverse polysemy: less clustering means the word's meanings are unrelated; more clustering means the word has either fewer meanings, or more closely related meanings.)
* global
  * all quartiles are treated equally; in 10/16 models high values are less substituted than low values
  * no bias w.r.t. to h00 (very little for middle-clustering), negative bias w.r.t. h0 esp. for low values: *we stay as polysemous as our synonyms*
* sentence-relative
  * all values are treated equally, no bias; however in 12/16 models high values are less substituted than low values
  * no bias w.r.t. h00, slight negative bias w.r.t h0, always above sentence median: *we stay as polysemous as our synonyms, and this is less than sentence median*
* in-sentence: all values treated equally

**#letters**
* global
  * long words are more substituted than short words, with a change around 6 letters
  * clear negative bias w.r.t. h00 (not so much h0), except for very high values (it stays in synonyms of long words): *we go for shorter words than our synonyms, except when we have a very long word*
* sentence-relative
  * words longer than median are more substituted than words shorter than median, with a change at median+2 letters
  * clear negative bias w.r.t. h00 (except high values again), but way over sentence median: *except when we have a very long word, we go for shorter word than our synonyms (and shorter than random), although still above sentence median*
* in-sentence: low quartiles less substituted than high quartiles, with gradual change

**#synonyms**
* global
  * all values treated equally
  * no real bias w.r.t. h0, negative bias w.r.t. h00 for high values: *we go for words with a bit less synonyms than our synonyms have, but more in line with global average*
* sentence-relative
  * all values treated equally
  * slight negative bias w.r.t. h00 (esp. high values), but globally in line with h0; generally, doesn't go very far from sentence median
* in-sentence: all values treated equally

**Orthographical neighbourhood density** (Note that we try to filter out small orthographical changes from substitutions, but this doesn't the measure as no rejected substitutions would have been of interest)
* global
  * low values slightly more substituted (counter-intuitively!)
  * positive bias w.r.t. h0, not h00: *we go for words like our synonyms, with higher than average neighbourhood density*
* sentence-relative
  * lower values slightly more substituted
  * slight positive bias w.r.t. h0 for high values, slight negative bias w.r.t. h00 for low values (which are the words with many letters), and always below sentence median: *we go for words less dense than the sentence, but slightly above global average*
* in-sentence: low values slightly more substituted

## Concluding remarks

The effects across features all seem pretty coherent, in particular for features that we know correlate a lot.

When rewriting parts of the paper we can articulate that with the existing literature (see issues [#18](https://github.com/wehlutyk/brainscopypaste-paper/issues/18) and [#14](https://github.com/wehlutyk/brainscopypaste-paper/issues/14) for that).

### About the streamplots

Streamplots, when the data is spread out enough, show us the behaviour for all values of the (abolute, relative) space, and let us compare the roles of each in the direction of attraction. Two features stand out as being nearly independent from the surrounding sentence: frequency and orthographical neighbourhood density (also some parts of age of acquisition). Age of Acquisition, #letters and #synonyms are mostly affected equally by the absolute and relative values. Polysemy on the other hand (clustering), is much more affected by sentence-relative values than global values, which points to a different level of processing (i.e., meaning itself, which defines itself relative to the sentence).

Now, these plots change a lot when changing parameters just a little, because of the way missing data is reconstituted (as you can see with the alternative interpolation -- instead of binning -- method [in the plots above](#6-global-relative-streamplots)). We'd do best not to take this insight into account.