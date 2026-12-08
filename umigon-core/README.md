# Umigon-core

The classification engine for sentiment analysis. The basic operations are:
- decompose the text into n-grams
- create a version of the n-gram which is stripped from accents etc.
- for each of these two versions of the ngrams: if the ngram belongs to a pre-established lexicon, apply a heuristic for this term.
- the editable lists are in [umigon-static-files](https://github.com/seinecle/umigon-static-files). The [lexicon library](https://github.com/seinecle/umigon-lexicons) loads the lists and evaluates term-level conditions.

## Classify text

`UmigonController.runSingleLine(text, lang)` is an instance method. It returns a `Document` carrying the classification and the evidence used to reach it. The sentiment controller recognizes `en`, `fr` and `es`. An unsupported language returns a document without running the classifier.

Use [decision](../umigon-decision/) for rules that arbitrate between sentiment signals and [explain](../umigon-explain/) for rendering the result. The latter module contains the end-to-end classification tests.

# License

[MIT License](LICENCE.md).

# Credit
For academic use, cite this reference:

Levallois, Clement. “Umigon: Sentiment analysis on Tweets based on terms lists and heuristics”. Proceedings of the 7th International Workshop on Semantic Evaluation (SemEval), 2013, Atlanta, Georgia


# Contact
Clement Levallois, @seinecle on Twitter or https://clementlevallois.net
