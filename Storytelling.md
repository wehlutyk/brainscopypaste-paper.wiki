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

This graph shows a significant effect of POS (confirmed by a Goodman-based goodness-of-fit test, p < .05), notably adverbs and stopword-likes are less substituted than nouns (compared to their reference appearance rates). As explained in the [POS section of the notebook on susceptibility](http://nbviewer.jupyter.org/github/wehlutyk/brainscopypaste/blob/master/notebooks/susceptibility.ipynb#3-On-which-POS-tags-do-substitutions-fall?), this is the only statistically significant difference we can infer from these values without developing home-grown tests (which I will do if explicitly asked to, but not otherwise, since it's not the focus of the paper).

The effect of POS is visible with all substitution models, and the pairwise differences between POSes is mostly stable, though with some fluctuations: in 13/16 models, nouns are more substituted than adverbs and stopword-likes (which doesn't mean it's not the case in the other models, but we just don't have a ready-made significance test to assess it), in 1 model it's only nouns more substituted than stopword-likes, and in 2/16 models we only know adverbs and stopword-likes are less substituted than their appearance rates.

All in all, POS does have an effect on substitutions, with nouns more substituted than adverbs or stopwords.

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

![Sentence-relative feature variations](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-variations-fixedbins_sentencerelpng)

![Sentence-relative feature variations](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-variations-quantilebins_sentencerel.png)

### 5 In-sentence variations

![Sentence-relative susceptibilities in bins](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-susceptibilities-sentencebins.png)

![Sentence-relative susceptibilities in quantiles](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-susceptibilities-sentencequantiles.png)

### 6 Absolute-relative streamplots

![Absolute-relative streamplots](https://github.com/wehlutyk/brainscopypaste/raw/master/data/figures/paper-feature_streams.png)

But **careful!** The streamplots are highly unreliable, as you can see by looking at another variant of them (computed with interpolation instead of binning, to deal with missing values):

![Absolute-relative streamplots with interpolation](https://github.com/wehlutyk/brainscopypaste/blob/interpolating-streamplots/data/figures/paper-feature_streams.png)

## Actual storytelling

We look at this per-feature, concentrating only on the features we detail in the paper (the other features are highly correlated to one of these, and go in an annex). We look at the effect on absolute and relative features, and add a comment from the combined streamplot which show the interaction of effects. **Note that the streamplot comments are unreliable due to the plots themselves being unreliable**.

**Frequency**
* globally
  * low frequency words are way more substituted
  * huge positive bias w.r.t. h0, and positive bias w.r.t. h00 except for very rare words (which are those learned later, with many letters)
* in sentence
  * low frequency words way more susceptible
  * same huge positive bias w.r.t. h0, slightly w.r.t. h00, always below sentence median: *in the sentence, we go from low-frequency to still low-frequency but higher than our synonyms' frequency*
* streamplot: the convergence front is nearly vertical, meaning the sentence-relative feature is not very important: *words are attracted towards to a value way above h0 pretty much independently of the frequency relative to the sentence*

**Age of Acquisition**
* globally
  * higher quartiles are slightly more substituted: *words learned later are slightly more substituted than other words*
  * clear negative bias w.r.t. h0 and h00 (except for high values, where it stays in synonyms of those): *we go for words learned earlier than the synonyms, except when our word is learned very late in which case we stay in the same area*
* in sentence
  * extreme quartiles, esp. high values, are more susceptible: *words learned late comparatively to the sentence are more susceptible*
  * same uniform negative bias w.r.t. h0 and h00, except high values: *we go for words learned earlier than synonyms, but still at or above sentence median*
* streamplot: the convergence front seems to have two regimes:
  * for words above sentence median, being further away from the median lowers the attraction point
  * for words below sentence median, only the absolute age-of-acquisition counts
  * so *words are attracted to a value way below h0, and that attraction points goes even lower if the word is way above sentence-median*

**Clustering** (This is more or less inverse polysemy: less clustering means the word's meanings are unrelated; more clustering means the word has either fewer meanings, or more closely related meanings.)
* globally
  * all quartiles are treated equally
  * no bias w.r.t. to h00, negative bias w.r.t. h0 for low values: *we stay as polysemous as our synonyms*
* in sentence
  * extreme quartiles are way more susceptible: *very polysemic or very non-polysemic words are more susceptible*
  * no bias w.r.t. h00, negative bias w.r.t h0, always above sentence median: *we stay as polysemous as our synonyms, and this is less than sentence median*
* streamplot: opposite to frequency, the front seems nearly horizontal, i.e. the absolute clustering value is not very important: *words are attracted to something slightly less polysemic than sentence median, and their absolute value modulates this only slightly (being more polysemic slightly strengthens the attraction to less polysemic)*

**#letters**
* globally
  * all quartiles are treated equally
  * clear negative bias w.r.t. h00 (not so much h0), except for high values (it stays in synonyms of long words): *we go for shorter words than our synonyms, except when we have a very long word*
* in sentence
  * extreme quartiles are way more susceptible: *words with very few letters and very many letters w.r.t. sentence are more substituted*
  * clear negative bias w.r.t. h00 (except high values again), but way over sentence average: *except when we have a very long word, we go for shorter word than our synonyms, although still above sentence median*
* streamplot: the attraction front seems to go along a regular negative slope, meaning both relative and absolute feature values are important; in fact *the two measures seem to have similar behaviours, going towards a value above sentence median but below h0*

**#synonyms**
* globally
  * low quartile slightly more substituted: *words with fewer synonyms are more substituted*
  * no real bias w.r.t. h0, negative bias w.r.t. h00 for high values: *we go for words with a bit less synonyms than our synonyms have, but more in line with global average*
* in sentence
  * extreme quartiles are more susceptible: *in a sentence, the words with very few or very many synonyms are more susceptible (so outliers, in a way)*
  * slight negative bias w.r.t. h00 (esp. high values), but globally in line with h0; generally, doesn't go very far from sentence median
* streamplot: similar to #letters, *both global and relative measures seem to have the same behaviour in attracting towards h0 and sentence median*

**Orthographical neighbourhood density** (Note that we try to filter out small orthographical changes from substitutions, which clearly biases this feature)
* globally
  * low quartile slightly more substituted (counter-intuitively! This could be because of our substitution filtering)
  * positive bias w.r.t. h0, not h00: *we go for words with higher than average neighbourhood density*
* in sentence
  * lower and very high values are more susceptible
  * slight positive bias w.r.t. h0, not h00, except for low values (which are the words with many letters), and always below sentence median: *we go for words less dense than the sentence, but slightly above global average*
* streamplot: the convergence front is nearly vertical, meaning sentence-relative feature is not very important: *words are attracted towards a density slightly above h0, independently of the sentence they are in*

## Concluding remarks

The effects across features all seem pretty coherent, in particular for features that we know correlate a lot.

When rewriting parts of the paper we can articulate that with the existing literature (see issues [#18](https://github.com/wehlutyk/brainscopypaste-paper/issues/18) and [#14](https://github.com/wehlutyk/brainscopypaste-paper/issues/14) for that).

### About the streamplots

Streamplots, when the data is spread out enough, show us the behaviour for all values of the (abolute, relative) space, and let us compare the roles of each in the direction of attraction. Two features stand out as being nearly independent from the surrounding sentence: frequency and orthographical neighbourhood density (also some parts of age of acquisition). Age of Acquisition, #letters and #synonyms are mostly affected equally by the absolute and relative values. Polysemy on the other hand (clustering), is much more affected by sentence-relative values than global values, which points to a different level of processing (i.e., meaning itself, which defines itself relative to the sentence).

Now, these plots change a lot when changing parameters just a little, because of the way missing data is reconstituted (as you can see with the alternative interpolation -- instead of binning -- method [in the plots above](#5-absolute-relative-streamplots)). We'd do best not to take this insight into account.