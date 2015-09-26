We're looking into using topic modeling for many aspects of our project in the upcoming months. Specifically, we think it can provide us the following interesting features:

1) Search the document corpus using topic modeling similarity.
2) Find the similarity between Q-A A-P and Q-P.

But besides those things, we are also simply exploring the topic space (bit of a pun).

# Vector generation methods

- Gensim methods
  - LSA, available on Gensim, search index
  - LDA, same
  - word2vec, same
- [GloVe vectors](http://nlp.stanford.edu/projects/glove/)
- [Composes Best Predict Vectors](http://clic.cimec.unitn.it/composes/semantic-vectors.html)

# Simple evaluations
These are using the equation format used in scripts/gensim/analog.py

## Analogical
- `compare(w('king') - w('man') + w('woman'), w('queen'))`
  - Should be high (e.g. > 0.6)
  - LSA: LDA: W2V: GloVe: CBP:
- `queenish=w('king') - w('man') + w('woman'); compare(queenish, w('queen')) - compare(queenish, w('king'))`
  - Should be positive (low is ok)
  - LSA: LDA: W2V: GloVe: CBP:
- `compare(w('putin') - w('russia') + w('usa'), w('obama'))`
  - Should be high
  - LSA: LDA: W2V: GloVe: CBP:
- `potusish = w('putin') - w('russia') + w('usa'); compare(potusish, w('obama')) - compare(potusish, w('putin'))`
  - Should be positive
  - LSA: LDA: W2V: GloVe: CBP:

## Synonymical
- `compare(w('democrat'), w('republican'))`
- `compare(w('democrat'), w('republican')) - compare(w('democrat'), w('