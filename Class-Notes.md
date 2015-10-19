## Applications of NLP
* Essay scoring in standardized testing
* Spelling suggestions
* Applications in Social Sciences

## Morphology
Morphemes: smallest grammatical unit in a language. May or may not stand alone. (The smallest meaningful part of a word)

_Derivational_ Morphemes: Change the meaning or part of speech (building/noun vs build/verb)

_Inflectional_ Morphemes: Modify the qualities of the word
**Stemming**: The removal of the inflectional ending from words
- Laughing -> laugh, laughs

Regex for Stemming

[Jabberwocky](https://en.wikipedia.org/wiki/Jabberwocky)
Certain sounds evoke certain meanings in peoples minds

### Is stemming useful?
For word counts and parts of speech tagging, it can be useful

# Parts of Speech Tagging
## 3 Kinds
n-gram
transformational
rule-based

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

# Language Models
Goal: compute the probability of a sentence or a sequence of words
`P(W) = P(w1, w2, w3...wn)`

We use the chain rule from probability theory.

## N-gram approximations
_The Markov Assumption_: probability of future event depends only on a limited history of preceding events.  
Bigram model: only look at preceding word
Trigram model: only look at the two preceding word  

Simplest Case: Unigram Model. Consider each word on its own.

Maximum Likelihood Estimate: How often did the word occur with the previous word divided by how often did the previous word occur. In other words, how many times did the previous word occur, and what percent of the time did this word follow that word?

# 6. Chunking

## Chunking in NLTK
- CONLL: Chunked Corpus
- SemCor (Semantic Corpus)
- Regex
    - A sequence of part-of-speech tags delimited using angle brackets ("\<DT\>\<JJ\>\<NN\>")
    - "\<NN\>+" matches one or more reps of the tag NN
    - "\<NN|JJ\>" matches the NN or JJ
    - Order of the rules matter

## Evaluating Chunking
### Metrics
- Precision: the fraction of the new chunks that are correct
- Recall: the fraction of the original chunks returned
- F-Score (F-measure): a combination of precision and recall (usually the "harmonic mean")
F = (2*precision*recall)/(precision+recall)

## Chunking vs Parsing
Chunking is a popular alternative to full parsing
- more efficient
- more robust
- often deterministic (only one solution)
- often sufficient

## IOB tags

## Collocation
### How to identify?

### Why think about them?
- Natural language generation
- Parsing / Chunking
- Better word counts and disambiguation

## Term Weighting
### TF-IDF
Term Frequency - Inverse Term Frequency  
w = (1 + log tf) x log(N / df)  

### PMI: Pointwise Mutual Information
From Manning & Schuetze: roughly a measure of how much one word tells us about another.  
Easy to compute  

Problems with PMI for Collocations: Low Counts  
- biased towards infrequent events
    - Laplace smoothing
- In NLTK, we can exclude infrequent words

## Information Extraction
extracting structured data from unstructured text  
Information Extraction = segmentation + classification + association

## Wordnet

### Homonymy
_Homographs_ same spelling, different meaning
_Homophones_ same sound, different meaning
_Homonyms_ same spelling, same meaning

### Polysemy
A _polysemous_ word has related meanings  
Most non-rare words have multiple meanings  
Example:
- The bank was constructed in 1875. (refers to a physical building)
- I withdrew the money from the bank. (refers to the institution)

### Synonym
Words that have the same meaning but are spelled differently  
But, not two words are really a perfect substitute for each other

[Graphwords](http://graphwords.com)

### Antonyms
Words that have opposite meaning and are spelled differently

### Hyponymy and Hypernymy
Hyper is above, more abstraction
Hypo is below, more detailed

### Synonymy
Difference between similarity and relatedness

# Machine Learning in Text Classification
bag of words: compare the count of word occurrences between documents  

## Naive Bayes
[Explanation: See Answer 2](http://stackoverflow.com/questions/10059594/a-simple-explanation-of-naive-bayes-classification)  
### Bayes' Rule
translates causal knowledge into diagnostic knowledge



