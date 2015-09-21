# Class Notes
***
#### Applications of NLP
* Essay scoring in standardized testing
* Spelling suggestions
* Applications in Social Sciences

#### Morphology
Morphemes: smallest grammatical unit in a language. May or may not stand alone. (The smallest meaningful part of a word)

_Derivational_ Morphemes: Change the meaning or part of speech (building/noun vs build/verb)

_Inflectional_ Morphemes: Modify the qualities of the word
**Stemming**: The removal of the inflectional ending from words
- Laughing -> laugh, laughs

Regex for Stemming

[Jabberwocky](https://en.wikipedia.org/wiki/Jabberwocky)
Certain sounds evoke certain meanings in peoples minds

#### Is stemming useful?
For word counts and parts of speech tagging, it can be useful

## Tagging
Decent improvement in going from unigrams to bigrams
Only small improvements in going from bigrams to trigrams

Performance depends on amount of training data, tagset, differences between traing and test, and number of unknown words

### Evaluation Metrics
#### Binary Condition 
(correct, incorrect)

#### Set-based metrics
(precision, recall)
F-measure: a way to balance between precision and recall


### Debugging
#### Confusion Matrix
common errors